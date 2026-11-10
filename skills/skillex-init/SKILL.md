---
name: skillex-init
description: Scaffold a new skillex project (docs/ tree, mkdocs.yml, git) in the current directory. Use when the user wants to start a new project with skillex, or says "set up skillex here" / "initialize skillex".
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - AskUserQuestion
---

<objective>
Scaffold the `docs/` tree, `mkdocs.yml`, and git for a project to be
developed with skillex. This is the entry point — every other skillex
skill assumes this has already run.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/init.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md

Templates to copy, referenced by the workflow above:
@${CLAUDE_PLUGIN_ROOT}/templates/PROJECT.md
@${CLAUDE_PLUGIN_ROOT}/templates/USECASES.md
@${CLAUDE_PLUGIN_ROOT}/templates/ARCHITECTURE.md
@${CLAUDE_PLUGIN_ROOT}/templates/UI.md
@${CLAUDE_PLUGIN_ROOT}/templates/TEST-STRATEGY.md
@${CLAUDE_PLUGIN_ROOT}/templates/index.md
@${CLAUDE_PLUGIN_ROOT}/templates/mkdocs.yml
</execution_context>

<process>
Follow the init workflow end to end. After scaffolding, suggest
`/skillex-context` as the next step.
</process>
