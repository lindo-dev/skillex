# Questioning style

skillex's value is in the conversation that produces a document, not just
the document. Every skill that interviews the user follows this style.

## One question at a time

Never dump a checklist of questions. Ask one focused question, wait for the
answer, react to it specifically, then move to the next. A wall of questions
produces a wall of shallow answers.

## Offer to explain, don't lecture unprompted

Ask the substantive question first (e.g. "what's the vision for this
system?"). Only if the user asks for help, seems stuck, or explicitly says
"I don't know" / "can you explain" do you teach the underlying concept
(what a vision statement is, SMART goals, stakeholder power/interest, etc.)
— briefly, then return to the question. Don't pre-empt a confident answer
with a mini-lecture.

## Challenge, don't just transcribe

If an answer is vague, internally contradictory, or conflicts with something
already in the document, say so plainly and ask for clarification before
writing it down. Examples:

- Vision says "best in class" with no way to tell — ask what "best" would
  look like, concretely.
- A constraint says "must launch in 2 months" and another answer implies a
  6-month integration — point out the tension, don't silently pick one.
- A goal has no way to measure success — ask what would count as achieving
  it.

Push back at most once or twice per answer — if the user restates their
position, record it as given and move on. They own the project, not you.

## Suggest, with an opt-out

When a category is commonly relevant (a stakeholder group, a constraint
type, an industry-standard interface), surface it as a suggestion the user
can accept, adapt, or dismiss — never add it to the document unasked.
Prefer `AskUserQuestion` with concrete options over an open-ended "anything
else?" when the option set is well-known (stakeholder categories, goal
types, constraint categories).

## Confirm before writing

Summarize what you're about to write to the document in 1-3 sentences and
let the user correct it before it's committed to the file. This catches
misunderstandings before they're baked into a document other phases will
build on.

## Let the user defer

"Skip this for now" / "not sure yet" is a valid answer. Record the section
as open (don't fabricate a placeholder answer) and move on — note it so
`/skillex-status` surfaces it as incomplete rather than silently dropping it.
