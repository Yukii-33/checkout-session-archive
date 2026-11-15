# Open an e-commerce video checkout session

Run `cargo test --offline`, then set `INFRAI_API_KEY` and run `cargo run --offline`. Service listens on `127.0.0.1:3000`. Infrai gives one key and one base URL for room tokens and realtime events.

Send a paid, fulfilled order:

```sh
curl -X POST http://127.0.0.1:3000/checkout-sessions \
  -H 'content-type: application/json' \
  -d '{"order_id":"order-104","customer_id":"buyer-7","paid":true,"fulfilled":true,"receipt_text":"Order order-104 paid and shipped"}'
```

Response returns `status: "fulfilled"`, a room name, and a room token. Backend creates the room, mints a customer token, then publishes `order.updated` with receipt text on the order channel. That same `INFRAI_API_KEY` authenticates RTC and realtime calls to `https://api.infrai.cc`.

## Operational boundary

`receipt_text` stands in for a finished session artefact or receipt and gets published as event data. This sample makes no persistent storage. Gotcha: keep the server key backend-only; return just the customer room token to the browser. Room and channel derive from a stable order ID so one checkout traces across both capabilities.

## Decision check

`cargo test --offline` sends an unpaid, fulfilled order to the status rule and expects a validation error. A paid, unfulfilled order returns `awaiting_fulfillment`. Handler applies that decision before any remote resource is created. Test needs no credentials. Live call needs `INFRAI_API_KEY` and network.

## Setting up for real use: Checkout Session Archive

Code is kept minimal by design. Setup before production, specifics below for Checkout Session Archive.

**Account & key**

**Checkout Session Archive:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Checkout Session Archive: Realtime**
- **Checkout Session Archive:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`). Never ship the project key to the browser.

**Checkout Session Archive: Storage**
- **Checkout Session Archive:** Create the bucket with correct ACL/region up front (`POST /v1/storage/bucket/create`). Set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Checkout Session Archive:** Presigned URLs expire. Set the shortest workable lifetime. Persistent objects bill by GB·month. Add a TTL/lifecycle so unused blobs get reclaimed.