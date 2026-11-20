# Workflow: Next

Goal: look at the current state and tell the user (or, if they say so,
just go ahead and do it) what the next concrete step is. Reuses the same
scan as `status.md`, then applies this priority order:

1. **No `docs/` at all** → suggest/run `/skillex-init`.

2. **Any document `status: needs-revision`** → surface it first, suggest
   `/skillex-revise`. This takes priority over moving forward, since
   building on a flagged document compounds the problem.

3. **`PROJECT.md` missing, or its Idea/Vision/Goals sections still
   placeholders and not explicitly deferred** → suggest `/skillex-idea`.

4. **`PROJECT.md`'s Constraints/Stakeholders/Interfaces sections still
   placeholders and not explicitly deferred** → suggest `/skillex-context`.

5. **`FEATURES.md` has no `FEAT-*` entries yet** → suggest
   `/skillex-feature`.

6. **`ARCHITECTURE.md`, `UI.md`, `PROJECT.md`'s Documentation section, or
   `QA.md`'s Test/Verification Concept sections are missing or still
   placeholders and not explicitly deferred** → suggest `/skillex-design`.

7. **No file exists under `docs/specs/` yet** → suggest `/skillex-specify`,
   naming a `FEAT-<n>` with no linked use case as a starting point. This
   isn't a completeness gate — Specification is explicitly partial, so
   don't hold this priority for every feature to have one, just get the
   first artifact started.

8. **Everything above is clear** → say so plainly: Context, Feature,
   Design, and at least one specification artifact are in place, and the
   Implementation/Test phases that would come next aren't implemented in
   skillex yet. Mention that `/skillex-feature` and `/skillex-specify` can
   both be run again any time to add more. Don't suggest a skill that
   doesn't exist.

Only act automatically (run the suggested skill without waiting for
confirmation) if the user invoked `/skillex-next --auto` or equivalently
asked to "just keep going" — otherwise suggest and wait.
