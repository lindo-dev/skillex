# Workflow: Design

Goal: fill in `ARCHITECTURE.md`, `UI.md`, `PROJECT.md`'s **Documentation**
section, and `QA.md`'s Test Concept / Verification Concept through a
guided interview. Follow `references/questioning-style.md` and
`references/overarching-behaviour.md` throughout. Work through the
sub-steps in order, but if the user has already answered a later
sub-step's question earlier in conversation, don't re-ask it — just
confirm and record it.

If these documents already have content, resume from the first sub-step
that's still a placeholder or marked incomplete, rather than restarting.

## 1. Architecture

Ask what architecture the user already has in mind — architectural
patterns, major components. Check `config.yaml` for whether this project
has already adopted arc42 as its architecture standard; if not recorded
yet, mention arc42 as a guideline you can loosely follow and ask whether
to adopt it (record the answer in `config.yaml` either way, see
`references/overarching-behaviour.md`). Whether or not arc42 is adopted,
don't duplicate what `PROJECT.md` already covers (Goals, Constraints,
Context/Stakeholders/Interfaces) — `ARCHITECTURE.md` only needs the parts
specific to architecture.

Challenge the user's ideas against what's already recorded: a pattern
that doesn't fit a stated constraint, or a component with no feature that
needs it, is worth questioning.

Ask for preferred technical components (frameworks, libraries, languages).
If the user doesn't have an opinion or something relevant seems to be
missing, research and suggest options — challenge these the same way.

Also cover the release and deployment strategy — don't let architecture
stop at the code structure:

- **Versioning** — what scheme (semver, calendar versioning, build
  number, ...) and what bumps each part.
- **Environments** — where the system runs (dev/staging/production or
  equivalent) and how a release is promoted from one to the next.
- **Release process** — how a release is built/packaged, what's
  automated (CI/CD) vs. manual, and what triggers one (continuous,
  scheduled, on-demand, a manual go-ahead).
- **Rollback** — how to revert a bad release in each environment.

Challenge these the same way as the rest of architecture — e.g. a
"continuous deployment to production" answer with no rollback plan is
worth questioning.

Write into **Solution Strategy**, **Technology & Frameworks**, **Building
Blocks** (one `module-<slug>` entry per major component), **Release &
Deployment Strategy**, and **Architectural Decisions** (one `AD-<n>`
entry per significant decision — see `references/doc-conventions.md` for
the ID scheme and the explicit `{ #ad-<n> }`/`{ #module-<slug> }` heading
anchors).

## 2. UI/UX

Ask for UI/UX information the user wants to provide: overarching
behaviour and the style they want. Challenge it against what's already
recorded (e.g. a style choice that conflicts with a stated constraint or
stakeholder expectation).

Make sure the default behaviour for common UI building blocks is covered
— notifications, confirmation dialogues, error states, and similar —
not just visual style.

Write into **Principles**, **Style**, **Default Behaviours**, and **Key
Flows** (one flow per feature where the UI matters, linked back to its
`FEAT-<n>`).

## 3. Documentation

Ask which documentation this project needs to produce (user manual, admin
manual, API docs, and similar) — suggest common categories if the user
wants help. Ask the format for each (markdown, PDF, in-app help, etc.).

Write into `PROJECT.md`'s **Documentation** section, below the scaffolded
note about skillex's own docs, as a table of what's needed and in what
format, with the next available `DOC-<n>` ID (see
`references/doc-conventions.md`). This list is what `/skillex-implement`
draws on when deciding whether a built artifact's scope touches a
documentation deliverable, and what `/skillex-test`'s Items-under-QA
checks may verify.

## 4. Test / Quality / Verification

Ask about the test plan the user already has in mind: which test levels
apply, who writes them, who runs them, and whether each is automated or
manual (writer and runner are independent — a hand-written test can still
run automatically).

Then ask what else, beyond tests, needs quality-checking or verification
(e.g. accessibility audit, security review, documentation review,
performance benchmarking) — the goal is a concept with no gaps, not just
a test matrix.

Write into `QA.md`'s **Test Concept** (the level/scope/writer/runner
table) and **Verification Concept** (the general approach). Then turn the
verification concept into a concrete, assigned-to-someone list in
**Items under QA** (one `QA-<n>` row per item — see
`references/doc-conventions.md` for the ID scheme). Leave **Feature
Requirements** as-is — no implemented phase fills it in yet.

## Wrap-up

Once all four sub-steps have content or an explicit "deferred" note, set
`status: approved` in each affected document's frontmatter (or `draft` if
parts remain deferred), bump each `updated`, and commit with message
`docs(design): define architecture, UI/UX, documentation needs, and QA
concept`.

Suggest `/skillex-specify` as the next step.
