# PetTransit — Roadmap

> Bootstrap checklist (epic E0) and high-level roadmap per epic. Each block of checks becomes issues on the GitHub board in Phase 6; from then on **the official status lives in GitHub Projects**, and this document gives the big picture.
>
> Rules, organisation and standards: [AGENTS.md](../AGENTS.md), [workflow](process/workflow.md), [code guidelines](guidelines/code.md), [ADRs](adr/README.md).
>
> 👤 marks a task the human does with Claude's support, following the [learning path](process/learning-path.md).

---

# ✅ E0 — Project foundation

## Phase 0 — Decisions and local environment
- [x] Choose the project folder (`PetTransit-IALab`)
- [x] Write architecture decisions as ADRs ([index](adr/README.md))
- [x] Docker available: Docker Engine 28.1 + Compose v2.35 inside WSL2 (Ubuntu 24.04)
- [x] Decide the local environment: [ADR-0019](adr/0019-local-development-environment-wsl2.md), project on Windows, infrastructure in Docker on WSL
- [x] Confirm the proposed ADRs: [0005](adr/0005-java-25-and-spring-boot-4.md) (Java 25 / Spring Boot 4), [0006](adr/0006-build-tools.md) (build tools), [0016](adr/0016-no-lombok.md) (no Lombok)
- [x] Install **Eclipse Temurin 25** on Windows: 25.0.5.1, with `JAVA_HOME` set (see [the guide](learning/install-a-development-tool.md)).
- [x] Install the **GitHub CLI** on Windows (2.106.1) and run `gh auth login`: HTTPS, token in the Windows credential store, and `gh auth setup-git` so git uses the same token for github.com. Git 2.45 is installed.
- [x] IDEs: IntelliJ IDEA (free edition), Android Studio, VS Code (for Angular)
- The Windows → Docker-in-WSL connection moved to Phase 4, where it is first needed.

## Phase 1 — Project governance on GitHub
- [x] Turn `PetTransit-IALab` into the container folder: move the current documentation into `pettransit-backend/` ([ADR-0004](adr/0004-repository-structure.md))
- [x] GitHub organization **`pettransit`** (Free plan), owned by the human. It keeps the project apart from the human's personal repositories and hosts the shared `.github` repository and the board
- [x] `git init` in `pettransit-backend`, first commits with the documentation, **public** [`pettransit/pettransit-backend`](https://github.com/pettransit/pettransit-backend) repository
- [x] **Commit identity:** user name and the GitHub *noreply* address, set per repository (`git config --local`). The real e-mail address never appears in commits; the account keeps it private and blocks pushes that would expose it. Commits carry no AI co-author trailer
- [x] Licence, `.gitignore`, `.gitattributes` (LF line endings everywhere, per ADR-0019). Licence decided by the human: **all rights reserved**, the code is public for viewing only and may not be reused. Moving to an open licence (e.g. Apache-2.0) later stays possible; the reverse would not apply to versions already published
- [x] Merge settings: squash merge only (PR title and description become the commit), head branches deleted on merge, no auto-merge, no wiki
- [x] Protect `main` with the `protect-main` **ruleset**: PR required (0 approvals, squash only, conversations resolved), the "Conventional Commits" check required, linear history, no deletion or force push, no bypass for anyone
- [x] Enable Dependabot (alerts, security updates, version updates for GitHub Actions), secret scanning, push protection and private vulnerability reporting
- [x] Public [`pettransit/.github`](https://github.com/pettransit/.github) repository: issue forms **Epic, Story** (with the [DoR](process/definition-of-ready.md)), **Bug, Spike**; PR template ([format](process/workflow.md#pr-description)); `CONTRIBUTING`, `SECURITY`, `CODE_OF_CONDUCT`; organization profile. Same merge settings, secret scanning and ruleset as the backend
- [x] Labels in `pettransit-backend`: `type:epic|story|task|bug|spike`, `area:backend|android|web|infra|docs`, `service:<name>`, `mode:assist|hands-on`. GitHub's default labels removed
- [x] Public [**GitHub Project**](https://github.com/orgs/pettransit/projects/1) (one for all repositories) with columns `Backlog · Ready · In progress · In review · Done`, a Board and a Table view
- [x] Project fields: `Priority` (P0–P3), `Size` (XS–XL), `Iteration` (2 weeks, from 2026-12-14). Instead of the planned `Epic` and `Mode` fields, the built-in **Parent issue** field (stories are sub-issues of their epic) and the `mode:*` labels are used, so each piece of information lives in one place
- [x] Project automations: see [board automations](process/workflow.md#board-automations)
- [x] Conventional Commits check in CI: [PR title workflow](../.github/workflows/pr-title.yml)

**Bootstrap exceptions** (stated explicitly, never to be repeated once `main` was protected): the first pushes of both repositories went directly to `main`, and the first three commits of `pettransit-backend` were rewritten once with `git push --force-with-lease` to remove an AI co-author trailer, minutes after creation and before anyone could have cloned them.

## Phase 2 — Base documentation (docs as code)
- [x] [`AGENTS.md`](../AGENTS.md) (the only agent instructions file, [ADR-0021](adr/0021-agents-md-as-agent-instructions.md))
- [x] [`docs/vision.md`](vision.md)
- [x] [`docs/glossary.md`](glossary.md)
- [x] [`docs/architecture/`](architecture/README.md): C4 levels 1–2, services, communication map, booking lifecycle
- [x] [`docs/adr/`](adr/README.md): template and ADRs 0001–0021
- [x] [`docs/guidelines/`](guidelines/): [code](guidelines/code.md), [testing](guidelines/testing.md), [API](guidelines/api.md), [events](guidelines/events.md)
- [x] [`docs/process/`](process/): [workflow](process/workflow.md), [DoR](process/definition-of-ready.md), [DoD](process/definition-of-done.md), [learning path](process/learning-path.md)
- [ ] Root `README.md`: what it is, how to run it locally, links. A minimal version (what it is, status, stack, documentation map, licence) is in place since Phase 1; "how to run it locally" is added in Phase 4, once there is something to run
- [x] Templates [`docs/services/_template.md`](services/_template.md) and [`docs/learning/_template.md`](learning/_template.md)

## Phase 3 — Agent architecture
- [ ] Initial agents in `.claude/agents/`: `product-owner`, `architect`, `mentor`, `code-reviewer`
- [ ] Skills in `.claude/skills/`:
  - [ ] `refine-story`: turns an idea into a story that meets the DoR
  - [ ] `new-adr`: creates a numbered ADR from the template and updates the index
  - [ ] `start-story`: reads the issue, creates the branch, moves the card, proposes the technical plan
  - [ ] `finish-story`: checks the DoD, runs the `code-reviewer`, opens the PR
- [ ] `.claude/settings.json`: permissions (allowed and forbidden commands, e.g. `git push --force`)
- [ ] Hooks: auto-format after edits, block direct commits to `main`
- [ ] Automated AI PR review in GitHub Actions (`anthropics/claude-code-action`; first check whether the subscription plan allows it at no extra cost)
- [ ] **Dry run:** a trivial story through the whole flow, end to end

## Phase 4 — Repository skeleton and local infrastructure
- [ ] `pettransit-backend` layout ([ADR-0004](adr/0004-repository-structure.md)):
  ```
  services/        account, pet, booking, payment, tracking, notification, api-gateway
  contracts/       openapi/, avro/, proto/
  infra/           docker/, keycloak/, observability/
  build-logic/     Gradle convention plugins
  docs/            system documentation
  .github/         workflows/
  ```
- [ ] Root Gradle build with version catalog and convention plugins ([ADR-0006](adr/0006-build-tools.md))
- [ ] **Quality wired into the convention plugins** so the build fails on violations: Spotless, Error Prone + NullAway, JaCoCo, PIT, shared ArchUnit rules, and a check that rejects the Lombok dependency ([ADR-0016](adr/0016-no-lombok.md)) ([ADR-0015](adr/0015-quality-enforced-by-tooling.md))
- [ ] Shared `.editorconfig`
- [ ] `infra/docker/compose.yaml` with **profiles**:
  - [ ] `core`: PostgreSQL (one database and user per service), MongoDB, MinIO, Keycloak, Mailpit
  - [ ] `messaging`: Kafka (KRaft), Schema Registry, Kafka UI
  - [ ] `observability`: Prometheus, Grafana, Elasticsearch, Kibana, Filebeat, Tempo (completed in E12)
- [ ] Connect Windows to Docker in WSL (one-off, per [ADR-0019](adr/0019-local-development-environment-wsl2.md), documented in the README): mirrored networking in `.wslconfig`, Docker API on `127.0.0.1:2375`, `DOCKER_HOST` variable. Raise the WSL memory limit in the same file only if needed (currently 31 GB of 64 GB, likely enough for infrastructure only).
- [ ] `.env.example` versioned, `.env` ignored
- [ ] Healthchecks, named volumes, pinned image versions (never `latest`)
- [ ] Documented start tasks (`up`, `down`, `reset`) and the "Commands" section of `AGENTS.md` filled in

## Phase 5 — Walking skeleton (minimal vertical slice)
- [ ] `account-service` with the full hexagonal structure, even if it does little
- [ ] One real, simple endpoint with a contract-first OpenAPI definition
- [ ] PostgreSQL with a Flyway migration
- [ ] Tests: domain unit test, Testcontainers integration test, ArchUnit rules
- [ ] Observability groundwork: JSON logs with `traceId`, Actuator, health
- [ ] `api-gateway` routing to `account-service`
- [ ] Docker image (multi-stage or buildpacks) running as non-root
- [ ] **Minimal CI:** build, tests and commit validation on every PR
- [ ] `docs/services/account-service.md` ("how it works")
- [ ] `docs/learning/gradle-vs-maven.md`: the real build configuration of `account-service` and its Maven equivalent, side by side ([ADR-0006](adr/0006-build-tools.md))

## Phase 6 — Living backlog
- [ ] Create epics E1–E13 as issues
- [ ] Split E1 and E2 into stories and refine the first 3–5 to *Ready*
- [ ] Plan **iteration 1**

---

# 🗺️ Epics (high level)

Each epic is broken into stories when its turn comes (just-in-time refinement). The clients (E9, E10) are interleaved as soon as useful APIs exist, to deliver end-to-end functionality. A feature that spans backend and a client is split into one story per repository ([ADR-0004](adr/0004-repository-structure.md)).

Which work the human does is decided per story with the [learning path](process/learning-path.md): Claude builds the first instance of each kind of work, and the human builds at least the next two.

### E1 — Identity and access
- [ ] Keycloak realm as code, roles `CUSTOMER`, `CARRIER`, `ADMIN`
- [ ] Gateway as a JWT resource server, token propagation
- [ ] Authorisation by role and resource ownership

### E2 — Accounts and carriers (`account-service`)
- [ ] Customer sign-up and profile, carrier sign-up and vehicles
- [ ] Carrier verification (pending → verified / rejected)
- [ ] Uniform errors (Problem Details), validation, pagination

### E3 — Pets and documents (`pet-service`)
- [ ] Pet management and document upload to MinIO (presigned URLs)
- [ ] Travel requirements per country
- [ ] gRPC server for pet lookups

### E4 — Transport requests, quotes and bookings (`booking-service`)
- [ ] Model and state machine (split between `TransportRequest` and `Booking`)
- [ ] gRPC client to pet-service with Resilience4j
- [ ] Contract testing

### E5 — Event-driven communication
- [ ] Kafka, Avro and Schema Registry; event catalog
- [ ] Transactional Outbox
- [ ] Idempotent consumers and Dead Letter Topics
- [ ] Local replica of verified carriers in booking

### E6 — Payments and saga (`payment-service`)
- [ ] Simulated gateway (or Stripe test mode)
- [ ] Choreographed saga with compensations

### E7 — Trip and real-time tracking (`tracking-service`)
- [ ] GPS ingestion (REST batches → Kafka → MongoDB time series)
- [ ] Trip timeline (stops, incidents, photos)
- [ ] Live SSE and geospatial queries

### E8 — Notifications (`notification-service`)
- [ ] Event consumer, templates, email (Mailpit), push (FCM), history

### E9 — Android app (Kotlin + Compose)
- [ ] `pettransit-android` repository with its `AGENTS.md`, CI, branch protection and SonarCloud project
- [ ] ADR on how contracts are published and consumed; the backend CI publishes versioned OpenAPI contracts
- [ ] Architecture (Clean Architecture, MVVM, Hilt) and OIDC login (AppAuth)
- [ ] Customer and carrier flows
- [ ] Live map and background GPS sending with an offline buffer
- [ ] Android CI

### E10 — Web client (Angular)
- [ ] Install **Node.js** on Windows, with the version pinned by `pettransit-web` (decided when the repository is created)
- [ ] `pettransit-web` repository with its `AGENTS.md`, CI, branch protection and SonarCloud project
- [ ] Architecture, OIDC login, JWT interceptor
- [ ] Customer and carrier dashboards
- [ ] Live map with SSE
- [ ] Tests and web CI

### E11 — Advanced CI/CD
- [ ] JaCoCo and PIT thresholds, SonarCloud quality gate and PR comment
- [ ] Path-filtered workflows per service in the backend repository, and Gradle caching
- [ ] Images on GHCR, Trivy, semantic versioning, release notes

### E12 — Observability
- [ ] OpenTelemetry in every service
- [ ] Prometheus and Grafana dashboards (technical and business)
- [ ] ELK: centralised logs, search by `traceId` and `bookingId`
- [ ] Tempo traces and alerting
- [ ] Guided debugging exercise with logs, metrics and traces

### E13 — (Optional) Local Kubernetes
- [ ] Local cluster with kind, manifests or Helm, probes, ConfigMaps and Secrets
