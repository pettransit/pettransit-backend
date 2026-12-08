# ADR-0015: Quality enforced by tooling in the build

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The goal is code at the level of a top software company: clean, SOLID, highly maintainable. Good intentions do not scale; quality must be guaranteed automatically, including for AI-generated code.

## Decision
Anything that can be checked automatically **fails the build or CI** when violated:

| Tool | Guarantees | Where |
|---|---|---|
| **Spotless** (palantir-java-format) | Uniform formatting, applied automatically | Build |
| **Error Prone + NullAway** (with **JSpecify** annotations) | Common bugs and `NullPointerException`s caught at compile time | Build |
| **ArchUnit** | Hexagonal architecture and dependency rules | Tests |
| **JaCoCo** | Minimum 80% coverage on new code | Build / CI |
| **PIT** (mutation testing) | Domain tests actually detect behaviour changes | Build / CI |
| **SonarCloud** | Quality gate: code smells, duplication, complexity, security | CI |
| **Contract linters** (OpenAPI, Avro, Protobuf) | Valid, backward-compatible contracts | CI |
| **Dependabot + Trivy** | Dependencies and images without known vulnerabilities | CI |
| **commitlint** | Conventional Commits | CI |

Configuration is centralised in the Gradle convention plugins ([ADR-0006](0006-build-tools.md)), so every new service starts with all rules enabled.

**A rule is never disabled to make the build pass.** A justified exception is documented in place (a targeted suppression with its reason) or in an ADR.

## Alternatives considered
- **SonarCloud only:** catches problems late (in CI) and does not prevent NPEs at compile time.
- **Checkstyle + PMD:** largely overlap with Spotless, Error Prone and Sonar. Can be added if a gap appears.

## Consequences
- ✅ Reviews focus on design, not formatting. Consistent quality across all services.
- ⚠️ Slightly slower builds (PIT is expensive): limited to the domain, run incrementally.
- ⚠️ Larger up-front investment in Phase 4 of the roadmap.
