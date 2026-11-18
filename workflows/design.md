# Workflow: Design

Goal: produce `docs/design/FEATURES.md`, `ARCHITECTURE.md`, `UI.md`, and
`TEST-STRATEGY.md`. Requires `docs/context/PROJECT.md` to have at least a
Vision and Goals filled in — if it doesn't, stop and point the user at
`/skillex-context` first.

Work through the four sub-steps in order; each builds on the previous one.
Follow `references/questioning-style.md`.

## 1. Feature design

Ask the user for the required features of the system: a headline/title
and a short description each. It doesn't have to be the complete set up
front — this step can be run again later to add, edit, or drop features.
Derive candidates from PROJECT.md's goals and stakeholders as a starting
list to react to, rather than an empty prompt — but confirm each one with
the user, don't write anything they haven't agreed to.

It's important that features share the same granularity — e.g. user
management, reporting, contract creation, recipe management, not "log in"
sitting next to "entire billing subsystem". A feature can bundle several
distinct use cases/behaviors; that's expected, and gets split out into
separate specs later. Challenge a feature if it doesn't look necessary to
reach a stated goal, or if it would be handled more easily outside the
system entirely.

Capture a one-paragraph **Summary** per feature, headline level only, per
`templates/FEATURES.md`. Explicitly resist the pull to write detailed
behavior/acceptance criteria here; that's the Specification phase's job.
If the user starts dictating detailed flow logic, note it's good input for
later and keep the feature entry at summary level.

Assign each feature the next `FEAT-n` id in sequence.

## 2. Architecture design

Ask about architectural decisions and constraints the user already has in
mind (e.g. layered architecture, "everything encrypted"), given
PROJECT.md's constraints (technical, budget, time) and the features just
defined. If the user wants help, check the other documents for signals
that a constraint/decision is missing. Challenge whether each one is
genuinely fixed or actually negotiable, and whether it fits what the other
documents already say.

For each significant decision, record an `AD-n` entry (context, decision,
consequences) — reserve this for decisions that were actually debatable;
don't manufacture an AD entry for something with one obvious choice.

Then ask for preferred technical solutions — framework, programming
language, other major platform choices. If the user doesn't have a
preference, or some obvious choices are missing, research options (your
own knowledge for common cases, the `skillex-researcher` agent for a less
familiar stack or domain) and suggest candidates with their tradeoffs —
present it as a decision to confirm, not a fait accompli.

Define the major modules and their responsibilities/boundaries (`module-*`
anchors) at a level that lets specs later say which module a feature
belongs to.

## 3. UI/UX design

Ask about UI/UX constraints and guidelines: platform(s), accessibility
target, branding/design-system to reuse, tone, and the UI's general
behavior (e.g. responsiveness, navigation patterns, how errors/feedback
are shown). This phase defines constraints the Implementation phase must
honor — it is not a substitute for actual mockups if the project needs
them; say so if the user starts asking for pixel-level design.

Check what the user gives you against `ARCHITECTURE.md`'s decisions and
constraints — flag anything that conflicts (e.g. a guideline assuming a
capability the architecture doesn't provide) rather than writing it down
silently.

For features where the UI matters, capture the flow at a step-list level
(screens/states the user moves through), linked back to the `FEAT-n` id.

## 4. Test design

Ask what test levels apply (unit, integration, e2e, manual exploratory,
performance, security, ...) — use `ARCHITECTURE.md`'s stack to suggest
sensible defaults for the chosen technology rather than asking from a
blank slate.

For each level, ask the user's test concept along two separate axes: who
or what **writes** the tests (hand-written vs. generated/scaffolded) and
who or what **runs** them (automated in CI/locally vs. a real person
walking through manual/exploratory steps) — these don't have to match (a
hand-written test can still run automatically, and vice versa). Record
both in `TEST-STRATEGY.md`'s table rather than collapsing them into a
single "owner".

For each feature, define at least one headline `TC-n` test case tracing to
it (`verifies: design/FEATURES.md#feat-n`). Detailed steps/assertions are
written later, against the finished spec, during the Test phase.

## Wrap-up

Set each document's `status` (`approved` once the user has confirmed it,
`draft` otherwise) and `updated` date. Commit with message
`docs(design): define features, architecture, UI/UX and test strategy`
(or split per sub-step if the user wants to review/commit incrementally —
ask which they prefer before starting).

Update `mkdocs.yml`'s nav if any extra pages were added beyond the
template's four.

Suggest `/skillex-specify` as the next step.
