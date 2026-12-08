# ADR-0020: English as the repository language

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
The developer communicates in Spanish. The initial documentation was written in Spanish, with code in English. English is the standard language of the software industry, of open-source projects and of most international teams.

## Decision
- **Everything in the repository is written in English**: code, documentation, ADRs, issues, PRs, commit messages and branch names.
- **Conversation with the AI stays in Spanish.** Explanations in chat are given in Spanish, and on request the agent explains or translates any document in the chat. Nothing translated is written to the repository.

## Alternatives considered
- **Spanish documentation, English code:** natural for a Spanish team, but it mixes two languages in the same repository and limits its value as a portfolio.
- **Bilingual documentation** (a Spanish translation under each section): tried and dropped. It doubles the maintenance of every document, the two versions drift apart, and it loads unnecessary text into every agent session.

## Consequences
- ✅ A single language in the repository, aligned with industry practice; the project is readable by any team.
- ✅ One version of each document to maintain, and a lean context for the agent.
- ⚠️ Domain terms must be agreed in English from the start (see the [glossary](../glossary.md)).
