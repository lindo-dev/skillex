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
   that section's own workflow (`idea.md`, `context.md`, `feature.md`,
   `design.md`, `specify.md`, `test.md`, or `release.md`) for just the
   parts that need to change — don't re-ask settled sections that aren't
   affected. A `TR-<n>` report is never revised this way — it's a dated
   record of a past round; point the user at running `/skillex-test`
   again instead. A `REL-<n>`'s Scope/Changelog/Build is the same (point
   at running `/skillex-release` again), but its `deploy_status` can
   still change in place via `/skillex-release`'s deploy/rollback
   steps — that's not a "revision" in this workflow's sense.

4. **Apply the change**, bump `updated`, and clear any `## Revision notes`
   section once addressed. Set `status: approved` once the user confirms,
   or leave `draft`/`in-review` if they want to keep iterating.

5. **Find what depends on it.** Use the `skillex-consistency-checker` agent
   to search `docs/` for every file referencing the changed section's
   anchor (e.g. `context/PROJECT.md#vision`, `#goals`, or a `FEAT-<n>`/
   `E-<n>`/`ST-<n>`/`UC-<n>`/`F-<n>`). Likely dependents: `FEATURES.md` on
   `PROJECT.md`'s Goals/Vision; `ARCHITECTURE.md`/`UI.md` on `PROJECT.md`
   and on `FEATURES.md`'s `FEAT-*` entries (via Key Flows); `QA.md`'s
   Test/Verification Concept on `FEATURES.md`; every `docs/specs/*.md`
   file on its `FEAT-<n>` and on any `E-<n>`/`ST-<n>` it references;
   every `TC-<n>` under `docs/tests/` on the `UC-<n>`/`F-<n>` it
   verifies; every `REL-<n>` under `docs/releases/` on every `UC-<n>`/
   `F-<n>` in its Scope. `QA.md`'s Feature Requirements section stays an
   empty placeholder — no implemented phase fills it in. `TR-<n>` reports
   are never flagged — they're a dated record of a past round, not
   something to revise in place.

6. **Flag each dependent document**: set its `status: needs-revision` and
   append a `## Revision notes` section with one line naming what changed
   upstream and why it might matter. Do not edit the dependent document's
   actual content — that's a decision for whoever revisits it (possibly
   the same user, right now, if they want to continue the chain; ask). If
   the flagged file is a `UC-<n>`/`F-<n>` with `implementation_status:
   implemented`, the agent downgrades it to `in-progress` and says so in
   the note — that's a signal existing code may need to change too, not
   just the spec text. If it's a `TC-<n>` with `result: pass`, the agent
   downgrades it to `not-run` the same way — that result can no longer
   be trusted. If it's a `REL-<n>`, the agent leaves `deploy_status`
   untouched — it's a historical fact about what's actually deployed, not
   a trust flag, so a human decides whether a flagged release needs a
   follow-up or a rollback.

7. **Commit** with message `docs: revise <document> and flag dependents`.

## Chaining

If the user wants to resolve a flagged dependent immediately and a skill
for its phase exists, continue into that skill's workflow. Otherwise,
mention that `/skillex-status` will list everything still flagged.
