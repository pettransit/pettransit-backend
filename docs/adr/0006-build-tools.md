# ADR-0006: Build tools, Gradle with Kotlin DSL for backend and Android, npm for web

- **Status:** Accepted
- **Date:** 2026-11-09 (accepted 2026-12-08)

## Context
The system has three repositories ([ADR-0004](0004-repository-structure.md)). The backend repository contains several Java services that must share the same versions and quality rules without copy-pasting configuration. The Android app and the Angular web client live in their own repositories with their own toolchains.

## Decision
| Repository | Build tool |
|---|---|
| `pettransit-backend` | **Gradle with Kotlin DSL**, version catalog and convention plugins |
| `pettransit-android` | **Gradle with Kotlin DSL** (required by Android), with its own build and version catalog |
| `pettransit-web` | **npm and the Angular CLI**, the native tooling for Angular |

In the backend:
- **Kotlin DSL** (`build.gradle.kts`): typed build scripts, with autocompletion and errors shown in the IDE.
- **Version catalog** (`gradle/libs.versions.toml`): the single source of library versions for every service.
- **Convention plugins** (in `build-logic/`): shared configuration written once (Java, tests, Spotless, Error Prone + NullAway, JaCoCo, PIT). Each service only declares what kind of module it is, for example `plugins { id("pettransit.java-service") }`, so no service can miss a quality rule.

Maven is not used in the project. Its equivalents to the Gradle setup are documented in `docs/learning/gradle-vs-maven.md` once the first service exists.

## Alternatives considered
- **Maven for the backend:** the most common choice for Java backends in Spanish companies, declarative and simple. A parent POM with plugin management can also centralise the quality rules, but less flexibly than convention plugins, and builds are not incremental or cached by default.
- **Maven for one backend service, Gradle for the rest:** the quality configuration would be duplicated and the rules would drift between services. No serious team mixes build tools in one backend.
- **Maven for the web client:** Maven builds JVM projects. Wrapping npm in Maven (`frontend-maven-plugin`) only makes sense when a frontend lives inside a Java project, and would be an anti-pattern in a standalone Angular repository.

## Consequences
- ✅ Shared versions and quality rules in one place for all backend services, with incremental and cached builds.
- ✅ Gradle knowledge carries over between backend and Android.
- ✅ Each repository uses the native tooling of its ecosystem.
- ⚠️ Gradle has a steeper learning curve than Maven; it is documented in `docs/learning/`.
- 🔁 The concepts (dependencies, scopes, lifecycle, plugins, profiles) map to Maven, and the comparison document keeps that mapping written down.
