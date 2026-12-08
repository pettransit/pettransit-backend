# ADR-0014: Observability with OpenTelemetry, Prometheus, Grafana, ELK and Tempo

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
In a distributed system a request crosses several services and Kafka. Without observability you cannot tell what fails or why something is slow. The developer wants to learn Grafana, Prometheus and Elasticsearch. The machine has 64 GB of RAM.

## Decision
The three pillars, instrumented with standard **OpenTelemetry**:
- **Metrics:** Micrometer → **Prometheus** → **Grafana**. Technical dashboards (latency, errors, JVM, Kafka consumer lag), business dashboards (bookings per hour, active trips) and alerts.
- **Logs:** structured JSON logs → Filebeat → **Elasticsearch** → **Kibana**. Searchable by `traceId`, `bookingId`, `tripId`.
- **Distributed traces:** OpenTelemetry → **Tempo**, visualised in Grafana.

Groundwork is **mandatory from the first service** (JSON logs with `traceId`, Actuator), even though the full stack is set up in E12. It runs under a Docker Compose profile (`observability`).

## Alternatives considered
- **Grafana Loki instead of ELK:** much lighter, but ELK is still very present in large enterprises and is an explicit learning goal.
- **Jaeger instead of Tempo:** equivalent; Tempo integrates natively with Grafana.
- **SaaS (Datadog, New Relic):** paid.

## Consequences
- ✅ Full visibility of the system, with market-standard tools.
- ⚠️ Resource usage (especially Elasticsearch), mitigated with Compose profiles and memory limits.
