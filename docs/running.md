# Running ratekit

These steps continue the [quick start](../README.md#quick-start).

**Invoicing** needs a month that has ended, and ingest refuses usage for a month once billing may have invoiced it. To try it at once, widen ingest's late-arrival window for the demo, send usage for last month, and invoice it:

```sh
LATE_ARRIVAL_GRACE=P62D docker compose up -d ingest       # demo only; the default is PT1H
LAST=$(date -u -v1d -v-1m +%Y-%m)                         # GNU date: date -u -d "$(date -u +%Y-%m-01) -1 month" +%Y-%m
curl -H "X-Api-Key: $SHOP" -X POST localhost:8081/v1/events -H 'Content-Type: application/json' \
  -d '{"eventId":"e-3","accountId":"acc-demo","meter":"sms","quantity":105,"occurredAt":"'$LAST'-15T10:00:00Z"}'
sleep 2                                                   # billing only waits for usage written before 01:00 on the 1st
curl -H "X-Api-Key: $OPERATOR" -X POST localhost:8083/v1/invoice-runs -H 'Content-Type: application/json' -d '{"period":"'$LAST'"}'
curl -H "X-Api-Key: $READONLY" "localhost:8083/v1/invoices/acc-demo?period=$LAST"
docker compose up -d ingest                               # back to the one-hour window
```

The invoice shows one `sms` line of 105 units and a total of `0.2500` (100 free, 5 at 0.05). Running the invoice again creates nothing: `{"invoicesCreated":0,"alreadyInvoiced":1}`.

**Services on the host** (to debug in an IDE): start only the infrastructure, build, and run the jars in separate terminals. The demo steps of the quick start and above work unchanged.

```sh
docker compose up -d postgres billing-postgres kafka
mvn -B verify
java -jar ingest/target/ingest-0.1.0-SNAPSHOT.jar
java -jar rating/target/rating-0.1.0-SNAPSHOT.jar
java -jar billing/target/billing-0.1.0-SNAPSHOT.jar
```

`rating` and `billing` each create their own schema on first start (Flyway), in separate databases (`ratekit` on port 5432, `billing` on 5433). `rating` writes every charge to an outbox in the same transaction and relays it to the `charges` topic; `billing` stores it in its own table ([ADR 0019](adr/0019-billing-database-and-charge-outbox.md)).

**Memory:** the full stack needs about 1.8 GB. Podman's default VM has 2 GB, which is too tight (the kernel killed Kafka); give it 4 GB with `podman machine set --memory 4096`. Even then, stop the stack before `mvn verify` if the VM is small, because the integration tests start their own Kafka and PostgreSQL. Details in [`specs/local-dev.md`](specs/local-dev.md).

To see what could not be processed, read the dead-letter topic (each record carries the original topic, partition, offset and the exception in its headers):

```sh
docker compose exec kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 --topic usage-events.dlq --from-beginning \
  --formatter-property print.key=true --formatter-property print.headers=true
```

**Podman and the tests:** the integration tests use Testcontainers. Point it at the Podman API socket:

```sh
DOCKER_HOST=unix:///var/run/docker.sock mvn -B verify
```

Compose services and their pinned images are described in [`specs/local-dev.md`](specs/local-dev.md).

**Secure Kafka (optional):** `scripts/kafka-certs.sh`, then `docker compose -f compose.yaml -f compose.secure.yaml up -d --build` runs the same stack with Kafka over SASL_SSL, one user per service and ACLs; see [Secure Kafka](specs/local-dev.md#secure-kafka) and [ADR 0018](adr/0018-kafka-transport-security.md).
