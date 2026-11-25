---
id: ARCHITECTURE
phase: design
status: draft
updated: <!-- YYYY-MM-DD -->
---

# Architecture

<!-- Loosely follows arc42 for the parts specific to architecture — Goals,
Constraints, Context/Stakeholders/Interfaces already live in PROJECT.md
and aren't duplicated here. Whether to follow arc42 formally is a
standards-check decision recorded in config.yaml (see
references/overarching-behaviour.md). -->

## Solution Strategy

<!-- The overall approach: key architectural patterns/paradigms chosen and why, tying back to PROJECT.md's Goals/Constraints. -->

## Technology & Frameworks

<!-- The chosen stack and why. One table row per major choice is usually enough. -->

| Area | Choice | Rationale |
|---|---|---|
| | | |

## Building Blocks

<!-- The major modules/components and their responsibilities and boundaries. Anchor each explicitly as `{ #module-<slug> }` — see references/doc-conventions.md. -->

### module-<slug>: <name> { #module-<slug> }

- **Responsibility:**
- **Depends on:**

## Release & Deployment Strategy

<!-- How the system is versioned, built into a release, promoted through
environments, and rolled back if something goes wrong. What
/skillex-release builds against — see references/doc-conventions.md. -->

### Versioning

<!-- The scheme (semver, calendar versioning, build number, ...) and what bumps each part. -->

### Environments

<!-- Where the system runs and how a release moves between environments. -->

| Environment | Purpose | Promoted from |
|---|---|---|
| | | |

### Release Process

<!-- How a release is built/packaged, what's automated (CI/CD) vs manual, and what triggers one (continuous, scheduled, on-demand, manual go-ahead). -->

### Rollback

<!-- How to revert a bad release in each environment. -->

## Architectural Decisions

<!-- One entry per significant decision. Keep "Context" honest about the alternatives considered, not just the outcome. -->

### AD-1: <title> { #ad-1 }

- **Context:** <!-- the problem/forces at play -->
- **Decision:** <!-- what was decided -->
- **Consequences:** <!-- what this makes easier, harder, or impossible later -->

## Risks & Technical Debt

<!-- Known risks or shortcuts taken, and their mitigation/plan, if any. -->
