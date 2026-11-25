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

6. **`ARCHITECTURE.md` (including its Release & Deployment Strategy),
   `UI.md`, `PROJECT.md`'s Documentation section, or `QA.md`'s Test/
   Verification Concept sections are missing or still placeholders and
   not explicitly deferred** → suggest `/skillex-design`.

7. **No file exists under `docs/specs/` yet** → suggest `/skillex-specify`,
   naming a `FEAT-<n>` with no linked use case as a starting point. This
   isn't a completeness gate — Specification is explicitly partial, so
   don't hold this priority for every feature to have one, just get the
   first artifact started.

8. **Any `UC-<n>`/`F-<n>` is eligible for `/skillex-implement`** — either
   `status: approved` with `implementation_status: not-started`, or
   flagged for adaptation (see `workflows/implement.md`'s step 1 and
   `references/doc-conventions.md`) — → suggest `/skillex-implement`,
   naming the eligible artifact(s). This isn't a completeness gate
   either — a single eligible artifact is enough to start an iteration.

9. **Any `UC-<n>`/`F-<n>` is `implementation_status: implemented` but
   unverified** — no `TC-<n>` verifies it with `result: pass`, or every
   one that does is flagged `needs-revision` (see `workflows/test.md`'s
   step 1) → suggest `/skillex-test`, naming the unverified artifact(s).
   Same as step 8, a single eligible artifact is enough to start a round.

10. **Any `UC-<n>`/`F-<n>` is verified but not yet covered by a
    still-current `REL-<n>`** (see `workflows/release.md`'s step 1) →
    suggest `/skillex-release`, naming the eligible artifact(s). Same as
    steps 8–9, a single eligible artifact is enough to start a release.

11. **Everything above is clear** → say so plainly: Context through
    Release are all in motion, and Release is the last phase skillex
    currently implements. Mention that `/skillex-feature`,
    `/skillex-specify`, `/skillex-implement`, `/skillex-test`, and
    `/skillex-release` can all be run again any time to add more.

Only act automatically (run the suggested skill without waiting for
confirmation) if the user invoked `/skillex-next --auto` or equivalently
asked to "just keep going" — otherwise suggest and wait. This never
extends to `/skillex-release`'s deploy/rollback steps: even under
`--auto`, reaching those still requires the user's explicit, specific
go-ahead (see `workflows/release.md`) — stop there and wait rather than
treating it as another step to run through.
