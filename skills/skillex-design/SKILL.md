---
name: skillex-design
description: Guide the user through the Design phase (architecture, UI/UX, documentation needs, test/QA concept) to fill in ARCHITECTURE.md, UI.md, QA.md, and PROJECT.md's Documentation section. Use when starting or resuming the Design phase of a skillex project, after Feature.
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
Fill in `docs/design/ARCHITECTURE.md` (architectural concept and
decisions), `docs/design/UI.md` (UI/UX concept and decisions), the
**Documentation** section of `docs/context/PROJECT.md` (what
documentation this project needs), and `docs/design/QA.md`'s Test Concept
and Verification Concept sections — in that order, through a guided
interview. Resume from the first incomplete sub-step if these already
have content.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/design.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If `FEATURES.md` has no `FEAT-*` entries yet,
suggest `/skillex-feature` first — architecture and UI decisions are
easier to challenge once there's at least a rough feature set, though the
user can insist on proceeding anyway.

Otherwise follow the design workflow end to end, one sub-step at a time,
confirming content with the user before writing it. Commit when done.

Specification, Implementation, and Test phases are not yet implemented in
skillex — say so plainly once Design is complete, rather than suggesting
a skill that doesn't exist.
</process>
