# Workflow: Specify

Goal: turn use cases into detailed, implementable specs — one
`docs/specs/SPEC-<id>-<slug>.md` per use case.

Requires `docs/design/USECASES.md` to exist with at least one use case.

## Steps

1. **Pick scope.** List use cases from `USECASES.md` that don't yet have a
   `Spec:` link, or whose linked spec is `status: needs-revision`. Ask the
   user which one(s) to specify now — default to "all remaining" if they
   don't narrow it down, but confirm before writing several at once.

2. **For each use case**, assign the next `SPEC-NNN` id (zero-padded, never
   reused — see `references/doc-conventions.md`), copy
   `templates/SPEC.md` to `docs/specs/SPEC-NNN-<slug>.md`, and fill in
   `trace:` with the use case's anchor plus any relevant `ARCHITECTURE.md`
   module anchor.

3. **Draft the content** — summary, acceptance criteria, behavior, data,
   open questions — by interviewing the user the same way as other phases
   (one question at a time, challenge vagueness, confirm before writing).
   For straightforward specs, or when specifying several use cases at
   once, delegate drafting to the `skillex-spec-writer` agent: give it the
   use case, the relevant `ARCHITECTURE.md`/`UI.md` sections, and any
   answers already gathered, and have it produce a draft for the user to
   react to rather than approve unseen — the user's confirmation step
   below still applies to agent-drafted content.

   Acceptance criteria must be checkable (yes/no answerable by a test).
   Push back on criteria that aren't.

4. **Confirm with the user**, set `status: approved` (or leave `draft` if
   they want to keep iterating), bump `updated`.

5. **Update `USECASES.md`**: fill in the use case's `Spec:` field with the
   new file's path.

6. **Update `mkdocs.yml`**: add the new spec to the `Specs` nav list.

7. **Commit** with message `docs(spec): add SPEC-NNN <name>` (one commit
   per spec, so history stays traceable to a single use case).

## Resolving `needs-revision`

If a spec was flagged `needs-revision` by `/skillex-revise` (because an
upstream use case or architecture decision it traces to changed), re-open
it with the user: show them the revision note left on the spec, ask how the
upstream change affects this spec's content, update accordingly, clear the
note, and set `status` back to `approved` once confirmed.

## Wrap-up

Suggest `/skillex-implement` as the next step once at least one spec is
approved.
