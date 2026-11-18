# Document conventions

skillex keeps no hidden state. The status of a project is derived entirely
from the markdown files under `docs/`. These conventions keep that derivable
and consistent. Every skill and agent that writes or reads a skillex document
must follow this file.

## Frontmatter

Every document skillex manages opens with a YAML frontmatter block:

```yaml
---
id: PROJECT            # stable identifier, see "IDs" below
phase: context          # context | design | specification | implementation | test | documentation
status: draft           # draft | in-review | approved | needs-revision
updated: 2026-11-10     # ISO date, bump on every substantive edit
---
```

Specs (`docs/specs/SPEC-*.md`) carry two additional fields:

```yaml
implementation_status: not-started   # not-started | in-progress | implemented | tested
trace:                                # anchors this spec depends on
  - design/FEATURES.md#feat-3
  - design/ARCHITECTURE.md#module-auth
```

Test reports (`docs/tests/TEST-REPORT-*.md`) carry:

```yaml
trace:
  - specs/SPEC-003-login.md
result: pass   # pass | fail | blocked
```

Data classes (`docs/specs/data/DATA-*.md`) and state machines
(`docs/specs/statemachines/SM-*.md`) carry:

```yaml
used_by:                              # specs that reference this class/state machine
  - specs/SPEC-003-login.md
```

`used_by` is forward-pointing and purely informational, for navigation —
unlike `trace:` below it isn't searched by `/skillex-revise`'s
dependent-finder. A spec's own `trace:` list (see below) is what makes the
dependency on a class or state machine discoverable.

Do not invent new status vocab. If a value doesn't fit, it's a sign the
document is in the wrong phase, not a reason to add a new status.

## IDs and anchors

- Features: `FEAT-1`, `FEAT-2`, ... as `## FEAT-1: <name>` headings in `FEATURES.md`. The anchor is `#feat-1`.
- Architecture decisions: `## AD-1: <name>` headings in `ARCHITECTURE.md`, modules as `## module-<slug>`.
- Specs (use cases): `SPEC-001`, `SPEC-002`, ... zero-padded to 3 digits, file name `SPEC-<id>-<slug>.md`.
- Data classes: `DATA-001`, `DATA-002`, ... zero-padded to 3 digits, file name `DATA-<id>-<slug>.md` in `docs/specs/data/`.
- State machines: `SM-001`, `SM-002`, ... zero-padded to 3 digits, file name `SM-<id>-<slug>.md` in `docs/specs/statemachines/`.
- Test cases: `TC-1`, `TC-2`, ... inside `TEST.md`; test reports are named `TEST-REPORT-<spec-id>.md`.

IDs are never reused and never renumbered, even if a feature or spec is
dropped — mark it `status: dropped` instead, so trace links elsewhere never
go stale silently.

## Trace links

A `trace:` entry is a path relative to `docs/`, optionally with a `#anchor`.
Links only ever point "backward" (specs point to features/architecture/data
classes/state machines, test reports point to specs) — never forward. This
makes impact analysis a plain-text search: to find what depends on
`FEATURES.md#feat-3`, grep `docs/` for the string `FEATURES.md#feat-3`.

A spec's `trace:` list isn't limited to its feature — it also includes any
`specs/data/DATA-*.md` or `specs/statemachines/SM-*.md` files its use case
depends on, so revising a class or state machine flags every spec built on
it (see "Propagating a revision" below).

## Propagating a revision

When `/skillex-revise` changes a document:

1. Bump its `updated` date; set `status: approved` once the user confirms the new content (otherwise leave `draft`/`in-review`).
2. Search `docs/` for every file that references the revised document's path or any of its anchors.
3. For each match, set that file's `status: needs-revision` and append a one-line note under a `## Revision notes` section naming what changed upstream and why it might matter — don't try to guess the fix.
4. Never silently edit a downstream document on someone else's behalf; `needs-revision` is a flag for a human (or a later skillex skill run) to act on.

## Human readability over tooling

If a convention here ever makes a document harder to read top-to-bottom as
plain text, the convention is wrong — fix this file, don't work around it.
Frontmatter stays short; narrative content is always plain prose and
markdown, never JSON/YAML blobs embedded in the body.
