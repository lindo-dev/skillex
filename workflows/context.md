# Workflow: Context

Goal: fill in the **Constraints**, **Stakeholders**, and **Up-/Downstream
Systems & Interfaces** sections of `docs/context/PROJECT.md` through a
guided interview. Follow `references/questioning-style.md` and
`references/overarching-behaviour.md` throughout. Work through the
sub-steps in order, but if the user has already answered a later sub-step's
question earlier in conversation, don't re-ask it — just confirm and
record it.

If these sections already have content, resume from the first one that's
still a placeholder or marked incomplete, rather than restarting.

## 1. Constraints

Ask what constraints the user already knows about, across technical,
organisational, legal, budget, and time — explain these categories if the
user wants help naming constraints in them. Constraints reduce the
solution space available to later decisions and can endanger the
project's success if missed now, so it's worth being thorough: if a
category comes back empty, suggest a couple of typical constraints for
that category and ask if any apply — don't assume absence means "ask once
and move on" without at least one prompt per category.

Challenge constraints that read as more negotiable than stated (e.g. a
"must" that's really a preference, or a deadline nobody has actually
committed to) — ask whether it's a hard constraint or a preference, and
record it accordingly (preferences can go in Goals instead, or be noted as
soft in the constraint itself). Cross-check against the **Goals** section
already written — a constraint that quietly rules out a stated goal is
worth flagging before it's recorded. Ask its source — the user, a
specific stakeholder, a legal/organisational requirement — rather than
assuming it's the user's own; see `references/overarching-behaviour.md`.

Write each as a row in **Constraints**' table with the next available
`CONSTRAINT-<n>` ID (see `references/doc-conventions.md`) and its
category; skip the row entirely (don't add a placeholder row) for a
category where genuinely nothing applies.

## 2. Stakeholders

Ask the user to list the stakeholders they already know about — anyone
with influence on the project, or who is influenced by it. Stakeholders
who could endanger the project's success (a blocked approval, a
dependency on someone else's roadmap, a group that could withdraw
support) are especially worth surfacing, even if they're uncomfortable
to name.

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

Ask whether the user also wants to capture **interest**, **influence**,
and **contact details** for each stakeholder, or keep it to the name
alone. Respect either choice — don't pad the table with empty columns if
they decline.

Write the table into **Stakeholders**, with the next available
`STAKEHOLDER-<n>` ID (see `references/doc-conventions.md`).

## 3. Up-/Downstream Systems & Interfaces

Ask what other systems this system will send data to, receive data from,
or otherwise integrate with. For each, capture direction and the nature of
the interface (API, file exchange, message queue, manual process, etc.).
If the domain is specialized, the `skillex-researcher` agent can suggest
interfaces that are standard for it (e.g. payment gateways, EDI formats) —
same rule as stakeholders: only spend the round-trip if it's not obvious.

Write into **Up-/Downstream Systems & Interfaces**, with the next
available `IFACE-<n>` ID (see `references/doc-conventions.md`).

## Wrap-up

Once Constraints, Stakeholders, and Interfaces all have content or an
explicit "deferred" note, set `status: approved` in the frontmatter (or
`draft` if any section across the whole document — including Idea/Vision/
Goals — remains deferred; see `references/doc-conventions.md`), bump
`updated`, and commit with message `docs(context): define project
context`.

Suggest `/skillex-feature` as the next step.
