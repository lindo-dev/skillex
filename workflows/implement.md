# Workflow: Implement

Goal: let the user pick one or more `UC-<n>`/`F-<n>` artifacts to build in
this iteration, then actually build them — code and the automated tests
`QA.md`'s Test Concept calls for — honoring `ARCHITECTURE.md`, `UI.md`,
`PROJECT.md`'s Constraints/Interfaces, and the entities/statemachines
involved, keeping each artifact's `implementation_status` honest along
the way. Follow `references/questioning-style.md` and
`references/overarching-behaviour.md` throughout. Like Feature and
Specification, this is iterative and partial by design: pick whatever
subset the user wants right now, not the whole backlog.

## 1. Scope this iteration

Scan `docs/specs/` for `UC-<n>`/`F-<n>` files and split what's eligible
into two buckets:

- **New** — `status: approved`, `implementation_status: not-started`.
- **To adapt** — `implementation_status: in-progress` (started but not
  finished, possibly in an earlier session), or `implementation_status:
  implemented` with `status: needs-revision` (the spec changed since it
  was built — see its `## Revision notes`; `/skillex-revise`'s propagation
  already downgrades these to `in-progress` when this happens, see
  `references/doc-conventions.md`).

Present both buckets grouped by `FEAT-<n>` (`AskUserQuestion`,
multi-select) and let the user pick which one(s) to work on now — one use
case is a valid scope, so is a whole feature's worth, so is mixing new
work with an adaptation. If the user names a feature instead of specific
artifacts, expand it to that feature's eligible use cases/functions and
let them narrow it down.

Exclude, and say why, anything `status: draft`/`in-review`, or
`needs-revision` with `implementation_status: not-started` (nothing built
yet, so there's nothing to adapt — just outdated to fix via
`/skillex-specify`/`/skillex-revise` first).

If nothing is eligible, say so plainly and point to `/skillex-specify`
(nothing approved yet) or `/skillex-revise` (everything approved is
flagged).

## 2. Gather context

Read everything the selected scope touches before planning anything:

- `PROJECT.md` — Constraints (non-negotiable, may rule out approaches),
  Interfaces (if a selected item talks to a listed up-/downstream system,
  account for it — a real call, or a clearly-noted stub if the real
  integration isn't feasible yet).
- `ARCHITECTURE.md` — Technology & Frameworks (the stack to build in),
  Building Blocks (which `module-<slug>` each selected item belongs to;
  if none fits, this becomes part of the plan in step 3), Release &
  Deployment Strategy, and any relevant `AD-<n>`.
- `UI.md` — Principles, Style, Default Behaviours, and the matching Key
  Flow, for anything user-facing.
- `QA.md`'s Test Concept — which test levels apply, who writes them, and
  whether they're automated.
- The `FEAT-<n>` each selected item belongs to, and every `E-<n>`/`ST-<n>`
  it references.

If `ARCHITECTURE.md`'s Technology & Frameworks or Building Blocks are
still placeholders, stop and suggest `/skillex-design` first — there's no
stack or structure to build against yet.

## 3. Plan and get a go-ahead

For each selected artifact (or a shared plan for several that clearly
belong together, e.g. the same module), draft a concrete implementation
plan before writing any code: files to add or change, how the
Preconditions/Main Scenario/Alternative Scenarios/Postconditions (or
Description, for a function) map to code, which `module-<slug>` it lives
in (proposing a new one or an extension if step 2 found no fit — don't
invent architecture silently), and the order of work if several
artifacts are in scope. If a codebase
already exists, follow its conventions; if this is the first
implementation work in the project, the plan includes bootstrapping the
chosen stack.

Present the plan and get the user's go-ahead before touching code.

## 4. Mark it started

Once a plan is approved, set that artifact's `implementation_status:
in-progress` and commit that alone (`docs(implement): start UC-<n>`) —
this keeps the record honest even if the work spans multiple sessions,
rather than only updating state once everything is finished.

## 5. Implement

For each selected artifact:

- Write the code for its Main Scenario/Alternative Scenarios/Description,
  covering the Entities Used and any State Changes against the
  referenced `ST-<n>`. Create the entity in code too if it doesn't exist
  yet — don't implement behavior against data that isn't there.
- Respect `PROJECT.md`'s Constraints and, for anything user-facing,
  `UI.md`'s Style/Default Behaviours.
- Write the automated tests `QA.md`'s Test Concept calls for at a level
  that applies to this work, where "Written by" is the AI/developer and
  "Automated?" is yes. For a level marked manual, or written by someone
  else, note in the artifact's Implementation section what still needs
  manual testing instead of silently skipping it.
- If something in the spec turns out to be ambiguous or wrong once
  you're actually implementing it, stop and raise it with the user rather
  than silently deciding — fix the spec (a quick, scoped
  `/skillex-revise`-style edit) before continuing, so the doc stays the
  source of truth.

## 6. Verify

Run the project's build/test commands (infer from the project —
`package.json` scripts, a `Makefile`, etc. — ask if they aren't obvious)
and report pass/fail. A failing build or a newly broken test blocks
marking the artifact `implemented`: fix it, or stop and raise it with the
user if the fix isn't yours to make. This checks for regressions and
buildability only — verifying the spec's own correctness in depth is
`/skillex-test`'s job, not this step's. If there's nothing to run yet
(first iteration, no test runner configured), say so plainly instead of
claiming verification happened.

## 7. Record and commit

Once an artifact's code is written and the build/tests are green, set its
`implementation_status: implemented` (or leave `in-progress` if only
partially covered this round — not everything has to finish in one
iteration) and fill in its **Implementation** section: `Tests` and
`Notes` (deviations, open follow-ups, manual-test callouts from step 5).
Bump `updated`. Leave `status` itself as-is — it's still about the
specification, not the code (see `references/doc-conventions.md`).

Commit the code and the updated spec file together, message
`feat(implement): implement UC-<n> <name>` (one commit per artifact if
several were batched, so history stays traceable — adjust to the
project's own commit conventions if they call for something else).

Check `PROJECT.md`'s Documentation table: if a row's scope is touched by
what was just built, ask whether to draft/update it now or defer — don't
write documentation unasked for a row the user wants to leave for later.

## 8. Loop or stop

Ask whether the user wants to implement another batch now. If yes, repeat
from step 1. If no, move to wrap-up.

## Wrap-up

Suggest `/skillex-test` to verify what was just implemented against
`QA.md`'s Test Concept and Items under QA. Also mention `/skillex-implement`
again for the next batch, or `/skillex-specify` if more needs specifying
first.
