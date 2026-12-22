<div align="center">

<img src="assets/ratekit-mark.svg" alt="ratekit logo" width="130">

# ratekit

**Open-source usage metering and rating engine: usage events in, priced charges out.**

[**Quick start →**](#quick-start)

[![CI](https://img.shields.io/github/actions/workflow/status/burakboduroglu/ratekit/ci.yml?branch=main&label=ci&style=flat-square)](https://github.com/burakboduroglu/ratekit/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/burakboduroglu/ratekit?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/burakboduroglu/ratekit?style=flat-square)](https://github.com/burakboduroglu/ratekit/commits)

![Java](https://img.shields.io/badge/Java-21-000?style=flat-square&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-000?style=flat-square&logo=springboot)
![Kafka](https://img.shields.io/badge/Kafka-4.3-000?style=flat-square&logo=apachekafka)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-000?style=flat-square&logo=postgresql)
![Maven](https://img.shields.io/badge/Maven-multi--module-000?style=flat-square&logo=apachemaven)

</div>

---

ratekit takes a stream of usage events (an SMS sent, a megabyte used, a minute called), decides what each one costs under the tariff that applied at that moment, and records the charge. It is the core of a prepaid charging and billing system, kept small enough to read in an afternoon.

> **Status: early development.** Ingest, rating, prepaid balance deduction, failure handling (retry and dead-letter) and monthly invoicing work end to end. Metrics and a k6 load test are in place; longer soak and spike load tests are still to come; see [Status](docs/status.md).

## What it is

An event enters through a REST endpoint and is written to Kafka. A rating service reads it, prices it against versioned tariffs, takes the charge from the account's prepaid balance and stores it in PostgreSQL. The pieces are separate services so each can scale and fail on its own, and Kafka sits between them so a slow or restarted service never loses an event.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ratekit-flow-dark.svg">
  <img src="assets/ratekit-flow.svg" alt="Animated diagram: usage events enter through ingest, are written to the usage-events Kafka topic (three partitions, keyed by account), are read by rating and stored in PostgreSQL. A duplicate event is skipped and an event the account cannot afford is rejected. billing turns the stored charges into monthly invoices." width="900">
</picture>

<sub>Events flow from the usage source through ingest and Kafka to rating and PostgreSQL. A redelivered event is skipped; an event the account cannot afford is rejected.</sub>

</div>

## Highlights

| | Feature | How it works |
| --- | --- | --- |
| 1 | **At-least-once with idempotent consumers** | Kafka may deliver a message twice. The primary key `(account_id, event_id)` on `processed_events` makes the second attempt insert zero rows, so it is detected and skipped. ratekit never claims exactly-once. |
| 2 | **Ordering per account** | The account id is the Kafka key, so one account's events stay in one partition and are consumed in order. |
| 3 | **Versioned tariffs** | A tariff is never edited. A price change is a new row with a later `effective_from`, so an old event is always priced with the tariff that applied when it happened. |
| 4 | **Three price models** | Flat, graduated tiers, and a free quota followed by a flat rate. Each is a strategy behind one `PriceModel` interface. |
| 5 | **Usage accumulates across events** | Free quotas and tiers count the whole calendar month (UTC), so an event that crosses a quota or a tier boundary is split correctly. |
| 6 | **Exact money** | `BigDecimal` only, scale 4, half-even rounding, rounded once per charge. Unit prices keep full precision. See [ADR 0001](docs/adr/0001-money-and-rounding.md). |
| 7 | **Prepaid hard stop, safe under concurrency** | One `UPDATE ... WHERE balance >= x` checks and deducts in a single step, so racing events can never overspend a balance. A test fires 60 events at a balance that fits 10: exactly 10 are accepted. See [ADR 0002](docs/adr/0002-balance-deduction.md). |
| 8 | **Nothing is silently lost** | Transient failures are retried with exponential backoff; permanent ones are dead-lettered at once with the original key, the original coordinates and the stack trace in headers. An unreadable message is kept byte for byte. See [ADR 0004](docs/adr/0004-retry-and-dead-letter.md). |
| 9 | **Idempotent monthly invoicing** | One invoice per account and month, guaranteed by a unique key and `ON CONFLICT DO NOTHING`: running twice, or four runs at once, still yields each invoice once. Accounts are processed in keyset-paged batches, each invoice in its own transaction. See [ADR 0005](docs/adr/0005-invoicing.md). |
| 10 | **Safety lives in the database** | `CHECK (balance >= 0)`, unique and foreign keys reject bad data even if application code is wrong. |
| 11 | **Framework-free domain** | The pricing logic has no Spring, Kafka or JDBC imports; a test fails the build if one appears. |
| 12 | **Documented API** | OpenAPI spec and Swagger UI generated from the code. |
| 13 | **Tested against the real thing** | Integration tests run against real Kafka and PostgreSQL containers via Testcontainers. |
| 14 | **Layered code, one job per class** | Controller, service, repository, mapper, DTO and config each live in their own package; see [Code structure](docs/code-structure.md) and [ADR 0003](docs/adr/0003-package-structure.md). |
| 15 | **One command, whole stack** | `docker compose up -d --build` builds three small images (multi-stage, JRE only, non-root user) and starts PostgreSQL, Kafka and the services in dependency order, each with a health check. See [`docs/specs/local-dev.md`](docs/specs/local-dev.md). |
| 16 | **CI on every push and pull request** | GitHub Actions builds and runs all unit and integration tests (real Kafka and PostgreSQL via Testcontainers), then builds the three service images in parallel. Images are built, not published. See [`.github/workflows/ci.yml`](.github/workflows/ci.yml). |
| 17 | **Observable and measured** | Every service exposes health and Prometheus metrics (events by outcome, rating time per event as a histogram, dead letters by cause, invoices). Performance claims come from a k6 load test and are in [`docs/perf.md`](docs/perf.md), with the machine and the limits stated. See [ADR 0006](docs/adr/0006-metrics.md). |

## Quick start

Requires a container runtime with Compose (Docker or Podman). To build and test from source you also need JDK 21 and Maven 3.9+.

**The quickest tour:** start the stack, then `scripts/demo.sh` (add `--invoice` to also invoice last month). It prints every request and answer: tariff, account, a retried top-up, usage, the 401/403/422/400 gates, the resulting balance and charges. Set `COMPOSE="podman compose"` when using Podman.

**Everything in containers** (PostgreSQL, Kafka and the three services, built from source):

```sh
# 1. Start the stack (the first build takes a few minutes)
docker compose up -d --build          # or: podman compose up -d --build
SHOP=local-shop-key OPERATOR=local-operator-key READONLY=local-readonly-key   # compose's default keys (see ADR 0017)

# 2. Create a demo tariff (100 free SMS a month, then 0.05 each), then open an account and top it up.
#    The tariff comes from SQL because it starts on 1 January, so it also prices last month's usage in
#    the invoicing demo below; the API only adds versions that start one cache TTL from now or later (POST /v1/tariffs).
docker compose exec -T postgres psql -U ratekit -d ratekit < scripts/seed-demo.sql
curl -H "X-Api-Key: $OPERATOR" -X POST localhost:8082/v1/accounts -H 'Content-Type: application/json' -d '{"accountId":"acc-demo"}'
curl -H "X-Api-Key: $OPERATOR" -X POST localhost:8082/v1/accounts/acc-demo/top-ups -H 'Content-Type: application/json' \
  -d '{"topUpId":"tu-1","amount":"100.00"}'

# 3. Send events that happen now
NOW=$(date -u +%Y-%m-%dT%H:%M:%SZ)
curl -H "X-Api-Key: $SHOP" -X POST localhost:8081/v1/events -H 'Content-Type: application/json' \
  -d '{"eventId":"e-1","accountId":"acc-demo","meter":"sms","quantity":95,"occurredAt":"'$NOW'"}'
curl -H "X-Api-Key: $SHOP" -X POST localhost:8081/v1/events -H 'Content-Type: application/json' \
  -d '{"eventId":"e-2","accountId":"acc-demo","meter":"sms","quantity":10,"occurredAt":"'$NOW'"}'

# 4. Look at the charges: e-1 is free, e-2 pays for the 5 units over the quota, so the balance is 99.7500
docker compose exec -T postgres psql -U ratekit -d ratekit \
  -c "SELECT event_id, quantity, amount FROM charges ORDER BY id;"
curl -H "X-Api-Key: $READONLY" localhost:8082/v1/accounts/acc-demo
```

Sending the same `eventId` twice produces one charge. An event dated next week, or last month, gets `422`.

Stop everything with `docker compose down`.

More in [Running ratekit](docs/running.md): the invoicing demo, running the services on the host, memory needs, the dead-letter topic, Testcontainers on Podman and secure Kafka.

## Architecture

### Modules

| Module | Role | What it does | Port |
| --- | --- | --- | --- |
| `common` | Shared library | The event contract (`UsageEvent`), the money rules (`Money`) and topic names. Plain Java, no Spring, so every service agrees on the same types and the same rounding. | none |
| `ingest` | Producer, the front door | `POST /v1/events` validates an event and writes it to Kafka, keyed by account. Answers `202` only after Kafka has acknowledged the write. Serves the OpenAPI spec and Swagger UI. | 8081 |
| `rating` | Consumer, the pricing core | Reads events from Kafka, skips duplicates, finds the tariff version in force at the event's time, computes the charge, deducts it from the prepaid balance and stores it. Refuses events the account cannot afford and dead-letters events it cannot process. Opens accounts and takes top-ups over HTTP. Owns the database schema. | 8082 |
| `billing` | Invoicing | Turns a finished month's charges into one invoice per account, with a line per meter. Safe to run again: an account already invoiced for the month is skipped. Has its own database: receives every charge from `rating` over the `charges` topic, stored once however often it arrives, and owns `invoices` and `invoice_lines`. | 8083 |

### How an event flows

1. A client sends `POST /v1/events` with `eventId`, `accountId`, `meter`, `quantity` and `occurredAt`.
2. `ingest` validates it. An invalid event gets `400` and nothing is written.
3. `ingest` publishes it to the `usage-events` topic with `accountId` as the message key and waits for the broker to acknowledge. Only then does it return `202`. If Kafka does not answer, the client gets `503` and retries.
4. Kafka stores the event in one partition. All events of one account share a partition, so they are read in order, while different accounts are processed in parallel.
5. `rating` reads the event and tries to record `(accountId, eventId)` in `processed_events`. If that row already exists the event is a redelivery and is skipped.
6. Otherwise `rating` loads the tariff versions for the meter, picks the one in force at `occurredAt`, adds up what the account already used this month, and prices the event.
7. `rating` deducts the charge from the account's balance in one atomic statement. If the balance is too low the event is recorded as rejected and nothing is charged; otherwise the charge is stored. Steps 5 to 7 run in one database transaction, so a failure leaves no half-processed event behind.
8. If processing fails, the failure decides what happens: a transient one (the database blinks) is retried with growing pauses; a permanent one (unknown account, no tariff, an invalid tariff row, unreadable message) goes straight to the `usage-events.dlq` dead-letter topic with the reason. After the last retry the record is dead-lettered too, and the partition moves on. See [ADR 0004](docs/adr/0004-retry-and-dead-letter.md).

Invoicing is a separate step. When a month has ended, `POST /v1/invoice-runs` on `billing` reads that month's charges (judged in UTC), sums them per account and meter in the database, and writes one invoice per account. An account that already has an invoice for the month is skipped, so the run can be repeated safely. See [ADR 0005](docs/adr/0005-invoicing.md).

## Project layout

```
assets/    logo, animated diagrams, social preview card (upload the PNG by hand: Settings > General > Social preview)
common/    shared event contract, money rules, topic names
ingest/    REST endpoint and Kafka producer
rating/    Kafka consumer, tariff domain, persistence, Flyway migrations
billing/   monthly invoicing: REST, scheduler, own Flyway tables
docs/      research, implementation plan, ADRs, specs
scripts/   demo data
load/      k6 load test, seed data and a runner script
Dockerfile  one parameterised multi-stage build for all three services
compose.yaml
```

Design decisions are recorded as ADRs in [`docs/adr/`](docs/adr/): money and rounding, balance deduction, package structure, retry and dead-letter policy, invoicing, metrics. The implementation plan is in [`docs/plans/`](docs/plans/).

## Development

`mvn -B verify` runs unit tests and integration tests; the integration tests start real Kafka and PostgreSQL containers, so a running container runtime is required. See [Testing and CI](docs/testing.md).

## Documentation

| Page | Holds |
| --- | --- |
| [API](docs/api.md) | Endpoints, request and response shapes, errors, API keys |
| [Running ratekit](docs/running.md) | Invoicing demo, services on the host, dead-letter topic, secure Kafka |
| [Configuration](docs/configuration.md) | Every property and its default |
| [Data model](docs/data-model.md) | Tables, constraints and tariff parameters |
| [Code structure](docs/code-structure.md) | Layers, object flow, design principles and patterns |
| [Testing and CI](docs/testing.md) | What the tests prove and what CI runs |
| [Observability and performance](docs/observability.md) | Metrics and load test results |
| [Status](docs/status.md) | What is done, what is next, known limits |
| [Architecture decisions](docs/adr/README.md) | One record per important decision |

## Contributing

- [**Contributing guide**](CONTRIBUTING.md) — setup, layout, tests, commits, pull requests
- [**Code of Conduct**](CODE_OF_CONDUCT.md) — how we treat each other here
- [**Security policy**](SECURITY.md) — what the services expose, and how to report a vulnerability privately

## License

Released under the [Apache License 2.0](LICENSE).

<div align="center">
<sub>Built by <a href="https://github.com/burakboduroglu">Burak Boduroğlu</a></sub>
</div>
