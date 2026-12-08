# ADR-0005: Java 25 LTS and Spring Boot 4

- **Status:** Accepted
- **Date:** 2026-11-09 (accepted 2026-12-08)

## Context
The project is meant to be built with today's industry standard for Java backends. It needs a Java version with long-term support and a framework generation that will stay current for the life of the project.

## Decision
- **Java 25 LTS**, **Eclipse Temurin** distribution (OpenJDK, free, no licensing restrictions).
- **Spring Boot 4.x** (Spring Framework 7) for every backend service.
- Modern Java features are used when they add clarity: `record`, `sealed`, pattern matching, switch expressions, text blocks, virtual threads.

## Alternatives considered
- **Java 21 LTS + Spring Boot 3.x:** perfectly valid and still very widespread. Could be adopted without changing the rest of the architecture.
- **Oracle JDK:** its licence for receiving updates comes with conditions; Temurin avoids any doubt and satisfies the zero-cost rule.
- **Kotlin on the backend:** interesting, but the goal is to deepen Java. Kotlin is used on Android.

## Consequences
- ✅ Current platform with long-term support, and the best material for learning modern Java.
- ⚠️ Some libraries may lag behind in Spring Boot 4 compatibility; verify when adding them.
- 🔁 Install Temurin 25 on Windows, where the build runs (see [ADR-0019](0019-local-development-environment-wsl2.md)).
