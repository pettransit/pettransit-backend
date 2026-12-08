# Event guidelines (Kafka)

Decision in [ADR-0010](../adr/0010-asynchronous-communication-kafka.md).

## Domain events vs integration events
- **Domain event** (`QuoteAccepted`): a Java class internal to the service, in `domain/event`. It can change freely.
- **Integration event** (`booking.quote-accepted`): a **public contract** between services, defined in Avro in `contracts/avro/`. Changing it affects other services.
- The messaging adapter translates one into the other. **A domain class is never published directly**: that would couple the internal model to every consumer.

## Topic naming
- Format: `<bounded-context>.<event-in-kebab-case>`, past tense: `booking.quote-accepted`, `payment.completed`, `trip.delivered`.
- A **breaking** schema change means a new topic with a version suffix (`booking.quote-accepted.v2`) and a coexistence period.
- Dead Letter Topic: `<topic>.dlt`.

## Schemas (Avro + Schema Registry)
- **BACKWARD** compatibility: consumers on the new schema can read old messages. New fields have defaults, and required fields are never removed.
- **Common envelope** for every event:

| Field | Description |
|---|---|
| `eventId` | Unique event UUID (for idempotency) |
| `eventType` | Event name |
| `occurredAt` | Instant (UTC) when the fact happened |
| `aggregateId` | Id of the affected entity (also the message key) |
| `payload` | Data about the fact: **only what is needed**, no unnecessary personal data |

- The `traceId` travels in the message **headers** (OpenTelemetry propagation), not in the payload.

## Partition key and ordering
The message key is the **aggregate id** (`bookingId`, `tripId`). Kafka guarantees ordering **within a partition**, so all events of a given booking are processed in order.

## Producers: Transactional Outbox
1. In the **same transaction** that persists the state change, the event is inserted into the service's `outbox` table.
2. A relay reads the table, publishes to Kafka and marks the entries as published.

This avoids the "dual write" problem: state is never saved without its event, and an event is never published for a change that wasn't saved. Delivery is **at least once**, which is why consumers must be idempotent.

## Consumers
- **Idempotent**: the processed `eventId` is recorded (`processed_events` table or equivalent) in the same transaction as the effect, and duplicates are ignored.
- **Bounded retries with backoff**; when exhausted, the message goes to `.dlt` with the cause in its headers. A partition is never blocked indefinitely.
- **Consumer group** = name of the consuming service.
- A consumer **does not assume ordering across different topics**.

## Event catalog
Maintained in `docs/architecture/event-catalog.md` from E5 onwards: topic, producer, consumers, schema, key and business meaning. The initial map is in [docs/architecture/README.md](../architecture/README.md#communication-map).
