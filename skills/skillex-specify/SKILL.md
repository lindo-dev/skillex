---
name: skillex-specify
description: Guide the user through the Specification phase — refine one or more features into use cases, entities, statemachines, and functions (docs/specs/UC-*.md, E-*.md, ST-*.md, F-*.md), cross-checked for consistency. Use when starting or resuming Specification, after Design, or whenever the user wants to specify a particular feature or use case. Partial and repeatable — not a one-time gate.
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - AskUserQuestion
---

<objective>
Refine one or more features from `docs/design/FEATURES.md` into use cases,
entities, statemachines, and functions — each its own file under
`docs/specs/` — cross-checked against each other and against
`FEATURES.md`/`PROJECT.md`. Doesn't need to cover a whole feature in one
pass; a single use case is a valid scope.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/specify.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md

Templates to copy, referenced by the workflow above:
@${CLAUDE_PLUGIN_ROOT}/templates/UC.md
@${CLAUDE_PLUGIN_ROOT}/templates/F.md
@${CLAUDE_PLUGIN_ROOT}/templates/E.md
@${CLAUDE_PLUGIN_ROOT}/templates/ST.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If `FEATURES.md` has no `FEAT-*` entries yet,
suggest `/skillex-feature` first — there's nothing to specify yet.

Otherwise follow the specify workflow end to end: scope what's being
specified, gather it, cross-check it against entities/statemachines/
features/project context, confirm and write it, then loop until the user
says they're done. Commit when done.

Suggest `/skillex-implement` once at least one artifact is
`status: approved` — implementation can start on a subset, specification
doesn't need to be complete first. Test phase is not yet implemented in
skillex — say so plainly rather than suggesting a skill that doesn't
exist.
</process>
