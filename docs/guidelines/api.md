# REST API guidelines

Decision in [ADR-0009](../adr/0009-synchronous-communication-rest-grpc.md).

## Contract-first
- The **OpenAPI 3.1** contract is written **before** the code, in `contracts/openapi/<service>.yaml`, and reviewed in the PR like any other code.
- Server interfaces and DTOs are **generated** from the contract (openapi-generator), or the contract is validated against the implementation. The choice is made in an ADR when the first service is implemented.
- The contract is linted (Spectral) in CI and checked for backward compatibility.
- **The contract is the only thing the clients share with the backend** ([ADR-0004](../adr/0004-repository-structure.md)). The backend CI publishes each contract version as an immutable, versioned artifact. The Android and web repositories pin a version and generate their client code from it. The publishing mechanism is decided in an ADR when the first client is built (E9).
- **Contract versions follow semantic versioning:** a minor version for backward-compatible additions, a major version (with a new `/api/vN` path) for breaking changes. A replaced version stays available during a deprecation period, because published apps keep using it.

## Resources and URLs
- **Plural**, **kebab-case** nouns: `/api/v1/transport-requests`, `/api/v1/pets/{petId}/health-documents`.
- **Version in the path** (`/api/v1/...`). A breaking change means a new version; compatible changes (a new optional field) do not.
- Actions that don't fit CRUD are modelled as a sub-resource with an explicit noun: `POST /api/v1/transport-requests/{id}/quotes/{quoteId}/acceptance`.
- Never put sensitive data in the URL or the query string.

## Methods and status codes
| Operation | Method | Success | Notes |
|---|---|---|---|
| Read | `GET` | `200` | `404` if it doesn't exist or doesn't belong to the user (don't reveal its existence) |
| Create | `POST` | `201` + `Location` header | Supports `Idempotency-Key` |
| Replace | `PUT` | `200` / `204` | Idempotent |
| Partial update | `PATCH` | `200` | |
| Delete | `DELETE` | `204` | Idempotent |
| Asynchronous process started | `POST` | `202` | E.g. starting a payment |

Errors: `400` (malformed request), `401` (unauthenticated), `403` (forbidden), `404`, `409` (state conflict, e.g. accepting an already accepted quote), `422` (business rule violated), `429`, `500`, `503`.

## Errors: Problem Details (RFC 9457)
Every error response uses `application/problem+json`:
```json
{
  "type": "https://pettransit.dev/problems/quote-not-acceptable",
  "title": "Quote cannot be accepted",
  "status": 409,
  "detail": "Transport request 7f3c… is in status ACCEPTED, expected QUOTED",
  "instance": "/api/v1/transport-requests/7f3c…/quotes/91ab…/acceptance",
  "code": "QUOTE_NOT_ACCEPTABLE",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```
Validation errors add `errors: [{ "field": "...", "message": "..." }]`. **Stack traces and internal details are never exposed.**

## Data format
- JSON in **camelCase**.
- **Date-times** in ISO-8601 UTC (`2026-11-09T17:30:00Z`); dates without time as `2026-11-09`.
- **Money** as an object with the amount as a decimal string, to avoid precision loss: `{ "amount": "120.50", "currency": "EUR" }`.
- **Identifiers** are UUIDs (v7, time-ordered), opaque to clients.
- **Enums** in `UPPER_SNAKE_CASE`.

## Pagination, filtering, sorting
- Lists are always paginated: `?page=0&size=20&sort=createdAt,desc`, with a maximum page size.
- The response includes page metadata (`page`, `size`, `totalElements`, `totalPages`).
- Cursor-based pagination for ever-growing streams (a trip's timeline).

## Idempotency
`POST` operations with significant effects (create a booking, start a payment) accept an `Idempotency-Key` header. Repeating the request with the same key returns the same result without duplicating the effect. This is essential on mobile, where retries on flaky connections are common.

## Security
- Every route requires a JWT unless explicitly public.
- Authorisation by role **and** by resource ownership.
- Rate limiting at the Gateway.
