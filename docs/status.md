# Status

| Done | Next |
| --- | --- |
| Maven multi-module build | Prometheus and Grafana in Compose (needs more VM memory) |
| PostgreSQL and Kafka via Compose | Longer soak and spike load tests |
| Event contract and money rules | Publish the images to a registry |
| `ingest` with OpenAPI | |
| Versioned tariffs and three price models | |
| `rating` consumer, idempotent, with charges stored | |
| Prepaid hard stop, atomic and concurrency-safe | |
| Retry with backoff and a dead-letter topic | |
| `billing`: idempotent monthly invoices | |
| Dockerfile and a one-command stack | |
| GitHub Actions CI: build, test (Testcontainers), build the three images | |
| Metrics, a k6 load test and measured results | |

Known limits today: a transient failure can hold up its partition for up to 7.5 seconds (configurable). Dead letters are inspected and replayed by hand. Events that arrive out of order are rated in arrival order. Rejections for insufficient balance are not reported back to the sender, who already received `202`. ingest refuses usage for a month once its one-hour grace has passed, and billing does not invoice a month until rating has committed every usage event written to Kafka before that grace ended (ADR 0010). An issued invoice is never rewritten; usage that reaches rating later by other routes (a replayed dead letter) is billed once, as an adjustment line naming its month, on the account's next invoice (ADR 0020). `billing` has its own database and waits, before invoicing, until rating's outbox relay has delivered every charge (ADR 0019). An invoice run is synchronous. The full stack needs about 1.7 GB, which is nearly all of a default 2 GB Podman VM (4 GB is recommended).
