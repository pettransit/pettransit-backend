# ADR-0018: AI agent-assisted development and learning model

- **Status:** Accepted
- **Date:** 2026-11-09 (learning model added 2026-12-08)

## Context
The project is developed with an AI coding agent (Claude Code). The human reviews in depth everything that is implemented and digs into its internals to learn. AI sessions do not remember previous conversations and their context is limited.

Reading code is not the same as being able to write it. The human therefore also needs to practise. The first example of each kind of work should come from established best practice, so that the human's own habits do not shape it.

## Decision
**Roles:**
- **The human** is Product Owner, final reviewer and learner. Nothing is merged without their approval on the PR.
- **The agent session** acts as tech lead and orchestrator within each story, delegating to **specialised subagents** (`.claude/agents/`), each with its own context: product-owner, architect, mentor and code-reviewer at first; developers, test-engineer and devops when needed.

**Organisation:**
- **One session per story**, starting by reading `AGENTS.md`, the issue and the docs.
- **State lives on GitHub and in the repository, not in the chat.** If a decision is not written down, it does not exist.
- **Skills** (`.claude/skills/`) automate the flow: refine a story, create an ADR, start and close a story.
- **Explanation commitments:** small PRs with atomic commits, didactic descriptions, `docs/services/` and `docs/learning/`, and the human explains the PR in their own words before merging.

**Learning model: reference, then repetition.**
1. **Reference:** for each *kind of work*, the agent builds the first instance and explains it in detail. A kind of work is a recurring pattern, for example writing an ADR, a use case with its tests, a REST endpoint, a persistence adapter, a Kafka consumer, a Compose screen or a CI workflow.
2. **Repetition:** the human builds at least the next two instances. The agent explains, gives hints, points to the reference and reviews, but does not write the solution unless the human asks for it after trying.
3. **Honest analysis of the human's observations:** when the human spots something that may be improvable, the agent analyses it on its merits. It neither agrees automatically nor defends its earlier work by default.
   - **If the human is right,** the agent fixes the reference, every existing instance of the pattern, and the affected guideline or ADR.
   - **If not,** the agent explains why with concrete arguments.
4. **Tracking:** the [learning path](../process/learning-path.md) lists each kind of work, its reference and the human's repetitions.

**Modes** (issue label):
- `mode:assist`: the agent implements and the human reviews. Used for references, and for kinds of work the human has already practised.
- `mode:hands-on`: the human writes the code, and the agent guides and reviews. Used for repetitions.

Full flow in [docs/process/workflow.md](../process/workflow.md).

## Alternatives considered
- **One long conversation for the whole project:** the context gets summarised and details are lost; not reproducible.
- **A few hands-on exercises per epic, with the agent implementing almost everything else:** faster, but too little practice; the risk of "understanding by reading" remains.
- **The human builds first and the agent corrects:** good for spotting gaps, but the starting point would be shaped by older habits instead of current practice.
- **The human writes all the code:** the most practice, but far slower, with no professional reference to learn from.

## Consequences
- ✅ Speed without losing quality (guaranteed by tooling, [ADR-0015](0015-quality-enforced-by-tooling.md)) or understanding (guaranteed by review, documentation and practice).
- ✅ Every pattern is first seen done well, then practised twice.
- ✅ The human's critical review is a quality mechanism: a good observation improves the whole codebase, not just one file.
- ⚠️ The project moves more slowly. Accepted: learning is the goal.
- ⚠️ Fixing every existing instance after a valid observation costs refactoring time. Accepted, so that the codebase never mixes two versions of the same pattern.
- 🔁 Revisit in retrospectives. Once a pattern is mastered, later instances can go back to `mode:assist`.
