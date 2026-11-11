# Workflow: Specify

Goal: turn features into detailed, implementable specs — one or more
`docs/specs/SPEC-<id>-<slug>.md` per feature, depending on how many
distinct behaviors it bundles.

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

4. **Draft the content** — summary, acceptance criteria, behavior, data,
   open questions — by interviewing the user the same way as other phases
   (one question at a time, challenge vagueness, confirm before writing).
   For straightforward specs, or when specifying several at once, delegate
   drafting to the `skillex-spec-writer` agent: give it the feature (and,
   if it was split, which specific behavior this spec covers), the
   relevant `ARCHITECTURE.md`/`UI.md` sections, and any answers already
   gathered, and have it produce a draft for the user to react to rather
   than approve unseen — the user's confirmation step below still applies
   to agent-drafted content.

   Acceptance criteria must be checkable (yes/no answerable by a test).
   Push back on criteria that aren't.

5. **Confirm with the user**, set `status: approved` (or leave `draft` if
   they want to keep iterating), bump `updated`.

6. **Update `FEATURES.md`**: add the new spec's path to the feature's
   `Specs:` list.

7. **Update `mkdocs.yml`**: add the new spec to the `Specs` nav list.

8. **Commit** with message `docs(spec): add SPEC-NNN <name>` (one commit
   per spec, so history stays traceable to a single feature/behavior).

## Resolving `needs-revision`

If a spec was flagged `needs-revision` by `/skillex-revise` (because an
upstream feature or architecture decision it traces to changed), re-open
it with the user: show them the revision note left on the spec, ask how the
upstream change affects this spec's content, update accordingly, clear the
note, and set `status` back to `approved` once confirmed.

## Wrap-up

Suggest `/skillex-implement` as the next step once at least one spec is
approved.
