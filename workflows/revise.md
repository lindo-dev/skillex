# Workflow: Revise

Goal: let the user go back to an earlier phase's document, change it, and
make sure anything that depended on it is flagged rather than silently
left stale. See `references/doc-conventions.md` for the mechanics this
workflow follows.

## Steps

1. **Pick the document.** Ask which document to revise if not already
   named (accept a phase name like "architecture" or a path).

2. **If the document is currently `needs-revision`**, show the user its
   `## Revision notes` section first — that's what triggered this and
   should drive the conversation, not a blank re-interview.

3. **Re-open the relevant interview.** Reuse the questioning approach from
   that document's own workflow (`context.md`, `design.md`, etc.) for just
   the parts that need to change — don't re-ask settled sections that
   aren't affected.

4. **Apply the change**, bump `updated`, and clear any `## Revision notes`
   section once addressed. Set `status: approved` once the user confirms,
   or leave `draft`/`in-review` if they want to keep iterating.

5. **Find what depends on it.** Search `docs/` for every file referencing
   this document's path or any of its anchors (e.g. grep for
   `design/ARCHITECTURE.md#module-auth`). This includes:
   - Specs that `trace:` to it (including specs that `trace:` to a
     `DATA-*.md`/`SM-*.md` file that itself changed)
   - Data class/state-machine files whose `used_by` lists a spec that
     changed in a way that affects the class/state shape
   - Test reports that `trace:` to an affected spec
   - `FEATURES.md` entries, if `ARCHITECTURE.md` or `UI.md` changed in a
     way that affects a feature's assumptions

6. **Flag each dependent document**: set its `status: needs-revision` and
   append a `## Revision notes` section with one line naming what changed
   upstream and why it might matter. Do not edit the dependent document's
   actual content — that's a decision for whoever revisits it (possibly
   the same user, right now, if they want to continue the chain; ask).

7. **Commit** with message `docs: revise <document> and flag dependents`.

## Chaining

If the user wants to resolve a flagged dependent immediately, continue:
for a spec, hand off to `specify.md`'s "Resolving `needs-revision`"
section; for a test report, re-run `test.md`. Otherwise, mention that
`/skillex-status` will list everything still flagged.
