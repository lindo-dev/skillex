# Workflow: Implement

Goal: implement one or more approved specs' (use cases') acceptance
criteria as working code, keeping each spec's `implementation_status`
honest, and leave the project in a state that builds and passes its
existing tests.

## Steps

1. **Pick scope.** List use cases (specs) that qualify, split into:
   - **New**: `status: approved`, `implementation_status: not-started`.
   - **To adapt**: `implementation_status: in-progress` (unfinished), or
     `implemented`/`tested` but now `status: needs-revision` (upstream
     changed — see its `## Revision notes`), or whose linked
     `DATA-*.md`/`SM-*.md` changed since it was last implemented.

   Let the user select one or more to work on now — don't force
   one-at-a-time if they want to batch several.

2. **For each selected spec, draft an implementation plan** before writing
   any code: which files/modules to add or change, how the spec's Use
   Case/Data Model/State Machine map to code constructs, how it fits the
   existing codebase and architecture (`ARCHITECTURE.md`'s modules/stack),
   and the order of work if several specs are in scope. Present the plan
   and get the user's go-ahead before touching code — don't start writing
   on an unapproved plan.

3. **Set `implementation_status: in-progress`** on each spec once its plan
   is approved, commit that alone (`docs(spec): start SPEC-NNN`), so the
   doc reflects reality even if implementation spans multiple sessions.

4. **Execute the plan.** Write the code satisfying every Acceptance
   Criteria item. Follow this project's own code conventions (languages,
   style, structure) — skillex governs the docs, not the code style;
   don't impose structure the spec didn't ask for. If something in the
   spec turns out to be ambiguous or wrong once you're implementing it,
   stop and raise it with the user rather than silently deciding — update
   the spec (via a quick `/skillex-revise`-style edit) before continuing,
   so the doc stays the source of truth.

5. **Check off** each Acceptance Criteria item in the spec as it's
   satisfied (`- [x]`), so the spec itself shows implementation progress
   without a separate tracker.

6. **Verify it builds and existing tests pass.** Run the project's own
   build system and test suite (infer the commands from the project —
   `package.json` scripts, a `Makefile`, etc. — and ask if they aren't
   obvious). A failing build or a newly broken test blocks marking the
   spec `implemented`: fix it, or stop and raise it with the user if the
   fix isn't yours to make. This checks for regressions and buildability
   only — verifying the spec's own acceptance criteria/test cases is
   `/skillex-test`'s job, not this step's.

7. **Once every criterion is checked and the build/tests are green**, set
   `implementation_status: implemented` and bump `updated`.

8. **Commit** the code and the spec update together, message
   `feat: implement SPEC-NNN <name>` (or split code/doc commits if the
   project's conventions call for that — ask if unclear). One commit per
   spec if several were batched, so history stays traceable.

## Wrap-up

Suggest `/skillex-test` as the next step for each implemented spec.
