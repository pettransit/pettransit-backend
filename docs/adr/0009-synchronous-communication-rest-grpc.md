# ADR-0009: Synchronous communication with REST/OpenAPI plus targeted gRPC

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The clients (Android and web) need to query and modify data, and some services need information from others **right now** in order to continue.

## Decision
**General rule:** synchronous communication is used **only when the caller needs the answer to continue**. To announce that something happened, use events ([ADR-0010](0010-asynchronous-communication-kafka.md)).

- **REST/JSON with an OpenAPI contract (contract-first)** for every public API, exposed through the API Gateway. The contract is written first in `contracts/openapi/` and code is generated from it or validated against it.
- **gRPC with Protobuf** for **one** internal call: `booking → pet`, which validates the pet and fetches a snapshot of its data when a transport request is created. This teaches the high-performance, strongly typed alternative.
- Every synchronous call between services has a **timeout, bounded retries and a circuit breaker** (Resilience4j).
- **Synchronous call chains are avoided** (A→B→C). If a service needs another's data constantly, it keeps a local replica fed by events.
- Errors are returned as **Problem Details (RFC 9457)**. See [docs/guidelines/api.md](../guidelines/api.md).

## Alternatives considered
- **gRPC for all internal communication:** more efficient, but less common in companies and harder to debug. Learned in a bounded case.
- **GraphQL for clients:** useful with many heterogeneous clients. Adds complexity this project does not need.

## Consequences
- ✅ REST is what most companies use; OpenAPI provides documentation and contract validation.
- ✅ gRPC is learned, along with when to use it.
- ⚠️ Temporal coupling (if pet is down, booking cannot create requests) is mitigated with Resilience4j and explained in the corresponding story.
