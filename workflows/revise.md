# Workflow: Revise

Goal: let the user go back to an earlier phase's document, change it, and
make sure anything that depended on it is flagged rather than silently
left stale. See `references/doc-conventions.md` for the mechanics this
workflow follows.

## Steps

1. **Pick the document.** Ask which document to revise if not already
   named (accept a phase/section name like "idea" or "constraints", or a
   path).

2. **If the document is currently `needs-revision`**, show the user its
   `## Revision notes` section first — that's what triggered this and
   should drive the conversation, not a blank re-interview.

3. **Re-open the relevant interview.** Reuse the questioning approach from
   that section's own workflow (`idea.md` or `context.md`) for just the
   parts that need to change — don't re-ask settled sections that aren't
   affected.

4. **Apply the change**, bump `updated`, and clear any `## Revision notes`
   section once addressed. Set `status: approved` once the user confirms,
   or leave `draft`/`in-review` if they want to keep iterating.

5. **Find what depends on it.** Use the `skillex-consistency-checker` agent
   to search `docs/` for every file referencing the changed section's
   anchor (e.g. `context/PROJECT.md#vision`). Right now that's only
   `design/ARCHITECTURE.md`, `UI.md`, `FEATURES.md`, and `QA.md` — they're
   placeholders until their phase is implemented, so there may be nothing
   to flag yet; that's expected, not a failure.

6. **Flag each dependent document**: set its `status: needs-revision` and
   append a `## Revision notes` section with one line naming what changed
   upstream and why it might matter. Do not edit the dependent document's
   actual content — that's a decision for whoever revisits it (possibly
   the same user, right now, if they want to continue the chain; ask).

7. **Commit** with message `docs: revise <document> and flag dependents`.

## Chaining

If the user wants to resolve a flagged dependent immediately and a skill
for its phase exists, continue into that skill's workflow. Otherwise,
mention that `/skillex-status` will list everything still flagged.
