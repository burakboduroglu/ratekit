# Contributing to ratekit

Thanks for looking. ratekit is a learning project: a usage metering and rating engine kept small enough to read in an afternoon. Small, focused changes are the easiest to accept. Before building anything substantial, open an issue and check the direction is wanted.

Please read the [Code of Conduct](CODE_OF_CONDUCT.md) before participating.

## Getting started

**Requirements:** JDK 21, Maven 3.9+ and a container runtime with Compose (Docker or Podman).

```bash
git clone https://github.com/burakboduroglu/ratekit.git
cd ratekit
mvn -B verify
docker compose up -d --build
```

| Command                        | What it does                                |
| ------------------------------ | ------------------------------------------- |
| `mvn -B verify`                | Build, unit tests and integration tests     |
| `docker compose up -d --build` | Start the whole stack                       |
| `scripts/demo.sh`              | Guided demo against the running stack       |
| `load/run.sh`                  | k6 load test, see [perf](docs/perf.md)      |

CI runs `mvn -B verify` on JDK 21, then builds the three service images. Podman and memory notes are in [Running ratekit](docs/running.md).

To enable the pre-commit hook (conflict markers, private keys and tokens in staged changes):

```bash
git config core.hooksPath .githooks
```

## Where the code lives

`common` holds the shared event contract and money rules; `ingest`, `rating` and `billing` are the services. Each service is split into one package per layer; see [Code structure](docs/code-structure.md).

## Rules for changes

- New code follows the layer layout ([ADR 0003](docs/adr/0003-package-structure.md)). Pricing rules stay in the framework-free `domain` package; a test enforces it.
- Money uses `BigDecimal` with an explicit rounding rule, never `double` ([ADR 0001](docs/adr/0001-money-and-rounding.md)).
- Delivery is at-least-once with idempotent consumers. Never claim exactly-once.
- Schema changes are Flyway migrations.
- AGPL projects may be read for ideas only; do not copy their code.
- Record important design decisions as an ADR in [`docs/adr/`](docs/adr/README.md).
- Add or update tests when behaviour changes.

Do not commit secrets, tokens, or machine-specific paths.

## Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org):

```
feat: add a price model
fix: skip a redelivered event
docs: clarify the late-arrival window
chore: tooling and dependencies
```

Use the imperative mood, keep the subject under ~72 characters, and put the reasoning in the body when the change is not self-evident. No emoji.

## Pull requests

Branch from `main`, keep the change focused, and fill in the template. Say what changed, why, and how you verified it.

## Reporting

- **Bugs and ideas:** [the issue tracker](https://github.com/burakboduroglu/ratekit/issues)
- **Vulnerabilities:** privately, per [SECURITY.md](SECURITY.md) — never as a public issue
