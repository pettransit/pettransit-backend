# ADR-0011: Identity with Keycloak (OAuth2 / OIDC)

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
There are three roles (customer, carrier, administrator) and two clients (Android and web). Writing a custom login and password management system is risky and not what companies do.

## Decision
- **Keycloak** as the identity provider, using **OpenID Connect**.
- Clients use **Authorization Code with PKCE** (AppAuth on Android, an OIDC library in Angular).
- The **API Gateway** validates the JWT. Services are resource servers and check roles and **resource ownership** ("you only see your own pets").
- The realm configuration is versioned as code in `infra/keycloak/`.

## Alternatives considered
- **Custom authentication with Spring Security:** reinventing something security-critical.
- **Auth0 / Okta / Cognito:** managed services with paid tiers above a certain usage. Keycloak is open source and runs in Docker.

## Consequences
- ✅ Industry standards (OAuth2/OIDC, JWT) and security delegated to a mature product.
- ⚠️ Keycloak is heavy and its configuration has a learning curve.
