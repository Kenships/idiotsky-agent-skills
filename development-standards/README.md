# development-standards

[SKILL.md](SKILL.md) defines the shared engineering standards for writing, modifying and reviewing code across languages and frameworks. Apply it alongside the relevant technology skills and repository instructions.

## Install

Keep the shared repository `git@github.com:idiotsky/agent-skills.git` at `~/.agents/skills/` on each development machine. Codex discovers the skill in `~/.agents/skills/development-standards/`.

To share the same copy with Claude Code, create a link under `~/.claude/skills/` using the command for your platform.

### Windows (PowerShell)

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\development-standards" -Target "$HOME\.agents\skills\development-standards"
```

### macOS and Linux

```sh
ln -s ~/.agents/skills/development-standards ~/.claude/skills/development-standards
```

## Use

Invoke `$development-standards` directly in Codex or reference the skill from another development skill or a repository's `AGENTS.md` with the following instruction.

> Read and apply the shared `development-standards` skill before writing, modifying or reviewing code.

Keep the shared rules in `SKILL.md`. Document language and framework conventions in their respective skills and project-specific contracts, commands and exceptions in the owning repository.
