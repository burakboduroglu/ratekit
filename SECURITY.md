# Security Policy

## Supported versions

ratekit has no releases yet. Only the current `main` branch is supported.

## What ratekit exposes

Worth knowing before you report, and before you run it:

- **API keys.** `/v1` calls on the three services need an `X-Api-Key` header only once keys are configured. Compose configures them with local default values; override them with `SHOP_API_KEY`, `OPERATOR_API_KEY` and `READONLY_API_KEY`. Actuator and Swagger stay open ([ADR 0017](docs/adr/0017-api-keys-with-scopes.md)).
- **Kafka** is not encrypted or authenticated by default. The SASL_SSL overlay is optional ([ADR 0018](docs/adr/0018-kafka-transport-security.md)).
- **The Compose setup is for local use.** It publishes the service, PostgreSQL and Kafka ports on the host and uses default credentials.

## Reporting a vulnerability

Please do **not** open a public issue for a security problem.

Report it privately in one of these ways:

1. **GitHub Security Advisories** — open a private draft advisory from the
   [Security tab](https://github.com/burakboduroglu/ratekit/security/advisories/new).
   This is preferred.
2. **Email** — <info@burakboduroglu.com.tr>.

A useful report includes:

- What the issue is and where it lives (file, class, or dependency).
- Steps to reproduce, or a proof of concept.
- The impact you believe it has.
- Any suggested fix, if you have one.

## What to expect

This is a personal project maintained in spare time, so treat these as
intentions rather than guarantees: an acknowledgement within a few days, an
assessment of whether it is reproducible, and a fix on `main` if it is. You
will be credited unless you would rather not be.
