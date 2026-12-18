---
name: angular-development
description: Apply shared engineering standards and official Angular guidance when writing, modifying or reviewing Angular applications, with additional rules for TypeScript runtime boundaries, RxJS concurrency, HTTP integration, internationalization, frontend testing and browser verification.
---

# Angular development

## Required skills

Before writing, modifying or reviewing Angular code, templates, styles, translations, tests or build configuration, evaluate each of the following sets of references independently.

1. Read [development-standards](../development-standards/SKILL.md) and all applicable shared engineering references.
2. Read the official `angular-developer` skill and its applicable references for Angular conventions, framework APIs and recommended practices.
3. Read the applicable supplementary references under Task-specific guidance below.

Apply all matching guidance. Reading the skill entries alone is insufficient when references apply. For reviews, read the shared [Code review](../development-standards/references/code-review.md) guide and any applicable [Testing](../development-standards/references/testing.md) and [Contracts](../development-standards/references/contracts.md) guides.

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

## Task-specific guidance

Before implementation or review, read all applicable references below. Combine them as needed and reassess when scope changes.

- [RxJS](references/rxjs.md) for observables, subscriptions, concurrency, cancellation or asynchronous state.
- [HTTP](references/http.md) for APIs, interceptors, authentication, retries, submission or request-related UI state.
- [Internationalization](references/internationalization.md) for user-facing text, locale, translation or direction in localized applications.
- [Frontend testing](references/testing.md) for behavior changes, bug fixes, refactoring or tests.
- [Browser verification](references/browser-verification.md) for rendering, layout, user-facing text, interaction, navigation, authentication, session management, storage or other browser-managed behavior. Verify affected behavior in an actual browser.
