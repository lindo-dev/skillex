---
name: skillex-status
description: Show the current status of a skillex project — phase/document status, spec and test progress, and anything flagged needs-revision — derived purely from the docs' frontmatter. Use when the user asks for project status, progress, or "where are we".
allowed-tools:
  - Read
  - Edit
  - Bash
  - Grep
  - Glob
---

<objective>
Report the project's current state by reading every managed document's
frontmatter under `docs/` — no separate state file exists; the documents
are the state.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/status.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
Follow the status workflow end to end: scan, summarize, report to the
user, refresh `docs/index.md`'s status table if it changed, and commit
only that file if changed. Suggest `/skillex-revise` if anything needs
attention, otherwise `/skillex-next`.
</process>
