# PetTransit — backend

**PetTransit** is a pet transport marketplace, including international trips. Customers publish transport requests, verified carriers send quotes, and the customer **tracks their pet in real time** during the trip.

This repository is the **system repository**: it holds the backend microservices, the API contracts, the local infrastructure and all the system documentation ([ADR-0004](docs/adr/0004-repository-structure.md)). The Android app and the web client will live in their own repositories.

It is a personal training project, built with an AI coding agent and held to the standards of a professional software company: tactical DDD, hexagonal architecture, contract-first APIs, event-driven communication and quality enforced by tooling.

## Status
**Foundation phase:** the documentation and the architecture decisions are written down; there is no runnable code yet. Progress is tracked in the [roadmap](docs/ROADMAP.md). How to build and run the system locally will be added here once there is something to run.

## Stack
Java 25 · Spring Boot 4 · Gradle · PostgreSQL · MongoDB · MinIO · Kafka + Schema Registry · Keycloak · Spring Cloud Gateway · gRPC · SSE · Docker Compose · GitHub Actions · OpenTelemetry · Prometheus · Grafana · ELK · Tempo.

## Documentation
| Document | Content |
|---|---|
| [Vision](docs/vision.md) | Problem, users and scope |
| [Glossary](docs/glossary.md) | Ubiquitous language |
| [Architecture](docs/architecture/README.md) | C4 diagrams, services and communication map |
| [ADRs](docs/adr/README.md) | Architecture Decision Records |
| [Guidelines](docs/guidelines/code.md) | Code, [testing](docs/guidelines/testing.md), [API](docs/guidelines/api.md) and [event](docs/guidelines/events.md) standards |
| [Workflow](docs/process/workflow.md) | How work is organised, with the [DoR](docs/process/definition-of-ready.md) and [DoD](docs/process/definition-of-done.md) |
| [Roadmap](docs/ROADMAP.md) | Phases and epics |
| [AGENTS.md](AGENTS.md) | Instructions for AI coding agents |

## License
Copyright (c) 2026 Scorpio19N. **All rights reserved.** The code is published for viewing only; see [LICENSE](LICENSE).
