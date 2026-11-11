---
name: skillex-specify
description: Turn features into detailed specs — one or more docs/specs/SPEC-NNN-slug.md per feature, with acceptance criteria and trace links. Use when starting the Specification phase, adding a spec for a new feature, or resolving a spec flagged needs-revision.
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
Create or update `docs/specs/SPEC-NNN-<slug>.md` files from the features
in `docs/design/FEATURES.md`, with checkable acceptance criteria and
`trace:` links back to the feature (and relevant architecture module).
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/specify.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
@${CLAUDE_PLUGIN_ROOT}/templates/SPEC.md
</execution_context>

<process>
If `docs/design/FEATURES.md` has no features, stop and point the user at
`/skillex-design` first.

Otherwise follow the specify workflow end to end: pick scope, draft each
spec (delegating to the `skillex-spec-writer` agent for straightforward or
batched specs), confirm with the user, update `FEATURES.md`'s `Specs:`
field and `mkdocs.yml`'s nav, and commit one spec at a time. Suggest
`/skillex-implement` once at least one spec is approved.
</process>
