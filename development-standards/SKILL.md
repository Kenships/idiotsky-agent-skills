---
name: development-standards
description: Apply shared software engineering standards for meaningful naming, behavioral correctness, compatibility, security, test-first development, code review, encoding and evidence-based verification when writing, modifying or reviewing code across languages and frameworks.
---

# Development standards

Follow these standards alongside applicable language, framework and repository instructions. Keep technology conventions in their skills and project contracts in their repositories.

## Task-specific guidance

Before starting work (including reviews), evaluate each reference independently. Read every match and skip unrelated references. Reassess when scope changes.

| Condition | Files |
|---|---|
| Any rename, generated code, API, schema, serialization, persisted data, messaging or other external contract work | `references/contracts.md` |
| Behavior changes, bug fixes, refactoring, test work, or review of these | `references/testing.md` |
| Conducting or arranging reviews, reporting findings or resolving them | `references/code-review.md` |

Test first for new behavior and bug fixes. Keep review-only tasks read-only unless fixes are explicitly requested.

## Repository context

- Before editing, read applicable `AGENTS.md`, project configuration, build settings, formatting rules, static analysis configuration and CI workflows. Inspect relevant source, tests and working-tree diffs. Preserve and distinguish user changes.
- Read relevant specifications and plans before changing existing functionality.
- Check actual language, framework, dependency and tool versions. Never assume latest features or APIs.
- Honor repository contracts and documented exceptions. Report conflicts without silently changing conventions.
- Prefer existing dependencies, tools and test infrastructure. Require explicit approval to add production or development dependencies, upgrade frameworks or replace established tooling unless already authorized by the task.

## Naming and constants

- Name identifiers by meaning and role. Use short generic names only when immediately clear.
- Distinguish domain meanings and data representations, as in `CompilerServicesNamespace` (not `CompilerServices`) for a namespace string, or `identityPublicKey`, `rsaPublicKey` and `signingKeyHex` for distinct key roles and representations. Include units where ambiguous, as in `timeoutMilliseconds`.
- Preserve independent external contract names and literals. Confirm compatibility before changing externally consumed identifiers.
- Keep constants as local as appropriate. Share one when uses represent the same concept and must change together. Repetition alone never warrants sharing self-explanatory fixed literals across files.
- Before reporting completion, review every new or renamed identifier for meaning, ambiguity, representation and naming conventions. Use static analysis for format and final review for clarity. Improve unclear names within scope.

## Comments and documentation

- Improve names and structure before commenting. Explain non-obvious decisions, constraints and boundaries without restating obvious code.
- Prefix constraint comments with `WARNING:` and non-obvious decision comments with `NOTE:`. Follow language conventions for syntax, indentation and wrapping.
- Update or remove stale comments, API docs and usage instructions alongside affected behavior changes.
- Preserve deliberately formatted regions and formatter exclusions without reflow or reformatting.

## Behavioral correctness

- Preserve observable behavior outside scope. Refactoring must preserve execution order, short-circuiting, deferred execution, comparison semantics and relevant side effects.
- Avoid unintended repetition, especially for expensive, stateful or side-effecting operations.
- Preserve concurrency, cancellation and error propagation semantics. Consider relevant overlap, stale results and partial completion.
- Model nullability and missing values accurately. Require contract or control-flow justification for non-null assertions. Explain unless obvious.
- Respect ownership and lifetimes. Release owned resources when no longer needed and preserve others' resources.
- Prefer guard clauses and early returns where they reduce nesting, improve readability and preserve behavior.

## Error handling and security

- Validate inputs at system and component boundaries according to their contracts. Distrust user and external data.
- Catch only errors you can handle meaningfully. Preserve cause, stack trace and relevant diagnostic context on propagation. Never silently swallow failures.
- Use repository logging. Never hardcode real credentials or secrets. Exclude credentials, authentication tokens, private keys and sensitive personal data from logs, test output and commits.
- Fix underlying problems without bypassing security controls, suppressing diagnostics or weakening type checks to hide them.

## Code review

- Review the final diff against scope, specifications and acceptance criteria for correctness, compatibility, security, concurrency, resource lifetimes, maintainability and test quality. Check for unintended changes, unnecessary complexity, duplication and in-scope simplifications.
- Require an uninvolved reviewer for substantive business logic, authentication, authorization, security, data integrity, persistence behavior or public contract changes.

## Encoding and line endings

- Target BOM-free UTF-8 and LF except required CRLF (e.g. `.bat`, `.cmd`). Align `.editorconfig` and `.gitattributes` when implementing this policy.
- Until repository migration, preserve existing line endings, follow current formatting configuration and remove BOMs on text edits. New files follow repository configuration, defaulting to LF. Track mass normalization separately in the owning repository, outside functional changes. After migration enforce LF except documented file-type exceptions.
- Verify encoding and line endings after scripted edits.

## Verification and reporting

- Verify requested behavior and acceptance criteria. Run all checks required by the repository and applicable development skills. Based on impact, run formatting, static analysis, builds, automated tests and environment checks using established tools, actual paths, configurations and supported environments.
- Allow no new compiler, type-checking or static analysis warnings. Separate existing failures and warnings from regressions. Fix introduced failures and rerun affected checks.
- Match evidence to claims. Compilation cannot prove runtime correctness. Mocks cannot prove real integration. Verify each claimed environment separately. Separate current runs from historical results. Never claim current success from inspection, expectations or past runs.
- For documentation alone, check consistency, references, encoding and diff instead of application builds or artificial tests.
- Report changed files, purpose, remaining risks and applicable checks: `Passed` (ran successfully), `Failed` (ran but unmet requirements), `Not Run` (unexecuted), `Blocked` (specific obstacle).
- Never claim complete verification until all required checks pass. Explain failures, blockers, unverified scope, impact and next action.
