# Internationalization

Apply this section only to applications with internationalization already configured.

- Use the application's existing internationalization mechanism. Include user-visible labels, validation messages, notifications, tooltips and accessible names.
- Keep complete translatable messages together. Use translation parameters and the existing pluralization mechanism instead of assembling sentences from translated fragments.
- Preserve translation keys, placeholders, interpolation parameters and pluralization rules. Update affected locale resources together and retain unrelated translations.
- Apply the appropriate locale when displaying dates, times, numbers and currencies. Keep display formatting separate from API and storage representations.
- When runtime language switching is supported, verify that affected components, validation messages, third-party controls and accessibility attributes reflect the selected language.
- Account for text expansion, non-ASCII content and right-to-left layout where supported. Prefer logical CSS properties when the layout should follow text direction.
