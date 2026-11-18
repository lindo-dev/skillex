# Workflow: Specify

Goal: turn features into detailed, implementable specs — one or more
`docs/specs/SPEC-<id>-<slug>.md` (use cases) per feature, depending on how
many distinct behaviors it bundles, each linked to its own
`docs/specs/data/DATA-<id>-<slug>.md` class files and, where relevant, a
`docs/specs/statemachines/SM-<id>-<slug>.md` file. Every use case, data
class, and state machine gets its own file, cross-linked both ways — no
dead ends.

Requires `docs/design/FEATURES.md` to exist with at least one feature.

## Steps

1. **Pick scope.** List features from `FEATURES.md` that don't yet have a
   `Specs:` entry, or whose linked spec(s) are `status: needs-revision`.
   Ask the user which one(s) to specify now — default to "all remaining"
   if they don't narrow it down, but confirm before writing several at
   once.

2. **For each feature, decide the spec split.** If it covers one coherent
   behavior, it gets one spec. If it bundles several distinct behaviors
   (e.g. a "user management" feature bundling "register", "reset
   password", "deactivate account"), confirm the split with the user and
   give each behavior its own spec — all of them still trace back to the
   same feature.

3. **For each spec**, assign the next `SPEC-NNN` id (zero-padded, never
   reused — see `references/doc-conventions.md`), copy
   `templates/SPEC.md` to `docs/specs/SPEC-NNN-<slug>.md`, and fill in
   `trace:` with the feature's anchor plus any relevant `ARCHITECTURE.md`
   module anchor.

4. **Draft the use case** by interviewing the user the same way as other
   phases (one question at a time, challenge vagueness, confirm before
   writing): **Summary** and **Acceptance Criteria** (must be checkable —
   yes/no answerable by a test; push back on criteria that aren't), then
   the **Use Case** itself — precondition(s), steps (including
   branches/error cases), and the resulting postcondition(s).

5. **Derive the data classes.** From the use case, identify the entities it
   touches. For each one, check whether a matching `specs/data/DATA-*.md`
   already exists (grep by class name/slug) — reuse it rather than
   duplicating:
   - **Existing class**: add this spec's path to its `used_by` frontmatter
     and `## Used By` list; link it from the spec's `Data Model` section.
   - **New class**: assign the next `DATA-NNN` id, copy
     `templates/DATA-CLASS.md` to `docs/specs/data/DATA-NNN-<slug>.md`,
     interview the user for its attributes (name, constraints, data type,
     cardinality — a non-basic data type should link to another
     `DATA-*.md` or the relevant `SM-*.md` rather than repeat its shape),
     set its `used_by` to this spec, and link it from the spec's `Data
     Model` section.
   Add every class file touched to the spec's `trace:` list.

6. **Derive the state machine, if any.** Ask whether the entity/component
   this use case covers has meaningful state. If not, delete the spec's
   `State Machine` section entirely — don't leave it empty. If so, check
   for an existing matching `specs/statemachines/SM-*.md` the same way as
   step 5; reuse (update `used_by`) or create one from
   `templates/STATEMACHINE.md` with the next `SM-NNN` id, deriving the
   states and their reachability (from/to) with the user and rendering it
   as a mermaid `stateDiagram-v2` alongside the table. Link it from the
   spec's `State Machine` section and add it to the spec's `trace:` list.

   For straightforward specs, or when specifying several at once, delegate
   steps 4–6 to the `skillex-spec-writer` agent: give it the feature (and,
   if it was split, which specific behavior this spec covers), the
   relevant `ARCHITECTURE.md`/`UI.md` sections, any already-existing
   `DATA-*.md`/`SM-*.md` files worth reusing, and any answers already
   gathered. Have it produce drafts of all touched files for the user to
   react to rather than approve unseen — the confirmation step below still
   applies to agent-drafted content.

7. **Confirm with the user**, set `status: approved` on the spec and on
   every new/updated class and state-machine file (or leave `draft` if
   they want to keep iterating), bump each file's `updated`.

8. **Update `FEATURES.md`**: add the new spec's path to the feature's
   `Specs:` list.

9. **Update `mkdocs.yml`**: add the spec under `Specs > Use Cases`, and any
   new class/state-machine files under `Specs > Data Model` /
   `Specs > State Machines`.

10. **Commit** with message `docs(spec): add SPEC-NNN <name>` (one commit
    per spec, including any class/state-machine files it introduced or
    touched, so history stays traceable to a single feature/behavior).

## Resolving `needs-revision`

If a spec was flagged `needs-revision` by `/skillex-revise` (because an
upstream feature or architecture decision it traces to changed), re-open
it with the user: show them the revision note left on the spec, ask how the
upstream change affects this spec's content, update accordingly, clear the
note, and set `status` back to `approved` once confirmed.

If the spec's `implementation_status` was already `implemented` or
`tested`, and the change actually affects behavior/data/state (not just
wording), set it back to `in-progress` — the existing code no longer
necessarily matches, and `/skillex-implement` picks up
`needs-revision`/`in-progress` specs as "to adapt".

## Wrap-up

Suggest `/skillex-implement` as the next step once at least one spec is
approved.
