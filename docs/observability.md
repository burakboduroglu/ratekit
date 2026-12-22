# Observability and performance

Each service serves `/actuator/health` and Prometheus-format metrics at `/actuator/prometheus` on its own port (`8081`, `8082`, `8083`). Nothing that reveals configuration or changes state is exposed.

| Metric | Service | Meaning |
| --- | --- | --- |
| `ratekit_events_accepted_total` | ingest | events written to Kafka and acknowledged |
| `ratekit_events_processed_total{outcome}` | rating | rated, rejected (no balance) or duplicate |
| `ratekit_rating_duration_seconds` | rating | time per event including the database commit, as a histogram |
| `ratekit_events_dead_lettered_total{cause}` | rating | records given up on, by root cause |
| `ratekit_retention_deleted_total{table}` | rating | rows removed by the daily retention cleanup |
| `ratekit_invoices_total{result}` | billing | invoices created or skipped as already issued |
| `kafka_consumer_fetch_manager_records_lag_max` | rating | how far behind the consumer is |

A k6 load test (`load/run.sh`) drove ingest on one laptop, with everything including the load generator sharing a 4 CPU, 4 GB virtual machine, so the numbers describe that setup and not production. No request failed in any run.

| Load (45 s each) | 1500 req/s, one rating thread | 1500 req/s, three rating threads | 3000 req/s, three rating threads |
| --- | --- | --- | --- |
| Events accepted | 66,267 | 66,245 | 126,621 |
| ingest latency, median / p95 | 0.43 ms / 30 ms | 0.85 ms / 54 ms | 1.3 ms / 151 ms |
| Rating time per event (mean) | 0.72 ms | 1.28 ms | 1.27 ms |
| Max consumer lag | 2,125 records | 75 records | 11,547 records |
| Rating caught up | 6 s after the load | 1 s after | 12 s after |

One rating thread handles about 1,400 events per second; three together drained a 3,000 per second backlog at about 2,900 per second. On this machine `ingest` runs out of CPU first, then the database. Atomic balance deduction was 8 times faster than `SELECT FOR UPDATE` on a single hot account. On the original 2 GB VM the stack did not fit and a run killed Kafka; after a restart every one of the 34,975 messages in the topic had been rated, none lost. Details, the history, caveats and what was not measured are in [`perf.md`](perf.md).
