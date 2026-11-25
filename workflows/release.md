# Workflow: Release

Goal: bundle verified work into a release, build/package it per
`ARCHITECTURE.md`'s Release & Deployment Strategy, and — only if the user
explicitly wants to, right now — deploy it to a target environment,
recording the whole thing as a dated `docs/releases/REL-<n>.md`. Follow
`references/questioning-style.md` and `references/overarching-behaviour.md`
throughout. Like Test, this is iterative and partial by design: release
whatever verified subset the user wants right now, not the whole backlog
at once, and run it again whenever more is ready.

Deploying is a real action against shared infrastructure, often hard to
reverse — never run it without the user's explicit, specific go-ahead
(step 6), and never infer that go-ahead from an earlier confirmation in
this workflow.

## 1. Scope this release

Scan `docs/specs/` for `UC-<n>`/`F-<n>` files that are
`implementation_status: implemented` **and** verified (per
`workflows/test.md`'s "Verified" bucket: at least one `TC-<n>` per
applicable Test Concept level with `result: pass`, none flagged
`needs-revision`) and not already covered by a still-current `REL-<n>`.

Present the eligible set (grouped by `FEAT-<n>`) and let the user pick
which to bundle into this release, or confirm "everything eligible" as
the default.

If `ARCHITECTURE.md`'s Release & Deployment Strategy section is still a
placeholder, stop and suggest `/skillex-design` first — there's no
versioning/environment/process/rollback definition to build against. If
nothing is verified yet, say so and point to `/skillex-test` — there's
nothing eligible to release.

## 2. Confirm the version

Read `ARCHITECTURE.md`'s Release & Deployment Strategy > Versioning. Propose
the next version per that scheme and confirm it with the user — whether
this is a patch/minor/major (or equivalent) bump is their call to make,
not something to decide silently, especially the first time there's no
prior release to compare against.

## 3. Build

Per Release Process, build/package the release (infer the project's
build/package command — `package.json` scripts, a `Makefile`, a CI
config, etc. — ask if it isn't obvious). If the project tracks its own
version file (`package.json`, `pyproject.toml`, a `VERSION` file, ...),
bump it to match. Record what ran and the result in the Build section.

A failed build blocks the rest of this round — stop and raise it with the
user rather than recording or deploying a release that didn't build.

## 4. Write the changelog

Draft the Changelog from the scope's `UC-<n>`/`F-<n>` summaries, in
user-facing terms. Confirm the wording and grouping with the user before
writing it (`questioning-style.md`'s "Confirm before writing").

## 5. Record the release

Create `docs/releases/REL-<n>.md` (next available `n`, from
`templates/REL.md`) with Version, Scope, Changelog, and Build filled in,
`deploy_status: not-deployed`. Add it to `mkdocs.yml`'s nav under
Releases. This happens regardless of whether a deploy follows — a built,
recorded, undeployed release is a valid outcome of this workflow.

## 6. Deploy, only if the user wants to, right now

Ask plainly whether to deploy this release now, naming the target
environment (from `ARCHITECTURE.md`'s Environments table — ask which one
if more than one applies) and exactly what will run (the deployment
process from Release Process). Wait for a clear, specific go-ahead.

- **If no (or deferred):** leave `deploy_status: not-deployed`, say
  plainly that the release is built and recorded but not deployed, and
  that `/skillex-release` can be re-run (or the user can deploy by hand)
  whenever they're ready.
- **If yes:** run the deployment process against the named environment,
  record exactly what ran and the outcome in the Deployment section, and
  set `deploy_status: deployed` only once it actually succeeded. If it
  fails, say so plainly, leave `deploy_status: not-deployed`, and ask
  whether to follow the Rollback plan now or leave it to fix and retry.

## 7. Rollback (only when asked)

If the user asks to roll back a previously deployed release (this round's
or an earlier one), find its `REL-<n>`, follow `ARCHITECTURE.md`'s
Rollback section for that environment, confirm with the user before
running anything (same explicit go-ahead as step 6, naming exactly what
will run), then record what ran and set `deploy_status: rolled-back` on
that `REL-<n>` once it's actually done.

## 8. Loop or stop

Ask whether the user wants to start another release now, or act
(deploy/roll back) on an existing one. If yes, repeat from step 1 (or go
straight to step 6/7 for an existing `REL-<n>`). If no, move to wrap-up.

## Wrap-up

Bump `updated` on every `REL-<n>` touched. Set `status: approved` once
the user confirms its Scope/Changelog/Build content — independent of
`deploy_status`, which tracks a different thing (see
`references/doc-conventions.md`). Commit the release file (and any
project version-file bump from step 3) together, message
`docs(release): record REL-<n> <version>` (or `chore(release):
deploy/roll back REL-<n>` for a deploy-only or rollback-only round on an
already-recorded release).

Release is the last phase skillex currently implements. Mention that
`/skillex-test` and `/skillex-release` can both be run again any time
more gets implemented and verified.
