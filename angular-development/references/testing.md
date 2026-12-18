# Frontend testing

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
