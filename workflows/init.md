# Workflow: Init

Goal: scaffold the `docs/` tree, `mkdocs.yml`, and git for a project that
will be developed with skillex.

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
   docs/guide/
   ```

4. **Copy templates**, filling in what's already known (today's date for
   `updated`, the project name where templates reference it) and leaving
   everything else as the template's placeholders — `/skillex-context` and
   `/skillex-design` fill in the actual content:
   - `templates/PROJECT.md` → `docs/context/PROJECT.md`
   - `templates/USECASES.md` → `docs/design/USECASES.md`
   - `templates/ARCHITECTURE.md` → `docs/design/ARCHITECTURE.md`
   - `templates/UI.md` → `docs/design/UI.md`
   - `templates/TEST-STRATEGY.md` → `docs/design/TEST-STRATEGY.md`
   - `templates/index.md` → `docs/index.md`

5. **Copy `templates/mkdocs.yml`** to the project root as `mkdocs.yml`,
   filling in `site_name`/`site_description`.

6. **Git.** If the project is not already a git repository, tell the user
   and ask whether to run `git init` here — don't do it unannounced, this
   may be an existing codebase with its own conventions. If it already is a
   repo, just note that skillex will commit `docs/` and `mkdocs.yml` changes
   as phases complete.

7. **mkdocs tooling.** Mention that previewing locally needs
   `pip install mkdocs-material` (or just `mkdocs` if they'd rather drop the
   `theme: material` line) and `mkdocs serve` — offer to run the install,
   don't run it unasked.

8. **Commit** the scaffolded files with message `docs: scaffold skillex project structure`.

9. **Point to the next step**: suggest running `/skillex-context` next.
