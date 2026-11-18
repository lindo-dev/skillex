---
name: skillex-implement
description: Implement one or more approved specs (new or needing adaptation) as working code — plan first, then execute on the user's go-ahead — keeping implementation_status and acceptance criteria checklists honest, and verifying the project still builds and its tests pass. Use when starting the Implementation phase or implementing a specific SPEC.
argument-hint: "[SPEC-NNN]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
  - AskUserQuestion
---

<arguments>$ARGUMENTS</arguments>

<objective>
Implement the code for one or more approved use cases (specs) — new ones,
or existing ones flagged for adaptation — by first proposing an
implementation plan for the user to approve, then executing it: checking
off acceptance criteria as they're satisfied, keeping
`implementation_status` current (`in-progress` → `implemented`), and
confirming the project builds and its tests pass before calling a spec
done.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/implement.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If an argument names a spec, use it; otherwise list new specs
(`status: approved`, `implementation_status: not-started`) and specs to
adapt (`in-progress`, or `implemented`/`tested` but `needs-revision`) and
ask which one(s) to implement — the user may pick several.

Follow the implement workflow end to end: draft an implementation plan per
spec and get the user's go-ahead, mark `in-progress`, execute the plan
(Use Case/Data Model/State Machine/Acceptance Criteria), raise anything
ambiguous with the user and fix the spec before continuing, check off
criteria, run the project's build and test suite and fix or raise any
failure, mark `implemented` once criteria are satisfied and the build/
tests are green, and commit. Suggest `/skillex-test` as the next step for
each implemented spec.
</process>
