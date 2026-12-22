# OpenCode — Kiro parity (centralized)

All shared agent config lives in the central hub `~/.agents/`. The tool-specific
locations are symlinks into it — edit the canonical file, never the symlink.

| Canonical file | Purpose | Symlinked at |
| --- | --- | --- |
| `~/.agents/context/q-context.md` | Global context and rules for every project | `~/.kiro/steering/q-context.md` |
| `~/.agents/AGENTS.md` (this file) | OpenCode adapter notes | `~/.config/opencode/AGENTS.md` |
| `~/.agents/opencode/opencode.jsonc` | Global OpenCode config | `~/.config/opencode/opencode.jsonc` |
| `~/.agents/skills/` | Shared skills | read directly by OpenCode (`~/.agents/skills`); each skill symlinked at `~/.kiro/skills/<name>` for Kiro |

## Per-project hubs

Each project can keep a local hub at `<repo>/.agents/` with the canonical rules,
steering, skills and OpenCode config; `.kiro/**`, `AGENTS.md` and `opencode.jsonc`
in the repo are symlinks into that hub. `my-fonosass` and `prompt-craft` use this
layout.

Project-specific context (stack, domain, commands, business rules) belongs in
that project's hub, never in `q-context.md`. Projects without a local hub fall
back to `AGENTS.md`/`CLAUDE.md`, the global globs (`.kiro/rules/*.md`,
`.kiro/skills/*.md`) plus `q-context.md`.

## Global skills

`~/.agents/skills/` holds shared procedures: `dev-workflow` (router for any
coding task), `spec-driven`, `dependency-triage`, `release` plus the installed
third-party skills. Each skill is symlinked at `~/.kiro/skills/<name>` so Kiro
and OpenCode load the same files.

## Kiro → OpenCode tool name mapping

`q-context.md` is tool-agnostic. In OpenCode use:

- read a file → `read`
- targeted edit → `edit`
- new file / rewrite → `write`
- shell/command execution → `shell`
- Kiro's `fs_read`, `str_replace` and `create` map to the same tools.

Everything else in `q-context.md` applies as written (response mode tags, file
modification rules, project standards discovery, shared skills, database
migration rule, timeout rule, git commit rule, brutal honesty default).
