# Workflow: Test

Goal: verify an implemented spec against the test cases `TEST-STRATEGY.md`
defined for its use case, and record the outcome.

## Steps

1. **Pick a spec.** List specs with `implementation_status: implemented`
   (not yet `tested`). Ask which to test now if more than one qualifies.

2. **Gather the relevant test cases**: find `TC-n` entries in
   `docs/design/TEST-STRATEGY.md` whose `verifies:` points at this spec's
   use case.

3. **Create or update** `docs/tests/TEST-REPORT-SPEC-NNN.md` from
   `templates/TEST-REPORT.md`, with `trace:` pointing at the spec.

4. **Execute the test cases** — run the project's actual test suite for
   automatable ones; walk through manual/exploratory ones with the user for
   the rest. Record steps, expected vs. actual, and a pass/fail/blocked
   result per test case in the report's table.

5. **Defects.** For anything that failed, write enough detail to reproduce
   under **Defects**. Don't fix the code as part of this workflow unless
   the user asks — testing surfaces issues, it doesn't silently resolve
   them, so the spec/report accurately show what's broken until it's
   deliberately fixed (then re-tested).

6. **Set the report's `result`** (`pass` only if every test case passed;
   `fail` if any failed; `blocked` if testing couldn't proceed) and
   `status: approved`.

7. **If `result: pass`**, set the spec's `implementation_status: tested`.
   If `fail` or `blocked`, leave it at `implemented` — it isn't tested
   until it passes.

8. **Update `mkdocs.yml`**'s `Tests` nav list with the new report.

9. **Commit** with message `test: record results for SPEC-NNN`.

## Wrap-up

If `result: fail`, tell the user what failed and that implementation needs
another pass before re-testing — don't suggest `/skillex-test` again until
that happens. If `pass`, suggest `/skillex-document` once enough specs are
tested to be worth documenting, or the next `/skillex-implement` otherwise.
