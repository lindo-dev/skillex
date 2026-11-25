# Workflow: Init

Goal: scaffold the `docs/` tree, `config.yaml`, `mkdocs.yml`, and git for a
project that will be developed with skillex.

## Steps

1. **Check for an existing skillex setup.** If `docs/context/PROJECT.md`
   already exists, stop and tell the user to use `/skillex-status` or
   `/skillex-revise` instead — don't overwrite an existing project.

2. **Determine the project name/description.** Look for obvious signals
   first (existing `README.md`, `package.json`, `pyproject.toml`, directory
   name) and propose what you find. Ask the user to confirm or correct it
   rather than asking from scratch when a reasonable guess exists.

3. **Create the folder structure** under `docs/`:
   ```
   docs/context/
   docs/design/
   docs/specs/
   docs/tests/
   docs/releases/
   ```

4. **Copy templates**, filling in what's already known (today's date for
   `updated`, the project name where templates reference it) and leaving
   everything else as the template's placeholders — `/skillex-idea` and
   `/skillex-context` fill in `PROJECT.md`'s Idea/Context content,
   `/skillex-feature` fills in `FEATURES.md`, `/skillex-design` fills in
   `ARCHITECTURE.md`, `UI.md`, `QA.md`'s Test/Verification Concept and
   Items under QA, and `PROJECT.md`'s Documentation section,
   `/skillex-specify` creates `docs/specs/UC-*.md`/`F-*.md`/`E-*.md`/
   `ST-*.md` on demand, `/skillex-test` creates
   `docs/tests/TC-*.md`/`TR-*.md` on demand, and `/skillex-release`
   creates `docs/releases/REL-*.md` on demand (no fixed file to scaffold
   ahead of time for any of these, so nothing is copied into
   `docs/specs/`, `docs/tests/`, or `docs/releases/` now). `QA.md`'s
   Feature Requirements section stays a placeholder — no implemented
   phase fills it in yet:
   - `templates/PROJECT.md` → `docs/context/PROJECT.md`
   - `templates/FEATURES.md` → `docs/design/FEATURES.md`
   - `templates/ARCHITECTURE.md` → `docs/design/ARCHITECTURE.md`
   - `templates/UI.md` → `docs/design/UI.md`
   - `templates/QA.md` → `docs/design/QA.md`
   - `templates/index.md` → `docs/index.md`

5. **Copy `templates/config.yaml`** to the project root as `config.yaml`,
   filling in the project name. This file tracks project-level preferences
   and any standards/best practices the project agrees to follow during
   later interviews — see `references/overarching-behaviour.md`.

6. **Copy `templates/mkdocs.yml`** to the project root as `mkdocs.yml`,
   filling in `site_name`/`site_description`.

7. **Git.** If the project is not already a git repository, tell the user
   and ask whether to run `git init` here — don't do it unannounced, this
   may be an existing codebase with its own conventions. If it already is a
   repo, just note that skillex will commit `docs/`, `config.yaml`, and
   `mkdocs.yml` changes as phases complete.

8. **mkdocs tooling.** Mention that previewing locally needs
   `pip install mkdocs-material` (or just `mkdocs` if they'd rather drop the
   `theme: material` line) and `mkdocs serve` — offer to run the install,
   don't run it unasked.

9. **Commit** the scaffolded files with message `docs: scaffold skillex project structure`.

10. **Point to the next step**: suggest running `/skillex-idea` next.
