# Testing and CI

## Testing

`mvn -B verify` runs unit tests and integration tests. The integration tests start real Kafka and PostgreSQL containers, so a running container runtime is required.

| Area | What is proven |
| --- | --- |
| Money and events | Rounding at the half-even boundaries, exact sums, invalid events rejected |
| Price models and tariff lookup | Tier and quota boundaries, version switch exactly at `effective_from`, no tariff found |
| Database schema | Duplicate events, negative balances and orphan charges are rejected by constraints |
| Ingest | `202` with the event in Kafka, same account in the same partition, `400` on invalid input, OpenAPI served |
| Rating | An event becomes one charge, a redelivery is rated once, quota is shared across events and resets monthly, the version at event time is used, a failing event leaves no trace |
| Balance | An affordable event is deducted, an exact-balance event leaves zero, an unaffordable one is rejected and recorded, a free event passes with an empty balance, a rejected event is not revived by a redelivery, 60 racing events never overspend |
| Billing | Totals are exact sums per meter, a rerun and four concurrent runs create each invoice once, the month includes its first instant and excludes the next month's, a usage is judged in UTC (01:00 in Turkey on 1 October is September), accounts are processed in batches, an open month is refused with 409, and the HTTP API answers with the right statuses |
| Metrics | Actuator health and Prometheus endpoints answer, event and invoice counters and the rating timer increase with the events, endpoints that reveal configuration or memory stay closed |
| Charge feed | A charge and its outbox row commit or roll back together, the relay sends one account's charges in order and marks them sent, then writes a marker on every partition; billing stores a redelivered charge once, and refuses to invoice until every partition's marker is newer than its check |
| Adjustments | A late charge lands on the next invoice as an adjustment naming its month and counts in the total, a replayed and redelivered dead letter is billed once, an account with only late usage gets an invoice of adjustments, a month never run is not swept up, and two runs racing for one late charge bill it once |
| Failure handling | An unknown account, a missing tariff and an invalid tariff row are dead-lettered without retrying, an unreadable message is dead-lettered with its original bytes, a transient failure is retried until it succeeds, exhausted retries end in the dead-letter topic, and in every case the next event on the partition is still rated |

## Continuous integration

Every push to `main` and every pull request runs [`.github/workflows/ci.yml`](../.github/workflows/ci.yml): first the **build and test** job (`mvn verify`, with the integration tests running against real Kafka and PostgreSQL through Testcontainers), then, once it passes, the three service images are built in parallel. The images are built to prove they build, not published.

Locally, `git config core.hooksPath .githooks` turns on a fast pre-commit hook that refuses conflict markers, private keys and tokens in staged changes ([`specs/local-dev.md`](specs/local-dev.md#git-hook)).

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/ratekit-ci-dark.svg">
  <img src="../assets/ratekit-ci.svg" alt="Animated diagram of the CI workflow. A push or pull request starts ci.yml. The build and test job runs checkout, set up JDK 21 and mvn verify. After it passes, a matrix builds the ingest, rating and billing images in parallel, with the shared common module built in, and the run ends with a CI passed check." width="900">
</picture>

</div>
