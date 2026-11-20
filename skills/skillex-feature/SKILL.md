---
name: skillex-feature
description: Guide the user through adding features to docs/design/FEATURES.md — one coarse-grained feature (name + summary) at a time, challenged against the goals in PROJECT.md. Use when starting or resuming the Feature phase of a skillex project, after Context, or whenever the user wants to add a new feature.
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
Add one or more coarse-grained features to `docs/design/FEATURES.md`
through a guided interview, each checked against the goals already
recorded in `docs/context/PROJECT.md`. Unlike Idea/Context, this isn't a
one-time gate — it's meant to be run again whenever a new feature comes
up.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/feature.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If it exists but **Goals** is still a placeholder,
suggest `/skillex-idea` first — there's nothing to challenge a feature
against yet, though the user can insist on proceeding anyway.

Otherwise follow the feature workflow end to end: one feature at a time,
confirming content with the user before writing it, looping until the
user says they're done. Commit when done.

Architecture, UI/UX, and QA (the rest of Design), plus Specification,
Implementation, Test, and Documentation, are not yet implemented in
skillex — say so plainly once the user is done adding features for now,
rather than suggesting a skill that doesn't exist.
</process>
