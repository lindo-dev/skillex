# Workflow: Idea

Goal: fill in the **Idea**, **Motivation**, **Vision**, and **Goals** sections of
`docs/context/PROJECT.md` through a guided interview. Follow
`references/questioning-style.md` and `references/overarching-behaviour.md`
throughout.

If `PROJECT.md` already has content here, resume from the first section
that's still a placeholder or marked incomplete, rather than restarting.

## 1. Idea

Ask what the user wants to build, and separately, why they want to build
it — don't accept a purely technical answer as the "motivation" (e.g. "because
there's no tool for X" is a "what's missing", not a motivation; dig one
level further: who feels that pain, and what does it cost them).

Challenge the idea if it's worth challenging: unclear who it's for, solving
a problem nobody described, or scope that doesn't match the stated
motivation. Check whether another existing solution could already solve
the problem (use the `skillex-researcher` agent for a quick prior-art check
if the domain is specialized enough that you're not confident from your own
knowledge) — surface what you find and ask whether building something new
is still the right call, don't just assert it is.

Write the confirmed idea and reasons into the **Idea** / **Motivation** sections.

## 2. Vision

Ask for the vision. If the user wants help, explain briefly what a vision
statement is (a single sentence describing the end-state the system makes
true — not a feature list, not a tagline) and what makes one good (concrete
enough to rule things out, not generic enough to apply to any project).
Challenge a vision that's too vague to rule anything out.

Write into **Vision**.

## 3. Goals

Ask for the main goals. If the user wants help, explain what a goal is
and how it is defined, then list the common goal categories —
business/organisational (costs, quality, revenue), user/customer
(satisfaction, usability, retention), technical (performance,
reliability, maintainability) — and walk through each category asking
if there's a goal there — skip categories the user says don't apply.
Aim for three to ten goals total; push back gently if the list is
running far past that ("do all of these drive decisions later, or are
some of these just nice-to-haves?").

For each goal, make sure it's checkable: ask what "achieved" would look
like if it's vague. Ask its source — the user themselves, a specific
stakeholder, a referenced standard — rather than assuming it's the user's
own; see `references/overarching-behaviour.md`.

Write each as a row in **Goals**' table with the next available `GOAL-<n>`
ID (see `references/doc-conventions.md` — IDs are never reused or
renumbered).

## Wrap-up

Once Idea, Motivation, Vision, and Goals all have content or an explicit
"deferred" note, bump `updated` in the frontmatter. Leave `status: draft`
if Context (Constraints/Stakeholders/Interfaces) is still empty — the
document as a whole isn't `approved` until both phases are done — and
commit with message `docs(idea): define project idea, vision and goals`.

Suggest `/skillex-context` as the next step.
