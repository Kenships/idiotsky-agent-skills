# HTTP and API integration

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
