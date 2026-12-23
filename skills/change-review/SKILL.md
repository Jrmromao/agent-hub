---
name: change-review
description: Review a change or prepare it for review using requirements, project standards, regression evidence and the actual diff. Use for pr-ready!, PR review, or review feedback.
---

# Change review and readiness

Read the project's rules and identify the current branch, base and full diff,
including relevant untracked files. Use the project's build system and checks;
do not apply another project's language or tooling rules.

## Review on two axes

1. **Requirements:** Find the brief, issue or approved spec. Check every
   acceptance criterion against the implementation and tests. Identify
   missing behavior and unintended scope. If requirements are unavailable,
   say so rather than inventing them.
2. **Standards:** Check project rules, existing patterns and the complete
   affected code paths. Trace callers, consumers and failure paths. Inspect
   config, migrations and operational impact where relevant.

For each finding, identify the affected code, the triggering conditions and
the consequence. Distinguish a confirmed defect from an unanswered question.
Prioritize actionable findings and avoid unsupported style complaints.

## Regression and verification

- Read fixtures and assertions: do they exercise the scenario named by the
  test? Check null, zero, empty and boundary cases where relevant.
- For a bug fix, establish that the regression test would fail without the
  fix. When feasible, verify safely in an isolated worktree or equivalent;
  never overwrite the user's changes just to run a negative test.
- Check all consumers of shared fields, configuration and interfaces.
- Run the focused checks, then the project's required broader checks. Read
  the output and record commands, results, skips and untested risks.
- Compare the PR description and test plan with the current change.

## Review feedback and permissions

Read feedback literally and verify it against the current code before
changing anything. Check previous decisions and review rounds; follow any
project-specific stop rule. This hub sets no universal round limit. When the
same issue remains unresolved across reviews, pause further fixes, explain the
pattern and discuss the approach with the user before continuing. Suggest
reviewer alignment when needed; do not contact anyone without authorization.
Do not treat an automated suggestion as proof. Re-run relevant checks after
fixes.

`pr-ready!` reports readiness and gaps; it does not push, open a PR, post a
review or send a message. Those actions need their own authorization.
