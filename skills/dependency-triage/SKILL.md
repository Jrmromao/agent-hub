---
name: dependency-triage
description: Triage and resolve Dependabot or dependency pull requests — inventory PRs, inspect CI, separate infra/flaky failures from real breakages, fix breaking majors, merge green PRs and close obsolete ones. Use when asked to clean up Dependabot PRs or upgrade dependencies.
---

# Dependency triage

## 0. Permission and safety

- Inspecting PRs, checks and logs is read-only and always allowed.
- Merging, closing PRs, pushing branches or deleting branches needs explicit
  user approval for that batch (or PR). The git commit rule still applies.
- Check `git status` and work on a clean branch or temporary worktree; never
  touch unrelated local changes.
- Read project rules and `.github/dependabot.yml`: pinned majors (for example
  Tailwind v3, Next/React majors), package manager, merge method and required
  checks.

## 1. Inventory

```bash
gh pr list --state open --search "author:app/dependabot" --limit 100
gh pr view <n> --json title,headRefName,mergeable,statusCheckRollup,files
```

Group by ecosystem (npm, GitHub Actions, Docker) and update level (patch,
minor, major or grouped). Read the release notes or changelog for every major.

## 2. Classify each PR

- **Green:** required checks passed and the branch is mergeable → candidate
  to merge.
- **Red — infra/flake:** cancelled, runner/network/timeout, rate limit or
  transient registry error → rerun failed jobs
  (`gh run rerun <run-id> --failed`) and re-check before touching code.
- **Red — real:** typecheck, lint, tests, build, peer dependency or migration
  failure → inspect `gh run view <run-id> --log-failed`, check out the PR
  branch, reproduce locally, fix the code or lockfile in the PR branch, and
  rerun the project's full verification (`yarn test`, `yarn build`,
  typecheck, and `yarn test:db` when DB is touched).
- **Obsolete:** superseded by a newer bump, version already on `main`,
  duplicate group or package no longer used → confirm `main` contains the
  target version, then close with a short reason and delete the branch.

## 3. Merge order

1. Small, low-risk grouped minor and patch bumps first.
2. GitHub Actions bumps, then runtime dependencies.
3. Majors last, one at a time, with a working local test run and release
   notes reviewed.

Before merging: update the branch if behind base (`gh pr update-branch` or
merge base in), wait for all required checks to pass, then merge with the
project's allowed method. Never bypass required checks, never force-push
shared or Dependabot branches, never merge with failing required checks.

## 4. Close out

- If asked to clean up all PRs, continue until no open Dependabot PRs remain.
- Remove temporary worktrees and local test branches.
- Report a table: PR, package, from→to, action (merged/fixed/closed),
  evidence (check run or local command), plus any remaining risk.
