# Workflow: Feature

Goal: add one or more coarse-grained features to `docs/design/FEATURES.md`,
each with a name and a short summary, challenged against the goals already
recorded in `docs/context/PROJECT.md`. Follow
`references/questioning-style.md` and `references/overarching-behaviour.md`
throughout. This workflow is iterative by design — it's meant to be run
again whenever a new feature comes up, not just once.

## 1. Gather one feature

Ask the user for a feature they want the system to have. A feature is
headline-level: a short name and a one-paragraph summary — not a detailed
use case or acceptance criteria (that belongs to later phases, not yet
implemented). Ask for a concrete example of what using the feature would
look like if the summary is too abstract to picture.

Keep features at a consistent granularity with any that already exist in
`FEATURES.md` (e.g. "user management", "reporting", "contract creation" —
not "add user" and "generate monthly report" mixed in alongside "user
management"). If the new feature looks finer- or coarser-grained than the
existing set, point out the mismatch and ask whether it should be split,
merged, or kept as-is.

## 2. Challenge it against the goals

Check the feature against the **Goals** (and **Vision**) already recorded
in `PROJECT.md`. If it's not obvious which goal the feature serves, ask —
a feature that serves no stated goal is worth questioning (is it actually
needed, or could it be handled outside the system more easily?), and a
feature that actively works against a goal or constraint is worth
flagging before it's recorded.

## 3. Confirm and write

Ask its source — the user, a specific stakeholder, derived from a
particular goal — rather than assuming it's the user's own; see
`references/overarching-behaviour.md`. Summarize the feature (name,
summary, source) and let the user correct it before writing it as a new
`## FEAT-<n>: <name>` entry in `FEATURES.md` (next available number — IDs
are never reused or renumbered, see `references/doc-conventions.md`).

## 4. Loop or stop

Ask whether the user wants to add another feature. If yes, repeat from
step 1. If no, move to wrap-up.

## Wrap-up

Bump `updated` in `FEATURES.md`'s frontmatter. Set `status: approved` if
the user considers the feature list complete enough for now, or leave
`draft` if they expect to come back and add more. Commit with message
`docs(feature): add feature(s) to FEATURES.md`.

Architecture, UI/UX, and QA (the rest of Design), plus Specification,
Implementation, Test, and Documentation, are not yet implemented in
skillex. Tell the user they can run `/skillex-feature` again any time to
add more, and that further phases will be added later — don't suggest a
skill that doesn't exist.
