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

## Contracts and compatibility

- When renaming identifiers, inspect both statically tracked references and string-based references in configuration, serialization, reflection, templates, queries, scripts, persisted data and documentation. Update affected references within scope.
- Verify external contracts against their authoritative definitions or implementations. Do not invent API endpoints, data structures, configuration values or behavioral guarantees.
- Check compatibility with affected callers and consumers when changing public APIs, serialization formats, schemas, persisted data or message contracts.
- Update affected contract definitions and their consumers in the same change when required to preserve consistency.
- Preserve generated code ownership. Change the authoritative source and regenerate affected artifacts using the established tooling instead of manually editing generated output.
- Identify breaking changes and explain required migration, deployment coordination and rollback steps when applicable.

## Implementation and testing

### Test-first development

- For new behavior and bug fixes, write and run a minimal observable-behavior test before implementing the change. Confirm that it fails for the expected behavioral reason. A compilation error, incorrect setup or unrelated failure does not establish the intended regression.
- Implement the smallest change that satisfies the test. Confirm that the test passes, then simplify the implementation as needed while keeping relevant tests green.
- For behavior-preserving refactoring, use existing tests to protect the current behavior. For hard-to-test code, add characterization tests before introducing minimal dependency seams.
- For changes without meaningful automated behavioral tests, such as documentation, formatting or purely visual adjustments, use the appropriate direct verification instead of creating artificial tests.

### Test quality

- Use the repository's existing test runner, conventions and helpers. Keep tests deterministic, independent and repeatable.
- Cover relevant normal, boundary and failure cases. Control time, randomness and I/O when they affect test determinism.
- Do not introduce interfaces or other production abstractions solely to facilitate mocking.
- Assert observable results and relevant side effects. Avoid assertions tied to implementation details unless those details are part of the contract.
- Use test doubles at real boundaries. Avoid mocking the behavior under test or replacing meaningful integration coverage with mocked assertions.
- Avoid arbitrary delays and dependencies on execution order, shared mutable state or uncontrolled external resources.
- Do not expand production visibility solely to facilitate testing. Prefer exercising behavior through existing contracts.
- Do not delete, skip or weaken valid tests or assertions to obtain a passing result. When requirements change, update affected tests to reflect the new contract.
- Use isolated integration tests for real databases, queues, services and other external systems. Verify configuration, setup, data isolation and cleanup before running them.

### Test naming

- Describe the behavior under test, the specific condition and the observable expected outcome. Follow the naming conventions of the applicable language and test framework.
- Use meaningful descriptions of expected behavior. Avoid vague outcomes such as `Works`, `Succeeds` or `Fails` when a more specific outcome is available.
- Distinguish test variants through meaningful conditions or expected outcomes. Never use numeric suffixes to distinguish test variants.
- Prefer parameterized tests when only input data varies and the expected behavior is the same.

## Code review

- Keep review-only tasks read-only unless fixes are explicitly requested.
- Report actionable findings with file paths, line numbers, severity, impact and supporting evidence. Distinguish confirmed defects from questions and unverified concerns.
- Review the final diff against the requested scope, applicable specifications and acceptance criteria. Inspect correctness, compatibility, security, concurrency, resource lifetimes, maintainability and test quality.
- Check for unintended changes, unnecessary complexity, duplication and opportunities to simplify the implementation within the requested scope.
- Require an uninvolved reviewer for substantive changes to business logic, authentication, authorization, security, data integrity, persistence behavior or public contracts. Review the actual diff and relevant requirements.
- Evaluate review findings on their merits. Correct confirmed issues within scope and rerun affected checks. Report unresolved findings and any limitations on independent review.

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
