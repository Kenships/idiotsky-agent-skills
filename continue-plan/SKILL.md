---
name: continue-plan
description: Resume one implementation slice from an existing repository plan, or create a sliced plan for a specification when explicitly asked. Use when asked to continue a plan, start its next slice, finish an outstanding slice closeout, or split a specification into a plan.
---

# Continue a Plan

Use this workflow for a specification delivered in reviewable slices. User instructions take precedence; applicable project instructions define required reading, confirmation gates, verification, translation and delivery requirements. This workflow supplies the common execution steps. Read linked project rules before editing; resolve consequential conflicts instead of silently choosing a different contract.

Resolve links inside this skill, such as `references/`, against this skill's directory. Resolve relative links inside a project document, such as a plan's specification link, against that document's directory. Resolve every other project path, including user-supplied plan paths, against the repository root.

## Choose the workflow

- Only when explicitly asked to plan a specification, read [Planning](references/planning.md). Stop after planning unless implementation was also requested.
- To locate a plan, resume a slice or finish closeout, read [Execution](references/execution.md) before selecting work. Continue only one slice or its outstanding closeout. This does not authorize a new plan, subsequent slices, commits or publication beyond existing user authorization.
- Prefer sequential slices. Before considering parallel sessions, also read [Parallel work](references/parallel-work.md). Reassess the applicable references if the task changes.

## Plan and State

The specification owns behavior; the plan owns slice scope, dependencies, status and decisions. Git and the working tree provide evidence, not proof that acceptance criteria pass. Each session focuses on one slice; an unfinished slice may span sessions.

Use `pending`, `in progress` and `done`. Start work as `in progress`. Set `done` only after acceptance criteria, required checks and review pass and the agreed delivery is ready to be completed. If the project requires a commit per slice, keep verified work `in progress` while awaiting commit authorization; set `done` in the plan as part of the authorized commit with the implementation. If committing fails, restore `in progress` and record the outstanding closeout. A commitless delivery is complete only when project or user instructions allow it. Never infer publication permission from a completed status.

The plan header also carries a plan-level `Status:` line. Set it to `done` only in the change that completes the last slice and leaves no outstanding closeout; set it back to `in progress` when a slice is added or completed work is reopened. Discovery skips plans marked `done`, so never mark a plan `done` early. A plan without this line is judged by its slice statuses; add the line when the plan is next edited.

Maintain these records where needed; accept equivalent existing fields without bulk migration:

- Decisions: decisions and reasons; approved behavior or contract changes also belong in the owning specification.
- Verification: actual commands, results, review outcomes and unverified scope with reasons. Separate historical evidence from checks run now. Re-run affected checks after subsequent changes.
- Resume: remaining work, blockers and the next concrete action or command. Clear when closeout is complete.
- Carry-over: constraints or work for later slices, distinct from this slice's remaining work.

Recheck relevant Preflight Findings and Carry-over against actual code. Write plans in English and keep a Simplified Chinese translation beside each new plan, named `<plan>.zh-CN.md`. The English plan is authoritative; whenever a plan with a translation changes, including status, decisions, verification and resume records, update the translation in the same change with equivalent content. Keep status values, slice tags, identifiers, paths, commands and Given/When/Then keywords in English in the translation. Maintain other translations where project or document instructions require them.
