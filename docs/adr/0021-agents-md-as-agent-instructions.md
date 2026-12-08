# ADR-0021: AGENTS.md as the only agent instructions file

- **Status:** Accepted
- **Date:** 2026-12-08 (revised the same day: `CLAUDE.md` removed)

## Context
The project's rules and conventions for AI agents lived in `CLAUDE.md`, a file only Claude Code reads. `AGENTS.md` is an open convention for the same purpose, read by most AI coding agents: OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot and others.

Since version 2.1.277, Claude Code also reads `AGENTS.md`. By default it does so **only as a fallback when there is no `CLAUDE.md`**, and the behaviour can be changed in its settings.

Depending on a vendor-specific file ties the project to one tool for no reason.

## Decision
- **`AGENTS.md` at the repository root is the only agent instructions file**, written for any agent rather than for a specific one.
- **There is no `CLAUDE.md` in the repository**, neither at the root nor anywhere else. Claude Code loads `AGENTS.md` through its fallback, and a `CLAUDE.md` would replace that fallback.
- **Tool-specific configuration stays in each tool's own folder.** For Claude Code, agents, skills, permissions and hooks live in `.claude/`. `AGENTS.md` standardises the instructions, not the tool configuration.

## Alternatives considered
- **Keep only `CLAUDE.md`:** works today, but no other agent reads it, and it goes against the industry convention.
- **`AGENTS.md` plus a thin `CLAUDE.md` that imports it (`@AGENTS.md`):** loading becomes explicit and independent of Claude Code's version and settings, and it leaves a place for Claude-only instructions. Rejected because it adds a vendor-specific file at the root, and Claude-specific configuration already has its place in `.claude/`.
- **Two full copies:** they would drift apart sooner or later. A single source of truth is non-negotiable.

## Consequences
- ✅ Any AI coding agent gets the project's rules, so the project is not tied to a single vendor.
- ✅ The root holds only vendor-neutral files.
- ⚠️ Claude Code depends on its `AGENTS.md` fallback: it needs version 2.1.277 or later with the default setting. Each new Claude Code session should start with the project rules in its context; if it does not, check the version and that setting before anything else.
- 🔁 If the fallback ever stops working reliably, a thin `CLAUDE.md` that imports `AGENTS.md` can be reintroduced, with a new ADR.
