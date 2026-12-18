---
name: development-standards
description: Apply shared software engineering standards for meaningful naming, behavioral correctness, compatibility, security, test-first development, code review, encoding and evidence-based verification when writing, modifying or reviewing code across languages and frameworks.
---

# Development standards

Apply these shared engineering standards together with the applicable language, framework and repository-specific instructions. Keep technology-specific conventions in their respective development skills and project-specific contracts in their owning repositories.

## Repository context

- Before editing, read the applicable `AGENTS.md`, project configuration, build settings, formatting rules, static analysis configuration and CI workflows.
- Read the relevant specifications and implementation plans before modifying existing functionality.
- Inspect the relevant source code, tests and working-tree differences before editing. Preserve existing user changes and distinguish them from changes made for the current task.
- Check the actual language, framework, dependency and tool versions. Do not assume that the latest features or APIs are available.
- Respect repository-specific contracts and explicitly documented exceptions. Report conflicting requirements rather than silently changing established conventions.
- Prefer existing dependencies, tools and test infrastructure. Obtain explicit approval before adding production or development dependencies, upgrading frameworks or replacing established tooling, unless the requested task already authorizes the change.

## Naming and constants

- Name variables, fields, parameters, properties, methods and types by what they represent and their role in context. Use short generic names only when their meaning is clear from the immediate context.
- Distinguish ambiguous domain meanings and data representations. A string holding a namespace is `CompilerServicesNamespace`, not `CompilerServices`. Distinguish a public key used for identity from a cryptographic key structure or an encoded signing key, as in `identityPublicKey`, `rsaPublicKey` and `signingKeyHex`.
- Include units in names when their omission could cause ambiguity, as in `timeoutMilliseconds` and `expirationUnixSeconds`.
- Preserve names and literal values that represent independent external contracts. Confirm compatibility before changing externally consumed identifiers.
- Keep constants within the smallest appropriate scope. Do not extract a fixed, self-explanatory literal into a shared constant solely because multiple files use the same value. Share a constant when its uses represent the same concept and must change together.
- Before reporting code changes complete, review every new or renamed identifier for meaning, ambiguity, representation and applicable naming conventions. Improve unclear names within the changed scope. Use static analysis for naming format and final review for semantic clarity.

## Comments and documentation

- Improve names and structure before adding explanatory comments. Use comments to explain non-obvious decisions, constraints and boundaries. Avoid restating self-explanatory code.
- Start comments stating constraints with `WARNING:` and comments explaining non-obvious decisions with `NOTE:`. Follow the applicable language conventions for comment syntax, indentation and wrapping.
- When changing behavior, update or remove affected stale comments, API documentation and usage instructions in the same change.
- Preserve deliberately formatted regions and explicit formatter exclusions. Do not reflow or otherwise reformat their contents.

## Behavioral correctness

- Preserve observable behavior outside the requested change. When refactoring, preserve execution order, short-circuit evaluation, deferred execution, comparison semantics and relevant side effects.
- Avoid unintended repeated execution, particularly when an operation is expensive, stateful or has side effects.
- Preserve concurrency, cancellation and error propagation semantics. Consider overlapping operations, stale results and partial completion when they affect correctness.
- Express nullability and missing values accurately. Use non-null assertions only when justified by the surrounding contract or control flow. Explain the justification when it is not immediately apparent.
- Respect resource ownership and lifetimes. Release owned resources when they are no longer needed and preserve resources owned by callers or other components.
- Prefer guard clauses and early returns to reduce unnecessary nesting when they improve readability and preserve behavior.

## Error handling and security

- Validate inputs at system and component boundaries according to their contracts. Treat user input and data received from external systems as untrusted.
- Catch only errors that can be handled meaningfully. Preserve the original cause, stack trace and relevant diagnostic context when propagating errors. Do not silently swallow failures.
- Use the repository's existing logging mechanisms. Never hardcode real credentials or secrets. Keep credentials, authentication tokens, private keys and sensitive personal data out of logs, test output and commits.
- Do not bypass security controls, suppress diagnostics or weaken type checking to conceal implementation problems. Address the underlying cause.

## Task-specific guidance

Evaluate each reference independently before starting work, including reviews. Read every matching reference, skip unrelated ones and reassess when the scope changes.

- [Contracts](references/contracts.md) for any rename, generated code, API, schema, serialization, persisted data, messaging or other external contract work, including review.
- [Testing](references/testing.md) for behavior changes, bug fixes, refactoring, test work or review of these changes.
- Read [Code review](references/code-review.md) before conducting or arranging a review, reporting findings or resolving them.
- For new behavior and bug fixes, write and run a minimal observable-behavior test before implementing the change. Confirm that it fails for the expected behavioral reason. A compilation error, incorrect setup or unrelated failure does not establish the intended regression.

## Code review

- Keep review-only tasks read-only unless fixes are explicitly requested.
- Review the final diff against the requested scope, applicable specifications and acceptance criteria. Inspect correctness, compatibility, security, concurrency, resource lifetimes, maintainability and test quality.
- Check for unintended changes, unnecessary complexity, duplication and opportunities to simplify the implementation within the requested scope.
- Require an uninvolved reviewer for substantive changes to business logic, authentication, authorization, security, data integrity, persistence behavior or public contracts. Review the actual diff and relevant requirements.

## Encoding and line endings

- The shared target is UTF-8 without BOM and LF for text files. Files whose format or tooling requires CRLF, such as `.bat` and `.cmd`, are explicit exceptions. Keep `.editorconfig` and `.gitattributes` consistent when implementing this policy.
- Until a repository's dedicated migration is complete, preserve existing file line endings and follow its current formatting configuration. Remove a BOM when editing a text file. New files follow current repository configuration, falling back to LF. Track mass normalization as a separate maintenance task in the owning repository and keep it out of functional changes. After migration, enforce LF except for documented file-type exceptions.
- Verify encoding and line endings after scripted edits.

## Verification and reporting

- Select checks according to the impact of the change using actual project paths, configurations and supported environments. Run all checks explicitly required by the repository and applicable development skills.
- Verify the requested behavior and acceptance criteria. Run relevant formatting, static analysis, compilation, automated tests and environment-specific checks using the repository's established tooling.
- Require no new compiler, type-checking or static analysis warnings. Distinguish pre-existing failures and warnings from those introduced by the change. Fix failures caused by the change and rerun affected checks.
- Match verification evidence to the behavior and environment being claimed. Compilation does not establish runtime correctness. Mocked tests do not establish real integration behavior. Verification in one environment does not establish success in another.
- Distinguish checks performed during the current task from previously recorded results. Never present source inspection, expected behavior or historical results as a successful current execution.
- Documentation-only changes require consistency, reference, encoding and diff checks rather than application builds or artificial unit tests.
- Report applicable verification results using `Passed` for successful execution, `Failed` for an executed check that did not satisfy its requirements, `Not Run` for an unexecuted check and `Blocked` for a check prevented by a specific obstacle.
- Report the files changed, the purpose of the changes and any remaining risks.
- Do not report verification as complete while required checks remain unsuccessful or unexecuted. Explain failures, blockers, remaining unverified scope, their impact and the next action needed.
