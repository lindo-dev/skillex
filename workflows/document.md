# Workflow: Document

Goal: produce/update human-facing documentation under `docs/guide/` —
distinct from the planning docs (context/design/specs/tests), which are
written for whoever is steering the project. This is for whoever will use
or maintain the finished software.

This workflow can run at any point once at least one spec is `tested`; it
doesn't require every phase to be finished first, and re-runs to pick up
new/changed specs.

## Steps

1. **Scope.** Ask the user who the documentation is for (end users,
   developers integrating with it, both) if that isn't already obvious
   from the project type. This decides what goes in `docs/guide/`:
   - End-user docs: what the system does, how to use each feature.
   - Developer docs: setup, architecture overview (link to
     `ARCHITECTURE.md` rather than duplicate it), API/interface reference.

2. **Gather source material**: `PROJECT.md` (vision, for framing),
   `ARCHITECTURE.md` (for a developer overview), every `SPEC-*.md` with
   `implementation_status: implemented` or `tested` (for feature
   descriptions — only document what's actually built), and the real code
   (to verify the spec still matches what's there; flag a mismatch to the
   user rather than documenting the spec's claim as fact).

3. **Draft the pages.** For a non-trivial amount of content, delegate to
   the `skillex-doc-writer` agent: hand it the source material for one
   page at a time and have it produce a draft. Review drafted content
   against the actual code/spec before accepting it — don't publish
   generated prose unchecked.

4. **Write/update** `docs/guide/*.md`. Reasonable starting pages: an
   overview/README, a getting-started guide, one page per major feature
   area (grouping related specs), and — for developer docs — a setup page
   and an API/interface reference.

5. **Update `docs/index.md`**'s status table (see `/skillex-status`'s
   logic — reuse it rather than recomputing differently here) and
   `mkdocs.yml`'s `Guide` nav list.

6. **If the target project has its own root `README.md`**, ask whether to
   add/update a short pointer to the docs site rather than duplicating
   content there.

7. **Commit** with message `docs(guide): update user/developer documentation`.

## Wrap-up

Mention that `mkdocs serve` (or `mkdocs build`) will render the result if
the user wants to preview it.
