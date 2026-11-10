---
name: skillex-design
description: Guide the user through the Design phase (use cases, architecture, UI/UX, test strategy) producing docs/design/USECASES.md, ARCHITECTURE.md, UI.md and TEST-STRATEGY.md. Use when starting or resuming the Design phase of a skillex project.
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
Produce the four Design-phase documents, building on an already-filled-in
`docs/context/PROJECT.md`: use cases at headline level, architecture
decisions and chosen stack, UI/UX constraints and flows, and a test
strategy with headline test cases traced to use cases.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/design.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` is missing Vision/Goals, stop and point the
user at `/skillex-context` first.

Otherwise follow the design workflow end to end through all four
sub-steps, confirming content with the user before writing it. Update
`mkdocs.yml` if needed, commit, and suggest `/skillex-specify` as the next
step.
</process>
