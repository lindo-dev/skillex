# Workflow: Next

Goal: look at the current state and tell the user (or, if they say so,
just go ahead and do it) what the next concrete step is. Reuses the same
scan as `status.md` — run that scan, then apply this priority order:

1. **No `docs/` at all** → suggest/run `/skillex-init`.

2. **Any document `status: needs-revision`** → surface it first, suggest
   `/skillex-revise`. This takes priority over moving forward, since
   building on a flagged document compounds the problem.

3. **`PROJECT.md` missing, or a section still a placeholder and not
   explicitly deferred** → suggest `/skillex-context`.

4. **Any of the four design docs missing or `status: draft` with empty
   sections** → suggest `/skillex-design`.

5. **A use case in `USECASES.md` has no linked spec** → suggest
   `/skillex-specify`.

6. **A spec is `status: approved` and `implementation_status:
   not-started`/`in-progress`** → suggest `/skillex-implement`, naming
   which spec.

7. **A spec is `implementation_status: implemented`** (not yet `tested`)
   → suggest `/skillex-test`, naming which spec.

8. **Everything above is clear, and at least one spec is `tested`, but
   `docs/guide/` is missing or older than the specs it should cover** →
   suggest `/skillex-document`.

9. **Nothing pending** → say so, and ask whether the user wants to add a
   new use case (back to `/skillex-design`'s use-case step) or consider
   the project done for now.

Only act automatically (run the suggested skill without waiting for
confirmation) if the user invoked `/skillex-next --auto` or equivalently
asked to "just keep going" — otherwise suggest and wait.
