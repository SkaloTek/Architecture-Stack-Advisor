# AGENTS.md

## Project overview
This repository follows an explicitly documented target architecture. Before changing structure, read:
- docs/adr/ADR-0001-target-architecture.md
- docs/architecture/architecture-scorecard.md
- docs/architecture/stack-recommendation.md
- docs/architecture/refactor-plan.md
- docs/architecture/architecture-tests.md

## Repo topology
- Type: <single-project | integrated monorepo | etc.>
- Main apps/packages:
- Shared modules:
- Areas with local AGENTS.md files:

## Approved architecture target
- Current architecture:
- Target architecture:
- Migration decision:
- First safe refactor currently approved:

## Stack notes
- Current approved stack:
- Advisory stack alternatives may be documented, but do not change stack unless the user/team explicitly approves it.

## Build and test
- Install:
- Run app(s):
- Run unit tests:
- Run lint/type checks:
- Run architecture tests:

## Boundary rules
- Domain/application must remain isolated from infrastructure/framework details.
- Do not bypass approved application/use-case entrypoints.
- Do not create new cross-slice dependencies without updating ADRs/tests.
- Keep provider SDKs inside adapters.

## BFF / frontend / backend rules
- Keep BFF focused on client-specific orchestration and shaping.
- Do not move domain policy into the BFF.
- Do not let frontend import server-only modules.

## Monorepo rules
- Respect nearest AGENTS.md.
- Do not create package-to-package dependencies that violate graph rules.
- Prefer package-local clarity over global convenience.

## Migration guardrails
- Prefer low-risk structural changes.
- Preserve behavior.
- Add or update tests when moving boundaries.
- Document uncertainty rather than forcing a redesign.
