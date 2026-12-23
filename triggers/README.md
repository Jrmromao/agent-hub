# Trigger router

These are conversational shortcuts, not shell commands. When the user invokes
one, read the linked skill and the applicable project rules, then follow that
procedure. An agent must load this router for the shortcuts to work; adding
this file alone does not configure any tool.

| Trigger | Route | Default effect |
| --- | --- | --- |
| `harness! plan <work-item>` | [`contract-delivery`](../skills/contract-delivery/SKILL.md) | Draft a spec and plan; wait for approval |
| `harness! status` | `contract-delivery` | Read-only progress report |
| `harness! work [task]` / `work all` | `contract-delivery` | Implement approved task slices |
| `harness! plan-review` / `review` | `contract-delivery` | Read-only review of plan or implementation |
| `harness! cycle [round]` | `contract-delivery` | Assess feedback and record decisions |
| `harness! release` | `contract-delivery` | Check readiness; do not publish |
| `harness! close [work-item]` | `contract-delivery` | Record closure under project rules |
| `pr-ready!` | [`change-review`](../skills/change-review/SKILL.md) | Check the change and report gaps |
| `bank!` | [`session-records`](../skills/session-records/SKILL.md) | Save a session to a configured archive |
| `argond!` | `session-records` | Write a configured team-session record |
| `goals!` / `goals! trends` / `goals! metrics` | `session-records` | Update goals or report available trends |
| `mirror!` | `session-records` | Record evidence-backed learning |
| `skill!` | `session-records` | Propose a reusable skill addition |

The project's existing rules and state remain authoritative for its own
workflow, subject to higher-priority instructions. Check them before using
these defaults. Do not copy records or rewrite a project's existing state
format to make it match this router.

This router owns the trigger names and routes. The linked skills own their
procedures and side effects; project-specific additions belong in the project
and should link to the relevant shared procedure rather than copy it.

Record-writing triggers allow only the local updates described in their
procedures. They do not authorize git commits, pushes, publication, external
messages or deletion. A separately configured environment may grant a
specific exception, but that exception does not transfer to other projects.

Example:

1. `harness! plan feature-name` creates a draft plan and pauses for approval.
2. After approval, `harness! work 1` implements and verifies one task.
3. `harness! review` and `pr-ready!` report any remaining gaps.
4. `bank!` saves notes only when an appropriate archive is configured.

No example authorizes a push, PR submission or message.
