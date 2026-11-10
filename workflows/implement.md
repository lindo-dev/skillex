# Workflow: Implement

Goal: implement an approved spec's acceptance criteria as working code,
keeping the spec's `implementation_status` honest.

## Steps

1. **Pick a spec.** List specs with `status: approved` and
   `implementation_status: not-started` or `in-progress`. Ask the user
   which to implement now if more than one qualifies.

2. **Set `implementation_status: in-progress`** on the spec before
   starting, commit that alone (`docs(spec): start SPEC-NNN`), so the doc
   reflects reality even if implementation spans multiple sessions.

3. **Implement.** Write the code the spec's Behavior/Data sections
   describe, satisfying every Acceptance Criteria item. Follow this
   project's own code conventions (languages, style, structure) — skillex
   governs the docs, not the code style; don't impose structure the spec
   didn't ask for. If something in the spec turns out to be ambiguous or
   wrong once you're implementing it, stop and raise it with the user
   rather than silently deciding — update the spec (via a quick
   `/skillex-revise`-style edit) before continuing, so the doc stays the
   source of truth.

4. **Check off** each Acceptance Criteria item in the spec as it's
   satisfied (`- [x]`), so the spec itself shows implementation progress
   without a separate tracker.

5. **Once every criterion is checked**, set
   `implementation_status: implemented` and bump `updated`.

6. **Commit** the code and the spec update together, message
   `feat: implement SPEC-NNN <name>` (or split code/doc commits if the
   project's conventions call for that — ask if unclear).

## Wrap-up

Suggest `/skillex-test` as the next step for this spec.
