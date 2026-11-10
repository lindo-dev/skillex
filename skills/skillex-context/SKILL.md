---
name: skillex-context
description: Guide the user through the Project Context phase (ideation, stakeholders, vision & goals, constraints, up-/downstream interfaces) to fill in docs/context/PROJECT.md. Use when starting or resuming the Context phase of a skillex project.
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - AskUserQuestion
  - Agent
---

<objective>
Fill in `docs/context/PROJECT.md` through a guided interview covering
ideation, stakeholders, vision & goals, constraints, and interfaces to
other systems. Resume from the first incomplete section if the file
already has content.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/context.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first.

Otherwise follow the context workflow end to end, one sub-step at a time,
confirming content with the user before writing it. Commit when done and
suggest `/skillex-design` as the next step.
</process>
