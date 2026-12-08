# ADR-0003: Hexagonal architecture in every service

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
We want highly maintainable, testable code in which business rules do not depend on frameworks (Spring, JPA, Kafka) that change over time.

## Decision
Every microservice follows the **hexagonal architecture** (ports and adapters):
- `domain`: pure business model (aggregates, value objects, domain events) and **outbound ports** (interfaces the domain needs, e.g. `LoadPetPort`). **No framework dependencies.**
- `application`: use cases, one class each, implementing the **inbound ports** and orchestrating the domain.
- `adapter.in`: translate the outside world into use case calls (REST, gRPC, Kafka consumers).
- `adapter.out`: implement the outbound ports (JPA, Mongo, Kafka producers, clients of other services).
- `config`: dependency wiring with Spring.

Dependencies **always point inwards** (adapters → application → domain), enforced by ArchUnit in the build.

## Alternatives considered
- **Classic layered architecture (controller → service → repository):** simpler, but the domain ends up coupled to JPA, with anaemic entities and logic scattered across services.
- **Full Clean Architecture rings:** conceptually equivalent. Hexagonal is lighter to name and explain.

## Consequences
- ✅ Domain testable in milliseconds without Spring. Swapping a technology only affects one adapter.
- ✅ It is SOLID applied: dependency inversion, ports segregated by intent, single responsibility per use case.
- ⚠️ More classes and mapping (domain ↔ persistence ↔ API). Accepted, and mitigated with MapStruct and clear conventions.
- 🔁 Avoid over-engineering: create a port when there is a real external dependency, not "just in case".
