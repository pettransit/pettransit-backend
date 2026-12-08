# ADR-0019: Local development environment on WSL2

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The machine runs Windows 11 with **Docker Engine 28 installed natively inside WSL2 (Ubuntu 24.04)**, without Docker Desktop. WSL gets 31 GB of RAM and 16 cores. Claude Code, IntelliJ and Android Studio run on Windows.

Two things need Docker:
- **Docker Compose** runs the local infrastructure: databases, Kafka, Keycloak, Grafana and so on.
- **Testcontainers** starts throwaway containers from the integration tests, so the JVM running the build must reach the Docker API.

Crossing the Windows ↔ WSL filesystem boundary is slow for I/O-heavy work, so where the code lives matters.

## Options considered
**A: everything inside WSL.** The repository, JDK and Gradle live in WSL, and the IDEs work through their WSL support.
- ✅ Fastest builds and the same OS as CI.
- ❌ Every Windows tool (Claude Code desktop, IDEs) works against `\\wsl.localhost` paths, and the day-to-day setup changes.

**B: the project on Windows, the infrastructure in WSL.** The repository, JDK, Gradle, IDEs and running services live on Windows. Only Docker (images, containers, volumes) lives in WSL.
- ✅ Native Windows paths for every tool, and the setup the human already uses.
- ❌ The build runs on a different OS from CI.
- ❌ The Docker API must be reachable from Windows.

## Decision
**Option B**, decided by the human. Docker in WSL only runs **infrastructure**: databases, messaging, identity, observability, and the containers Testcontainers starts. The project itself is built and run on Windows:
- the source code (`C:\Users\…\PetTransit-IALab\pettransit-backend`)
- JDK 25 and Gradle
- the IDEs, Claude Code, `gh`
- the services started from the IDE or Gradle.

### How Windows reaches WSL
1. **WSL mirrored networking** (`networkingMode=mirrored` in `%UserProfile%\.wslconfig`). Windows and WSL share `localhost`, so a port published by a container (e.g. PostgreSQL on `5432`) is reachable from Windows at `localhost:5432`. The default NAT mode with localhost forwarding also works, but mirrored mode is more reliable with the random ports Testcontainers uses.
2. **The Docker API listens on loopback TCP only**, in addition to its Unix socket: `tcp://127.0.0.1:2375`. Windows uses it through `DOCKER_HOST=tcp://localhost:2375` (a Windows user environment variable), which Testcontainers picks up automatically.
3. **Compose runs through WSL:** `wsl docker compose -f infra/docker/compose.yaml …` from the repository on Windows. Phase 4 wraps this in documented commands, so nobody types it by hand.

### Security trade-off (stated explicitly)
The Docker API over TCP has **no authentication or TLS**. Anyone who can reach it effectively has root on WSL. This is acceptable **only because it is bound to `127.0.0.1`**, which is never reachable from the network.
- Binding to `0.0.0.0` is forbidden.
- If the machine ever becomes shared, switch to TLS (`2376`) or an SSH-based Docker context.

Docker itself warns about this setup, and that warning is expected.

## Consequences
- ✅ No change to the current way of working. Claude Code, IntelliJ and Android Studio use native Windows paths.
- ✅ All infrastructure is isolated in WSL, and image versions are pinned in Compose (never `latest`).
- ⚠️ **Local builds run on Windows, CI runs on Linux.** CI is the authority: a PR is only good when CI is green. To shrink the gap:
  - `.gitattributes` forces **LF line endings** (scripts and config files are mounted into Linux containers).
  - Code never relies on OS specifics: no hard-coded path separators, and files are read with an explicit UTF-8 charset.
- ⚠️ Bind mounts from the Windows repository go through `/mnt/c`, which is slow. They are used only for small, read-only configuration files (e.g. `prometheus.yml`, the Keycloak realm), never for data. Data lives in named Docker volumes inside WSL.
- 🔁 One-off setup, done by the human with `sudo` in WSL and documented in the README in Phase 4:
  - enable mirrored networking
  - add the loopback TCP listener to the Docker daemon (a systemd override)
  - set `DOCKER_HOST`
- 🔁 Install on Windows: **Eclipse Temurin 25** and the **GitHub CLI**.
