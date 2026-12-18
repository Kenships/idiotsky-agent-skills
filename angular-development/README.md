# angular-development

[SKILL.md](SKILL.md) supplements the official Angular guidance with rules for TypeScript runtime boundaries, RxJS concurrency, API integration, internationalization, frontend testing and browser verification.

## Dependencies

- [development-standards](../development-standards/README.md) supplies the shared engineering rules. Keep it alongside `angular-development` in the same checkout.
- [angular-developer](https://github.com/angular/skills/tree/main/angular-developer) supplies the official Angular guidance. Install it separately and keep its `references/` directory with it.

## Install

Keep the shared repository `git@github.com:idiotsky/agent-skills.git` at `~/.agents/skills/`. Codex discovers both shared skills there. The examples below assume the official skill is installed at `~/.codex/skills/angular-developer/`.

For Claude Code, link the same three directories under `~/.claude/skills/`. Run only the commands for missing links.

### Windows (PowerShell)

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\development-standards" -Target "$HOME\.agents\skills\development-standards"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\angular-developer" -Target "$HOME\.codex\skills\angular-developer"
New-Item -ItemType Junction -Path "$HOME\.claude\skills\angular-development" -Target "$HOME\.agents\skills\angular-development"
```

### macOS and Linux

```sh
ln -s ~/.agents/skills/development-standards ~/.claude/skills/development-standards
ln -s ~/.codex/skills/angular-developer ~/.claude/skills/angular-developer
ln -s ~/.agents/skills/angular-development ~/.claude/skills/angular-development
```

## Use

Invoke `$angular-development` in Codex or include the following instruction in a project's `AGENTS.md`.

> Read and apply the shared `angular-development` skill before writing, modifying or reviewing Angular code, templates, styles, tests or build configuration.

Keep project-specific framework versions, UI libraries, API contracts, viewport sizes and verification commands in the owning repository.
