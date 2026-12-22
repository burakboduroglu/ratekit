# Code structure

Each service is split into layers, one package per layer, and a class does one job. The pricing rules sit in a pure `domain` package that knows nothing about Spring, Kafka or the database.

```
ingest/  io.github.burakboduroglu.ratekit.ingest
  controller/   EventController
  dto/          EventRequest, EventResponse
  mapper/       EventMapper
  service/      EventIngestService, EventTimeWindow
  messaging/    EventPublisher
  config/       KafkaTopicConfig, KafkaProducerConfig, IngestConfig, EventTimeProperties
  exception/    EventPublishException, EventTimeOutOfRangeException, ApiExceptionHandler

rating/  io.github.burakboduroglu.ratekit.rating
  controller/   AccountController, TariffController
  dto/          CreateAccountRequest, AccountResponse, TopUpRequest, TopUpResponse,
                TariffRequest, TariffResponse
  messaging/    UsageEventListener, DeadLetterProducer, ChargeFeedProducer, ChargeFeedPublisher
  service/      RatingService, AccountService, TopUpService, TariffService, TariffBookCache,
                ChargeRelayService
  scheduler/    ChargeRelayScheduler
  repository/   AccountRepository, ChargeRepository, ProcessedEventRepository,
                RejectedEventRepository, TariffRepository, TariffRow, TopUpRepository,
                UsageCounterRepository, ChargeOutboxRepository, OutboxEntry
  mapper/       TariffMapper, TariffApiMapper, AccountMapper
  config/       KafkaTopicConfig, DeadLetterConfig, ConsumerErrorHandlingConfig, RetryProperties,
                ClockConfig, TariffCacheConfig, TariffCacheProperties, ChargeFeedConfig,
                ChargeFeedProperties
  exception/    UnknownAccountException, InvalidTariffException, AccountNotFoundException,
                AccountAlreadyExistsException, TopUpConflictException, TariffStartsTooSoonException,
                TariffVersionExistsException, ChargeFeedPublishException, ApiExceptionHandler
  domain/       PriceModel, FlatPrice, TieredPrice, FreeQuotaThenFlat,
                Tariff, TariffBook, Rater, Charge, Account, NoTariffException

billing/  io.github.burakboduroglu.ratekit.billing
  controller/   InvoiceRunController, InvoiceController
  dto/          InvoiceRunRequest, InvoiceRunResponse, InvoiceResponse, InvoiceLineResponse,
                AdjustmentLineResponse
  mapper/       InvoiceMapper, BillingPeriodMapper
  service/      InvoiceRunService, InvoiceService, RatingProgress, ChargeFeedProgress,
                WatermarkChargeFeedProgress, ChargeIntakeService
  repository/   ChargeUsageRepository, InvoiceRepository, UsageRow, ReceivedChargeRepository,
                ChargeFeedWatermarkRepository, InvoicedPeriodRepository
  scheduler/    InvoiceScheduler
  config/       BillingConfig, BillingProperties, ChargeFeedErrorHandlingConfig
  messaging/    KafkaRatingProgress, ChargeFeedListener
  exception/    InvalidPeriodException, PeriodNotClosedException, InvoiceNotFoundException,
                RatingNotCaughtUpException, RatingProgressUnknownException, ChargesInFlightException,
                ApiExceptionHandler
  domain/       Invoice, InvoiceLine, AdjustmentLine

common/  io.github.burakboduroglu.ratekit.common
                UsageEvent, ChargeEvent, ChargeFeedWatermark, Money, BillingPeriod, Topics
```

| Layer | Responsibility | Rule |
| --- | --- | --- |
| `controller` | HTTP entry point | Translates the request, calls a service, translates the answer. No business logic. |
| `dto` | API request and response shapes | Plain data, no behaviour, no conversion. |
| `mapper` | Conversions between layers | One conversion concern per class (request to event, database row to tariff). |
| `service` | Use cases and transactions | Coordinates repositories and the domain. |
| `repository` | Database access | SQL only. |
| `messaging` | Kafka producer and listener | Adapters between Kafka and the service layer. |
| `config` | Spring configuration | One concern per class. |
| `exception` | Exception types and their HTTP translation | Controllers stay free of error handling. |
| `domain` | Pricing rules | Plain Java, enforced by a test that fails on framework imports. |

Dependencies point inward: controller and listener call the service, the service calls repositories and the domain, and the domain depends on nothing. How a request moves through the layers in `ingest`:

```
HTTP request
    -> EventController            validates the body (EventRequest)
    -> EventMapper                EventRequest -> UsageEvent
    -> EventIngestService         the use case
    -> EventPublisher             writes to Kafka, waits for the acknowledgement
    <- EventMapper                UsageEvent -> EventResponse
HTTP 202 with EventResponse
```

### Which object goes where

The diagrams follow the objects through the services: which DTO, domain object, Kafka message or table each one is, and which class converts it. `UsageEvent`, `Money` and `BillingPeriod` live in `common` and are shared.

**Write path** (client to Kafka, rating, PostgreSQL, and the dead-letter topic):

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/ratekit-objects-write-path-dark.svg">
  <img src="../assets/ratekit-objects-write-path.svg" alt="Object flow of the write path. A JSON body becomes EventRequest, then UsageEvent through EventMapper, is published to the usage-events Kafka topic, read by UsageEventListener, rated inside RatingService.handle, and ends as a row in charges or rejected_events; failures go to usage-events.dlq." width="900">
</picture>

</div>

**Invoicing** (client to billing, charges, invoices):

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/ratekit-objects-invoicing-dark.svg">
  <img src="../assets/ratekit-objects-invoicing.svg" alt="Object flow of invoicing. A period request becomes BillingPeriod, usage rows summed from charges become invoice lines and an Invoice, which is stored in invoices and invoice_lines; reading an invoice maps it to InvoiceResponse." width="900">
</picture>

</div>

## Design principles and patterns

| Pattern or principle | Where | Why |
| --- | --- | --- |
| Strategy | `PriceModel` with `FlatPrice`, `TieredPrice`, `FreeQuotaThenFlat` | A new pricing model is a new class; `Rater` does not change. |
| Repository | `repository` package | SQL is isolated from business logic and swappable in tests. |
| DTO and mapper | `dto`, `mapper` | The API shape can change without touching the domain, and the other way round. |
| Service layer | `service` package | One place for use cases and transaction boundaries. |
| Adapter | `messaging` package | Kafka details stay at the edge. |
| Value object | `Money`, `UsageEvent` | Immutable records that validate themselves on construction. |
| Idempotent consumer | `RatingService` with `processed_events` | A redelivered message is detected and skipped. |
| Constructor injection | every Spring bean | Dependencies are explicit and easy to replace with test doubles. |
| Fail fast at the boundary | `EventRequest` bean validation, `UsageEvent` invariants | Bad input is rejected before it reaches Kafka. |

SOLID, as applied here:

| Principle | Example |
| --- | --- |
| Single responsibility | `TariffRepository` runs SQL; `TariffMapper` parses JSON; `KafkaTopicConfig` and `KafkaProducerConfig` each configure one thing. |
| Open/closed | Adding a price model means adding a `PriceModel` implementation; only the mapper learns its stored name. |
| Liskov substitution | Any `PriceModel` can stand in for another inside `Rater`. |
| Interface segregation | `PriceModel` has a single method. |
| Dependency inversion | The domain depends on nothing outward. Repositories are concrete classes injected by Spring and are not hidden behind interfaces: with one implementation each, an interface would add ceremony without a benefit. |
