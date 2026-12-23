# Shared agent workflow

This document records the patterns used across the personal hub and a separate
Kiro and Grok Build/Cursor workflow. It describes the workflow; it does not
install or configure any tool.

## Context in layers

| Layer | Contents | Location |
| --- | --- | --- |
| Global context | Cross-project behavior and guardrails | This hub's `context/q-context.md` |
| Project context | Stack, architecture, commands, domain rules and links | Each project's `.agents/` hub |
| Skills | Reusable procedures, loaded for the task | Shared or project-local `skills/` |
| Working records | Decisions, session notes, review history and goals | The appropriate private archive or project |
| Tool adapters | Tool-specific instructions and configuration | The relevant tool's configuration |

Keep project facts out of global context. Use the
[project context template](project-context-template.md) to organize them.
Keep confidential work records separate from this public repository.
This hub's global context is already project-neutral. For an existing
environment with a larger context file, identify the facts and their owners,
then agree a project-local home before changing references. Do not copy
confidential material to this public hub or move an existing private archive.

Global rules should stay short and describe behavior. Skills contain the
steps; project documents contain the facts and decisions those steps need.
Read the relevant project rules first and follow the stricter applicable
guardrails when instructions conflict.

## How a task flows

1. Identify the request: answer, investigate, review or implement. Read-only
   requests do not authorize changes.
2. Read the project's context, existing code and relevant prior decisions.
   Load the applicable skill instead of duplicating its procedure in context.
3. For a feature or other multi-layer change, agree a spec and plan before
   implementation. This hub's `spec-driven` skill defines its approval gate.
4. Implement in focused slices, keeping unrelated changes untouched. Add
   regression coverage when behavior changes.
5. Verify the change and report what ran, what passed and what remains
   unverified. Review against requirements and existing patterns.
6. Record useful decisions and lessons in the appropriate project or private
   archive. Commit, push, merge and send messages only with the required
   authorization.

For review feedback, understand the underlying issue and trace the affected
behavior before changing code. Check prior feedback for repeated patterns.
Capture a reusable lesson in a skill or checklist only when it applies beyond
the current change.

## Tool-specific loading

The personal hub currently documents Kiro and OpenCode in `AGENTS.md` and
`README.md`. The separate work setup uses a shared context entry point, skills,
rules and MCP configuration for Kiro and Grok Build/Cursor. Each tool has its
own loading mechanism; the workflow and project boundaries should not depend
on a particular agent.

In that setup, a Kiro launcher injects the shared context, while skills are
available from its configured skills directory. Grok Build uses a launcher
that seeds context and reads the configured Cursor-compatible skills, rules
and MCP locations. Trigger definitions route to skills or to the relevant
context procedure. Project facts and archived sessions remain separate from
tool configuration.

These are separate setups, not an instruction to merge their files or replace
symlinks. Check each environment's actual configuration before changing it.
Do not copy credentials, MCP secrets or private project facts into this repo.

## Workflow shortcuts

The [trigger router](../triggers/README.md) is the source for this hub's
shortcuts and routes; the linked skills own their procedures. Triggers are
conversational instructions, not executable commands, and must be loaded by
the agent. The separate work environment retains its own definitions,
destinations and permissions; those do not automatically transfer to this hub.
