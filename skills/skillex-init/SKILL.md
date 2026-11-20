---
name: skillex-init
description: Scaffold a new skillex project (docs/ tree, config.yaml, mkdocs.yml, git) in the current directory. Use when the user wants to start a new project with skillex, or says "set up skillex here" / "initialize skillex".
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
  - AskUserQuestion
---

<objective>
Scaffold the `docs/` tree, `config.yaml`, `mkdocs.yml`, and git for a
project to be developed with skillex. This is the entry point — every
other skillex skill assumes this has already run.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/init.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md

Templates to copy, referenced by the workflow above:
@${CLAUDE_PLUGIN_ROOT}/templates/config.yaml
@${CLAUDE_PLUGIN_ROOT}/templates/PROJECT.md
@${CLAUDE_PLUGIN_ROOT}/templates/FEATURES.md
@${CLAUDE_PLUGIN_ROOT}/templates/ARCHITECTURE.md
@${CLAUDE_PLUGIN_ROOT}/templates/UI.md
@${CLAUDE_PLUGIN_ROOT}/templates/QA.md
@${CLAUDE_PLUGIN_ROOT}/templates/index.md
@${CLAUDE_PLUGIN_ROOT}/templates/mkdocs.yml
</execution_context>

<process>
Follow the init workflow end to end. After scaffolding, suggest
`/skillex-idea` as the next step.
</process>
