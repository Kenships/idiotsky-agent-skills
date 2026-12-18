---
name: dotnet-development
description: Apply C# naming, formatting, implementation and test conventions and verify .NET changes on Windows and Linux when writing, modifying or reviewing .NET code and build configuration.
---

# .NET development

Read and apply the shared [development-standards](../development-standards/SKILL.md) skill before writing, modifying or reviewing .NET code or build configuration. This skill does not authorize commits, publication, deployment, or repository-wide cleanup.

Before editing, check the applicable `.editorconfig`, project files and imported build settings for target frameworks, C# language version and nullable context.

## Naming and C# style

- Use `nameof` for identifier references that should follow renames.
- Use the `Async` suffix for production methods that follow the Task-based Asynchronous Pattern unless existing contracts or framework conventions dictate otherwise.
- Private and protected fields, instance and static, use `m_camelCase`; constant fields use PascalCase; public and internal fields use PascalCase; local constants use camelCase. Preserve existing public contracts unless the task requires changing them.
- Build strings with `$""` interpolation: a variable or expression goes in a hole, never next to `+`. When a string does not fit on one line, split it into string literals and interpolated strings joined by `+` at the end of each line; every operand of that `+` is a literal or an interpolated string. The operands line up in one column: continuation lines start under the first operand, and when that does not fit in 120 characters, break after `=` and start every operand on its own line four columns further in. This is what Rider produces with "Align multiline constructs → Binary expressions" on. Arithmetic `+` is unaffected.
- Use explicit local types, including built-in types. Use `var` only when the type cannot be named explicitly, such as an anonymous type.
- Write the type once. For non-collection types, use target-typed `new` where the declared language version supports it, as in `StringBuilder text = new();`.
- Collections use collection expressions: `List<string> names = [];`, `HashSet<string> seen = [with(StringComparer.Ordinal)];` for a constructor argument such as a comparer, `[a, b]` for elements, and `[.. query]` instead of a trailing `.ToList()` or `.ToArray()`. Use syntax supported by the declared language version. Preserve constructor arguments and semantics when a collection expression cannot express them.
- An empty dictionary is `Dictionary<string, int> counts = [];`; one with initial entries uses target-typed `new()` with a collection initializer, one `{ key, value }` pair per line. Use an index initializer such as `["Apple"] = 1` only when overwriting an existing value is intentional.
- A collection value inside an entry is a collection expression too: `{ "AUS Eastern Standard Time", ["Australia/Sydney", "Australia/Melbourne"] },` on one line when it fits; otherwise put `{`, the key, the value and `}` on their own lines, and when the value itself does not fit, put `[` and `]` on their own lines with one element per line.
- When a declaration or assignment is too long, keep the start of the right-hand side on the `=` line and wrap inside it. Indent continuation lines by four spaces. Break after `=` only when the left-hand side leaves no room or when the rules for string concatenation, initializers, raw strings or collection expressions require it.
- For an assignment or declaration with a multi-line initializer, keep `new()` on the `=` line with `{` and `}` aligned under `new`, as Rider lays it out. Only when that alignment would push a line past 120 characters or force a member to wrap that fits on one line otherwise, put `new()` on the next line, indented four spaces, with `{` and `}` under `new`, and keep each such member on one line. When `new()` is on its own line and the initializer is followed by chained calls on their own lines (`}`, then `.Add(...)`, then `.Write(...)`), keep Rider's layout: `{`, the entries, `}` and the chained calls four columns further in than `new`. A single call right after `}` on the same line, as in `}.Build();`, does not change the layout.
- For a multi-line raw string in a declaration or assignment, put the opening `"""` on the next line, indented four spaces. Align the content and closing `"""` with the opening delimiter, preserving significant whitespace.
- When a collection expression does not fit on the `=` line, put it on the next line, indented four spaces, if it fits there. Otherwise put `[` and `]` on their own lines at the declaration's indent, with the elements or the `..` spread indented four spaces.
- Keep method calls on one line when they fit within 120 characters. For a single argument, break before `(` for a lambda expression and after `(` otherwise. For multiple arguments, prefer breaking after commas. Break after `(` if the first argument does not fit. Indent continuation lines by four spaces and wrap individual arguments further as needed.
- An object initializer goes on one line when the whole object creation fits on the line where it starts; do not break after `=` only to make it fit. Otherwise every member goes on its own line, never two on one line.
- A multi-line object or collection initializer ends its last entry with a comma, like every other entry.
- An argument that is an object creation with a multi-line initializer starts on its own line, four columns further in than the call, with `{` and `}` under `new` and the entries four columns further in: `.Add("lib/net48",`, then `new FixtureAssembly`, `{`, `Name = "App",`, `})` on separate lines. Do not align the initializer under a `new` that follows other arguments on the call's line.
- Keep C# lines, including XML comments and string literals, within 120 characters.
- For code touched by the change, collapse unnecessary line breaks when the resulting line fits within 120 characters and follows the shared formatting rules. Preserve line breaks required by those rules or needed for readability; keep unrelated formatting out of scope.
- Code between `// @formatter:off` and `// @formatter:on` is deliberately laid out: do not wrap, reflow or otherwise reformat it, even past 120 characters.
- Make a new class `static` when it can be; otherwise make it `sealed` unless it is designed to be inherited. Do not change existing public classes this way without checking for inheritors and external consumers.
- Prefer method groups for lambdas that only forward a call when overload resolution, receiver evaluation and execution semantics remain unchanged. Invoke extension methods on their receiver.
- Use explicit `StringComparison` or `StringComparer` values when comparison semantics matter. Prefer ordinal comparisons for non-linguistic identifiers and culture-aware comparisons for user-facing text.
- Keep `await` out of conditions: await on a separate line, store the result in a meaningfully named local, then evaluate the condition. Preserve short-circuit behavior by nesting the awaited call where needed.
- For `// WARNING:` and `// NOTE:` comments, indent continuation text four spaces after `//`. Separate distinct comment blocks with a bare `//` line.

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
