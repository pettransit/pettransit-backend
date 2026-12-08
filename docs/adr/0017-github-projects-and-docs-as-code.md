# ADR-0017: GitHub Projects for work management, docs as code

- **Status:** Accepted
- **Date:** 2026-11-09

## Context
We need somewhere to manage the backlog (epics and stories) and somewhere to keep documentation. Project rule: **zero cost** apart from AI. The developer is used to Jira.

## Decision
- **Public GitHub repository**: Actions, SonarCloud and GHCR are free, and the project doubles as a portfolio.
- **GitHub Issues + GitHub Projects** as the agile tool: Kanban board, epics with sub-issues, custom fields (priority, size, iteration, mode), automations. Claude reads and updates it with the `gh` CLI.
- **Docs as code** in `docs/`: Markdown with Mermaid diagrams, versioned and reviewed in PRs.

## Alternatives considered
- **Jira Cloud (free plan):** familiar, but means syncing two systems and one more integration for the AI.
- **Confluence / Notion:** separate documentation from code.

## Consequences
- ✅ Everything in one place, with code, tasks, reviews and docs linked together (`Closes #12`).
- ✅ The concepts (epics, DoR, DoD, PR flow) are the same as in Jira.
- ⚠️ **Public repository: committing secrets is forbidden.** Secret scanning and push protection are enabled.
