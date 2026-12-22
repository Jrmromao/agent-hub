---
name: dev-workflow
description: Entry point for any coding task. Classify the request (question, small fix, feature/spec, migration, dependency PR, release), load the right procedure and enforce project rules, tests and verification. Use at the start of coding, bugfix, refactor, dependency, database or release work.
---

# Development workflow router

Do not restate rules here; read them from the project.

## 0. Load project rules

- Read `<repo>/.agents/AGENTS.md` and `<repo>/.agents/rules.md` (plus
  `.agents/steering/*` and `.agents/skills/*`). For repos without a hub read
  `AGENTS.md`, `CLAUDE.md`, `.kiro/steering/*`, `.kiro/rules/*`.
- Project rules always win over global defaults and over this skill.
- Check `git status` before editing; leave unrelated changes alone.

## 1. Route the request

| Request | Path |
| --- | --- |
| Question, explanation, review only | Answer or review; do not edit or commit unless asked. For a review, lead with blockers, then risks, then nits, with file:line evidence. |
| Bug fix, typo, copy, one-file change, test-only change | Small change: reproduce, implement the smallest fix, add a regression test when behavior changes, verify. |
| New feature, new page/API/integration, schema or permissions change, multi-layer work | Load the `spec-driven` skill; write or update the spec (`docs/specs/<slug>/`), get approval, then implement in slices. |
| Prisma/SQL migration, schema drift, DB credentials | Use the project DB skill/procedure (e.g. `.agents/skills/db-ops/`); migrations only, never push/reset/drop. |
| Dependabot or dependency PRs, upgrades, audit fixes | Load the `dependency-triage` skill. |
| Release, changelog, tag, version bump | Load the `release` skill. |
| Spec/plan is ambiguous or the request is large/unclear | Ask one focused question with options; do not guess. |

## 2. Invariants for every path

- Follow the project package manager (for example `yarn`, never mix
  lockfiles) and existing patterns; do not add a library when the repo
  already solves it.
- Keep the diff scoped. No drive-by refactors, no reformatting untouched code.
- Tests are part of the change: write them unprompted for new behavior, keep
  every test that verified the work, and map spec requirements to tests.
- Never commit, push or merge without explicit permission for that action.
- If a rule is missing or contradicts the codebase, flag it instead of
  silently choosing a side.

## 3. Verify before saying done

1. Run the focused check first (related test file, typecheck).
2. Run the project's full verification (`yarn test`, `yarn build`, and DB
   tests such as `yarn test:db` when schema or constraints changed).
3. Report what changed, the exact commands and counts, and anything still
   broken or untested. Never claim a check passed if it was not run.

## 4. When a referenced skill is not installed

Follow the project's rules for that procedure and say so; propose installing
or writing the skill if the procedure repeats.
