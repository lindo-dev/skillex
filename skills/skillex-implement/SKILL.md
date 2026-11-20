---
name: skillex-implement
description: Guide the user through picking which use cases and/or functions from the Specification phase to build (new ones, or already-implemented ones flagged for adaptation) in this iteration, then implement them end to end — plan, code, and the automated tests QA.md calls for, honoring ARCHITECTURE.md/UI.md/PROJECT.md's constraints — before marking them implemented. Use when starting an implementation iteration, after Specification, or whenever the user wants to build out one or more UC-*/F-* artifacts. Partial and repeatable — not a one-time gate.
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
Let the user select one or more eligible `UC-<n>`/`F-<n>` specification
artifacts — new ones (`status: approved`, `implementation_status:
not-started`) or ones flagged for adaptation (already built but the spec
moved on) — to build in this iteration. Plan each one and get a
go-ahead, implement it — source code and the automated tests
`docs/design/QA.md`'s Test Concept calls for, consistent with
`docs/design/ARCHITECTURE.md`, `docs/design/UI.md`, and
`docs/context/PROJECT.md`'s Constraints/Interfaces — verify the project
still builds and its tests pass, then record it via the artifact's
`implementation_status` and Implementation section. Doesn't need to
cover every eligible artifact in one pass; a single use case is a valid
scope.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/implement.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If no file exists under `docs/specs/` yet, or
nothing is eligible (see the workflow's step 1 buckets), suggest
`/skillex-specify` first — there's nothing ready to build yet.

Otherwise follow the implement workflow end to end: scope the iteration,
gather the architecture/UI/constraint context it needs, plan and confirm
with the user, implement and verify, then record what was built. Loop
until the user says they're done for now.

Test/Verification as a distinct phase is not yet implemented in
skillex — say so plainly once the user is done, rather than suggesting a
skill that doesn't exist.
</process>
