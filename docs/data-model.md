# Data model

| Table | Purpose | Key rule |
| --- | --- | --- |
| `accounts` | Prepaid balance per account | `CHECK (balance >= 0)` |
| `tariffs` | Tariff versions per meter, model parameters as JSON | Unique `(meter, effective_from)`; never edited, a price change is a new row |
| `processed_events` | Idempotency ledger | Primary key `(account_id, event_id)` |
| `charges` | One priced charge per processed event | Foreign key to `processed_events`, unique `(account_id, event_id)` |
| `rejected_events` | Events refused for lack of balance, with what they would have cost | Foreign key to `processed_events` |

`billing` has a database of its own (ADR 0019), with its own Flyway history (`billing_schema_history`):

| Table | Purpose | Key rule |
| --- | --- | --- |
| `invoices` | One invoice per account and month, with the total | Unique `(account_id, period_start)`: the guard that makes a run repeatable |
| `invoice_lines` | One line per meter on an invoice | Primary key `(invoice_id, meter)` |
| `invoice_adjustments` | Late usage of an earlier, already invoiced month, per month and meter | Primary key `(invoice_id, original_period_start, meter)` |
| `invoiced_periods` | Months whose invoice run has completed | An unbilled charge of such a month is late |
| `charges` | billing's copy of every charge, delivered over Kafka, with the invoice that billed it | Primary key `(account_id, event_id)`: a redelivery stores nothing; `invoice_id` is set once, so a charge is billed once |
| `charge_feed_watermarks` | The newest progress marker per partition of `charges` | An invoice run waits until every partition's marker is newer than its check |

`rating` adds `charge_outbox`: one row per charge, written in the charge's transaction and marked sent once Kafka has acknowledged it. The contract between the services is `ChargeEvent` in `common` ([ADR 0019](adr/0019-billing-database-and-charge-outbox.md)).

Tariff parameters are stored as JSON, one shape per model:

| Model | `params` |
| --- | --- |
| `FLAT` | `{"rate": "0.05"}` |
| `FREE_QUOTA_THEN_FLAT` | `{"freeUnits": 100, "rate": "0.10"}` |
| `TIERED` | `{"tiers": [{"upTo": 100, "rate": "0.10"}, {"upTo": null, "rate": "0.05"}]}`, bounds ascending, the last tier unbounded |

Rates keep full precision; only the final charge is rounded (scale 4, half-even). Schema changes are Flyway migrations in `rating/src/main/resources/db/migration`.
