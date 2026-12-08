# `<service-name>`: how it works

One sentence: what this service does for PetTransit, in the words of the [glossary](../glossary.md).

- **Bounded context:** Name of the context it implements.
- **Persistence:** PostgreSQL | MongoDB | MinIO | none.
- **Exposes:** REST | gRPC | SSE | events only.
- **Related decisions:** [ADR-NNNN](../adr/NNNN-title.md), …

## Responsibility
What the service is responsible for, as a short list.

**Out of scope:** what it deliberately does *not* do, and which service does it instead. Boundaries matter as much as features.

## Domain model
The aggregates, their main entities and value objects, and the invariants each aggregate protects.

| Aggregate | Invariants it protects |
|---|---|
| `AggregateName` | Rule that must always hold, in business terms |

If an aggregate has a lifecycle, show it as a state diagram:

```mermaid
stateDiagram-v2
    [*] --> StateA
    StateA --> StateB: command or event
    StateB --> [*]
```

## Use cases
One row per application service (inbound port).

| Use case | Triggered by | Result |
|---|---|---|
| `DoSomething` | `POST /resource` or `event.name` | What changes and which events are published |

## Interfaces

### Inbound
- **REST:** contract in `contracts/openapi/<service-name>.yaml` (link it). Do not repeat the endpoints here; link the contract.
- **gRPC:** contract in `contracts/proto/…`, if any.
- **Events consumed:** topic, event, what the service does with it, and how idempotency is guaranteed.

### Outbound
- **Events published:** topic, event, when it is published (via the Transactional Outbox).
- **Calls to other services:** which service, why it must be synchronous, and what happens if it fails.

## Data
Where the service stores its data and what it owns (tables, collections, buckets). Mention anything non-obvious: indexes that support a query, the outbox table, retention.

## Key flows
One or two sequence diagrams for the flows that matter most. Show where the transaction boundary is and which steps are asynchronous.

```mermaid
sequenceDiagram
    actor User
    participant Service as <service-name>
    User->>Service: request
    Service-->>User: response
```

## Code map: where to start reading
Hexagonal layout ([ADR-0003](../adr/0003-hexagonal-architecture.md)) under `services/<service-name>/`:

| Package | Holds | Start with |
|---|---|---|
| `domain` | Aggregates, value objects, domain events, outbound ports | `AggregateName` |
| `application` | Use cases (inbound ports and their implementations) | `DoSomethingService` |
| `adapter.in` | REST controllers, event consumers, gRPC servers | `ResourceController` |
| `adapter.out` | Repositories, event publishers, clients of other services | `JpaAggregateRepository` |
| `config` | Spring wiring | `ServiceConfig` |

Suggested reading order, and why.

## Running locally
- **Port:** `NNNN`.
- **Infrastructure it needs:** Docker Compose profiles (`core`, `messaging`, …).
- **Configuration:** environment variables and their purpose. Never values that are secrets.
- **How to run it and its tests:** the exact commands.

## Observability
What is specific to this service: business metrics, important log events, spans worth looking for in traces, dashboards.

## Known limitations and shortcuts
Every shortcut taken, why, and the issue that tracks removing it. "None" is a valid answer; an empty section is not.
