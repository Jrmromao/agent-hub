# agents hub

Global agent configuration shared by Kiro and OpenCode on this machine.
Project-specific rules live in each repository's `.agents/` hub; this repo
holds only cross-project context and shared skills.

## Layout

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Main entry point and Kiro → OpenCode tool mapping |
| `context/q-context.md` | Global rules: response tags, file modification, project standards discovery, migrations, timeouts, git rule, brutal honesty default |
| `opencode/opencode.jsonc` | Global OpenCode config (instruction globs) |
| `skills/` | Global skills — custom ones and vendored third-party skills |
| `triggers/` | Conversational shortcuts and skill routing |
| `docs/` | Workflow and project context guidance |
| `.skill-lock.json` | Installer metadata for third-party skills |

## Workflow documentation

- [Shared workflow](docs/shared-workflow.md): context layers, delivery process
  and how the separate Kiro and Grok Build/Cursor setup relates to this hub.
- [Project context template](docs/project-context-template.md): a starting
  point for keeping project facts in each project's own hub.
- [Trigger router](triggers/README.md): shortcuts, their skill routes and
  their permission boundaries.
- [Trigger smoke tests](docs/trigger-smoke-tests.md): manual checks for an
  agent using the router.

## Symlinks on the machine

These are local wiring, not tracked in this repo:

- `~/.config/opencode/AGENTS.md` → `~/.agents/AGENTS.md`
- `~/.config/opencode/opencode.jsonc` → `~/.agents/opencode/opencode.jsonc`
- `~/.kiro/steering/q-context.md` → `~/.agents/context/q-context.md`
- `~/.kiro/skills/<name>` → `~/.agents/skills/<name>`

New skills need their own Kiro links before Kiro can load them through this
layout. This repository does not create links or configure the current machine.

## Custom skills

| Skill | Use |
| --- | --- |
| `dev-workflow` | Router for any coding task: question, small fix, feature/spec, migration, dependency PR, release |
| `spec-driven` | Requirements, design and tasks for features; approval gate and test traceability |
| `contract-delivery` | Contract-first delivery, resumable tasks and `harness!` |
| `change-review` | Requirements and standards review, regression checks and `pr-ready!` |
| `session-records` | Session notes, goals and learning triggers |
| `dependency-triage` | Dependabot/dependency PR triage: CI inspection, breaking-major fixes, merges, obsolete cleanup |
| `release` | Release notes, hand-written highlights, tags and push with explicit approval |

The directories for the custom skills listed above are the canonical copies.

## Third-party skills

The remaining directories in `skills/` (Stripe, Supabase, Connect, Metronome,
Humanizer, find-skills, upgrade-stripe) are vendored copies installed from
their upstream sources and remain subject to their own licenses. They are
tracked here so the global skills folder is reproducible.

## Rules

- No secrets, tokens, credentials or personal data in this repo.
- Project-specific rules do not belong here; put them in the project's
  `.agents/` hub.
- Update the canonical files here, never the tool symlinks.
