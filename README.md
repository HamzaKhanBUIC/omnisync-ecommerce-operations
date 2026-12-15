# OmniSync

> An in-memory inventory-sync engine for stores selling on both Shopify and WooCommerce: one master ledger takes HMAC-verified order webhooks, deducts stock under a per-SKU lock, and pushes the new level to every channel, so a sale on one store does not oversell the other.

**Status:** Prototype (Aug 2026; security hardening merged via [PR #1](https://github.com/HamzaKhanBUIC/omnisync-ecommerce-operations/pull/1)) · in-memory ledger; the Shopify and WooCommerce adapters are mocks, so no real store is connected · 74 tests pass across 13 files (`npm test`, verified on Node 24.15.0)
**Demo:** none yet (no video or live deployment)

![OmniSync operations console](docs/assets/dashboard_preview.png)

*The dashboard is real, but parts of it are scripted: the throughput chart uses random values and the "chaos" console is an animation (`src/frontend/app.js`).*

## How it works

1. A signed webhook arrives at `/api/v1/webhooks/shopify/:storeId` or `/api/v1/webhooks/woocommerce/:storeId`. Unknown stores or mismatched platforms return `404`; unconfigured store secrets fail closed with `503`. Otherwise the HMAC-SHA256 signature is checked over the raw body with a timing-safe compare.
2. An idempotency guard (`IdempotencyGuard.reserve()`, 24-hour TTL) claims both the event ID and order key (`order:<storeId>:<orderId>`) synchronously before the first `await`, blocking concurrent duplicate deliveries and alternate event IDs for the same order (stockout rejections release the keys so orders can be retried after restock).
3. The ledger (`src/backend/ledgerEngine.ts`) applies a signed stock delta under a per-SKU lock, in a single process, and appends to an audit log.
4. Updated levels go through an in-process event emitter to the **mock** channel adapters (`src/integrations/channelAdapter.ts`), which write to local maps. Nothing calls Shopify or WooCommerce.
5. A drift check compares channel stock to the ledger and corrects differences. It runs only when you call `POST /api/v1/reconciliation/trigger`.

Also included: four warehouse locations with transfers, bundle SKUs that deduct their components, a three-state circuit breaker, per-channel token-bucket limiters, and a server-sent-events stream of CloudEvents-shaped messages.

## Quickstart

Requires Node.js 22.18 or newer (the code runs `.ts` files directly through Node's type stripping; the repo was tested on Node 24.15). There are no runtime dependencies, so no install step is needed to run.

```bash
git clone https://github.com/HamzaKhanBUIC/omnisync-ecommerce-operations.git
cd omnisync-ecommerce-operations
cp .env.example .env    # set OMNISYNC_API_TOKEN, SHOPIFY_WEBHOOK_SECRET, WOO_WEBHOOK_SECRET
npm test                # 74 tests (incl. subtests) across 13 files, ~33 s
node --env-file=.env src/index.ts   # or npm start -> http://localhost:3000
```

`npm start` runs `node src/index.ts` and seeds a demo catalog of 5 SKUs and two demo stores (`store_shopify_us`, `store_woo_eu`). Without configured secrets/token, the server still starts for read-only inspection and prints `[security]` warnings while rejecting webhook and mutating routes with `503` (fail closed).

`npm run build` (`tsc`) currently fails with type and config errors; it is not needed to run or test.

## Configuration

Copy [`.env.example`](.env.example) to `.env`. All security settings fail closed (`503`) when unset:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `3000` | HTTP port |
| `OMNISYNC_API_TOKEN` | unset | Bearer token required for mutating routes (`/adjust`, `/transfer`, `/reconciliation/trigger`); returns `503` when unset |
| `SHOPIFY_WEBHOOK_SECRET` | unset | HMAC signing secret for `store_shopify_us`; returns `503` when unset |
| `WOO_WEBHOOK_SECRET` | unset | HMAC signing secret for `store_woo_eu`; returns `503` when unset |
| `ALLOWED_ORIGINS` | unset | Comma-separated exact CORS origins (unset = no cross-origin headers; same-origin UI needs no entry) |
| `AUTO_START` | unset | Set `true` to start the HTTP server when `src/index.ts` is imported |
| `NODE_ENV` | unset | Set `test` to prevent auto-starting when imported by test files |

## API

| Method | Endpoint | Auth / Behavior | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Public | Uptime and store counts |
| `GET` | `/api/v1/inventory` | Public | Ledger stock and channel mappings (optional `sku` filter; not paginated) |
| `POST` | `/api/v1/inventory/adjust` | Bearer `OMNISYNC_API_TOKEN` (`503` if unset, `401` if invalid) | Manual stock adjustment |
| `POST` | `/api/v1/inventory/transfer` | Bearer `OMNISYNC_API_TOKEN` (`503` if unset, `401` if invalid) | Transfer between warehouse locations |
| `GET` | `/api/v1/orders` | Public | Order stream |
| `GET` | `/api/v1/audit` | Public | Ledger audit trail |
| `POST` | `/api/v1/reconciliation/trigger` | Bearer `OMNISYNC_API_TOKEN` (`503` if unset, `401` if invalid) | Run the drift check |
| `GET` | `/api/v1/circuit-breakers` | Public | Circuit breaker states |
| `GET` | `/api/v1/events/stream` | Public | Server-sent events |
| `POST` | `/api/v1/webhooks/shopify/:storeId` | `X-Shopify-Hmac-Sha256` (`503` if secret unset, `404` unknown store, `401` bad HMAC) | Shopify-style order webhook |
| `POST` | `/api/v1/webhooks/woocommerce/:storeId` | `X-WC-Webhook-Signature` (`503` if secret unset, `404` unknown store, `401` bad HMAC) | WooCommerce-style order webhook |

## Limitations

- **All state is in memory.** There is no database, no persistence and no multi-process support. A restart resets everything. There is no PostgreSQL, Prisma, transactional outbox or version-based concurrency control.
- **Channels are mocked.** No request is sent to Shopify or WooCommerce. Latency and rate-limit behavior are properties of the mocks. No latency benchmark exists in the repo.
- **Security hardening merged ([PR #1](https://github.com/HamzaKhanBUIC/omnisync-ecommerce-operations/pull/1)):**
  - Webhook secrets (`SHOPIFY_WEBHOOK_SECRET`, `WOO_WEBHOOK_SECRET`) and mutating API auth (`OMNISYNC_API_TOKEN`) now come from environment variables and fail closed with `503` when unset (with `404` on unknown store IDs/platform mismatches and `401` on invalid signatures/tokens).
  - CORS uses an explicit `ALLOWED_ORIGINS` allow-list instead of wildcard `*`.
  - `IdempotencyGuard.reserve()` claims event and order keys synchronously before `await`, blocking concurrent duplicate deliveries; `src/shared/validation.ts` enforces integer bounds, allowed adjustment reasons/warehouses, identifier lengths, and a `1 MB` body cap (`413`).
- **Remaining security/UI caveats:**
  - Read-only routes (`/health`, `/api/v1/inventory`, `/api/v1/orders`, `/api/v1/audit`, `/api/v1/circuit-breakers`, `/api/v1/events/stream`) are unauthenticated by design.
  - The dashboard (`src/frontend/app.js`) prompts for `OMNISYNC_API_TOKEN` in memory for mutating actions, and still renders order and inventory fields with `innerHTML`.
- **Dashboard** values for throughput and the chaos console are simulated (`src/frontend/app.js`).
- **Docs in `docs/` and `testing/` still describe PostgreSQL, Redis and production operations**, which do not match the code. Treat them as design notes.
- The Python scripts under `scripts/` only print hard-coded data; they do not call the server.

## License

MIT. See [LICENSE](LICENSE).
