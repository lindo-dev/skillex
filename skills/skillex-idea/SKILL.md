---
name: skillex-idea
description: Guide the user through the Project Idea phase (idea, vision, goals) to begin filling docs/context/PROJECT.md. Use when starting the Idea phase of a new skillex project, before Context.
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
Fill in the **Idea**, **Motivation**, **Vision**, and **Goals** sections of
`docs/context/PROJECT.md` through a guided interview. Resume from the first
incomplete section if the file already has content.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/idea.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first.

Otherwise follow the idea workflow end to end, one sub-step at a time,
confirming content with the user before writing it. Commit when done and
suggest `/skillex-context` as the next step.
</process>
