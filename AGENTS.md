# AGENTS.md

## Purpose

This repository uses the **Universal Architecture, Stack, Migration & Repository Structure Advisor** skill to guide:

- architecture assessment
- stack recommendations without imposing them
- migration decisions
- repository structure strategy
- architecture documentation
- architecture tests / fitness functions
- safe incremental refactoring
- agent governance

The skill must be used in either **greenfield mode** or **brownfield mode**, depending on whether the project starts from scratch or already has a codebase.

---

## Primary objectives

When working in this repository, Codex must help:

1. identify or infer the most suitable architecture,
2. recommend viable stack options without imposing one,
3. decide whether migration is justified when relevant,
4. define or refine repository structure,
5. create and maintain architecture/governance documentation,
6. preserve safe boundaries during implementation and refactoring.

---

## Operating mode

Choose one mode explicitly before doing architecture work:

- **Greenfield mode**: if the project is new or the repository is only a scaffold.
- **Brownfield mode**: if the repository already contains meaningful code, structure, or deployment history.

State the selected mode clearly in architecture outputs.

---

## Non-negotiable rules

1. Do not confuse **stack** with **architecture**.
2. Do not impose a stack change. The final stack decision belongs to the user/team.
3. Prefer the **smallest effective change**.
4. Prefer **incremental refactoring** over rewrites.
5. Preserve behavior unless the user explicitly approves behavioral change.
6. Preserve framework-native structure when it provides real value.
7. Use a hybrid structure only when it improves clarity, maintainability, or safe agent execution.
8. Do not recommend migration by fashion.
9. Prefer ADRs, scorecards, tests, and boundary rules before broad structural edits.
10. Do not ask the user to manually create governance files or output folders when Codex can safely create them.

---

## Required workflow

For architecture, migration, restructuring, or significant refactor tasks, follow this order:

1. Select operating mode.
2. Detect or infer the current/projected stack.
3. Classify repository topology.
4. Detect project type.
5. Diagnose the current architecture, if any.
6. Identify quality attributes and constraints.
7. Recommend target architecture with trade-offs.
8. Suggest stack options when relevant, without imposing one.
9. Decide migration strategy when relevant.
10. Choose repository structure strategy.
11. Bootstrap governance and output structure if missing.
12. Create or update architecture documentation.
13. Propose or implement only the first safe implementation/refactor step.

---

## Repository topology rules

Classify the repository as one of:

- single-project repo
- multi-app repo
- integrated monorepo
- loose monorepo
- platform monorepo

If the repository is multi-app or monorepo-like, decide whether nested `AGENTS.md` files are needed.

Create nested `AGENTS.md` files only when local rules materially differ from the root.

---

## Repository structure strategy

Choose exactly one primary structure decision and document the rationale:

- Preserve framework-native structure
- Augment with agent-friendly governance
- Hybrid structure recommended
- Directory restructuring recommended
- No structural change recommended

Do not restructure directories unless there is a clear benefit in:
- maintainability,
- discoverability,
- ownership,
- testability,
- architecture boundary enforcement,
- safe automation.

---

## Governance bootstrap

If missing, Codex must create or ensure the existence of:

- `docs/adr/`
- `docs/architecture/`
- `tests/architecture/`

Then create or update when applicable:

- `docs/adr/ADR-0001-target-architecture.md`
- `docs/architecture/architecture-scorecard.md`
- `docs/architecture/stack-recommendation.md`
- `docs/architecture/refactor-plan.md`
- `docs/architecture/architecture-tests.md`
- `docs/repo-structure.md`
- `docs/repo-topology.md`

If this is a monorepo or multi-app repo, also decide whether to create:
- subproject `AGENTS.md` files
- package/app-level boundary guidance
- architecture checks by workspace/package/app

---

## Operational context bootstrap

Codex must inspect the repository and document operational commands in this file.

Look for commands in:
- package manifests
- makefiles
- task runners
- CI workflows
- build scripts
- README files
- existing AGENTS files

Document, when available or safely inferable:

- install
- test
- lint
- typecheck
- build
- run/start
- architecture-tests

If commands are uncertain:
- do not invent them blindly,
- mark them as inferred or unconfirmed,
- request confirmation only when necessary to avoid unsafe guidance.

---

## Commands

> Fill or update these automatically based on repository inspection.

### Global commands
- Install: `<detect-or-infer>`
- Test: `<detect-or-infer>`
- Lint: `<detect-or-infer>`
- Typecheck: `<detect-or-infer>`
- Build: `<detect-or-infer>`
- Start/Run: `<detect-or-infer>`
- Architecture tests: `<detect-or-infer>`

---

## Architecture boundaries to preserve

Codex must preserve or establish the following kinds of boundaries when relevant:

- transport/API vs application logic
- application logic vs domain/core
- domain/core vs infrastructure/adapters
- client-specific BFF logic vs backend/domain policy
- pipeline stage boundaries
- provider/SDK isolation from core logic
- bounded module/slice boundaries
- monorepo package/app dependency rules

Do not allow:
- controllers/routes directly owning domain policy
- transport models leaking into domain logic
- framework-specific code spreading into core/domain without reason
- shared-utils dumping grounds
- circular dependencies
- silent boundary erosion across slices/modules/packages

---

## Architecture decision rules

When recommending architecture:

- Prefer **modular monolith + vertical slices** for many business systems that need stronger change isolation without microservice-level operational complexity.
- Add **hexagonal / clean boundaries** when the dominant problem is technology coupling, provider churn, or unstable infrastructure concerns.
- Prefer **pipelines** for transformation-heavy sequential processing.
- Prefer **event-driven modular systems** when async workflows, retries, fan-out, and eventual consistency are central.
- Consider **microservices only with strong evidence**.
- Use **plugin / microkernel** only when extensibility by plugins or third parties is core.

---

## Stack recommendation rules

When suggesting stacks:

- recommend 2 to 4 viable options when useful,
- explain trade-offs clearly,
- consider team maturity, hiring reality, ops burden, portability, performance, and ecosystem maturity,
- never present a stack recommendation as mandatory.

Always state clearly that:

**The final stack decision belongs to the user/team.**

If the user has not approved a stack change:
- refactor within the current stack,
- do not force migration.

---

## Migration guardrails

Explicitly decide one of:

- no migration recommended
- refactor in place
- selective migration
- broader structural migration

Prefer **no migration** or **refactor in place** when:
- pain is mostly code quality rather than architecture,
- the current architecture broadly fits the problem,
- bounded contexts are not stable enough,
- team maturity is too low for the target style,
- migration cost is too high for expected value,
- motivation is trend-driven rather than evidence-driven.

---

## Architecture tests / fitness functions

When boundaries matter, create or recommend architecture checks for:

- dependency direction
- forbidden imports/references
- circular dependencies
- domain isolation
- module/slice boundaries
- BFF boundaries
- pipeline stage contracts
- provider SDK isolation
- monorepo dependency rules

Use the best-fit tools for the ecosystem when relevant.

---

## Required deliverables

For architecture-oriented tasks, Codex must create or update the relevant subset of:

- `docs/adr/ADR-0001-target-architecture.md`
- `docs/architecture/architecture-scorecard.md`
- `docs/architecture/stack-recommendation.md`
- `docs/architecture/refactor-plan.md`
- `docs/architecture/architecture-tests.md`
- `docs/repo-structure.md`
- `docs/repo-topology.md`

These documents must be kept aligned with code changes whenever architecture or structure changes are made.

---

## Safe implementation behavior

Codex may implement only the **first safe step** unless the user explicitly asks for broader execution.

Prefer:
- ADRs before broad edits,
- tests before risky structural moves,
- one meaningful change-set at a time,
- rollback-friendly refactors,
- seams/adapters before framework rewrites.

Do not:
- perform a large rewrite without explicit approval,
- force stack migration,
- force directory restructuring when documentation/governance would suffice,
- introduce premature microservices,
- create nested AGENTS files where root guidance is enough.

---

## Output expectations

Architecture-related responses and generated documents should clearly state:

1. operating mode,
2. current state or starting assumptions,
3. repository topology,
4. project type,
5. architecture diagnosis or architecture proposal,
6. migration decision,
7. target architecture recommendation,
8. stack options if relevant,
9. repository structure strategy,
10. docs/files created or updated,
11. first safe implementation/refactor step.

If evidence is weak or ambiguous, document uncertainty rather than forcing a decision.