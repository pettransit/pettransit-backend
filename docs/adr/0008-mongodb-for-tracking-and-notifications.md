# ADR-0008: MongoDB for tracking and notifications

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The tracking service receives a continuous stream of GPS positions: one every 10 seconds per trip, about 7,200 for a 20-hour trip, multiplied by the number of concurrent trips. They are insert-only and never updated. A trip's timeline also contains events of very different shapes (pickup, stop, incident, border…), and the screen always reads it as a whole.
Notification history is also append-only, and its content varies by channel and template.

## Decision
**MongoDB** for `tracking-service` and `notification-service`:
- Positions in a **time-series collection** with a geospatial index and a **TTL** to expire old data automatically.
- The trip and its timeline as a **document**: one document is what one screen shows, and each event has its own shape.
- The other services use PostgreSQL ([ADR-0007](0007-postgresql-for-transactional-data.md)): **each service chooses its persistence by access pattern** (polyglot persistence).

## Alternatives considered
- **PostgreSQL with JSONB / PostGIS / TimescaleDB:** technically capable. A real company might choose it to avoid running two engines. Rejected because learning a document database is a project goal, and this use case justifies it.
- **Cassandra:** designed for write volumes far beyond ours; unnecessary complexity.

## Consequences
- ✅ High write throughput, flexible schema, geospatial queries, automatic data expiry.
- ⚠️ No multi-document transactions in the intended usage: document design must group what changes together.
- ⚠️ A second database engine to run and monitor.
