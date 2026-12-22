---
name: release
description: Prepare and publish a release — generate release notes or changelog from commits, hand-write highlights, commit, tag and push with explicit approval. Use when asked to cut a release, bump a version, tag, or update release notes.
---

# Release

Read the project's release rules first (for example `.agents/rules.md` →
Releases and the changelog, or equivalent). Never invent a process that
contradicts them.

## 0. Preconditions

- Working tree clean or only release files modified; branch synced with
  `main`; CI green on the commit being released.
- Know the version scheme (for example `v0.1`, `v0.2`) and the last tag:
  `git describe --tags --abbrev=0 --match 'v*'`.
- Committing, pushing and tagging need explicit user approval for this
  release. The user controls git operations.

## 1. Collect changes

```bash
git log --no-merges --oneline <last-tag>..HEAD
git diff --stat <last-tag>..HEAD
```

Check for breaking changes, migration notes or dependency bumps that need
mentioning.

## 2. Generate the notes draft

Use the project's script or tooling when it exists (for example
`yarn release:notes --version <v> --write` or an equivalent changelog
generator). Otherwise draft from commit subjects and map types to sections
(feat → new features, fix → fixes, perf/refactor/copy → improvements, others
internal). Follow the project's language and audience: write for the people
who read the notes, not for the implementer.

## 3. Write the highlights by hand

If the project has a highlights section (for example `## Destaques` in
`docs/releases/<date>.md`), write 3–5 plain-language lines for the product
owner and have the owner review them. Do it after generation — rerunning the
generator overwrites the file. Never generate highlights automatically and
never mention AI or internal tooling in user-facing notes.

## 4. Review and publish (only with approval)

1. Review the final notes files: dates, version, links, typos, no PII.
2. Commit only the release files with the project's commit convention.
3. Create an annotated tag: `git tag -a vX.Y -m "Release X.Y"`.
4. Push the branch and tag when authorized: `git push origin main vX.Y`.
   Never force-push.
5. Report: version, date, file path, highlights, commit and tag, commands
   run.

If something does not add up (wrong range, missing commits, failed checks),
stop and report instead of improvising.
