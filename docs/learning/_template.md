# Concept name, phrased as what you will learn

One sentence: the concept and why it matters in PetTransit.

- **Worked example:** where we use it, with a link to the code or the PR (for example `account-service`, PR #NN).
- **Related decisions:** [ADR-NNNN](../adr/NNNN-title.md), …

This template is for explaining a concept. A step-by-step guide (for example [installing a development tool](install-a-development-tool.md)) only needs the steps, the expected result and notes.

## The problem
What hurts without this concept: the bug, the coupling or the repeated work it prevents. Start here, because the "why" makes the "what" easy to remember.

## The idea
The concept itself, short and in plain words. Use the [glossary](../glossary.md) vocabulary. Add a diagram if it helps:

```mermaid
flowchart LR
    A[Before] --> B[After]
```

## In our code
The core of the document: the worked example, step by step, on our real code. Link files and lines (`services/<service>/src/main/java/…/ClassName.java`) or quote short snippets, and explain the reasoning behind each non-obvious line. Never invent a toy example when real code exists.

## Alternatives
Other ways to solve the same problem and why we did not choose them here. A side-by-side table works well:

| | Our choice | Alternative |
|---|---|---|
| Aspect | How it looks | How it would look |

## Common mistakes
| Symptom | Cause | Fix |
|---|---|---|
| What you see (error message, wrong behaviour) | What went wrong | What to do |

## Try it yourself
Something the reader can run or change to see the concept work, or break on purpose: a command, a test to write, a line to change and the result to expect.

## Further reading
Official documentation first, then other good sources. One line each on why it is worth reading.
