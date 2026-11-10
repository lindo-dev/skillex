---
name: skillex-next
description: Look at the current state of a skillex project and suggest (or, with --auto, perform) the single next concrete step. Use when the user isn't sure what to do next, asks "what's next", or wants to keep moving through the phases.
argument-hint: "[--auto]"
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

<arguments>$ARGUMENTS</arguments>

<context>
**Flags:**
- `--auto` — after identifying the next step, perform it immediately
  (following that step's own workflow file) instead of just suggesting
  it. Repeats until something needs the user's input or nothing is
  pending.
</context>

<objective>
Determine the single highest-priority next action for this project and
either suggest it or, with `--auto`, carry it out.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/next.md
@${CLAUDE_PLUGIN_ROOT}/workflows/status.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
Follow the next workflow's priority order end to end. Without `--auto`,
name the suggested step and stop. With `--auto`, load and follow that
step's own workflow file directly, then re-evaluate and repeat until
something requires the user's input or nothing is left pending.
</process>
