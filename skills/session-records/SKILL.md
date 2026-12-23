---
name: session-records
description: Save session notes and update configured private goals or learning records for bank!, argond!, goals!, mirror! and skill!. Preserve existing history and avoid unapproved external actions.
---

# Session records

These workflows use the current project's or user's configured private
locations. Read the relevant instructions and existing records first. If a
destination or access is unclear, ask instead of guessing or writing into
this public hub. Never copy secrets, customer data or private work details
into a public repository.

## `bank!`

Summarize only what is supported by the session: work completed, work in
progress, decisions, blockers, verification and learning. Create a new
session note in the configured archive without overwriting existing history.
Use the project's naming convention, check for collisions first, then verify
the note exists before starting any integration. If the note cannot be
saved, stop and report the failure. On a retry, use the verified note from the
prior attempt instead of creating another; if it cannot be identified, ask.

After the note is safe, run any explicitly configured goals, learning,
team-session or dashboard steps within the authorized scope. Classify them
as required or optional according to the environment, not by guessing. If
one fails, preserve the note and continue with other independent authorized
steps where safe; skip anything that depends on the failed step. Do not
repeat successful writes on retry. If a step's required status is unclear,
report the uncertainty rather than claiming the workflow is complete.

Report the note location and each step's outcome. A failed or unavailable
required step means `bank!` is incomplete; name the blocker and retry only
the unfinished steps when safe. Report optional failures separately; they do
not invalidate a saved note. Do not invent progress.

## `argond!`

Create or update the configured team-session record with delivered work,
in-progress work, blockers, learning and business value where known. Keep
private details out of shared records. This trigger does not by itself
authorize a commit or push in this hub.

## `goals!`

Read the configured goals and append dated progress supported by evidence.
Do not claim outcomes that did not happen. For `goals! trends` or
`goals! metrics`, report the available data and any gaps rather than
fabricating counts.

## `mirror!`

Record evidence-backed observations about approach, diagnosis, review
judgment and learning in the configured private tracker. Do not score a
habit when there is insufficient evidence.

## `skill!`

Identify a reusable pattern, check the relevant skill for an existing rule,
and propose the exact addition and rationale. Wait for approval before
changing a skill. Put project-specific lessons in the project, not the
global hub.

## Boundaries

Invoking a record-writing trigger authorizes only its described local record
updates. Commit, push, publish, message, delete or overwrite only with
separate explicit permission. An environment may define a narrower or broader
exception, but it applies only in that environment and to the named paths.
