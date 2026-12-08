# Learning path

Tracks the learning model of [ADR-0018](../adr/0018-ai-agent-assisted-development.md):
1. For each **kind of work**, Claude builds the first instance as the **reference**.
2. The human then builds **at least two repetitions** with Claude's support.

When refining a story, check this table: if the story contains a kind of work whose reference exists but whose repetitions are pending, it is a `mode:hands-on` candidate.

## How to update it
- When Claude completes a reference, fill in the **Reference** column with a link (PR, commit or file).
- When the human completes a repetition, fill in the next **Repetition** column.
- A kind of work not listed here is added the first time it appears, **only if it involves transferable design or engineering judgement**. Mechanical tasks (for example, installing a tool with a package manager) get no repetitions: they are done directly and documented once.
- If a valid observation from the human changes a pattern, the reference and every instance are fixed ([ADR-0018](../adr/0018-ai-agent-assisted-development.md)), and the change is noted in **Notes**.

## Kinds of work
| Kind of work | Expected in | Reference (Claude) | Repetition 1 (human) | Repetition 2 (human) | Notes |
|---|---|---|---|---|---|
| Write an ADR | Ongoing | [ADR-0001](../adr/0001-record-architecture-decisions.md) to [ADR-0021](../adr/0021-agents-md-as-agent-instructions.md) | — | — | The human writes the next two ADRs (ADR-0021 was written by Claude at the human's request) |
| Configure GitHub governance (labels, templates, protection) | E0 Phase 1 | `pettransit-backend` and `.github`: [Phase 1 in the roadmap](../ROADMAP.md#phase-1--project-governance-on-github) | — | — | Repetitions: `pettransit-android` (E9) and `pettransit-web` (E10), copying merge settings, security, ruleset and labels |
| Refine a story to meet the DoR | E0 Phase 6 | — | — | — | |
| Infrastructure service in Docker Compose | E0 Phase 4 | — | — | — | |
| Domain aggregate or value object with unit tests | E2 | — | — | — | |
| Use case (inbound port + application service) with fakes | E2 | — | — | — | |
| Contract-first REST endpoint (OpenAPI + controller + Problem Details) | E2 | — | — | — | |
| Persistence adapter (JPA + Flyway) with a Testcontainers test | E2 | — | — | — | |
| Event producer through the Transactional Outbox | E5 | — | — | — | |
| Idempotent Kafka consumer | E5 | — | — | — | |
| gRPC server or client | E3 / E4 | — | — | — | |
| Compose screen with its ViewModel | E9 | — | — | — | |
| Angular component | E10 | — | — | — | |
| GitHub Actions workflow | E0 Phase 5 / E11 | [PR title check](https://github.com/pettransit/pettransit-backend/pull/2) | — | — | The Phase 5 build workflow is a repetition candidate |
| Grafana dashboard or alert | E12 | — | — | — | |
