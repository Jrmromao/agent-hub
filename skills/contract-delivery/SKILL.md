---
name: contract-delivery
description: Run contract-first feature delivery with the harness! trigger. Plan, implement approved slices, review requirements coverage, track feedback and close work using the project's existing spec conventions.
---

# Contract-first delivery

Use the existing `spec-driven` skill for requirements, design, tasks and
approval. This skill adds a resumable delivery loop; it does not create a
second spec or require a particular issue tracker.

## Plan

For `harness! plan <work-item>`, read the project rules, the work item and
acceptance criteria, related code and any existing specs. If there is no issue
tracker, use the user's brief. Record scope, exclusions, unknowns, decisions,
verification and small tasks in the project's spec location. Show the plan and
wait for explicit approval before implementing.

## Work and status

- `harness! status`: read the existing spec and tasks and report approval,
  completed work, next task and blockers. Do not modify files.
- `harness! work [task]`: confirm approval, re-read the contract, implement
  one task, run focused checks and record the result in the task ledger.
- `harness! work all`: do the remaining approved tasks in order, recording
  evidence after each. Do not ask for approval between routine tasks.
- Stop if an unresolved decision blocks the work, a check fails or the work
  would exceed the approved scope. Explain the issue and wait for direction.
  Defensive tests within the contract do not require a scope change.
- On a later session, read the existing spec and task ledger before resuming.
  Do not assume approval from an incomplete or missing record.

Use the project's own state files if they exist. Never create a competing
tracker or commit private working state merely to use this workflow.

## Review and feedback

- `harness! plan-review`: review the plan against the actual code and report
  gaps without editing it or approving it on the user's behalf.
- `harness! review`: assess requirements coverage and project standards
  independently of the implementation pass. Report missing evidence and
  out-of-scope changes.
- `harness! cycle [round]`: read the actual feedback and current code,
  categorize each item, and record decisions and evidence in the task ledger.
  Follow the feedback and stop rules in `change-review`. Do not automatically
  push or send a response. Capture a reusable lesson only with the required
  approval.
- `harness! release`: run `pr-ready!` and check every requirement against
  evidence. Report remaining gaps; this does not publish or merge a release.
- `harness! close [work-item]`: verify completion in the project's source of
  truth, record any incomplete tasks honestly and follow its archive rules.
  If completion is unclear, stop and ask. Do not delete records.
