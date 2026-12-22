---
name: spec-driven
description: Plan and deliver features from versioned requirements, design and tasks. Use when a task asks for a spec, needs product/technical decisions before coding, changes a database schema or permissions, or spans more than one layer. Also use before starting a medium/large feature to avoid implementing from chat memory.
---

# Spec-driven workflow

Use versioned specs as the contract for what is being built and how it will
be proven. Project rules always win: read the project's `AGENTS.md`,
`.agents/rules.md` and any existing `docs/specs/README.md` first.

## 1. Decide whether a spec is needed

Write a spec when the change:

- touches the database schema, migrations, permissions or user data;
- creates a new surface (page, admin flow, integration, API area);
- spans more than one layer (data + API + UI) or has decisions worth keeping.

Skip the spec for dependency bumps, copy fixes, typos and one-file bug fixes.
For those, use a small change with a regression test.

## 2. Find the canonical location

- Prefer the project convention: usually `docs/specs/<slug>/`.
- If the project uses Kiro, check whether `.kiro/specs` is a symlink to that
  folder; if not, propose making it one instead of duplicating files.
- Read existing specs and plans first. If a plan doc and a spec disagree, the
  spec wins and the plan should link to it.

## 3. Create the three files

Use the project templates if present (`docs/specs/_template/`). Otherwise use
this shape:

- `requirements.md`: context, target user/role, numbered `R1`, `R2`...
  requirements with EARS criteria, non-functional requirements, out of scope,
  risks/dependencies, open questions, verification table.
- `design.md`: decisions with rationale/alternatives/consequences, data model,
  API, UI, security/LGPD, migration/rollout, test strategy.
- `tasks.md`: phased checklist; every task cites its requirement id and the
  test/command that proves it; include a definition of done.

Rules for the content:

- EARS wording: `WHEN <event>, the system MUST <observable behavior>` (in the
  project's language, e.g. `QUANDO ... o sistema DEVE ...`).
- No personal data, real e-mails, tokens, secrets or production ids. Use roles
  such as `role = ADMIN`.
- Each requirement has at least one verification row and each task maps back
  to a requirement.
- Record decisions; do not hide open questions.

## 4. Approval gate

Set status to `draft` while writing and `review` when ready. Do **not** start
implementation until requirements and design are approved by the project
owner; clinical/product rules may also need a domain reviewer. Never mark a
spec `approved` on your own.

## 5. Implement and keep the spec alive

- Work in small slices; write tests with the behavior, not after.
- Check off tasks as they land and add the test file/name next to them.
- If implementation changes a decision, update `design.md` and note why.
- Run the project verification commands (for example `yarn test`,
  `yarn build`, and database tests such as `yarn test:db` when the schema or
  constraints change).
- Update related plan docs and the spec status to `shipped`; link the PR in
  the header.

## Guardrails

- One source of truth: do not duplicate data models across specs and plans.
- Specs are for decisions and verification, not ceremony; keep them short and
  concrete.
- Update the spec when reality changes; never silently let it drift.
