# Workflow: Context

Goal: fill in `docs/context/PROJECT.md` through a guided interview. Follow
`references/questioning-style.md` throughout. Work through the sub-steps in
order, but if the user has already answered a later sub-step's question
earlier in conversation, don't re-ask it — just confirm and record it.

If `PROJECT.md` already has content, resume from the first section that's
still a placeholder or marked incomplete, rather than restarting.

## 1. Ideation

Ask what the user wants to build, and separately, why they want to build
it — don't accept a purely technical answer as the "why" (e.g. "because
there's no tool for X" is a "what's missing", not a motivation; dig one
level further: who feels that pain, and what does it cost them).

Challenge the idea if it's worth challenging: unclear who it's for, solving
a problem nobody described, or scope that doesn't match the stated
motivation. Don't challenge for its own sake if the idea is clear and
reasonable.

Write the confirmed idea and reasons into the **Idea** / **Why** sections.

## 2. Stakeholders

Ask the user to list the stakeholders they already know about, with their
role in the project.

Then suggest other stakeholder groups that are typically relevant for a
project of this kind — use the `skillex-researcher` agent to look up
stakeholder categories typical for the project's industry/domain if it's
a specialized one (regulatory bodies, industry-specific user groups, etc.);
for common cases (internal business software, consumer app) your own
knowledge of standard categories (end users, sponsors/budget holders,
operations/support, compliance/legal, integration partners) is enough —
don't spend a research round-trip on the obvious.

Present suggestions as options to accept/adapt/dismiss, never add
unconfirmed.

Ask whether the user also wants to capture **influence** and **contact
details** for each stakeholder, or keep it to name + role. Respect either
choice — don't pad the table with empty columns if they decline.

Write the table into **Stakeholders**.

## 3. Vision and Goals

Ask for the vision first. If the user wants help, explain briefly what a
vision statement is (a single sentence describing the end-state the system
makes true — not a feature list, not a tagline) and what makes one good
(concrete enough to rule things out, not generic enough to apply to any
project). Challenge a vision that's too vague to rule anything out.

Then ask for the main goals. If the user wants help, explain the common
goal categories (business/organisational, user/customer, technical) and
walk through each category asking if there's a goal there — skip categories
the user says don't apply. For each goal, make sure it's checkable: ask what
"achieved" would look like if the vague.

Write into **Vision** and **Goals**.

## 4. Constraints

Ask what constraints the user already knows about, across technical,
organisational, legal, budget, and time. If a category comes back empty,
suggest a couple of typical constraints for that category and ask if any
apply — don't assume absence means "ask once and move on" without at least
one prompt per category.

Challenge constraints that read as more negotiable than stated (e.g. a
"must" that's really a preference, or a deadline nobody has actually
committed to) — ask whether it's a hard constraint or a preference, and
record it accordingly (preferences can go in Goals instead, or be noted as
soft in the constraint itself).

Write into **Constraints**, split by category; leave a category's heading
with no content (not a placeholder sentence) if genuinely nothing applies.

## 5. Up-/Downstream Systems & Interfaces

Ask what other systems this system will send data to, receive data from,
or otherwise integrate with. For each, capture direction and the nature of
the interface (API, file exchange, message queue, manual process, etc.).

Write into **Up-/Downstream Systems & Interfaces**.

## 6. Quality Requirements

Ask what quality/non-functional requirements the user already knows about
— performance, security, availability, usability, scalability,
maintainability, and similar categories. If a category comes back empty,
suggest a couple of typical requirements for it and ask if any apply.

Challenge any that are stated as fixed but read as more negotiable —
ask whether it's genuinely a hard requirement or a preference, and record
it accordingly.

Write into **Quality Requirements**.

## Wrap-up

Once all sections have content or an explicit "deferred" note, set
`status: approved` in the frontmatter (or `draft` if sections remain
deferred — see `references/doc-conventions.md`), bump `updated`, and commit
with message `docs(context): define project context`.

Suggest `/skillex-design` as the next step.
