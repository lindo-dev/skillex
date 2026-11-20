---
name: skillex-context
description: Guide the user through the Project Context phase (constraints, stakeholders, up-/downstream interfaces) to fill in docs/context/PROJECT.md. Use when starting or resuming the Context phase of a skillex project, after Idea.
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
Fill in the **Constraints**, **Stakeholders**, and **Up-/Downstream Systems
& Interfaces** sections of `docs/context/PROJECT.md` through a guided
interview. Resume from the first incomplete section if the file already has
content.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/context.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If it exists but **Idea**/**Vision**/**Goals** are
still placeholders, suggest `/skillex-idea` first — context decisions
(especially constraints) are easier to challenge once there's a vision to
check them against, though the user can insist on proceeding anyway.

Otherwise follow the context workflow end to end, one sub-step at a time,
confirming content with the user before writing it. Commit when done.

Design, Specification, Implementation, Test, and Documentation phases are
not yet implemented in skillex — say so plainly once Context is complete,
rather than suggesting a skill that doesn't exist.
</process>
