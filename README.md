# skillex

A Claude Code plugin for spec-driven software development. skillex walks
you through a sequence of phases and keeps every decision in plain,
human-readable markdown. There is no hidden state: the status of the
project is whatever the markdown files in `docs/` (and `config.yaml`) say
it is, tracked in git and browsable as a static site with mkdocs.

## Why

Frameworks like GSD or BMAD automate a lot of the process but keep most of
the state in JSON/config files you're not meant to read. skillex optimizes
for the opposite: every artifact is a document a human can open, read top
to bottom, and edit by hand if they want to — the skills exist to help you
write those documents well and keep them consistent, not to hide them.

## Goals

- **Structured but iterative** — some steps are mostly settled early in
  the project, but the process is built to be revisited, not a one-way
  pipeline (see `/skillex-revise`).
- **Human-readable results** — every output is plain markdown a person
  can read top to bottom, while still being structured enough (frontmatter,
  stable anchors) for AI tooling to use it too.
- **Supportive but challenging** — skillex helps you write a good answer,
  but pushes back on vague, contradictory, or ill-considered input rather
  than transcribing it as-is (see `references/questioning-style.md` and
  `references/overarching-behaviour.md`).

## Phases

| Phase | Skill | Produces |
|---|---|---|
| Project init | `/skillex-init` | `docs/` tree, `config.yaml`, `mkdocs.yml` |
| Idea | `/skillex-idea` | Idea, Motivation, Vision, Goals in `docs/context/PROJECT.md` |
| Context | `/skillex-context` | Constraints, Stakeholders, Interfaces in `docs/context/PROJECT.md` |
| Feature | `/skillex-feature` | One or more `FEAT-*` entries in `docs/design/FEATURES.md` — repeatable, not a one-time gate |
| Design | `/skillex-design` | Architecture (`ARCHITECTURE.md`), UI/UX (`UI.md`), documentation needs (`PROJECT.md`'s Documentation section), test/QA concept (`QA.md`) |
| Specification | `/skillex-specify` | Use cases, functions, entities, and statemachines (`docs/specs/UC-*.md`/`F-*.md`/`E-*.md`/`ST-*.md`) — repeatable and partial, not a one-time or all-or-nothing gate |
| Implementation | `/skillex-implement` | Code and the automated tests `QA.md` calls for, for a user-picked subset of approved `UC-*`/`F-*` artifacts — repeatable and partial, same as Specification |
| Test | `/skillex-test` | Test cases and dated reports (`docs/tests/TC-*.md`/`TR-*.md`) verifying implemented `UC-*`/`F-*` artifacts against `QA.md`'s Test Concept and Items under QA — repeatable and partial, meant to run after every implementation iteration. Never edits `QA.md` itself |
| Release | `/skillex-release` | Dated release records (`docs/releases/REL-*.md`) bundling verified `UC-*`/`F-*` artifacts into a version, built/packaged per `ARCHITECTURE.md`'s Release & Deployment Strategy, with an optional deploy (and rollback) step gated behind the user's explicit go-ahead — repeatable and partial, same as Test |

Release is the last phase skillex currently implements. `QA.md`'s
Feature Requirements section stays a placeholder until a phase fills it
in.

Supporting skills:

- `/skillex-status` — show phase/document status at a glance.
- `/skillex-next` — look at the current state and suggest (or run) the next step.
- `/skillex-revise` — reopen an earlier document, update it, and flag any downstream documents that now need a second look.

## Conventions

Every generated document carries a small YAML frontmatter block (`id`,
`phase`, `status`, `updated`). See
[`references/doc-conventions.md`](references/doc-conventions.md) for the
full schema, and
[`references/overarching-behaviour.md`](references/overarching-behaviour.md)
for the standards-check/guidance/cross-check behaviour every interviewing
skill follows. This frontmatter is the only "state" skillex keeps — there
is no separate database or state file.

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
agents/                      subagents used by the skills (research, consistency checks)
templates/                   markdown/config templates copied into a project's docs/ tree
workflows/                   step-by-step instructions each skill follows
references/                  shared conventions (doc frontmatter schema, questioning style, overarching behaviour)
```
