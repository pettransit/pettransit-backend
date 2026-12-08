# Workflow

How work is organised between the human and the AI agents. Decision in [ADR-0018](../adr/0018-ai-agent-assisted-development.md).

## Principle: context lives in files, not in the chat
AI sessions don't remember previous conversations, and a very long conversation gets summarised and loses details. Therefore:

| Where | What it holds |
|---|---|
| `AGENTS.md` | Rules, conventions, commands for any AI agent. Loaded automatically at the start of every session ([ADR-0021](../adr/0021-agents-md-as-agent-instructions.md)) |
| `docs/` | Knowledge: ADRs, guidelines, architecture, "how it works" |
| GitHub Issues / Project | State: what to do, acceptance criteria, what is in progress |
| PRs and their comments | Decisions behind each change, reviews |
| Git history | What was done |

**If a decision is not written down, it does not exist.**

## Roles
- **Human:** Product Owner (prioritises and accepts), final reviewer (approves every PR) and learner (builds the repetitions of the [learning path](learning-path.md)).
- **Claude Code session:** tech lead and orchestrator of the story. It delegates to subagents (`.claude/agents/`), each with its own context, which keeps the main conversation lean.

| Agent | Role | Created |
|---|---|---|
| `product-owner` | Writes and refines stories, checks the DoR | Phase 3 |
| `architect` | Design, boundaries, ADRs, contracts | Phase 3 |
| `mentor` | Explains concepts, supports the human's hands-on work | Phase 3 |
| `code-reviewer` | Reviews against the [checklist](../guidelines/code.md#8-code-reviewer-checklist) (read-only) | Phase 3 |
| `backend-developer`, `test-engineer`, `devops` | Implementation, tests, infrastructure | When needed |
| `android-developer`, `web-developer` | Clients | E9 / E10 |

## Repositories and sessions
The system lives in three repositories of the **`pettransit` GitHub organization** ([ADR-0004](../adr/0004-repository-structure.md)), cloned side by side in the `PetTransit-IALab/` container folder. The organization's `.github` repository (shared templates) is cloned next to them:

| Repository | Holds | Open the session here for |
|---|---|---|
| `pettransit-backend` | Services, contracts, infrastructure and **all system documentation** | Backend stories, ADRs, process and documentation work |
| `pettransit-android` | Android app (from E9) | Android stories |
| `pettransit-web` | Web client (from E10) | Web stories |
| `PetTransit-IALab/` (not a repository) | The three repositories | Only the exceptional story that must change two repositories at once |

**One story, one repository.** A feature that spans backend and a client is split into one story per repository, under the same epic:
1. **Backend story:** contract change, implementation, and publication of the new contract version.
2. **Client story** (one per client): depends on the backend story and consumes the published contract version.

**Contracts between repositories:**
- Clients never read the backend's source. They pin a published contract version and generate their own code from it.
- Upgrading to a new contract version is its own PR in the client repository.
- Backward compatibility is mandatory; a breaking change means a new API version ([API guidelines](../guidelines/api.md#contract-first)).

**Board:** one [GitHub Project](https://github.com/orgs/pettransit/projects/1) groups the three repositories. Each issue lives in the repository whose code it changes; epics live in `pettransit-backend`, with sub-issues in any repository. The board holds issues only; each PR shows inside the card of the issue it closes.

**Labels:** `pettransit-backend` is the source of the label scheme. A new repository copies it with `gh label clone pettransit/pettransit-backend --repo pettransit/<new-repo>` (after deleting GitHub's default labels).

**Agent context:** each client repository has a short `AGENTS.md` that links to the system rules in `pettransit-backend`. When a client session needs the system docs, the agent asks for access to the backend folder instead of copying the docs.

## Methodology: Kanban with light iterations
- **Hierarchical backlog:** Epic → Story → Tasks (checklist inside the story).
- **Board:** `Backlog → Ready → In progress → In review → Done`, with **WIP of 1–2**.
- **Two-week iterations:**
  - 15-minute planning at the start.
  - Review and a written **retrospective** in `docs/retros/` at the end.
- **Just-in-time refinement:** only upcoming stories are detailed.
- A story moves to *Ready* when it meets the [DoR](definition-of-ready.md) and is closed when it meets the [DoD](definition-of-done.md).
- **Fields:** `Priority` (P0–P3), `Size` (XS–XL; stories S–L, XL only for epics), `Iteration`. The epic is the built-in *Parent issue* field and the mode is the `mode:*` label.

### Board automations
Built-in Project workflows (configured in the web UI, since GitHub offers no API for them):

| Event | Effect |
|---|---|
| Issue created in a linked repository | Added to the board (*Auto-add to project*, filter `is:issue`) in **Backlog** (*Item added to project*) |
| Sub-issue added to an issue on the board | Added to the board (*Auto-add sub-issues to project*) |
| PR linked to an issue (`Closes #n`) | Issue moves to **In review** (*Pull request linked to issue*) |
| Issue closed (its PR merged) | Issue moves to **Done** (*Item closed*) |

Manual moves: **Backlog → Ready** (the human, when the story meets the DoR) and **Ready → In progress** (when work starts; done by `/start-story` from Phase 3). *Pull request merged* and *Auto-close issue* stay off: PRs are not board items, and *Done* must mean merged.

## Learning model and story modes
Defined in [ADR-0018](../adr/0018-ai-agent-assisted-development.md):
1. **Reference:** for each kind of work, Claude builds the first instance and explains it in detail.
2. **Repetition:** the human builds at least the next two instances. Claude supports with explanations, hints and review, but does not write the solution unless the human asks for it after trying.
3. **Observations:** when the human spots something improvable, Claude analyses it honestly. If the human is right, Claude fixes the reference, every existing instance and the affected docs. If not, Claude explains why.

Progress is tracked in the [learning path](learning-path.md). Each story gets one mode label:
- `mode:assist`: Claude implements, the human reviews and understands. Used for references, and for kinds of work the human has already practised.
- `mode:hands-on`: the human writes the code, Claude guides and reviews. Used for repetitions.

## Story lifecycle
1. **New session** in the story's repository (see [Repositories and sessions](#repositories-and-sessions)) → `/start-story <n>` (Phase 3 skill). Claude reads the issue, creates the `feat/<n>-<slug>` branch and moves the card to *In progress*.
2. **Technical plan:** Claude proposes the design (with the `architect` if needed) and **writes no code until the human approves it**.
3. **Implementation** in small atomic commits, explaining each step. In `mode:hands-on`, the human implements and Claude guides.
4. **Quality:** local build green (formatting, static analysis, tests, ArchUnit) and `code-reviewer` review.
5. **PR** (`/finish-story`): template filled in, didactic description, `Closes #<n>`.
6. **CI green:** build, tests, coverage, Sonar, automated review.
7. **Human review on GitHub** with line comments. Claude reads them with `gh` and addresses them in the same session.
8. **The human explains the PR in their own words.** If they can't, it is walked through again before approval.
9. **Squash merge** → card moves to *Done* automatically → [learning path](learning-path.md) updated if needed → session archived.

## Session guidelines
1. **One session = one story** (or one spike or big question). Small questions go in the story's session.
2. **Deep learning conversations** go in a separate session, to keep the story context clean.
3. **Decisions are written down** in an ADR, the issue or `AGENTS.md`. Claude flags when this is needed.
4. **If Claude contradicts something documented, correct it.** The docs win until updated.
5. **Review the permissions Claude asks for** at first, instead of granting blanket access.
6. **Never paste secrets into the chat.**
7. **One story at a time.** Later, independent stories can run in parallel in sessions with their own repository copy (worktree). Worktrees require the session to be opened in a repository, not in the container folder.
8. **If a story keeps forcing the conversation to be summarised, it was too big:** split it.

## Git
- **Trunk-based:** `main` always stable; short-lived branches `feat/<issue>-<slug>`, `fix/…`, `chore/…`, `docs/…`.
- **Conventional Commits:** `feat(booking): accept quote for transport request`, `fix(tracking): …`, `docs(adr): …`, `test(pet): …`, `refactor(account): …`, `build: …`, `ci: …`.
- **Squash merge.** The PR title follows Conventional Commits, since it becomes the commit on `main`.
- `main` is protected by the `protect-main` **ruleset** in every repository: no direct pushes, no `--force`, no deletion, linear history, PR with green CI required (today the "Conventional Commits" check on the PR title), review conversations resolved before merging, no bypass for anyone. No required approving review: the agent works through the human's `gh` session, so the human is the PR author, and GitHub does not let authors approve their own PRs. The human's approval is the merge itself, done only after steps 7 and 8. Only the human merges, never the agent.
- **Small PRs** (under ~400 lines of real change). Bigger means split.
- **Commit identity:** the human's GitHub user name and *noreply* address, set per repository with `git config --local`; the real e-mail address never appears in a commit. No AI co-author trailer in commits and no AI attribution line in PRs.

## PR description
```markdown
## What
Summary of the change and link to the story (Closes #n).
## Why
The business or technical problem it solves.
## How (and alternatives)
Design decisions, rejected alternatives and why.
## Where to start reading
Recommended order of files / commits.
## How to test
Steps to verify it locally.
## DoD checklist
- [ ] …
```
