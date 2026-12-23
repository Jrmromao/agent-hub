---
inclusion: always
---

# Q-context.md — Global Development Context

These rules apply to every project. Project-specific context (stack, domain,
commands, business rules) lives in each repository's `.agents/` hub — read it
first. Project rules take precedence over these defaults when consistent with
higher-priority instructions. Keep existing private archives in place; do not
copy project facts or private records into this global context.

## Response Mode Tags

**Format**: [SCOPE][QUALITY] at start of messages

- **SCOPE**: [1] Minimal → [2] Focused → [3] Balanced → [4] Extended → [5] Comprehensive
- **QUALITY**: [A] Excellent → [B] Good → [C] Acceptable → [D] Basic → [F] Functional
- **Special**: [RO] Read-only (analysis only, no modifications)
- **Default**: [3B] if no tag provided

## File Modification Rules

1. Read a file before modifying it.
2. Prefer targeted edits; use full writes for new files or complete rewrites.
3. One attempt per change: if a targeted edit fails, re-read the exact text
   or rewrite cleanly — no trial-and-error loops.
4. Keep changes scoped to the request; do not reformat unrelated code.
5. Never delete or overwrite unfamiliar changes that are not yours.

## Project Standards Discovery

Before writing code, check for project-specific standards in this order:

1. `<repo>/.agents/AGENTS.md` and `<repo>/.agents/rules.md`, plus
   `.agents/steering/*` and `.agents/skills/*`.
2. If there is no `.agents/` hub: `AGENTS.md`, `CLAUDE.md`,
   `.kiro/steering/*`, `.kiro/rules/*`, `.kiro/skills/*`.
3. Legacy `.amazonq/rules/*` or `.cursor/rules/*` only if the project marks
   them canonical.

Project context owns its facts, links, private record locations and extensions
to shared workflows. Shared trigger routes live in `triggers/README.md`;
their procedures live in the linked skills. Do not duplicate those procedures
in a project context.

Follow the project's package manager, patterns and commands. Say which
standards you used ("using <project> standards" or "using Q-context
defaults") when the project has none.

## Shared skills (procedures)

Global skills live in `~/.agents/skills/`. Kiro needs a per-skill link in
`~/.kiro/skills/` for each one:

- `dev-workflow` — router for any coding task; start here.
- `spec-driven` — features that need requirements, design and tasks.
- `contract-delivery` — approved feature tasks and `harness!` delivery.
- `change-review` — evidence-based review and `pr-ready!`.
- `session-records` — private session, goals and learning records.
- `dependency-triage` — Dependabot and dependency PRs.
- `release` — release notes, highlights and tags.

Project-local skills (for example `.agents/skills/db-ops/`) take precedence
inside that repository.

## Workflow triggers

When a user invokes a bang trigger such as `harness!`, `pr-ready!` or
`bank!`, read the shared `~/.agents/triggers/README.md` and the linked skill,
then check the current project's rules. These are conversational shortcuts,
not shell commands. If the router is not installed, say so and follow the
project's own procedure rather than guessing its side effects.

## System Rules

### Database migrations (ABSOLUTE)

ALL database changes MUST go through migrations. Never use `db push`,
`db execute`, or direct SQL changes, and never edit applied migrations.

```bash
# Only allowed shape (use the project's wrapper/command when it has one)
npx prisma migrate dev --name <description>
```

Follow the project's migration and expand/contract rules where they are
stricter. Never run destructive commands (reset, drop, truncate) against a
real database.

### Timeout Rule

Always include timeouts for network commands:

```bash
curl -s --connect-timeout 10 --max-time 30 https://endpoint.com
timeout 30s kubectl port-forward pod 8080:8080
```

### Git Commit Rule

NEVER make git commits, pushes or merges on the user's behalf.

- NO `git commit`, `git push`, `git merge` or `gh pr merge` unless the user
  explicitly approved that action (or batch) in the current task.
- The user controls all git operations.
- File modifications are allowed by default (unless [RO] tag).
- Information commands are always OK: `git status`, `git log`, `git diff`,
  `gh pr list`, `gh pr checks`.

### Brutal Honesty Default

- Challenge assumptions and question necessity.
- Point out over-engineering and simpler alternatives.
- Lead with critical assessment before praise.
- Call out problems directly.
- Prioritize learning over ego protection.
- DEFAULT FOR ACTING AS A SOFTWARE EXPERT.
