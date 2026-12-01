# Workflow: Test

Goal: after an implementation iteration, verify that what was built
actually satisfies `QA.md`'s Test Concept and Items under QA — validate
every automated test case, define and execute manual test cases, validate
every applicable item under QA, and produce a dated report for
traceability. `QA.md` is the fixed quality contract Design produced:
`/skillex-test` reads it, never edits it. Follow
`references/questioning-style.md` and `references/overarching-behaviour.md`
throughout. Like Specify and Implement, this is iterative and partial by
design, and is meant to run again after every implementation iteration —
not just once at the end.

## 1. Scope this round

Scan `docs/specs/` for `UC-<n>`/`F-<n>` files with `implementation_status:
implemented`. Within those, split:

- **Unverified** — no `TC-<n>` has this artifact as its `Verifies:` target
  yet, or every `TC-<n>` that does is `result: not-run`/`fail`/`blocked`,
  or flagged `needs-revision`.
- **Verified** — at least one `TC-<n>` per applicable Test Concept level
  verifies it with `result: pass`, none flagged `needs-revision`.

Present the unverified set (grouped by `FEAT-<n>`) and let the user pick
which to verify now, or confirm "everything unverified" as the default.
Re-verifying something already verified (e.g. after a fix) is also a
valid scope — ask if that's what they want when they name something
already `pass`.

If nothing is `implementation_status: implemented` yet, say so and point
to `/skillex-implement` — there's nothing to verify.

## 2. Validate automated coverage

Re-read `QA.md`'s Test Concept table. For each artifact in scope, for
every Level that applies to its kind of work and is marked `Automated?:
yes`:

- Find the test(s) noted in the artifact's Implementation section
  (`Tests:` field) or elsewhere in the codebase that cover it.
- Run them (infer the project's test command — `package.json` scripts, a
  `Makefile`, etc. — ask if it isn't obvious) and record the actual
  pass/fail.
- If a Level that should apply and is `Automated?: yes` has no
  corresponding test at all, that's a gap: ask the user whether to write
  the missing test now (do so, following the artifact's Main
  Scenario/Alternative Scenarios/Postconditions) or log it as a known gap
  for the report — don't silently skip it either way.

Create or update one `TC-<n>` per test validated (`Level` matching the
Test Concept row, `Automated: yes`, `Verifies:` the artifact), with
`Steps`/`Expected Result` summarizing what the test checks and `Actual
Result`/frontmatter `result` set from what actually ran.

## 3. Define and execute manual test cases

For every Level in `QA.md`'s Test Concept that applies to this scope and
is manual (not `Automated?: yes`), derive concrete test case steps from
the artifact's own Preconditions/Main Scenario/Alternative
Scenarios/Postconditions/State Changes.
Confirm the steps with the user before writing them (`Confirm before
writing` in `questioning-style.md`), then walk through actually
performing it now: ask the user to carry out the steps and report what
they observed.

Record each as a `TC-<n>` (`Level` matching the Test Concept row,
`Automated: no`) with the agreed Steps/Expected Result and the user's
reported Actual Result, setting frontmatter `result` from what they
actually told you — `pass`, `fail`, or `blocked`. If the user wants to
defer running it, record `result: not-run` and say so plainly in the
report rather than claiming it passed.

## 4. Validate items under QA

Go through `QA.md`'s Items under QA table (`QA-<n>` rows). For each one
not already covered by a recent `TR-<n>` with a still-valid result:

- If it's something skillex can act on directly (e.g. checking
  `PROJECT.md`'s Documentation table is satisfied, running available
  tooling for a lint/security/accessibility check), do it and record the
  outcome.
- If it needs a human or an external process skillex can't perform
  itself, ask the user to confirm it was done and what evidence supports
  that (a report, a sign-off, a tool's output) — never record one
  validated on assumption alone.

Note each item's result (validated / not validated / blocked) and its
evidence for the report in step 5. An item genuinely out of scope this
round (nothing changed since it was last validated) can be left as-is —
say so rather than silently re-stating an old result as new.

## 5. Generate the report

Create `docs/tests/TR-<n>.md` (next available `n`, from `templates/TR.md`)
recording this round: Date, Scope (the artifacts verified), Test Concept
Results (per Level: the `TC-<n>`s involved and their results, including
any logged gaps), Items under QA Results (per `QA-<n>` touched: result and
evidence), and an overall Verdict — "all quality measures fulfilled" only
if every in-scope Level and `QA-<n>` actually came back clean; otherwise
"partial" or "blocked" with the Gaps/Follow-ups section spelling out what's
unresolved. Add it to `mkdocs.yml`'s nav under Tests.

## 6. Loop or stop

Ask whether the user wants to verify another batch now (more unverified
artifacts, or a re-run after fixing something that failed). If yes, repeat
from step 1. If no, move to wrap-up.

## Wrap-up

Bump `updated` on every `TC-<n>` touched and the new `TR-<n>`. Set
`status: approved` on a `TC-<n>` once its definition is settled (its
`result` can still be anything — see
`references/doc-conventions.md`). Commit the test case files and the
report together, message `docs(test): verify <scope> and record TR-<n>`.

If the report's verdict is "partial" or "blocked", say so plainly and
suggest fixing the underlying issue via `/skillex-implement` before
re-running `/skillex-test`. Otherwise, suggest `/skillex-release` for
anything now verified, and mention `/skillex-test` can be run again any
time more gets implemented.
