# Planning (Only When Requested)

Use this section only when the user explicitly asks for a plan. Read the specification and resolve open behavior, compatibility and data decisions. Split by observable, independently verifiable outcomes. Technical prerequisites are valid slices when they name the dependency they unblock, independent verification and rollback. Avoid empty layers or placeholder infrastructure.

Put the plan next to its specification. Use a `-Plan.md` suffix, preserving existing project conventions. Adjust relative links to the plan's actual directory. Record scope, references, dependencies and acceptance criteria per slice; keep workflow steps here rather than copying them into plans. Specify whether delivery requires a commit, following project rules. Use a short slice tag for commit discovery; do not record a commit's own hash in its contents.

```markdown
# <Title> — Implementation Plan

Spec: [<Title>](<spec-file>.md)
Status: pending
Slice tag: `<tag>`
Delivery: <project-required completion and commit requirements>

## How to Continue

Use the shared continue-plan skill; resume one slice or outstanding closeout under project instructions.

## Slices

| # | Scope | Status | Depends on |
|---|-------|--------|------------|
| 1 | <Observable outcome> | pending | None |

### Slice 1 — <Title>

- Scope / exclusions:
- Spec refs:
- Depends on:
- Acceptance criteria: Given ..., when ..., then ...
- Decisions:
- Verification:
- Resume:
- Carry-over:
```

Create the plan's Chinese translation as described in "Plan and State", opening with a note that links the English plan and states that it is authoritative.

Present the plan for review, commit only when authorized, and stop before implementation unless the user requested it too.
