---
name: dotnet-development
description: Apply shared C# style, meaningful naming, test-first development, and Windows/Linux verification when writing, modifying, or reviewing .NET code and build configuration.
---

# .NET development

Read the repository's applicable `AGENTS.md`, project files, `.editorconfig`, build settings and CI before editing. Repository-specific contracts and explicit exceptions remain authoritative; report conflicts rather than silently changing them. Apply these rules to task-related changes, preserving unrelated code. This skill does not authorize commits, publication, deployment, or repository-wide cleanup.

## Naming and C# style

- Name variables, fields, parameters and properties by what their values represent and their role in context. Distinguish ambiguous domain meanings and representations: `CompilerServicesNamespace`, `rsaPublicKey`, `identityPublicKey`, `signingKeyHex`. Use short generic names only when their meaning is clear from the immediate context.
- Use `nameof` for identifier references that should follow renames. Preserve literal strings that represent independent external contracts.
- Use the `Async` suffix for production methods that follow the Task-based Asynchronous Pattern unless existing contracts or framework conventions dictate otherwise.
- Private and protected fields, instance and static, use `m_camelCase`; constant fields use PascalCase; public and internal fields use PascalCase; local constants use camelCase. Preserve existing public contracts unless the task requires changing them.
- Build strings with `$""` interpolation: a variable or expression goes in a hole, never next to `+`. When a string does not fit on one line, split it into string literals and interpolated strings joined by `+` at the end of each line; every operand of that `+` is a literal or an interpolated string. The operands line up in one column: continuation lines start under the first operand, and when that does not fit in 120 characters, break after `=` and start every operand on its own line four columns further in. This is what Rider produces with "Align multiline constructs → Binary expressions" on. Arithmetic `+` is unaffected.
- Use explicit local types, including built-in types. Use `var` only when the type cannot be named explicitly, such as an anonymous type.
- Write the type once. For non-collection types, use target-typed `new` where the declared language version supports it, as in `StringBuilder text = new();`.
- Collections use collection expressions: `List<string> names = [];`, `HashSet<string> seen = [with(StringComparer.Ordinal)];` for a constructor argument such as a comparer, `[a, b]` for elements, and `[.. query]` instead of a trailing `.ToList()` or `.ToArray()`. Use syntax supported by the declared language version. Preserve constructor arguments and semantics when a collection expression cannot express them.
- An empty dictionary is `Dictionary<string, int> counts = [];`; one with initial entries uses target-typed `new()` with a collection initializer, one `{ key, value }` pair per line. Use an index initializer such as `["Apple"] = 1` only when overwriting an existing value is intentional.
- A collection value inside an entry is a collection expression too: `{ "AUS Eastern Standard Time", ["Australia/Sydney", "Australia/Melbourne"] },` on one line when it fits; otherwise put `{`, the key, the value and `}` on their own lines, and when the value itself does not fit, put `[` and `]` on their own lines with one element per line.
- When a declaration or assignment is too long, keep the start of the right-hand side on the `=` line and wrap inside it. Indent continuation lines by four spaces. Break after `=` only when the left-hand side leaves no room or when the rules for string concatenation, initializers, raw strings or collection expressions require it.
- For an assignment or declaration with a multi-line initializer, put `new()` on the next line, indented four spaces, with `{` and `}` under `new`. When the initializer is followed by chained calls on their own lines (`}`, then `.Add(...)`, then `.Write(...)`), keep Rider's layout: `{`, the entries, `}` and the chained calls four columns further in than `new`. A single call right after `}` on the same line, as in `}.Build();`, does not change the layout.
- For a multi-line raw string in a declaration or assignment, put the opening `"""` on the next line, indented four spaces. Align the content and closing `"""` with the opening delimiter, preserving significant whitespace.
- When a collection expression does not fit on the `=` line, put it on the next line, indented four spaces, if it fits there. Otherwise put `[` and `]` on their own lines at the declaration's indent, with the elements or the `..` spread indented four spaces.
- Keep method calls on one line when they fit within 120 characters. For a single argument, break before `(` for a lambda expression and after `(` otherwise. For multiple arguments, prefer breaking after commas. Break after `(` if the first argument does not fit. Indent continuation lines by four spaces and wrap individual arguments further as needed.
- An object initializer goes on one line when the whole object creation fits; otherwise every member goes on its own line, never two on one line.
- A multi-line object or collection initializer ends its last entry with a comma, like every other entry.
- An argument that is an object creation with a multi-line initializer starts on its own line, four columns further in than the call, with `{` and `}` under `new` and the entries four columns further in: `.Add("lib/net48",`, then `new FixtureAssembly`, `{`, `Name = "App",`, `})` on separate lines. Do not align the initializer under a `new` that follows other arguments on the call's line.
- Keep C# lines, including XML comments and string literals, within 120 characters. Markdown paragraphs and list items stay on one line without column wrapping.
- For code touched by the change, collapse unnecessary line breaks when the resulting line fits within 120 characters and follows the shared formatting rules. Preserve line breaks required by those rules or needed for readability; keep unrelated formatting out of scope.
- Code between `// @formatter:off` and `// @formatter:on` is deliberately laid out: do not wrap, reflow or otherwise reformat it, even past 120 characters.
- Make a new class `static` when it can be; otherwise make it `sealed` unless it is designed to be inherited. Do not change existing public classes this way without checking for inheritors and external consumers.
- Prefer method groups for lambdas that only forward a call when overload resolution, receiver evaluation and execution semantics remain unchanged. Invoke extension methods on their receiver.
- Use explicit `StringComparison` or `StringComparer` values when comparison semantics matter. Prefer ordinal comparisons for non-linguistic identifiers and culture-aware comparisons for user-facing text.
- Prefer guard clauses and early returns to reduce unnecessary nesting when they improve readability and preserve behavior.
- Keep `await` out of conditions: await on a separate line, store the result in a meaningfully named local, then evaluate the condition. Preserve short-circuit behavior by nesting the awaited call where needed.
- Start comments stating constraints with `// WARNING:` and comments explaining non-obvious decisions with `// NOTE:`. Indent continuation text four spaces after `//`; separate distinct comment blocks with a bare `//` line.

## Implementation and tests

- When renaming identifiers, inspect compiler-tracked references and string-based references in reflection, configuration, serialization, SQL, scripts and documentation. Update affected references within scope; confirm external-contract compatibility before changing externally consumed names.
- When changing behavior, update or remove affected stale comments, XML documentation and usage instructions in the same change. Improve names and structure before adding explanatory comments. Use comments to explain non-obvious reasons, constraints and boundaries. Avoid restating self-explanatory code.
- Style changes to asynchronous calls or collection conversions must preserve execution order, short-circuit evaluation, deferred execution, enumeration count, comparers and resource lifetimes. When replacing `.ToList()` or `.ToArray()` with collection expressions, verify that these semantics remain unchanged.
- Avoid repeated enumeration of `IEnumerable<T>` when enumeration is expensive, stateful or has side effects. Materialize once when appropriate, preserving any required deferred execution.
- Prefer direct implementations, composition and existing dependencies; introduce abstractions only for actual variation. Read the actual framework, language and nullable settings rather than assuming versions.
- Express nullability accurately and justify `!`. Follow asynchronous I/O chains with `async`/`await`, propagate supported cancellation tokens, avoid `.Result`/`.Wait()` in those chains, and dispose owned resources with `using`/`await using` while respecting dependency lifetimes.
- Validate boundary inputs, catch only exceptions that can be handled, and preserve stack traces. Use existing structured logging without credentials, tokens or sensitive personal data; keep these out of commits too.
- Parameterize queries and define transaction boundaries. Check API, serialization, schema and message consumer compatibility; explain required migration and rollback steps.
- For new behavior and bug fixes, run a minimal observable-behavior test and confirm the expected behavioral failure before implementation. Implement minimally, then simplify with relevant tests green. Use the repository's test runner and helpers.
- Name test methods `MethodName_WhenCondition_ExpectedBehavior`. Use the exact name of the method under test, preserving its `Async` suffix when present. Use `Constructor` for constructor tests. A test being asynchronous does not itself require an `Async` suffix.
- Describe the specific condition and observable expected behavior in PascalCase. Use meaningful verbs such as `Returns`, `Throws`, `Creates`, `Updates`, `Persists` and `Rejects`. Avoid vague outcomes such as `Works`, `Succeeds` or `Fails` when a more specific outcome is available.
- Distinguish test variants through meaningful conditions or expected behaviors. Never use numeric suffixes to distinguish test variants. Prefer parameterized tests when only input data varies and the expected behavior is the same.
- Keep unit tests deterministic and independent; use doubles at real boundaries. Assert observable results and relevant side effects. Avoid assertions tied to implementation details unless those details are part of the contract. For hard-to-test legacy code, add characterization tests before minimal dependency seams. Use isolated integration tests for real databases, queues and third parties, verifying setup, cleanup and configuration before running.
- Review the final diff for scope, correctness, compatibility, security, concurrency and test quality. Require an uninvolved reviewer for substantive business logic, public contracts, data integrity or security changes; report review limitations.

## Encoding and line endings

- The shared target is UTF-8 without BOM and LF for text files. Files whose format or tooling requires CRLF, such as `.bat` and `.cmd`, are explicit exceptions. Keep `.editorconfig` and `.gitattributes` consistent when implementing this policy.
- Until a repository's dedicated migration is complete, preserve existing file line endings and follow its current formatting configuration; remove a BOM when editing a text file. New files follow current repository configuration, falling back to LF. Do not mix mass normalization into functional changes. After migration, enforce LF except for documented file-type exceptions.

## Verification

- Before reporting code changes complete, review every new or renamed identifier, including variables, fields, parameters, properties and methods, for meaning, ambiguity, representation and naming conventions. Improve unclear names within the changed scope; preserve unrelated names and existing public contracts. Use analyzers for naming format and final review for semantic clarity.
- Select checks by impact using actual project or solution paths and the repository's configured target frameworks. Windows and Linux are the two required operating systems; this does not introduce additional target framework versions.
- Affected cross-platform .NET projects must build and pass relevant tests on both Windows and Linux before work is considered verified. Check SDK/dependency prerequisites and analyzers; require no new compiler warnings and distinguish existing failures.
- Only explicitly documented Windows-only projects or components are exempt from Linux build/runtime checks. Record the path, technical reason and applicable Windows checks in project documentation; an exception does not exempt unrelated projects or shared libraries.
- Use actual Linux execution or CI results for Linux acceptance; a Windows build with a Linux runtime identifier does not establish Linux test success. If a required platform is unavailable, report it as Not Run or Blocked with the impact and next action.
- Documentation-only changes require consistency, references, encoding and diff checks rather than application builds or artificial unit tests. Report actual checks and remaining unverified scope honestly.
