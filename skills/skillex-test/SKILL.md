---
name: skillex-test
description: Verify an implemented spec against the test cases defined for its use case, and record the outcome in a TEST-REPORT. Use when starting the Test phase or testing a specific SPEC.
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
Execute the test cases from `docs/design/TEST-STRATEGY.md` that verify a
spec's use case, record results in `docs/tests/TEST-REPORT-SPEC-NNN.md`,
and set the spec's `implementation_status: tested` only once everything
passes.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/test.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
@${CLAUDE_PLUGIN_ROOT}/templates/TEST-REPORT.md
</execution_context>

<process>
If an argument names a spec, use it; otherwise list specs with
`implementation_status: implemented` and ask which to test.

Follow the test workflow end to end: gather the relevant test cases, run
or walk through them, record results and any defects, set the report's
`result` and the spec's `implementation_status` accordingly, update
`mkdocs.yml`'s nav, and commit. If anything failed, say so clearly and
don't suggest re-testing until implementation is revisited.
</process>
