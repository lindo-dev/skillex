# Workflow: Design

Goal: produce `docs/design/USECASES.md`, `ARCHITECTURE.md`, `UI.md`, and
`TEST-STRATEGY.md`. Requires `docs/context/PROJECT.md` to have at least a
Vision and Goals filled in — if it doesn't, stop and point the user at
`/skillex-context` first.

Work through the four sub-steps in order; each builds on the previous one.
Follow `references/questioning-style.md`.

## 1. Use-Case design

Ask the user to describe, at headline level, what the system lets its
actors do. Derive candidate use cases from PROJECT.md's goals and
stakeholders as a starting list to react to, rather than an empty prompt —
but confirm each one with the user, don't write anything they haven't
agreed to.

For each use case, capture: actor, trigger, and a one-paragraph summary —
headline level only, per `templates/USECASES.md`. Explicitly resist the pull
to write detailed behavior/acceptance criteria here; that's the
Specification phase's job. If the user starts dictating detailed flow
logic, note it's good input for later and keep the use case entry at
summary level.

Assign each use case the next `UC-n` id in sequence.

## 2. Architecture design

Ask about technology/framework preferences or constraints the user already
has, then propose a stack given PROJECT.md's constraints (technical,
budget, time) and the use cases just defined. Present it as a decision to
confirm, with the key tradeoffs named, not a fait accompli.

For each significant decision, record an `AD-n` entry (context, decision,
consequences) — reserve this for decisions that were actually debatable;
don't manufacture an AD entry for something with one obvious choice.

Define the major modules and their responsibilities/boundaries (`module-*`
anchors) at a level that lets specs later say which module a feature
belongs to.

## 3. UI/UX design

Ask about UI/UX constraints and guidelines: platform(s), accessibility
target, branding/design-system to reuse, tone. This phase defines
constraints the Implementation phase must honor — it is not a substitute
for actual mockups if the project needs them; say so if the user starts
asking for pixel-level design.

For use cases where the UI matters, capture the flow at a step-list level
(screens/states the user moves through), linked back to the `UC-n` id.

## 4. Test design

Ask what test levels apply (unit, integration, e2e, manual exploratory,
performance, security, ...) and what tooling/ownership applies to each —
use `ARCHITECTURE.md`'s stack to suggest sensible defaults for the chosen
technology rather than asking from a blank slate.

For each use case, define at least one headline `TC-n` test case tracing to
it (`verifies: design/USECASES.md#uc-n`). Detailed steps/assertions are
written later, against the finished spec, during the Test phase.

## Wrap-up

Set each document's `status` (`approved` once the user has confirmed it,
`draft` otherwise) and `updated` date. Commit with message
`docs(design): define use cases, architecture, UI/UX and test strategy`
(or split per sub-step if the user wants to review/commit incrementally —
ask which they prefer before starting).

Update `mkdocs.yml`'s nav if any extra pages were added beyond the
template's four.

Suggest `/skillex-specify` as the next step.
