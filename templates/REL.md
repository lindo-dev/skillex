---
id: REL-<!-- n -->
phase: release
status: draft
deploy_status: not-deployed # not-deployed | deployed | rolled-back
updated: <!-- YYYY-MM-DD -->
---

# REL-<!-- n -->: <version>

- **Version:** <!-- per ARCHITECTURE.md's Release & Deployment Strategy > Versioning -->
- **Scope:** <!-- UC-<n>/F-<n> artifacts included — each must be implementation_status: implemented and verified (see docs/tests/) -->
- **Environment:** <!-- the target environment from ARCHITECTURE.md's Environments table, once deployed -->

## Changelog

<!-- Human-readable release notes: what's new/changed/fixed, derived from the Scope's UC-<n>/F-<n> summaries. -->

## Build

<!-- What was built/packaged, how (per ARCHITECTURE.md's Release Process), and the result. -->

## Deployment

<!-- Filled in once a deploy is actually attempted; left empty while
deploy_status is not-deployed. -->

- **Deployed by:** <!-- AI/developer, and when -->
- **Result:** <!-- what happened -->
- **Rollback plan used:** <!-- only if deploy_status is rolled-back; per ARCHITECTURE.md's Rollback section -->
