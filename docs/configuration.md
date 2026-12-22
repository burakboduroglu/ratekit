# Configuration

Defaults suit the Compose setup. Any property can be overridden with a Spring environment variable (for example `SPRING_KAFKA_BOOTSTRAP_SERVERS`).

| Property | Default | Service |
| --- | --- | --- |
| `server.port` | `8081` / `8082` / `8083` | ingest / rating / billing |
| `spring.kafka.bootstrap-servers` | `localhost:9092` | all three |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/ratekit` / `jdbc:postgresql://localhost:5433/billing` | rating / billing |
| `spring.datasource.username`, `password` | `ratekit` / `billing` | rating / billing |
| `spring.kafka.consumer.group-id` | `ratekit-rating` | rating |
| `spring.kafka.consumer.auto-offset-reset` | `earliest` | rating |
| `ratekit.ingest.event-time.max-future-skew` | `PT5M` | ingest |
| `ratekit.ingest.event-time.late-arrival-grace` | `PT1H` (compose: `LATE_ARRIVAL_GRACE`) | ingest |
| `ratekit.security.keys[n].name`, `.key`, `.scopes` | unset: no key required (compose: `shop`, `operator`, `readonly`, see `x-api-keys`) | ingest, rating, billing |
| `ratekit.security.api-key` | deprecated, unset; one key with every scope, named `legacy`, removed in the next release | ingest, rating, billing |
| `ratekit.rating.retention.rejected-max-age` | `P90D` (at least `P35D`) | rating |
| `ratekit.rating.retention.batch-size` | `1000` | rating |
| `ratekit.rating.retention.cron` | `0 30 3 * * *` (03:30 UTC daily) | rating |
| `ratekit.rating.retry.max-retries` | `4` | rating |
| `ratekit.rating.retry.initial-interval-ms` | `500` | rating |
| `ratekit.rating.retry.multiplier` | `2.0` | rating |
| `ratekit.rating.retry.max-interval-ms` | `5000` | rating |
| `ratekit.rating.tariff-cache.ttl` | `PT30S` (`PT0S` turns the cache off) | rating |
| `ratekit.billing.batch-size` | `500` | billing |
| `ratekit.billing.scheduler.enabled` | `false` | billing |
| `ratekit.billing.scheduler.cron` | `0 0 2-23 1 * *` (hourly from 02:00 UTC on the 1st; a run that finds rating behind is skipped) | billing |
| `ratekit.billing.rating-progress.enabled` | `true` (`false` runs billing without Kafka and without the check) | billing |
| `ratekit.billing.rating-progress.consumer-group` | `ratekit-rating` | billing |
| `ratekit.billing.rating-progress.late-arrival-grace` | `PT1H`, must equal ingest's `late-arrival-grace` | billing |
| `ratekit.billing.rating-progress.timeout` | `PT10S` | billing |
| `ratekit.billing.rating-progress.charge-feed-wait` | `PT30S` (how long a run waits for the charge feed's marker) | billing |
| `ratekit.billing.rating-progress.clock-skew-margin` | `PT1S` | billing |
| `ratekit.rating.charge-feed.enabled` | `true` (the outbox relay) | rating |
| `ratekit.rating.charge-feed.batch-size`, `poll-interval`, `watermark-interval` | `500`, `PT0.5S`, `PT2S` | rating |
| `spring.kafka.producer.acks` | `all`, with idempotent producer | ingest |
