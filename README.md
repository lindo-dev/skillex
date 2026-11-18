# skillex

A Claude Code plugin for spec-driven software development. skillex walks you
through a fixed sequence of phases — **Context → Design → Specification →
Implementation → Test**, with **Documentation** running alongside — and keeps
every decision in plain, human-readable markdown. There is no hidden state:
the status of the project is whatever the markdown files in `docs/` say it
is, tracked in git and browsable as a static site with mkdocs.

## Why

Frameworks like GSD or BMAD automate a lot of the process but keep most of
the state in JSON/config files you're not meant to read. skillex optimizes
for the opposite: every artifact is a document a human can open, read top to
bottom, and edit by hand if they want to — the skills exist to help you write
those documents well and keep them consistent, not to hide them.

## Phases

| Phase | Skill | Produces |
|---|---|---|
| Project context | `/skillex-context` | `docs/context/PROJECT.md` |
| Design | `/skillex-design` | `docs/design/FEATURES.md`, `ARCHITECTURE.md`, `UI.md`, `TEST.md` |
| Specification | `/skillex-specify` | `docs/specs/SPEC-<id>-<slug>.md` (one or more per feature), each cross-linked to its `docs/specs/data/DATA-<id>-<slug>.md` classes and, if relevant, a `docs/specs/statemachines/SM-<id>-<slug>.md` |
| Implementation | `/skillex-implement` | code + an updated spec (`implementation_status`, trace links) |
| Test | `/skillex-test` | `docs/tests/TEST-REPORT-<id>.md` |
| Documentation | `/skillex-document` | `docs/guide/*` — user/developer-facing docs, wired into mkdocs nav |

Supporting skills:

- `/skillex-init` — scaffold `docs/`, `mkdocs.yml`, and git for a new or existing project.
- `/skillex-status` — show phase/document status at a glance.
- `/skillex-next` — look at the current state and suggest (or run) the next step.
- `/skillex-revise` — reopen an earlier document, update it, and flag any downstream documents that now need a second look.

## Conventions

Every generated document carries a small YAML frontmatter block (`status`,
`phase`, `updated`, and for specs `implementation_status` + `trace:` links
back to the feature / architecture decision it implements). See
[`references/doc-conventions.md`](references/doc-conventions.md) for the
full schema. This frontmatter is the only "state" skillex keeps — there is
no separate database or state file.

## Installation

Add this directory as a plugin marketplace entry (or symlink it into your
Claude Code plugins directory) and enable the `skillex` plugin. Then, inside
any project you want to develop with it, run:

```
/skillex-init
```

## Layout of this plugin

```
.claude-plugin/plugin.json   plugin manifest
skills/                      slash-command / model-invoked skills (one per phase + utilities)
agents/                      subagents used by the skills (research, drafting, consistency checks)
templates/                   markdown templates copied into a project's docs/ tree
workflows/                   step-by-step instructions each skill follows
references/                  shared conventions (doc frontmatter schema, questioning style)
```
