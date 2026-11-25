---
name: skillex-test
description: Verify that implemented work satisfies QA.md's Test Concept and Items under QA — validate automated test cases, define and execute manual test cases, validate items under QA, and record a dated test report (docs/tests/TC-*.md, TR-*.md) for traceability. Never edits QA.md itself. Use after an /skillex-implement iteration, or whenever the user wants to verify implemented UC-*/F-* artifacts. Partial and repeatable — meant to run after every implementation iteration, not a one-time gate.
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
Let the user select one or more `implementation_status: implemented`
`UC-<n>`/`F-<n>` artifacts to verify. For each, validate the automated
test cases `docs/design/QA.md`'s Test Concept calls for (run them, or
write the missing ones with the user's go-ahead), define and run through
manual test cases for the levels that call for them, and validate the
applicable `QA-<n>` items under QA — recording everything as `TC-<n>`
files plus a dated `TR-<n>` report under `docs/tests/`. `QA.md` is read,
never written. Doesn't need to cover every implemented artifact in one
pass; a single use case is a valid scope.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/test.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md

Templates to use, referenced by the workflow above:
@${CLAUDE_PLUGIN_ROOT}/templates/TC.md
@${CLAUDE_PLUGIN_ROOT}/templates/TR.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If no `UC-<n>`/`F-<n>` under `docs/specs/` has
`implementation_status: implemented`, suggest `/skillex-implement`
first — there's nothing built yet to verify.

Otherwise follow the test workflow end to end: scope the round, validate
automated coverage, define and execute manual cases, validate items
under QA, generate the report, then record and commit. Loop until the
user says they're done for now.

Deploy as a distinct phase is not yet implemented in skillex — say so
plainly once the user is done, rather than suggesting a skill that
doesn't exist.
</process>
