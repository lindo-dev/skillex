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

7. **Everything above is clear** → say so plainly: Context, Feature, and
   Design are in place, and the Specification/Implementation/Test phases
   that would come next aren't implemented in skillex yet. Mention that
   `/skillex-feature` can be run again any time to add more features.
   Don't suggest a skill that doesn't exist.

Only act automatically (run the suggested skill without waiting for
confirmation) if the user invoked `/skillex-next --auto` or equivalently
asked to "just keep going" — otherwise suggest and wait.
