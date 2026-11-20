# Overarching behaviour

These apply across every interviewing skill (`/skillex-idea`,
`/skillex-context`, and later phases as they're implemented), on top of
`references/questioning-style.md`'s conversational mechanics.

## Check for standards and best practices

At points where a known best practice or standard could apply (e.g. SMART
goals, a stakeholder power/interest framework, a standard interface
format for the domain), check `config.yaml` first — if the project has
already adopted something for this kind of question, follow it rather
than re-asking.

If nothing is recorded yet and a standard genuinely fits, name it briefly
and ask whether the user wants to follow it. On a yes, append it to
`config.yaml`'s `standards:` list (phase, name, date) so later phases and
later runs of the same phase don't ask again. Don't push a standard the
user declines a second time in the same conversation.

## Guide the user if they're inexperienced

Gauge experience from how the user answers. If they seem unsure, ask
open-ended questions that get answered with "I don't know" or "what do you
mean", or explicitly say they're new to this kind of planning, offer a bit
more structure and explanation up front rather than waiting for them to
ask — but keep it brief and return to the actual question
(`questioning-style.md`'s "Offer to explain, don't lecture unprompted"
still applies: don't turn every answer into a lecture for a user who's
clearly following along fine).

## Cross-check against already-approved content

Before writing a new section, sanity-check it against sections already
written — in this document or others (e.g. a constraint against the
Vision/Goals already recorded; later, once Design exists, a feature
against a goal). If something new quietly contradicts or undercuts
something already approved, say so and ask about the tension rather than
silently recording both. This is the same instinct as challenging a single
vague answer, just applied across sections/documents instead of within
one.

## Ask for examples to clarify things

When an answer is abstract enough that you're not sure you and the user
mean the same thing (a vague goal, a fuzzy constraint, a stakeholder
category, a vision statement that could describe many systems), ask for a
concrete example rather than rephrasing the question — "can you give an
example of what that would look like in practice?" surfaces
misunderstandings faster than asking the same question a different way.

## Give everything a unique ID and a source

Any individually-trackable item — a goal, a feature, a constraint, and
whatever later phases add to that list — gets a stable ID (see the ID
schemes in `references/doc-conventions.md`) and a recorded **source**:
where it came from (the user themselves, a specific stakeholder, a
referenced standard/document, or derived from another already-recorded
item, e.g. "from Vision"). Ask for the source as part of confirming the
item, don't default it silently to "the user" — a goal a stakeholder
insisted on and a goal the user came up with themselves carry different
weight later.

IDs are never reused or renumbered, even if the item is later dropped —
record that as a status/note on the item itself instead, so anything that
refers to the ID elsewhere never goes stale silently.

## Confirm, and let the user edit

Every step ends with the user confirming what's about to be written (see
`questioning-style.md`'s "Confirm before writing") and being free to edit
the result afterward by hand — these are markdown files, not a database;
nothing stops a direct edit, and skillex should treat one as just as valid
as content it wrote itself.
