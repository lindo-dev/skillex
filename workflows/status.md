# Workflow: Status

Goal: give an accurate picture of where the project stands, derived purely
by reading the documents' frontmatter — never from a separate state file.

## Steps

1. **Scan `docs/`** and read every managed document's frontmatter
   (`context/PROJECT.md`, `design/FEATURES.md`, `design/ARCHITECTURE.md`,
   `design/UI.md`, `design/QA.md`, every `specs/*.md`, every
   `tests/*.md`, every `releases/*.md`), plus `config.yaml` if present.

2. **Build a summary**:
   - Context: `PROJECT.md` status, and which of its sections (Idea,
     Motivation, Vision, Goals, Constraints, Stakeholders, Interfaces)
     are still placeholders/deferred.
   - Feature: `FEATURES.md` status and count of `FEAT-*` entries.
   - Design: status of `ARCHITECTURE.md` (count of `AD-*`/modules), `UI.md`,
     `PROJECT.md`'s Documentation table, and `QA.md`'s Test/Verification
     Concept and Items under QA sections.
   - Specification: count of `UC-*`/`F-*`/`E-*`/`ST-*` files by `status`,
     and which `FEAT-*` entries have no linked use case/function yet —
     report this as information, not a gap to close (Specification is
     explicitly partial).
   - Implementation: count of `UC-*`/`F-*` files by `implementation_status`
     (not-started/in-progress/implemented — see
     `references/doc-conventions.md`), and which are flagged
     `needs-revision` while already `implemented`/`in-progress` (code may
     be stale). Report as information, not a gap — Implementation is
     explicitly partial too.
   - Test: count of `TC-*` files by `result` (not-run/pass/fail/blocked),
     count of `TR-*` reports and the latest one's Verdict, and which
     `implemented` `UC-*`/`F-*` artifacts have no passing, non-stale
     `TC-*` yet (unverified — see `workflows/test.md`'s step 1). Report
     as information, not a gap — Test is explicitly partial too, same as
     Implementation.
   - Release: count of `REL-*` files by `deploy_status`
     (not-deployed/deployed/rolled-back), each one's version and
     environment, and which verified `UC-*`/`F-*` artifacts aren't yet
     covered by a still-current `REL-*` (see `workflows/release.md`'s
     step 1). Report as information, not a gap — Release is explicitly
     partial too, same as Implementation and Test.
   - `QA.md`'s Feature Requirements section stays a placeholder — note
     plainly that no implemented phase fills it in yet, so empty there is
     expected, not a problem to flag.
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
