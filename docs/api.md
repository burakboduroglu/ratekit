# API

| Method | Path | Success | Errors |
| --- | --- | --- | --- |
| `POST` | `/v1/events` | `202 Accepted` with `{eventId, accountId, status: "ACCEPTED"}`; the event is stored in Kafka | `400` invalid event, `422` `occurredAt` is in the future or in a month closed for billing, `503` Kafka did not acknowledge |

```json
{
  "eventId": "evt-0001",
  "accountId": "acc-demo",
  "meter": "sms",
  "quantity": 2,
  "occurredAt": "2026-10-03T10:00:00Z"
}
```

- `eventId` must be unique per account; it is the idempotency key.
- `quantity` is a positive whole number in the meter's smallest unit.
- `occurredAt` is when the usage happened, not when it was sent. It selects the tariff version and the billing month. It may be at most 5 minutes ahead of the server clock, and a month's usage is accepted until one hour after the month ends; after that the month belongs to billing and the event gets `422` ([ADR 0007](adr/0007-event-time-window.md)).

Swagger UI is at `http://localhost:8081/swagger-ui.html` and the raw spec at `http://localhost:8081/v3/api-docs` while `ingest` runs.

`rating` (port 8082) manages accounts and their prepaid balance, documented at `http://localhost:8082/swagger-ui.html`:

| Method | Path | Success | Errors |
| --- | --- | --- | --- |
| `POST` | `/v1/accounts` with `{"accountId": "acc-42"}` | `201` with `{accountId, balance}`; the balance starts at `0.0000` | `400` invalid id, `409` already exists |
| `GET` | `/v1/accounts/{accountId}` | `200` with `{accountId, balance}` | `404` no such account |
| `POST` | `/v1/accounts/{accountId}/top-ups` with `{"topUpId": "tu-1", "amount": "10.00"}` | `201` credited, or `200` if this `topUpId` was already credited (nothing changes); both return the new balance | `400` amount not positive or more than 4 decimals, `404` no such account, `409` `topUpId` reused with another amount |

Money enters a balance only through a top-up, and the caller-chosen `topUpId` makes a retry safe ([ADR 0008](adr/0008-accounts-and-top-ups.md)).

Tariffs are managed on the same port:

| Method | Path | Success | Errors |
| --- | --- | --- | --- |
| `POST` | `/v1/tariffs` with `{"meter": "sms", "model": "FREE_QUOTA_THEN_FLAT", "effectiveFrom": "2026-11-01T00:00:00Z", "params": {"freeUnits": 100, "rate": "0.05"}}` | `201` with the stored version; `effectiveFrom` may be omitted for "now plus the cache TTL" (30 s) | `400` unknown model or parameters rating could not price with, `409` the meter already has a version starting at that instant, `422` `effectiveFrom` is earlier than now plus the cache TTL |
| `GET` | `/v1/tariffs?meter=sms` | `200` with the meter's versions, oldest first | |

A version is never edited: a price change is a new version, starting at least one tariff-cache TTL (30 s by default) from now, so every rating instance has dropped the old versions before the new one applies ([ADR 0012](adr/0012-tariff-cache.md)). New parameters are checked with the same code rating prices with, so a tariff rating could not read never gets in ([ADR 0009](adr/0009-tariff-versions-api.md)). Every `/v1` call on the three services needs a key in an `X-Api-Key` header once keys are configured, which compose does: `shop` (`events:write`), `operator` (read and write on accounts, tariffs and billing) and `readonly` (the read scopes), with local defaults that `SHOP_API_KEY`, `OPERATOR_API_KEY` and `READONLY_API_KEY` override. A missing or unknown key gets `401`, a known key without the endpoint's scope `403`. Actuator and Swagger stay open ([ADR 0017](adr/0017-api-keys-with-scopes.md)).

`billing` (port 8083) has its own API, also documented at `http://localhost:8083/swagger-ui.html`:

| Method | Path | Success | Errors |
| --- | --- | --- | --- |
| `POST` | `/v1/invoice-runs` with `{"period": "2026-09"}` | `200` with `{period, invoicesCreated, alreadyInvoiced}` | `400` invalid period, `409` the month has not ended, rating has not yet rated everything accepted for it, or its charges have not all reached billing, `503` Kafka could not be asked |
| `GET` | `/v1/invoices/{accountId}?period=2026-09` | `200` with the invoice: lines per meter, adjustments for late usage of earlier months, and the total | `400` invalid period, `404` no such invoice |

Amounts are decimal strings with four digits (`"0.2500"`) so no client rounds them as floating point.
