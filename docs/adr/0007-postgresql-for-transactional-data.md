# ADR-0007: PostgreSQL for transactional data

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
Accounts, pets, bookings and payments are relational data that need referential integrity and operations that must never be left half-done. They must run in Docker.

## Decision
- **PostgreSQL** for `account`, `pet`, `booking` and `payment`.
- **One logical database and one user per service.** Locally they share a single PostgreSQL server (to save resources), but each service only has privileges on its own database. In production they would be separate instances.
- The schema is **always** managed with versioned **Flyway** migrations, never with `ddl-auto`.

## Alternatives considered
- **MySQL / MariaDB:** valid, but PostgreSQL is the most common choice for new projects and is more feature-rich (JSONB, extensions such as PostGIS).
- **Oracle / SQL Server:** common in large enterprises, but licensed.

## Consequences
- ✅ ACID transactions, maturity, free official Docker image.
- ⚠️ Sharing the server locally is a conscious shortcut: isolation is logical, not physical.
