# Workflow: Specify

Goal: refine features into use cases, entities, statemachines, and
functions — the four specification artifact types — each as its own file
under `docs/specs/`, cross-checked against each other and against
`FEATURES.md`/`PROJECT.md`. Follow `references/questioning-style.md` and
`references/overarching-behaviour.md` throughout. This workflow is
iterative and partial by design: run it for one use case, one feature, or
the whole system, whatever the user wants right now — it's not required
to cover a feature completely before moving on.

## 1. Scope this round

Ask what the user wants to specify right now: a use case, a function, an
entity, or a statemachine. If they name a feature instead of a specific
artifact, ask which use case(s) of that feature to start with — one at a
time is fine.

## 2. Gather the artifact

**Use case** — ask for the main scenario (the steps an actor takes when
nothing goes off the happy path), any alternative scenarios that branch
off it (and where each one rejoins or ends), the preconditions, and the
postconditions. Which `FEAT-<n>` does it belong to? Ask which entities it
reads or writes, and whether any of those changes are a state transition.

**Function** — ask what triggers it (a scheduled batch, an event
listener, called from a use case), then the same shape of questions as a
use case: the main scenario, any alternative scenarios branching off it,
the preconditions, and the postconditions. Which `FEAT-<n>` does it
belong to? Same entity/state-change questions as a use case too.

**Entity** — ask for its attributes: name, type, constraints (length,
min/max, ...), cardinality. Ask whether it has state that changes over
its lifetime — if so, it needs a statemachine (existing or new).

**Statemachine** — ask for its states and the transitions between them
(which states each one is reachable from/to).

Whichever type, ask for a concrete example if the description stays
abstract, and ask the item's **source** (see
`references/overarching-behaviour.md`).

## 3. Cross-check

Verify the new artifact against what already exists:

- Any data a use case or function reads or writes must be represented in
  an entity — if it isn't, offer to create or extend one (ask first,
  don't invent attributes unasked).
- Any state or state change a use case or function causes must be
  represented in a statemachine — if it isn't, offer to create or extend
  one.
- An entity that has state references the statemachine governing it.

Also check the use case/function against the feature it belongs to (does
it match the feature's summary in `FEATURES.md`?) and against
`PROJECT.md`'s Goals/Constraints — the same cross-check instinct as
earlier phases.

## 4. Confirm and write

Summarize what's about to be written and let the user correct it before
writing. Assign the next available ID for the artifact type (`UC-<n>`,
`F-<n>`, `E-<n>`, `ST-<n>` — IDs are never reused or renumbered, see
`references/doc-conventions.md`) and create `docs/specs/<ID>.md` from the
matching template (`templates/UC.md`, `F.md`, `E.md`, `ST.md`). Add the
new file to `mkdocs.yml`'s nav under its matching Specs subsection.

## 5. Loop or stop

Ask whether the user wants to specify another artifact now. If yes,
repeat from step 1. If no, move to wrap-up.

## Wrap-up

Bump `updated` on every file touched this round. Set `status: approved`
per file once the user confirms it, or leave `draft` if they expect to
revise it further. Commit with message `docs(specify): add specification
artifact(s)`.

Suggest `/skillex-implement` once at least one `UC-<n>`/`F-<n>` is
`status: approved` — that's enough to start an implementation iteration.
Also tell the user they can run `/skillex-specify` again any time to
specify more.
