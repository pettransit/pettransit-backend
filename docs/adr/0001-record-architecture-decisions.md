# ADR-0001: Record architecture decisions as ADRs

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The project makes many technical decisions where several alternatives are reasonable. It is also built with AI sessions that **do not remember previous conversations**: a decision that only lives in a chat is lost.

## Decision
Every relevant architectural or convention decision is documented as an ADR in `docs/adr/`, following the [template](0000-template.md) and the rules in the [index](README.md).

## Alternatives considered
- **External wiki (Confluence, Notion):** separates docs from code, is not reviewed in PRs, and may cost money.
- **Not documenting decisions:** in a few months nobody would know why each choice was made.

## Consequences
- ✅ Traceability: the *why* is versioned next to the code and reviewed in PRs.
- ✅ Any new session can rebuild the context by reading the ADRs.
- ⚠️ Requires discipline: write the ADR before implementing the change.
