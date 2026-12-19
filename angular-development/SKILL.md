---
name: angular-development
description: Apply shared engineering standards and official Angular guidance when writing, modifying or reviewing Angular applications, with additional rules for TypeScript runtime boundaries, RxJS concurrency, HTTP integration, internationalization, frontend testing and browser verification.
---

# Angular development

## Step 1: Load guidance

If the skill list shows another location for `angular-developer`, use that location for its files.

Your first action is to read these files together, before answering, for every task including reviews, translations and small changes:

1. `../development-standards/SKILL.md`
2. `../angular-developer/SKILL.md`
3. Every file in the table below whose condition matches the task.

Read each applicable file only once per task unless its contents change or are no longer available in context. Batch independent reads whenever possible.

| Condition | Files |
|---|---|
| Review | `../development-standards/references/code-review.md` |
| Behavior change, bug fix, refactoring, tests, or review of these | `../development-standards/references/testing.md`, `references/testing.md`, `../angular-developer/references/testing-fundamentals.md` |
| Rename, generated code, API, schema, serialization, persisted data or other external contract | `../development-standards/references/contracts.md` |
| Observables, subscriptions, concurrency, cancellation, asynchronous state | `references/rxjs.md` |
| Login, authentication, session management | `references/http.md`, `references/browser-verification.md`, `../angular-developer/references/http-client.md` |
| HTTP, interceptors, retries, submission, request-related UI state | `references/http.md`, `../angular-developer/references/http-client.md` |
| Translation, locale, direction, or user-facing text in a localized application | `references/internationalization.md`, `references/browser-verification.md` |
| Styles, rendering, layout | `references/browser-verification.md`, `../angular-developer/references/component-styling.md` |
| Other user-facing text, interaction, navigation, storage or other browser-managed behavior | `references/browser-verification.md` |

The table is not exhaustive. Also read every other guide listed by `development-standards` or `angular-developer` that matches the task, such as `router-testing.md` for route tests. Reassess when the scope changes. Verify affected browser behavior in an actual browser.

## Repository configuration

- Inspect the applicable `package.json`, lockfile, `angular.json`, TypeScript configuration, ESLint configuration, Prettier configuration and `.editorconfig`. Identify the configured application, build targets, test runner and package manager.
- Follow the official Angular recommendations applicable to the installed version. Prefer stable, supported APIs for new code. Avoid deprecated APIs and unnecessary compatibility layers.
- Use the repository's configured formatting and linting tools. Respect its TypeScript, template and stylesheet conventions, including any explicit formatting exclusions.
- Check existing application providers, routing configuration, HTTP interceptors and shared utilities before introducing equivalent functionality.

## TypeScript and runtime boundaries

- Preserve strict TypeScript and Angular template type checking. Avoid `any`, unsafe type assertions, `$any()` and diagnostic suppression. Use `unknown` and narrow the type when handling values of uncertain shape. Justify any necessary use of `any` and limit it to the smallest practical scope.
- Distinguish `null`, `undefined`, missing properties and empty values. Preserve valid falsy values such as `0`, `false` and `''` when applying defaults or checking for missing data.
- Use `??` when only `null` and `undefined` should trigger a fallback. Use `||` only when all falsy values should trigger it.
- Check serialization behavior when distinguishing omitted properties from explicitly supplied values, particularly in partial updates.
- Preserve numeric precision across API and storage boundaries. Check whether identifiers, large integers and decimal values can be represented accurately before converting them to JavaScript numbers.
- Distinguish date-only values, local date-times, UTC instants and timestamps. Preserve the intended time zone and timestamp unit during parsing, comparison, serialization and display.
- Treat browser storage, route parameters, query parameters, URL fragments and cross-context messages as runtime input. Handle missing, malformed and incompatible values according to the application's contract.
