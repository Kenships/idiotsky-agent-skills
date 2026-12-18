# RxJS and asynchronous behavior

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
