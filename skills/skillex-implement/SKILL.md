---
name: skillex-implement
description: Implement an approved spec as working code, keeping its implementation_status and acceptance criteria checklist honest. Use when starting the Implementation phase or implementing a specific SPEC.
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
Implement the code for an approved spec, checking off its acceptance
criteria as they're satisfied and keeping `implementation_status` current
(`in-progress` → `implemented`).
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/implement.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If an argument names a spec, use it; otherwise list specs with
`status: approved` and `implementation_status: not-started`/`in-progress`
and ask which to implement.

Follow the implement workflow end to end: mark `in-progress`, write the
code per the spec's Behavior/Data/Acceptance Criteria, raise anything
ambiguous with the user and fix the spec before continuing, check off
criteria, mark `implemented` once all are satisfied, and commit. Suggest
`/skillex-test` as the next step for this spec.
</process>
