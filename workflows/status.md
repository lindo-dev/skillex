# Workflow: Status

Goal: give an accurate picture of where the project stands, derived purely
by reading the documents' frontmatter — never from a separate state file.

## Steps

1. **Scan `docs/`** and read every managed document's frontmatter
   (`context/PROJECT.md`, `design/*.md`, `specs/SPEC-*.md`,
   `specs/data/DATA-*.md`, `specs/statemachines/SM-*.md`,
   `tests/TEST-REPORT-*.md`).

2. **Build a summary**:
   - Context: `PROJECT.md` status, and which of its sections are still
     placeholders/deferred.
   - Design: status of each of the four design docs.
   - Specification: count of features with/without at least one spec;
     count of specs by `status`; count of data classes and state machines
     by `status`.
   - Implementation: count of specs by `implementation_status`.
   - Test: count of test reports by `result`.
   - **Needs attention**: every document currently `status: needs-revision`,
     with its revision note — surface this prominently, it's the thing
     most likely to be forgotten.

3. **Report it** to the user as a compact table or list — this is a
   read-only workflow, don't ask questions, just present findings.

4. **Refresh `docs/index.md`**'s status table to match (it's documentation
   too, and should be kept truthful) and commit only that single file if it
   changed, message `docs: refresh status table`.

## Wrap-up

If anything is `needs-revision`, suggest `/skillex-revise`. Otherwise
suggest `/skillex-next` to pick the next concrete action.
