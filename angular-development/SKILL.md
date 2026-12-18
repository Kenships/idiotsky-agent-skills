---
name: angular-development
description: Apply shared engineering standards and official Angular guidance when writing, modifying or reviewing Angular applications, with additional rules for TypeScript runtime boundaries, RxJS concurrency, HTTP integration, internationalization, frontend testing and browser verification.
---

# Angular development

Read and apply the shared [development-standards](../development-standards/SKILL.md) skill and the official `angular-developer` skill before writing, modifying or reviewing Angular code, templates, styles, tests or build configuration.

Use `development-standards` for shared engineering requirements and `angular-developer` for Angular conventions, framework APIs and recommended development practices. Apply the following supplementary rules to Angular application development.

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

## RxJS and asynchronous behavior

- Choose flattening operators according to the required concurrency semantics. Use `switchMap` when newer work supersedes earlier work, `concatMap` when every operation must execute in order, `mergeMap` for independent concurrent operations and `exhaustMap` when new triggers must be ignored while an operation is active.
- Avoid nested subscriptions when an observable pipeline can express the same behavior. Keep cancellation, completion and error handling within the intended subscription chain.
- Make subscription ownership explicit. Use `takeUntilDestroyed()` for long-lived imperative subscriptions tied to an Angular lifecycle when appropriate. Do not assume that destruction should cancel work owned by another component or service.
- Place lifecycle and cancellation operators where they also terminate active inner subscriptions when required.
- When sharing an observable, define whether callers should share only an in-flight operation or also reuse a completed result. Choose `share` or `shareReplay` configuration deliberately and verify subscription lifetime, replay behavior, error recovery and cache invalidation.
- Place `finalize` according to the lifetime being managed. Distinguish cleanup of a shared operation from cleanup of an individual subscription.
- Place `catchError` according to whether a failure should terminate the entire stream or only the current inner operation. Preserve future user interactions when an individual request fails.
- Prevent stale asynchronous results from overwriting newer state. Account for changes in the active user, route, selection or request parameters while work is in progress.
- Keep loading, error and completion state consistent when operations overlap, fail or are cancelled. Do not let completion of an earlier operation clear the loading state of a later one.
- Convert observables to promises only when the required completion, first-value and cancellation semantics are understood. Avoid conversions that leave promises pending indefinitely or discard necessary cancellation behavior.

## HTTP and API integration

- Keep HTTP request construction and API-specific data mapping in the application's established API clients or services. Keep presentation components focused on interaction and display.
- Match the actual API contract for HTTP methods, paths, query parameters, headers, request bodies, response types, status codes and error payloads.
- Preserve the distinction between transport models and application models when their representations differ. Perform explicit conversions at the appropriate boundary.
- Reuse the configured HTTP interceptor chain. Check interceptor ordering, request classification, credential handling and exclusion rules when modifying request behavior.
- Restrict authentication headers and other sensitive credentials to intended destinations. Evaluate URL origin and path according to the application's actual routing contract.
- Retry requests only when the operation and failure mode make retrying safe. Account for duplicate writes, idempotency, retry limits and authentication retry loops.
- Do not assume that cancelling a client-side request prevents the server from completing a mutation. Preserve the application's required reconciliation behavior.
- Prevent duplicate submissions where repeated actions could create unintended side effects. Preserve user-entered data when a submission fails unless the application explicitly requires clearing it.
- Distinguish initial loading, successful empty results, request failures and previously loaded data when these states require different user-visible behavior.
- Preserve the application's authentication and session lifecycle. When relevant, account for concurrent requests, expired credentials, session restoration, sign-out and changes of user identity.

## Internationalization

Apply this section only to applications with internationalization already configured.

- Use the application's existing internationalization mechanism. Include user-visible labels, validation messages, notifications, tooltips and accessible names.
- Keep complete translatable messages together. Use translation parameters and the existing pluralization mechanism instead of assembling sentences from translated fragments.
- Preserve translation keys, placeholders, interpolation parameters and pluralization rules. Update affected locale resources together and retain unrelated translations.
- Apply the appropriate locale when displaying dates, times, numbers and currencies. Keep display formatting separate from API and storage representations.
- When runtime language switching is supported, verify that affected components, validation messages, third-party controls and accessibility attributes reflect the selected language.
- Account for text expansion, non-ASCII content and right-to-left layout where supported. Prefer logical CSS properties when the layout should follow text direction.

## Frontend testing

### Component and service tests

- Exercise component behavior through inputs, outputs, DOM events and rendered content. Verify the user-visible result of interactions, including relevant disabled, loading, empty, validation and error states.
- Prefer stable, meaningful DOM queries based on element semantics or established test identifiers. Avoid selectors coupled to incidental markup, generated class names or third-party component internals.
- Test services through their public behavior, including observable emissions, state transitions, completion, cancellation and relevant side effects.
- Use the repository's established fixtures, providers and test helpers. Keep test setup focused on the behavior being exercised.
- Use controlled asynchronous execution, framework stabilization and appropriate timer facilities. Verify behavior after the relevant asynchronous work has completed.

### HTTP tests

- Use Angular's HTTP testing facilities, including `provideHttpClientTesting()` and `HttpTestingController`, when verifying HTTP client behavior. Register the testing backend after the HTTP client configuration it replaces.
- Verify the relevant request method, URL, query parameters, headers and body. Assert the number and order of requests when they are part of the contract.
- Flush representative responses and verify the resulting state, returned values and error handling. Cover relevant backend failures, network failures and cancellation.
- Verify that no unexpected requests remain outstanding after each test. Account explicitly for cancelled requests when cancellation is part of the expected behavior.
- Test interceptors through the configured HTTP chain when request transformation, interceptor ordering, retries or error propagation are part of the behavior.
- When testing authentication or credential handling, verify both requests that should receive credentials and requests that must remain unchanged.

### Asynchronous and concurrency tests

- For shared operations, verify concurrent callers, the number of underlying operations and the behavior of subsequent calls after completion or failure.
- For replaceable requests, verify that obsolete results cannot overwrite the current state.
- For operations that reject or queue concurrent triggers, verify the intended request count, execution order and recovery after failure.
- Verify cleanup and state restoration after success, failure and cancellation when these paths have different effects.

## Browser verification

- Verify changes that affect rendered appearance, layout, interaction or browser-specific behavior in an actual browser. Use the repository's existing browser automation or manual verification workflow.
- For visual changes, inspect the affected views at the project's supported viewport sizes. Check alignment, overflow, clipping, scrolling, text wrapping and interaction with surrounding content.
- For interactive changes, verify relevant keyboard navigation, focus management, accessible names, disabled controls, touch interaction and error feedback.
- For routing changes, verify applicable navigation, direct URL entry, refresh, redirects and browser history behavior.
- For changes involving authentication, cookies, CORS, browser storage or session restoration, use the applicable real browser and backend configuration. Verify relevant reload and session-transition behavior.
- For cross-tab behavior, use multiple browser tabs or windows sharing the intended browser context. Verify synchronization, isolation and relevant concurrent actions.
- For file uploads, downloads, clipboard access and other browser-managed operations, verify the actual browser interaction and resulting outcome.
- For changes affecting critical end-to-end workflows, run relevant existing E2E tests and identify important coverage gaps. Do not introduce new E2E tooling without authorization.
- Identify which checks used mocked services, a testing HTTP backend, a real API or a real browser. State the browser and viewport coverage when reporting visual or browser-specific verification.
