---
name: skillex-document
description: Generate or update human-facing documentation (docs/guide/) for whoever will use or maintain the finished software, from the project's specs, architecture and actual code. Use when the user asks to document the software, write user/developer docs, or update the docs site.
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
Produce or update `docs/guide/*.md` — end-user and/or developer-facing
documentation — from `PROJECT.md`, `ARCHITECTURE.md`, implemented/tested
specs, and the real code, keeping it wired into `mkdocs.yml`'s nav.
</objective>

<execution_context>
@${CLAUDE_PLUGIN_ROOT}/workflows/document.md
@${CLAUDE_PLUGIN_ROOT}/references/doc-conventions.md
</execution_context>

<process>
Follow the document workflow end to end: confirm the audience, gather
source material from docs and code, delegate drafting non-trivial pages to
the `skillex-doc-writer` agent, review drafts against the actual
spec/code before accepting them, write the pages, refresh
`docs/index.md`'s status table and `mkdocs.yml`'s `Guide` nav, and commit.
</process>
