# ADR-0004: Three repositories, backend, Android and web

- **Status:** Accepted
- **Date:** 2026-11-09 (revised 2026-12-08: from a monorepo to three repositories; owner set to the `pettransit` organization)

## Context
The system has several backend microservices with shared contracts and infrastructure, an Android app and a web client. It is built by one person with an AI agent, following the practices of a professional company.

How code is split into repositories tends to mirror how teams are organised (Conway's law). In many companies, and very often in Spain, backend, mobile and web live in separate repositories: they use different toolchains, release on different cycles (an app store update takes days to reach users, and several app versions coexist) and are often owned by different teams.

## Decision
The system is split into **three repositories**, plus GitHub's special `.github` repository for shared defaults. All of them belong to the **`pettransit` GitHub organization** (Free plan, owned by the human), not to a personal account: the shared defaults of `.github` then apply only to this project, and the board belongs to the organization.

| Repository | Contents | Created |
|---|---|---|
| `pettransit-backend` | All microservices, the API gateway, contracts (OpenAPI, Avro, Protobuf), local infrastructure (Docker Compose, Keycloak, observability), Gradle build logic, and **all system documentation** (ADRs, architecture, glossary, guidelines, process). It is the "system repository" | Phase 1 |
| `pettransit-android` | The Android app (Kotlin + Compose) with its own Gradle build and CI | When epic E9 starts |
| `pettransit-web` | The web client (Angular) with its own build and CI | When epic E10 starts |
| `.github` | Default issue templates, PR template and community health files, which GitHub applies to every repository of the organization | Phase 1 |

Client repositories are not created before they are needed (YAGNI).

### Local layout
The three repositories are cloned side by side in a container folder that is not itself a repository:
```
PetTransit-IALab/
├── pettransit-backend/
├── pettransit-android/
└── pettransit-web/
```

### Rules
1. **One story, one repository.** A feature that spans backend and a client is split into one story per repository. The client story depends on the backend story, and both belong to the same epic. A story that truly needs two repositories at once is an exception: it is worked from the container folder, with one linked PR per repository.
2. **Clients consume published, versioned contracts, never the backend's source.**
   - The OpenAPI contracts live in `pettransit-backend/contracts/openapi/`.
   - The backend CI publishes each contract version as an immutable, versioned artifact.
   - Each client pins the contract version it uses and generates its own code from it (Retrofit on Android, a TypeScript client on the web). Upgrading the contract version is a PR in the client repository.
   - The exact publishing mechanism (for example GitHub Packages or release assets) is decided in an ADR when the first client is built (E9).
   - Avro and Protobuf contracts are only used between backend services, so they are not published outside the backend repository.
3. **Backward compatibility is mandatory.** Published clients keep using older contract versions, so a breaking change means a new API version (`/api/v2`) and a deprecation period ([API guidelines](../guidelines/api.md)).
4. **Inside the backend repository, services stay independent:** separate deployable images and versions, CI filtered by path, and no shared domain code ([ADR-0002](0002-microservices-by-bounded-context.md)).
5. **System documentation lives only in `pettransit-backend`.** Each client repository has a short `AGENTS.md` with its own rules and a link to the system rules and docs.
6. **One GitHub Project groups all repositories.** Each issue lives in the repository whose code it changes. Epics live in `pettransit-backend` and have sub-issues in any repository.

### Sessions with the AI agent
| Work | Where the session is opened |
|---|---|
| Backend story | `pettransit-backend/` |
| Android story | `pettransit-android/` |
| Web story | `pettransit-web/` |
| Exceptional story spanning repositories | `PetTransit-IALab/` (container folder) |

Opening the session in the specific repository keeps the agent's context focused and allows isolated parallel sessions (git worktrees), which are not possible from the container folder.

## Alternatives considered
- **Monorepo (everything in one repository):** simpler for one person, with atomic changes across contracts, backend and clients, and full context for the agent. Rejected because it is less realistic, and because API discipline and independent release cycles would depend only on convention.
- **One repository per microservice (full polyrepo):** around eleven repositories for one person, with versioned shared build logic and coordinated PRs for every contract change. The cost outweighs the learning value; the backend services stay together, with service independence enforced by rule 4.
- **Joining the repositories with git submodules:** a known way of grouping repositories, but error-prone and of no benefit here.

## Consequences
- ✅ The API is truly decoupled from its clients: it is designed, versioned and evolved like a product.
- ✅ Each product has its own release cycle, versions and changelog.
- ✅ Simpler, faster and isolated CI per repository: a web failure never blocks a backend PR.
- ✅ Each toolchain stays in its own repository (JVM Gradle, Android Gradle Plugin, Node), and each IDE opens only what it needs.
- ✅ Finer security: secrets and permissions per repository (for example, the Android signing key only exists in the Android repository).
- ✅ Focused agent sessions that load only the relevant code.
- ✅ Each repository can be presented on its own as part of a portfolio.
- ⚠️ More coordination: a feature needs several stories and PRs, and contracts must be published before clients use them.
- ⚠️ CI, branch protection, Dependabot and SonarCloud are configured once per repository. Issue and PR templates are shared through the `.github` repository.
- 🔁 If coordination becomes a burden, bringing the clients back into one repository is possible, with a new ADR.
