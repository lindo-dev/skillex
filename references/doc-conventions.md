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
phase: context          # context | feature | design | specification | test | release
status: draft           # draft | in-review | approved | needs-revision
updated: 2026-11-20     # ISO date, bump on every substantive edit
---
```

Do not invent new status vocab. If a value doesn't fit, it's a sign the
document is in the wrong phase, not a reason to add a new status.

`UC-<n>.md` and `F-<n>.md` carry one additional frontmatter field:

```yaml
implementation_status: not-started   # not-started | in-progress | implemented
```

See "Implementation status on specification artifacts" below for what
this tracks and how it differs from `status`.

`TC-<n>.md` carries one additional frontmatter field:

```yaml
result: not-run   # not-run | pass | fail | blocked
```

See "Test results on test case artifacts" below for what this tracks and
how it differs from `status`.

`REL-<n>.md` carries one additional frontmatter field:

```yaml
deploy_status: not-deployed   # not-deployed | deployed | rolled-back
```

See "Deployment status on release artifacts" below for what this tracks
and how it differs from `status`.

`config.yaml` isn't a markdown document and carries no frontmatter — see
`templates/config.yaml` for its shape. It tracks the project name and any
standards/best practices adopted during an interview (see
`references/overarching-behaviour.md`).

## Anchors

A document's anchors are just its markdown headings, lowercased and
hyphenated the way most renderers (and mkdocs) do it automatically — e.g.
`## Vision` in `PROJECT.md` is `context/PROJECT.md#vision`. No separate ID
scheme is needed for `PROJECT.md`.

Individually-trackable items within a document get a numbered ID instead
of relying on headings, since there can be any number of them:

- Features: `FEAT-1`, `FEAT-2`, ... as `## FEAT-1: <name> { #feat-1 }`
  headings in `FEATURES.md` (anchor `#feat-1`).
- Goals: `GOAL-1`, `GOAL-2`, ... as table rows in `PROJECT.md`'s Goals
  table.
- Constraints: `CONSTRAINT-1`, `CONSTRAINT-2`, ... as table rows in
  `PROJECT.md`'s Constraints table.
- Stakeholders: `STAKEHOLDER-1`, `STAKEHOLDER-2`, ... as table rows in
  `PROJECT.md`'s Stakeholders table.
- Interfaces: `IFACE-1`, `IFACE-2`, ... as table rows in `PROJECT.md`'s
  Up-/Downstream Systems & Interfaces table.
- Documentation deliverables: `DOC-1`, `DOC-2`, ... as table rows in
  `PROJECT.md`'s Documentation table.
- Architectural decisions: `AD-1`, `AD-2`, ... as
  `### AD-1: <name> { #ad-1 }` headings under `## Architectural Decisions`
  in `ARCHITECTURE.md` (anchor `#ad-1`).
- Building blocks/modules: `### module-<slug>: <name> { #module-<slug> }`
  headings under `## Building Blocks` in `ARCHITECTURE.md` (anchor
  `#module-<slug>`) — the slug, not a number, is the stable identifier;
  pick it once and don't rename it just to tidy up.

**Every ID heading carries its anchor explicitly** (`{ #feat-1 }`, rendered
via mkdocs' `attr_list` extension, enabled in `templates/mkdocs.yml`).
Without it, renderers derive the anchor from the whole heading —
`## FEAT-1: Audit order intake` becomes `#feat-1-audit-order-intake` — so
links to `#feat-1` land at the top of the page instead, and the anchor
would change whenever the item is renamed. The explicit anchor is always
just the lowercased ID. When writing a link, check that its target
heading has one. For a project scaffolded before this rule, add
`attr_list` to its `mkdocs.yml` and the missing anchors to its existing
ID headings. That's a formatting fix, not a content revision, so it
doesn't trigger `needs-revision` propagation.
- Items under QA: `QA-1`, `QA-2`, ... as table rows in `QA.md`'s Items
  under QA table.
- Entity attributes and statemachine states: a bare number (`1`, `2`,
  ...) as the `ID` column in each `E-<n>`/`ST-<n>` file's own Attributes/
  States table — scoped to that one file, not a project-wide scheme,
  since nothing outside the file references them.

Specification artifacts go one step further and each get their own file
under `docs/specs/`, named after their ID with no slug:

- Use cases: `docs/specs/UC-1.md`, `UC-2.md`, ...
- Functions: `docs/specs/F-1.md`, `F-2.md`, ...
- Entities: `docs/specs/E-1.md`, `E-2.md`, ...
- Statemachines: `docs/specs/ST-1.md`, `ST-2.md`, ...

Test artifacts follow the same one-file-per-ID pattern, under
`docs/tests/`:

- Test cases: `docs/tests/TC-1.md`, `TC-2.md`, ... — one per test case,
  automated or manual, each verifying a specific `UC-<n>`/`F-<n>`.
- Test reports: `docs/tests/TR-1.md`, `TR-2.md`, ... — one per
  `/skillex-test` round, a dated, point-in-time record of what was
  verified and with what result. Never edited after the fact once
  written (see "Propagating a revision" below) — a later round writes a
  new `TR-<n>`, it doesn't amend an old one.

Release artifacts follow the same pattern, under `docs/releases/`:

- Releases: `docs/releases/REL-1.md`, `REL-2.md`, ... — one per
  `/skillex-release` round, bundling a set of verified `UC-<n>`/`F-<n>`
  into a version, with its changelog, build record, and (if deployed)
  deployment record. Its `deploy_status` can change after the fact as
  the actual deployment state changes (e.g. `deployed` → `rolled-back`)
  — see "Deployment status on release artifacts" below — but its Scope
  and Changelog, once written, are a historical record like `TR-<n>`.

Features, Goals, Constraints, and every specification artifact also carry
a **Source** — see `references/overarching-behaviour.md`'s "Give
everything a unique ID and a source". Architectural decisions and Items
under QA don't: an AD's `Context`/`Decision` fields already capture the
rationale, and a QA item's Owner already covers who's responsible for
it. Stakeholders, Interfaces, and Documentation deliverables don't
either — each row is a direct, self-evident fact the user states (who a
stakeholder is, what system it integrates with, what documentation is
needed), not something that was derived from elsewhere or could carry a
different source with different weight, the way a goal or constraint
can.

IDs are never reused or renumbered, even if the item is dropped — mark it
dropped in its own entry/row/file instead (a `- **Status:** dropped —
<reason>` line for a feature, decision, or specification artifact, or
`dropped` in the Category/Owner cell for a goal/constraint/QA item, with
the reason alongside it), so references elsewhere never go stale
silently.

Release is the last phase skillex currently implements — there's no
further phase these conventions need to anticipate.

## Implementation status on specification artifacts

`UC-<n>.md` and `F-<n>.md` each carry a frontmatter `implementation_status`
(`not-started` | `in-progress` | `implemented`), set by `/skillex-implement`,
and an **Implementation** body section (Tests/Notes) it fills in
alongside that field. `implementation_status` is deliberately separate
from the file's frontmatter `status`: `status` tracks whether the
*specification* is settled (draft/in-review/approved/needs-revision);
`implementation_status` tracks whether *code* exists for it. A use case
can be `status: approved` and `implementation_status: not-started` at the
same time — that's the normal, expected state for anything not yet
picked for an iteration, not a contradiction. Don't fold one into the
other or invent a combined status value.

Entities (`E-<n>`) and statemachines (`ST-<n>`) don't get their own
`implementation_status` — they're realized as part of whichever
`UC-<n>`/`F-<n>` implements them, so tracking it there is enough.

## Test results on test case artifacts

`TC-<n>.md` carries a frontmatter `result` (`not-run` | `pass` | `fail` |
`blocked`), set by `/skillex-test` once the test case is actually
executed (automated run, or a manual step walked through with the
user). `result` is deliberately separate from the file's frontmatter
`status`: `status` tracks whether the *test case's definition* is settled
(draft/in-review/approved/needs-revision — e.g. its Preconditions/Steps/
Expected Result); `result` tracks what happened the *last time it ran*. A
test case can be `status: approved` and `result: not-run` at the same
time (defined, not yet executed this round) — that's expected, not a
contradiction. `/skillex-test` never silently records a `pass` it didn't
actually observe (run the command, or get the user's confirmation for a
manual step) — a deferred manual case stays `not-run`, reported plainly as
such.

`QA.md` itself is never edited by `/skillex-test` — it's the fixed
quality contract Design produced. Results live in `TC-<n>` files and the
`TR-<n>` report, not in `QA.md`.

## Deployment status on release artifacts

`REL-<n>.md` carries a frontmatter `deploy_status` (`not-deployed` |
`deployed` | `rolled-back`), set by `/skillex-release`. `deploy_status`
is deliberately separate from the file's frontmatter `status`: `status`
tracks whether the *release record itself* is settled (draft/in-review/
approved/needs-revision — its Scope, Changelog, Build section);
`deploy_status` tracks what's actually true of the running system right
now. A release can be `status: approved` and `deploy_status:
not-deployed` at the same time — built and recorded, but the user chose
not to deploy it yet, which is a valid outcome of `/skillex-release`, not
an incomplete one. Unlike `implementation_status`/`result`,
`deploy_status` is not a trustworthiness flag on a past result — it's a
live fact that can legitimately change after the record was written
(`deployed` → `rolled-back` if the release is later rolled back), and
`/skillex-release` updates it in place when that happens rather than
writing a new `REL-<n>` for the same release. `/skillex-release` never
records `deployed` without having actually run the deployment (or the
user confirming they did) — a built-but-undeployed release stays
`not-deployed`, reported plainly as such.

Only a `UC-<n>`/`F-<n>` verified by `/skillex-test` (see "Test results on
test case artifacts" above) is eligible for a release's Scope —
`/skillex-release` doesn't ship something `/skillex-test` hasn't signed
off on.

## Propagating a revision

When `/skillex-revise` changes a document:

1. Bump its `updated` date; set `status: approved` once the user confirms the new content (otherwise leave `draft`/`in-review`).
2. Search `docs/` for every file that references the revised document's path or any of its anchors.
3. For each match, set that file's `status: needs-revision` and append a one-line note under a `## Revision notes` section naming what changed upstream and why it might matter — don't try to guess the fix.
4. Never silently edit a downstream document on someone else's behalf; `needs-revision` is a flag for a human (or a later skillex skill run) to act on.
5. If the flagged file is a `UC-<n>`/`F-<n>` with `implementation_status: implemented`, say so explicitly in the revision note (e.g. "already implemented in `src/...` — code may need to change too") and downgrade `implementation_status` to `in-progress` — this is bookkeeping about implementation state, not an edit to the spec's content, so it doesn't conflict with point 4. Leave `not-started`/`in-progress` as they are; there's nothing finished to flag as newly stale.
6. If the flagged file is a `TC-<n>` with `result: pass`, say so in the note (e.g. "verifies UC-<n>, which just changed — this result can no longer be trusted") and downgrade `result` to `not-run` — same bookkeeping rationale as point 5. Leave `not-run`/`fail`/`blocked` as they are; there's no trustworthy result to invalidate.
7. If the flagged file is a `REL-<n>`, say so in the note (e.g. "includes UC-<n>, which just changed since this release shipped — a follow-up release may be needed") but leave `deploy_status` untouched — it's a historical fact about what's actually running, not a trust flag on a result, so there's nothing to downgrade. A human decides whether that warrants a new release or a rollback.

`FEATURES.md` is a dependent of `PROJECT.md` (each feature is checked
against its Goals/Vision). `ARCHITECTURE.md`, `UI.md`, and `QA.md` are
dependents of both `PROJECT.md` and `FEATURES.md`. Every file under
`docs/specs/` is a dependent of `FEATURES.md` (via its `Feature:` field)
and, for use cases/functions, of whichever `E-<n>`/`ST-<n>` files it
references. Every `TC-<n>` under `docs/tests/` is a dependent of the
`UC-<n>`/`F-<n>` it verifies (via its `Verifies:` field). Every `REL-<n>`
under `docs/releases/` is a dependent of every `UC-<n>`/`F-<n>` in its
Scope. `TR-<n>` reports are the one exception: they're a dated record of
a past round, never revised in place — don't flag a `TR-<n>`
`needs-revision`; a later `/skillex-test` round simply writes a new one.
`QA.md`'s Feature Requirements section stays an empty placeholder — no
implemented phase fills it in yet, so finding nothing to flag there is
expected, not a bug in the search.

## Human readability over tooling

If a convention here ever makes a document harder to read top-to-bottom as
plain text, the convention is wrong — fix this file, don't work around it.
Frontmatter stays short; narrative content is always plain prose and
markdown, never JSON/YAML blobs embedded in the body.
