---
name: dotnet-development
description: Apply C# naming, formatting, implementation and test conventions and verify .NET changes on Windows and Linux when writing, modifying or reviewing .NET code and build configuration.
---

# .NET development

This skill does not authorize commits, publication, deployment, or repository-wide cleanup.

## Step 1: Load guidance

Your first action is to read these files together, before answering, for every task including reviews, build configuration and small changes:

1. `../development-standards/SKILL.md`
2. Every file in the table below whose condition matches the task.

Read each applicable file only once per task unless its contents change or are no longer available in context. Batch independent reads whenever possible.

| Condition | Files |
|---|---|
| Review | `../development-standards/references/code-review.md` |
| Behavior change, bug fix, refactoring, tests, or review of these | `../development-standards/references/testing.md` |
| Rename, generated code, API, schema, serialization, persisted data or other external contract | `../development-standards/references/contracts.md` |
| Writing, modifying or reviewing any C# source, including tests, tools and C# build scripts | `references/csharp-style.md` |

Also read any other guide listed by `development-standards` that matches the task. Reassess when the scope changes.

Before editing, check the applicable `.editorconfig`, project files and imported build settings for target frameworks, C# language version and nullable context.

## Implementation and tests

- Include SQL references in rename checks and XML documentation in behavior updates.
- Preserve enumeration count and comparers when restyling asynchronous calls or collection conversions, including replacements of `.ToList()` or `.ToArray()` with collection expressions.
- Avoid repeated enumeration of `IEnumerable<T>` when enumeration is expensive, stateful or has side effects. Materialize once when appropriate, preserving any required deferred execution.
- Prefer direct implementations and composition. Introduce abstractions only for actual variation.
- Follow asynchronous I/O chains with `async`/`await`, propagate supported cancellation tokens, avoid `.Result`/`.Wait()` in those chains, and dispose owned resources with `using`/`await using` while respecting dependency lifetimes.
- Use the project's existing structured logging facilities.
- Parameterize queries and define transaction boundaries.
- Name test methods `MethodName_WhenCondition_ExpectedBehavior`. Use the exact name of the method under test, preserving its `Async` suffix when present. Use `Constructor` for constructor tests. A test being asynchronous does not itself require an `Async` suffix.
- Write the condition and expected behavior in PascalCase. Use verbs such as `Returns`, `Throws`, `Creates`, `Updates`, `Persists` and `Rejects`.

## Windows and Linux verification

- Use the actual project or solution paths and the repository's configured target frameworks. Check SDK, dependency and test prerequisites and run the configured analyzers. Verifying both operating systems does not require adding target frameworks.
- Affected cross-platform .NET projects must build and pass relevant tests on both Windows and Linux before work is considered verified.
- Only explicitly documented Windows-only projects or components are exempt from Linux build/runtime checks. Record the path, technical reason and applicable Windows checks in project documentation; an exception does not exempt unrelated projects or shared libraries.
- Use actual Linux execution or CI results for Linux acceptance; a Windows build with a Linux runtime identifier does not establish Linux test success.
- If a required platform is unavailable, report its checks as `Not Run` or `Blocked` following the shared verification and reporting rules.
