---
name: skillex-revise
description: Reopen an earlier skillex document, change it, and flag any downstream documents (specs, test reports, use cases) that now need a second look. Use when the user wants to go back and redo/update a phase or a specific document.
argument-hint: "[document name or phase]"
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

<objective>
Let the user revise a document from any earlier phase, then find every
other skillex document that traces to it and flag it `needs-revision`
with a note — never silently edit a dependent document on the user's
behalf.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/revise.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If an argument names a document/phase, use it; otherwise ask which to
revise.

Follow the revise workflow end to end: show any existing revision note,
re-open the relevant interview for just the affected parts, apply the
change, then use the `skillex-consistency-checker` agent to search `docs/`
for dependents and flag each one. Commit, and offer to chain into
resolving a flagged dependent now if the user wants to.
</process>
