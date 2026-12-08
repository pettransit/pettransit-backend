# ADR-0002: Microservices split by bounded context

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The learning goal requires a realistic microservice architecture. The biggest risk with microservices is splitting them wrongly (by technical layer or by individual entity), which produces a "distributed monolith" full of chatty calls between services.

## Decision
Microservices are split by DDD **bounded context**, i.e. by business areas with their own language and rules: `account`, `pet`, `booking`, `payment`, `tracking`, `notification`, plus `api-gateway` and Keycloak as infrastructure.

Rules:
- **Each service owns its data** (database per service). No service accesses another service's database.
- A service can be deployed without deploying the others.
- Services share **contracts** (OpenAPI, Avro, Protobuf), never domain code.

## Alternatives considered
- **Modular monolith:** a very sensible starting point for a real project of this size, but it would not meet the learning goal. Its spirit is kept: modules with clear boundaries.
- **One service per entity** (`quote-service`, `vehicle-service`…): excessive; it multiplies communication and coupling.

## Consequences
- ✅ Clear boundaries, independent deployment and scaling, the right persistence technology per service.
- ⚠️ Distributed complexity: eventual consistency, network failures, observability required. Accepted on purpose, since it is what we want to learn.
- 🔁 If two services call each other constantly, the split is wrong and must be revisited.
