---
name: skillex-release
description: Bundle verified UC-*/F-* artifacts into a release, build/package it per ARCHITECTURE.md's Release & Deployment Strategy, and — only with the user's explicit go-ahead — deploy it to a named environment, recording everything as a dated docs/releases/REL-*.md. Can also roll back a previously deployed release. Use after an /skillex-test round has verified work ready to ship, or whenever the user wants to cut or deploy a release. Partial and repeatable — not a one-time gate, and the last phase skillex currently implements.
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
Let the user pick one or more `implementation_status: implemented` and
test-verified `UC-<n>`/`F-<n>` artifacts to bundle into a release. Confirm
the version, build/package it per `docs/design/ARCHITECTURE.md`'s Release
& Deployment Strategy, write a changelog, and record it as
`docs/releases/REL-<n>.md`. Deployment to a named environment only
happens with the user's explicit, specific go-ahead in the same round —
building and recording a release that stays undeployed is a valid,
complete outcome. Can also roll back an already-deployed `REL-<n>` on
request. Doesn't need to cover every verified artifact in one pass; a
single use case is a valid scope.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/release.md
@${CLAUDE_PLUGIN_ROOT}/references/questioning-style.md
@${CLAUDE_PLUGIN_ROOT}/references/overarching-behaviour.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md

Templates to use, referenced by the workflow above:
@${CLAUDE_PLUGIN_ROOT}/templates/REL.md
</execution_context>

<process>
If `docs/context/PROJECT.md` does not exist, tell the user to run
`/skillex-init` first. If `ARCHITECTURE.md`'s Release & Deployment
Strategy section is still a placeholder, suggest `/skillex-design`
first — there's no versioning/environment/process/rollback definition to
build against. If no `UC-<n>`/`F-<n>` is both `implementation_status:
implemented` and verified (per `/skillex-test`), suggest `/skillex-test`
first — there's nothing eligible to release yet.

Otherwise follow the release workflow end to end: scope the release,
confirm the version, build, write the changelog, record it, then ask
explicitly about deploying before touching any real infrastructure. Loop
until the user says they're done for now. A request to deploy or roll
back an existing `REL-<n>` (no new scope) jumps straight to the
workflow's deploy/rollback steps.

Release is the last phase skillex currently implements — say so plainly
once the user is done, rather than suggesting a skill that doesn't exist.
</process>
