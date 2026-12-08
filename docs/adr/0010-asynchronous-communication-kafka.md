# ADR-0010: Asynchronous communication with Kafka, Avro and Transactional Outbox

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
Many business facts interest several services ("the booking was confirmed", "the payment completed"). With REST calls, the producer would have to know every interested party and would fail whenever one of them was down. GPS also produces a continuous data stream.

## Decision
**Apache Kafka** (KRaft mode, no ZooKeeper) for events between services. It is used when:
- Announcing that **something happened**, and one or more services react.
- The result **does not have to be immediate**: eventual consistency is acceptable.
- There are **continuous data streams** (GPS positions).
- A **business process spans several services**, solved with **choreographed sagas** (booking → payment → confirmation or compensation).

Mandatory practices:
- **Avro + Schema Registry**: versioned, backward-compatible event contracts.
- **Transactional Outbox**: the event is stored in the same transaction as the state change and published afterwards, so events are never lost or invented.
- **Idempotent consumers**: processing the same message twice has no duplicated effect.
- **Dead Letter Topics** for messages that keep failing.
- **Partition key = aggregate id** (`bookingId`, `tripId`) to preserve ordering per entity.

Detailed conventions in [docs/guidelines/events.md](../guidelines/events.md).

## Alternatives considered
- **RabbitMQ:** an excellent message queue, but it does not keep a replayable log and is less common in streaming architectures.
- **REST for everything:** coupling between services and cascading failures.
- **Orchestrated saga** (a central orchestrator): valid for complex processes. For a short flow, choreography is simpler; the difference is documented in `docs/learning/`.

## Consequences
- ✅ Decoupling, resilience (a consumer that was down catches up when it returns), scalability.
- ⚠️ Eventual consistency: the UI must show intermediate states (e.g. "payment in progress").
- ⚠️ Harder to debug, which makes distributed tracing essential ([ADR-0014](0014-observability-stack.md)).
