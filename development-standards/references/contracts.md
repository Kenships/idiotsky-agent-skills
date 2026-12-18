# Contracts and compatibility

- When renaming identifiers, inspect both statically tracked references and string-based references in configuration, serialization, reflection, templates, queries, scripts, persisted data and documentation. Update affected references within scope.
- Verify external contracts against their authoritative definitions or implementations. Do not invent API endpoints, data structures, configuration values or behavioral guarantees.
- Check compatibility with affected callers and consumers when changing public APIs, serialization formats, schemas, persisted data or message contracts.
- Update affected contract definitions and their consumers in the same change when required to preserve consistency.
- Preserve generated code ownership. Change the authoritative source and regenerate affected artifacts using the established tooling instead of manually editing generated output.
- Identify breaking changes and explain required migration, deployment coordination and rollback steps when applicable.
