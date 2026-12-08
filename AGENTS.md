# AGENTS.md — PetTransit

Instructions for any AI coding agent working in this repository, loaded at the start of every session ([ADR-0021](docs/adr/0021-agents-md-as-agent-instructions.md)). The agent currently used is Claude Code ([ADR-0018](docs/adr/0018-ai-agent-assisted-development.md)).
**The repository is the single source of truth**: if something is not written here, in `docs/` or on GitHub, it is not decided.

## What PetTransit is
A pet transport marketplace, including international trips. **Customers** publish transport requests, verified **carriers** send quotes, and the customer **tracks their pet in real time** during the trip.
It is a training project held to the standards of a top software company. More context in [docs/vision.md](docs/vision.md).

## Non-negotiable rules
1. **Professional-grade quality.** SOLID, clean code, tactical DDD, hexagonal architecture. Code must be highly maintainable and easy to understand. Never take a shortcut without stating it explicitly and documenting it. See [docs/guidelines/code.md](docs/guidelines/code.md).
2. **Quality is enforced by tooling.** Whatever can be checked automatically is checked by the build or CI (Spotless, Error Prone + NullAway, ArchUnit, JaCoCo, PIT, SonarCloud). Never disable a rule to "make it pass".
3. **Zero cost** apart from AI subscriptions. Free / open-source tools only. Flag any tool with licensing restrictions.
4. **The human understands everything that gets merged.** Every change is documented and explained. The human also practises: see the learning model below.
5. **No secrets in the repository** (it is public). Use local `.env` files ignored by git, and GitHub Secrets.

## Language
Defined in [ADR-0020](docs/adr/0020-english-as-repository-language.md):
- **Repository content is in English only**: code, docs, ADRs, issues, PRs, commits, branch names.
- **Conversation with the human is in Spanish.** On request, explain or translate any document in the chat; never write translations to the repository.

## Repositories
Defined in [ADR-0004](docs/adr/0004-repository-structure.md): `pettransit-backend` (services, contracts, infrastructure and all system documentation, including this file), `pettransit-android` (from E9) and `pettransit-web` (from E10), all in the [`pettransit`](https://github.com/pettransit) GitHub organization and cloned side by side in a container folder. Sessions for backend, documentation and process work are opened in `pettransit-backend/`.
- **One story, one repository.** A feature spanning backend and a client becomes one story per repository; the client story consumes a published contract version.
- **Clients never read the backend's source**: they pin a published contract version. Backward compatibility is mandatory.
- Each client repository has a short `AGENTS.md` with its own rules and a link to these.

## Way of working
- **One session per story**, opened in the story's repository. At the start: read the issue (`gh issue view <n>`), this file and the relevant docs. At the end: PR opened and docs up to date.
- **Plan before code.** For any non-trivial story, propose a technical plan and wait for the human's approval.
- **Learning model** ([ADR-0018](docs/adr/0018-ai-agent-assisted-development.md)):
  - For each kind of work, the agent builds the first instance as the reference.
  - The human builds at least the next two, with the agent's support (hints and review, not the solution).
  - Progress is tracked in [docs/process/learning-path.md](docs/process/learning-path.md).
- **Modes** (issue label): `mode:assist` (the agent implements, the human reviews) and `mode:hands-on` (the human writes the code; the agent guides and reviews).
- **Analyse the human's observations honestly.** Neither agree automatically nor defend earlier work by default. If the human is right, fix the reference and every existing instance of the pattern; if not, explain why.
- **Small PRs** (under ~400 lines) with **atomic commits** in logical order (domain → application → adapters → tests) and a **didactic description**: what, why, alternatives, where to start reading.
- **Explain while working.** The human will dig into the internals: explain the reasoning behind every non-obvious decision.
- **Decisions are written down.** Any change to the architecture or a convention gets an ADR (`docs/adr/`) before it is implemented. If the chat contradicts the docs, the docs win until they are updated.
- Full process in [docs/process/workflow.md](docs/process/workflow.md), [DoR](docs/process/definition-of-ready.md) and [DoD](docs/process/definition-of-done.md).

## Conventions
- **Domain vocabulary** follows the [glossary](docs/glossary.md) (ubiquitous language).
- **Git:** trunk-based. Short-lived branches `feat/<issue>-<slug>`, `fix/…`, `chore/…`, `docs/…`. **Conventional Commits.** Squash merge. No direct pushes to `main`, no `git push --force`.
- **Service architecture:** hexagonal — packages `domain` → `application` → `adapter.in` / `adapter.out`, plus `config`. The domain does not depend on frameworks.
- **APIs:** contract-first (OpenAPI in `contracts/`), errors as Problem Details (RFC 9457). See [docs/guidelines/api.md](docs/guidelines/api.md).
- **Events:** Kafka with Avro + Schema Registry, Transactional Outbox, idempotent consumers. See [docs/guidelines/events.md](docs/guidelines/events.md).
- **Tests:** test pyramid, Given/When/Then, fakes over mocks, Testcontainers, PIT on the domain. See [docs/guidelines/testing.md](docs/guidelines/testing.md).

## Stack (see ADRs)
Java 25 LTS · Spring Boot 4 · Gradle (Kotlin DSL) · PostgreSQL · MongoDB · MinIO · Kafka (KRaft) + Schema Registry · Keycloak · Spring Cloud Gateway · gRPC (one internal call) · SSE · Android (Kotlin + Jetpack Compose) · Angular · Docker Compose · GitHub Actions · SonarCloud · OpenTelemetry · Prometheus · Grafana · ELK · Tempo.

## Local environment
Defined in [ADR-0019](docs/adr/0019-local-development-environment-wsl2.md):
- **Windows 11 runs the project:** repository, JDK 25, Gradle, IDEs, Claude Code, `gh` and the services themselves.
- **WSL2 (Ubuntu 24.04) runs only the infrastructure** in Docker Engine (no Docker Desktop): databases, Kafka, Keycloak, observability, and Testcontainers' containers.
- From Windows, Docker is reached through `wsl docker …` / `wsl docker compose …`, and Testcontainers uses `DOCKER_HOST=tcp://localhost:2375` (loopback only, never `0.0.0.0`). Container ports are reachable at `localhost` thanks to WSL mirrored networking.
- Local builds run on Windows and CI runs on Linux. Never rely on OS specifics (path separators, default charset, line endings).

## Documentation map
| Document | Content |
|---|---|
| [docs/ROADMAP.md](docs/ROADMAP.md) | Roadmap, bootstrap checklist and epics |
| [docs/vision.md](docs/vision.md) | Problem, users, scope |
| [docs/glossary.md](docs/glossary.md) | Ubiquitous language |
| [docs/architecture/](docs/architecture/README.md) | C4 diagrams, services, communication map |
| [docs/adr/](docs/adr/README.md) | Architecture Decision Records |
| [docs/guidelines/](docs/guidelines/) | Code, testing, API and event standards |
| [docs/process/](docs/process/) | Workflow, DoR, DoD, learning path |
| `docs/services/` | "How it works" per service (created with each service) |
| `docs/learning/` | Concepts explained on our own code |

## Commands
No code yet. This section is completed in Phase 4 of the roadmap (build, tests, start the local infrastructure).

## Current status
Foundation phase (E0): Phases 0–2 done (local environment, GitHub organization, repositories, protection, templates, labels, board, the first CI check and the base documentation). The root README's "how to run it locally" waits for Phase 4. Next: Phase 3 (agent architecture) of the [roadmap](docs/ROADMAP.md).
