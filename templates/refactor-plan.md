# Refactor Plan

## Goal
Move toward the selected target architecture with minimal delivery risk.

## Guardrails
- Preserve behavior
- Avoid broad rewrites
- Prefer adapters and seams first
- Add/strengthen tests before structural moves when possible
- Stop if evidence contradicts the target

## Phase 0 — Stabilize
- Baseline tests:
- Smoke checks:
- CI checks to trust:

## Phase 1 — Create Architectural Seams
- Introduce explicit boundaries:
- Isolate provider/framework dependencies:
- Add anti-corruption layers if legacy integrations exist:

## Phase 2 — Move One Slice / Module
- Choose the first slice/module:
- Acceptance criteria:
- Rollback plan:

## Phase 3 — Expand Pattern
- Next modules/slices:
- Duplication to consolidate:
- Shared policies to extract carefully:

## Phase 4 — Enforce Architecture
- Add architecture tests:
- Add CI gates:
- Update AGENTS.md:

## Risks and Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| | | | |

## Done Criteria
- ADR approved
- First structural move merged
- Architecture tests green
- No regression in key behavior
