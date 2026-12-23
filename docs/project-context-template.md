# Project context template

Keep a project's facts in its own `.agents/` hub rather than in global context.
Use the project's existing conventions where they differ. This is a template,
not an instruction to create files or configure symlinks.

Suggested entry point: `<project>/.agents/AGENTS.md`.

```markdown
# Project name

## Purpose and scope
- What the project does and does not do.
- Users and domain terms needed to understand the work.

## Architecture
- Main components, data flow and important boundaries.
- Related repositories and authoritative design documents.

## Development
- Languages, frameworks and package manager.
- Setup, build, focused test and full verification commands.
- Project-specific rules and the location of relevant skills.

## Delivery
- Spec and plan location, approval gates and review expectations.
- Project-specific review stop rules and who can resolve repeated feedback.
- Deployment, migration and rollback constraints.

## Private records and workflow extensions
- Where session records and decisions live, if configured.
- Which `bank!` follow-up steps are required or optional, and dependencies.
- Links to project-specific trigger extensions and applicable permissions.

## Current decisions and open questions
- Link to dated decisions and specs rather than duplicating their contents.
- Record what is undecided and who can decide it.
```

Keep shared procedures in skills and long-lived project decisions in project
docs. An existing private archive stays where it is: link to its approved
location from private project context rather than copying, moving or deleting
it. Do not guess missing destinations.

Before publishing, remove credentials, internal links, customer data and other
information that should not be public. Do not copy private archives into this
repository.
