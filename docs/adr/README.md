# Architecture Decision Records (ADR)

An ADR documents **one relevant architectural decision**: its context, what was decided, the alternatives that were rejected and the consequences. ADRs let anyone, including a fresh AI session, understand **why** the system is the way it is, even a year from now.

## Rules
- One ADR per decision, numbered in the order decisions are made, and **never deleted**. If a decision changes, a new ADR **supersedes** the old one, which is marked "Superseded".
- Start from the [template](0000-template.md).
- Statuses: `Proposed` (awaiting the human's confirmation), `Accepted`, `Rejected`, `Superseded`.
- No architectural or convention change is implemented **without its ADR**.

## Index by theme

### Way of working
| ADR | Decision | Status |
|---|---|---|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions as ADRs | Accepted |
| [0017](0017-github-projects-and-docs-as-code.md) | GitHub Projects for work management, docs as code | Accepted |
| [0018](0018-ai-agent-assisted-development.md) | AI agent-assisted development and learning model | Accepted |
| [0020](0020-english-as-repository-language.md) | English as the repository language | Accepted |
| [0021](0021-agents-md-as-agent-instructions.md) | AGENTS.md as the only agent instructions file | Accepted |

### Architecture
| ADR | Decision | Status |
|---|---|---|
| [0002](0002-microservices-by-bounded-context.md) | Microservices split by bounded context | Accepted |
| [0003](0003-hexagonal-architecture.md) | Hexagonal architecture in every service | Accepted |
| [0004](0004-repository-structure.md) | Three repositories: backend, Android and web | Accepted |

### Platform and build
| ADR | Decision | Status |
|---|---|---|
| [0005](0005-java-25-and-spring-boot-4.md) | Java 25 LTS and Spring Boot 4 | Accepted |
| [0006](0006-build-tools.md) | Build tools: Gradle with Kotlin DSL for backend and Android, npm for web | Accepted |
| [0016](0016-no-lombok.md) | No Lombok in the project | Accepted |

### Data
| ADR | Decision | Status |
|---|---|---|
| [0007](0007-postgresql-for-transactional-data.md) | PostgreSQL for transactional data | Accepted |
| [0008](0008-mongodb-for-tracking-and-notifications.md) | MongoDB for tracking and notifications | Accepted |

### Communication
| ADR | Decision | Status |
|---|---|---|
| [0009](0009-synchronous-communication-rest-grpc.md) | Synchronous communication: REST/OpenAPI plus targeted gRPC | Accepted |
| [0010](0010-asynchronous-communication-kafka.md) | Asynchronous communication with Kafka, Avro and Outbox | Accepted |
| [0012](0012-live-tracking-with-sse.md) | SSE for live tracking | Accepted |

### Security and clients
| ADR | Decision | Status |
|---|---|---|
| [0011](0011-identity-with-keycloak.md) | Identity with Keycloak (OAuth2 / OIDC) | Accepted |
| [0013](0013-clients-android-compose-and-angular.md) | Clients: Android with Kotlin + Compose, web with Angular | Accepted |

### Quality and operations
| ADR | Decision | Status |
|---|---|---|
| [0014](0014-observability-stack.md) | Observability: OpenTelemetry, Prometheus, Grafana, ELK, Tempo | Accepted |
| [0015](0015-quality-enforced-by-tooling.md) | Quality enforced by tooling in the build | Accepted |
| [0019](0019-local-development-environment-wsl2.md) | Local development environment on WSL2 | Accepted |
