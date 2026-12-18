# Browser verification

- Verify changes that affect rendered appearance, layout, interaction or browser-specific behavior in an actual browser. Use the repository's existing browser automation or manual verification workflow.
- For visual changes, inspect the affected views at the project's supported viewport sizes. Check alignment, overflow, clipping, scrolling, text wrapping and interaction with surrounding content.
- For interactive changes, verify relevant keyboard navigation, focus management, accessible names, disabled controls, touch interaction and error feedback.
- For routing changes, verify applicable navigation, direct URL entry, refresh, redirects and browser history behavior.
- For changes involving authentication, cookies, CORS, browser storage or session restoration, use the applicable real browser and backend configuration. Verify relevant reload and session-transition behavior.
- For cross-tab behavior, use multiple browser tabs or windows sharing the intended browser context. Verify synchronization, isolation and relevant concurrent actions.
- For file uploads, downloads, clipboard access and other browser-managed operations, verify the actual browser interaction and resulting outcome.
- For changes affecting critical end-to-end workflows, run relevant existing E2E tests and identify important coverage gaps. Do not introduce new E2E tooling without authorization.
- Identify which checks used mocked services, a testing HTTP backend, a real API or a real browser. State the browser and viewport coverage when reporting visual or browser-specific verification.
