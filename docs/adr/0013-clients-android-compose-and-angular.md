# ADR-0013: Clients — Android with Kotlin + Compose, web with Angular

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
We need a mobile client (for customers, and for carriers, who send GPS) and a web client. The developer has experience with classic Android and Java, and knows the Spanish corporate landscape.

## Decision
- **Android:** Kotlin + **Jetpack Compose**, Clean Architecture with MVVM/MVI, Hilt, Retrofit/OkHttp, Coroutines + Flow, AppAuth for OIDC.
- **Web:** **Angular** (modern: standalone components, signals, strict TypeScript).
- Both consume the Gateway's REST API and the tracking SSE stream.

## Alternatives considered
- **React + TypeScript (or Next.js):** the most in-demand option globally, but less opinionated (each piece is chosen separately). Preferable for an international or startup-oriented path.
- **Java on Android:** Compose requires Kotlin, which is also today's Android standard.
- **Cross-platform (Flutter, Kotlin Multiplatform):** outside the learning goal.

## Consequences
- ✅ Angular brings structure, dependency injection and TypeScript (concepts close to Spring), and dominates the Spanish corporate market.
- ✅ Kotlin comes naturally after Java.
- ⚠️ Two more front-end ecosystems to maintain, each with its own CI.
