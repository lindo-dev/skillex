# Document conventions

skillex keeps no hidden state. The status of a project is derived entirely
from the markdown files under `docs/` and `config.yaml` at the project
root. These conventions keep that derivable and consistent. Every skill
and agent that writes or reads a skillex document must follow this file.

## Frontmatter

Every document skillex manages opens with a YAML frontmatter block:

```yaml
---
id: PROJECT            # stable identifier, matching the file name
phase: context          # context | feature | design (further phase values are added as later phases are implemented)
status: draft           # draft | in-review | approved | needs-revision
updated: 2026-11-20     # ISO date, bump on every substantive edit
---
```

Do not invent new status vocab. If a value doesn't fit, it's a sign the
document is in the wrong phase, not a reason to add a new status.

`config.yaml` isn't a markdown document and carries no frontmatter — see
`templates/config.yaml` for its shape. It tracks the project name and any
standards/best practices adopted during an interview (see
`references/overarching-behaviour.md`).

## Anchors

A document's anchors are just its markdown headings, lowercased and
hyphenated the way most renderers (and mkdocs) do it automatically — e.g.
`## Vision` in `PROJECT.md` is `context/PROJECT.md#vision`. No separate ID
scheme is needed for `PROJECT.md`.

Features use a numbered ID instead, since they're individual entries
within one document rather than fixed sections: `FEAT-1`, `FEAT-2`, ... as
`## FEAT-1: <name>` headings in `FEATURES.md` (anchor `#feat-1`). IDs are
never reused or renumbered, even if a feature is dropped — mark it
`status: dropped` in its own entry instead (as a line under the feature,
e.g. `- **Status:** dropped — <reason>`), so references elsewhere never go
stale silently.

Further ID/anchor conventions (for architecture decisions, specs, etc.)
will be defined once the phases that produce them are implemented — don't
invent them ahead of that.

## Propagating a revision

When `/skillex-revise` changes a document:

1. Bump its `updated` date; set `status: approved` once the user confirms the new content (otherwise leave `draft`/`in-review`).
2. Search `docs/` for every file that references the revised document's path or any of its anchors.
3. For each match, set that file's `status: needs-revision` and append a one-line note under a `## Revision notes` section naming what changed upstream and why it might matter — don't try to guess the fix.
4. Never silently edit a downstream document on someone else's behalf; `needs-revision` is a flag for a human (or a later skillex skill run) to act on.

`FEATURES.md` is a real dependent of `PROJECT.md` (each feature is checked
against its Goals/Vision). `ARCHITECTURE.md`, `UI.md`, and `QA.md` remain
empty placeholders until their own phase is implemented — finding nothing
to flag there is expected, not a bug in the search.

## Human readability over tooling

If a convention here ever makes a document harder to read top-to-bottom as
plain text, the convention is wrong — fix this file, don't work around it.
Frontmatter stays short; narrative content is always plain prose and
markdown, never JSON/YAML blobs embedded in the body.
