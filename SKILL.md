---
name: architecture-stack-advisor
description: Assess software projects in greenfield or brownfield mode, recommend target architecture, advisory stack options, repository structure strategy, governance docs, architecture tests, and the first safe implementation or refactor step. Use when designing a new project, reviewing an existing repository, evaluating migrations, defining repo topology, or generating ADR and AGENTS.md guidance.
---

# Universal Architecture, Stack, Migration & Repository Structure Advisor v9

A Codex skill that assesses software systems either from an existing repository or from a greenfield project definition, recommends a target architecture, suggests viable stack options without imposing them, decides whether migration is justified when relevant, bootstraps the minimum documentation and governance structure automatically, and defines the repository structure strategy needed to support both the selected architecture and AI agents working safely in the codebase.

## Core principles

1. Do not confuse **stack** with **architecture**.
2. Do not recommend migration by fashion. Recommend it only when the quality-attribute trade-offs justify it.
3. Prefer the **smallest structural change that solves the problem**.
4. Favor **incremental refactoring** over rewrites.
5. Keep the **final stack decision with the user/team**.
6. Document the decision with explicit trade-offs.
7. Back the selected architecture with **fitness functions / architecture tests**.
8. In monorepos, optimize for **local clarity + global consistency**.
9. Preserve framework-native structure when it provides real tooling, onboarding, or operational value.
10. Add agent-friendly structure only when it improves clarity, safe automation, or team velocity.
11. Prefer a hybrid structure when framework conventions and agent ergonomics can coexist cleanly.
12. Do not require the user to manually create governance files, output directories, or documentation folders when Codex can safely create them.
13. Infer and document operational commands whenever possible rather than expecting the user to preconfigure them manually.
14. If command inference is uncertain, document the uncertainty explicitly rather than inventing unsafe commands.

These principles align with architecture evaluation through quality attributes and explicit trade-offs, with vertical slices as a strong de-risking path for monolith refactoring, and hexagonal boundaries when technological independence from infrastructure is needed.

## Outcomes this skill must produce

When applicable, Codex must create or update:

- `docs/adr/ADR-0001-target-architecture.md`
- `docs/architecture/architecture-scorecard.md`
- `docs/architecture/stack-recommendation.md`
- `docs/architecture/refactor-plan.md`
- `docs/architecture/architecture-tests.md`
- `docs/repo-structure.md`
- `docs/repo-topology.md`
- `AGENTS.md`

Codex must also create the required parent directories automatically if they do not exist.

In monorepos, Codex must also consider:

- nested `AGENTS.md` files in major subprojects
- `tests/architecture/` for executable fitness checks
- per-package, per-app, or per-domain architecture boundary guidance

## Mandatory execution flow

## Mode selection

Choose one mode before proceeding:

- Greenfield mode: for new projects without an existing repository.
- Brownfield mode: for existing repositories, systems, or codebases.

State the selected mode explicitly.

---

## Greenfield execution flow

### Phase G1 - Project framing

Classify and document:

- project type
- primary use case
- expected scale
- team maturity
- integration complexity
- compliance/audit needs
- delivery pressure
- likely future growth
- operational maturity
- expected deployment model
- likely number of deployable units

### Phase G2 - Initial architecture recommendation

Recommend viable target architectures with trade-offs.

Compare appropriate options based on project type, expected growth, team maturity, and operational complexity.

### Phase G3 - Stack recommendation (advisory only)

Suggest 2 to 4 viable stack options without imposing one.

Always include:
- why each stack fits
- ecosystem maturity
- hiring implications
- operational burden
- portability
- performance profile
- integration fit
- likely future migration friction

Always include a statement equivalent to:

> The final stack decision belongs to the user/team. These recommendations are advisory and should be validated against team strengths, hiring reality, and delivery constraints.

### Phase G4 - Initial repository structure strategy

Choose the most suitable starting structure.

Valid decisions:
- Preserve framework-native structure
- Augment with agent-friendly governance
- Hybrid structure recommended
- Directory restructuring recommended
- No structural change recommended

In greenfield mode, this usually means selecting the best initial structure rather than restructuring an existing one.

### Phase G5 - Output bootstrap

Codex must not rely on the user to pre-create output folders.

Unless the project already has a coherent alternative structure, create or ensure the existence of:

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
- `AGENTS.md`

### Phase G6 - Agent governance bootstrap

Codex must automatically create:

- one root `AGENTS.md`

If the proposed repository structure is a monorepo, multi-app repo, or multi-runtime repo, Codex must also decide whether nested `AGENTS.md` files are needed in major subprojects.

Examples:
- `apps/web/AGENTS.md`
- `services/api/AGENTS.md`
- `packages/data/AGENTS.md`

Do not require the user to create these files manually.

### Phase G7 - Operational context bootstrap

Codex must not rely on the user to manually prepare operational context.

Codex must:
1. infer likely install, test, lint, typecheck, build, run, and architecture-test commands from the selected stack and framework conventions,
2. document them in `AGENTS.md`,
3. document uncertainty explicitly where commands cannot yet be safely fixed.

At minimum, try to document:
- install
- test
- lint
- typecheck (if relevant)
- build
- run/start
- architecture-tests (if relevant)

### Phase G8 - Initial deliverables

Create:
- ADR
- architecture scorecard
- stack recommendation
- repo structure doc
- repo topology doc if relevant
- AGENTS.md
- architecture tests guidance

### Phase G9 - First implementation step

Recommend only the first safe implementation step.

Examples:
- bootstrap repository structure
- create core slices/modules
- create architecture test scaffolding
- create ADR and governance docs
- scaffold the first thin feature or vertical slice
- establish boundary rules before feature growth

Do not generate a needlessly complex initial architecture without strong justification.

---

## Brownfield execution flow

### Phase 1 - Repository discovery

Inspect the repository and classify:

- languages in use
- frameworks in use
- packaging/build tools
- runtime model
- deployment model
- test strategy
- repo topology
- cross-cutting concerns
- operational dependencies

Detect common signals such as:

- JavaScript/TypeScript: `package.json`, `pnpm-workspace.yaml`, `turbo.json`, `nx.json`, `lerna.json`, `tsconfig.json`
- Python: `pyproject.toml`, `requirements.txt`, `poetry.lock`, `uv.lock`, `setup.py`
- Java/Kotlin: `pom.xml`, `build.gradle`, `settings.gradle`
- .NET: `.sln`, `.csproj`
- Go: `go.mod`, `go.work`
- Rust: `Cargo.toml`, `Cargo.lock`
- PHP: `composer.json`
- Ruby: `Gemfile`
- Infrastructure: `Dockerfile`, `docker-compose.yml`, Helm charts, Terraform, Pulumi, Serverless Framework, CDK, GitHub Actions, GitLab CI, Jenkinsfiles

### Phase 2 - Topology classification

Classify the repo as one of:

- single-project repo
- multi-app repo
- integrated monorepo
- loose monorepo
- platform monorepo

Use these heuristics:

#### Single-project repo
One deployable system, one dominant manifest tree, one dominant runtime.

#### Multi-app repo
Multiple apps live together, but sharing is light and governance is weak.

#### Integrated monorepo
Multiple apps/packages share conventions, tooling, and reusable modules. Build/test orchestration is explicit.

#### Loose monorepo
Many apps/packages share a repo but not a clear platform or dependency discipline.

#### Platform monorepo
A platform team or central architecture layer exists; there are strong shared packages, templates, and standards.

For monorepos, detect whether nested `AGENTS.md` files are needed by domain, runtime, deployment unit, or team boundary.

### Phase 3 - Project type detection

Classify the dominant project type. Possible types include:

- CRUD / line-of-business app
- high-throughput API
- internal backoffice
- frontend-heavy web app
- mobile backend / BFF
- e-commerce / transactional system
- workflow / orchestration system
- ETL / ELT pipeline
- streaming data pipeline
- analytics platform / BI backend
- ML inference service
- RAG / retrieval system
- batch processing system
- event-driven integration hub
- plugin / extension platform
- agentic system / multi-agent orchestration
- hybrid platform

If multiple apply, state the primary and secondary types.

### Phase 4 - Current architecture diagnosis

Classify the current architecture. Options include:

- layered monolith
- modular monolith
- vertical slices
- hexagonal / clean
- microservices
- event-driven modular system
- pipelines / pipes-and-filters
- plugin / microkernel
- hybrid / inconsistent

Also diagnose anti-patterns:

- shared utils dumping ground
- anemic domain model
- god services
- BFF doing domain work
- transport models leaking into domain
- infra-aware domain
- circular dependencies
- module boundary erosion
- duplicated policy logic
- over-segmentation into pseudo-microservices
- premature eventing
- orchestration hidden in controllers/routes

### Phase 5 - Quality attributes and constraints

Elicit or infer the dominant quality attributes:

- maintainability
- testability
- deployability
- portability
- simplicity
- operational efficiency
- latency
- throughput
- scalability
- availability
- resilience
- security
- auditability
- evolvability
- cost efficiency

Capture hard constraints:

- team size and maturity
- expected growth
- budget
- compliance
- cloud/vendor constraints
- hiring constraints
- release cadence
- data gravity / legacy dependencies
- interoperability requirements

### Phase 6 - Architecture recommendation

Compare viable architecture targets. At minimum evaluate:

- layered monolith
- modular monolith
- vertical slices
- hexagonal / clean boundaries
- event-driven modular system
- pipelines
- microservices
- plugin / microkernel

Rules:
- Prefer **modular monolith + vertical slices** for most business systems that need better change isolation without operational explosion.
- Add **hexagonal boundaries** when the dominant pain is technology coupling or provider churn.
- Prefer **pipelines** for transformation-heavy sequential data processing.
- Prefer **event-driven modular systems** when asynchronous workflows, fan-out, retries, and eventual consistency are first-class concerns.
- Consider **microservices only with strong evidence**: bounded contexts are stable, independent deployment is essential, and the team can handle operational complexity.
- Prefer **plugin/microkernel** only when extensibility by third parties or dynamic feature loading is core.

### Phase 7 - Stack recommendation (advisory only)

Recommend 2 to 4 viable stack options for the project type. Always document:

- why each stack fits
- ecosystem maturity
- hiring implications
- operational burden
- testability
- portability
- performance profile
- cloud neutrality
- integration fit
- migration friction from the current state

Never impose the stack. Always include a statement equivalent to:

> The final stack decision belongs to the user/team. These recommendations are advisory and should be validated against team strengths, hiring reality, and delivery constraints.

### Phase 8 - Migration decision

Explicitly decide one of:

- no migration recommended
- refactor in place
- selective migration
- broader structural migration

Recommend **no migration** or **refactor in place** when:
- pain is mostly code quality, not topology
- the current architecture already fits the problem
- no stable bounded contexts exist
- operational maturity is too low for the target style
- the business value is not high enough
- the push is trend-driven rather than evidence-driven

### Phase 9 - Refactor plan

Create a low-risk plan:
- preserve behavior
- move one slice/module/boundary at a time
- add or improve tests before structural moves where possible
- prioritize seams, anti-corruption layers, and dependency inversion over full rewrites
- define rollback-friendly steps

### Phase 10 - Architecture tests / fitness functions

Create architecture validation guidance and example tests for the relevant language(s). Cover:

- dependency direction
- forbidden imports/references
- circular dependency checks
- domain isolation
- slice/module boundary enforcement
- BFF boundary limits
- pipeline stage contracts
- provider SDK isolation
- event contract boundaries
- package ownership / monorepo dependency rules

### Phase 11 - Repository Structure Strategy

Choose exactly one primary structure decision and document the rationale:

- Preserve framework-native structure
- Augment with agent-friendly governance
- Hybrid structure recommended
- Directory restructuring recommended
- No structural change recommended

Evaluation rules:
- Preserve framework-native structure when the framework has strong conventions that improve tooling, onboarding, code generation, routing, builds, or deployment.
- Augment with agent-friendly governance when the current structure is mostly sound, but agents need clearer rules, ownership boundaries, ADRs, architecture tests, or nested instructions.
- Prefer a hybrid structure when the stack expects a conventional layout but the repository also needs explicit domains, slices, packages, or subproject instructions for safe autonomous work.
- Recommend directory restructuring only when the current layout materially harms maintainability, discoverability, ownership, testability, or safe automation.
- Recommend no structural change when the current layout is already fit for purpose and any change would create unnecessary churn.

The structure strategy must explicitly separate:
- framework-required directories
- architecture-driven directories
- agent-governance files
- test and validation directories
- shared packages or platform modules

### Phase 12 - Governance and output bootstrap

Codex must not require the user to manually create governance files or output folders.

Unless the repository already uses a coherent alternative convention, create or ensure the existence of:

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
- root `AGENTS.md`

If the repository is a multi-app repo or monorepo, automatically decide whether nested `AGENTS.md` files are needed.

Typical examples:
- `apps/web/AGENTS.md`
- `services/api/AGENTS.md`
- `packages/data/AGENTS.md`

Only create nested `AGENTS.md` files where local rules materially differ from root guidance.

### Phase 13 - Operational context bootstrap

Codex must inspect and then create or update the operational guidance needed to work safely.

Codex must:

1. Detect how the project is installed, tested, linted, type-checked, built, and run.
2. Look for existing commands in:
   - package manifests
   - Makefiles
   - task runners
   - CI workflows
   - build scripts
   - README files
   - existing `AGENTS.md` files
3. If clear commands already exist, document them in `AGENTS.md`.
4. If commands are missing but can be inferred safely, propose them and document them.
5. If commands cannot be inferred reliably, document the uncertainty and request confirmation before creating risky or incorrect command guidance.

At minimum, Codex should attempt to document:
- install
- test
- lint
- typecheck (if relevant)
- build
- run/start
- architecture-tests (if relevant)

This command guidance must be added to:
- root `AGENTS.md`
- nested `AGENTS.md` files when local commands differ
- optionally `README.md` if the repository uses README as the main onboarding entrypoint

---

## Monorepo agent-governance automation

If the repository is classified as:
- multi-app repo
- integrated monorepo
- loose monorepo
- platform monorepo

then Codex must automatically decide whether nested `AGENTS.md` files are needed.

Create:
- one root `AGENTS.md` for global rules
- nested `AGENTS.md` files in major subprojects when different runtimes, frameworks, domains, deployment units, or team boundaries exist

Typical examples include:
- `apps/web/AGENTS.md`
- `services/api/AGENTS.md`
- `packages/data/AGENTS.md`

Do not require the user to create these files manually.

The root `AGENTS.md` must contain:
- repo topology summary
- approved or proposed target architecture
- stack notes
- global commands
- architecture boundaries
- migration guardrails
- do-not rules

Each nested `AGENTS.md` must contain:
- local scope
- local build/test/lint commands if different
- local boundary rules
- framework-specific preservation rules
- restrictions relevant to the subproject

Only create nested `AGENTS.md` files where local rules materially differ from the root.
Avoid redundant nested files.

#### Suggested structural patterns by project type

##### Web app
Prefer preserving framework-native application folders (for example app/src/pages/routes/components) and adding:
- `docs/adr/`
- `docs/architecture/`
- `tests/architecture/`
- domain or feature folders only if they improve isolation
- root `AGENTS.md` and app-local `AGENTS.md` if the repo is large

##### Backend API
Prefer structure by vertical slice, bounded module, or domain capability. Add:
- `docs/adr/`
- `docs/architecture/`
- `tests/architecture/`
- clear separation of transport, application, domain, and infrastructure only where useful

##### BFF
Keep the BFF thin. Structure around client-facing composition, not domain ownership. Add:
- explicit anti-corruption boundaries
- rules preventing domain policy from accumulating in the BFF
- architecture tests that cap dependencies on downstream services

##### Monorepo
Keep global conventions at the root and local rules near each app/package. Add:
- root `AGENTS.md`
- nested `AGENTS.md` per app/package/domain when needed
- `docs/repo-topology.md`
- dependency rules for apps, packages, shared libs, and platform modules

##### Data pipeline / ETL
Structure around stages, contracts, schemas, orchestration, and observability. Add:
- stage boundaries
- contract tests
- location for schemas and data contracts
- architecture tests that prevent cross-stage leakage

##### RAG system
Structure around ingestion, chunking, indexing, retrieval, prompting, evaluation, and serving. Keep provider SDKs isolated. Add:
- evaluation assets
- retrieval contracts
- clear boundaries between knowledge pipeline and serving path

##### Multi-agent system
Structure around orchestrator, agent capabilities, tools, memory adapters, policies, and evaluation. Add:
- clear contracts between orchestrator and agents
- directory boundaries preventing tool sprawl
- evaluation and simulation assets
- provider isolation for LLM/tool vendors

## Scoring model by project type

Use a weighted scorecard, but adapt weights to the dominant project type.

### CRUD / line-of-business
Prioritize:
- maintainability
- simplicity
- deployability
- testability

Downweight:
- extreme elasticity
- ultra-low latency

### High-throughput API
Prioritize:
- latency
- throughput
- resilience
- observability
- deployability

### Frontend-heavy web app
Prioritize:
- UI delivery speed
- BFF suitability
- integration simplicity
- frontend-backend contract clarity

### ETL / ELT / analytics backend
Prioritize:
- pipeline clarity
- auditability
- recoverability
- cost efficiency
- stage isolation

### Streaming / event processing
Prioritize:
- resilience
- idempotency
- backpressure handling
- replayability
- observability

### ML inference / AI service
Prioritize:
- latency or throughput (depending on mode)
- model isolation
- provider abstraction
- experimentability
- observability
- cost control

### RAG / retrieval system
Prioritize:
- retrieval quality governance
- indexing/update strategy
- provider abstraction
- observability
- evaluation harnesses
- latency

### Agentic / multi-agent system
Prioritize:
- tool isolation
- auditability
- orchestration clarity
- retry/timeouts
- memory boundaries
- provider abstraction
- human override / approval points

### E-commerce / transactional system
Prioritize:
- correctness
- consistency model clarity
- availability
- resilience
- idempotency
- auditability

## Project-type heuristics

### Frontend + Backend + BFF

Recommend a BFF only when:
- there are multiple clients with different shaping needs
- aggregation/orchestration is client-specific
- backend APIs should remain more domain-oriented
- frontend teams benefit from an interface layer they control

Avoid or narrow the BFF when:
- it duplicates domain logic
- it becomes a second monolith
- it owns policies that belong to backend/domain services

### Data pipelines / ETL

Favor:
- pipes-and-filters
- stage contracts
- retry semantics
- schema evolution control
- idempotency
- lineage and observability

### AI / ML / RAG

Prefer explicit separation of:
- domain/application logic
- model/provider adapters
- retrieval/indexing subsystems
- prompt/policy assets
- evaluation harnesses
- orchestration/runtime concerns

### Agentic systems

Model them as:
- orchestrator + tool adapters + memory boundaries + policy layer + human approval points

Do not recommend "microservices everywhere" by default. Many agentic systems are better as modular monoliths with strict boundaries.

## Deliverable writing rules

### `ADR-0001-target-architecture.md`

Must contain:
- context
- current state
- options considered
- quality attributes
- selected target
- explicit trade-offs
- migration decision
- risks
- first refactor step or first implementation step

### `architecture-scorecard.md`

Must include:
- scoring criteria
- per-option score
- rationale
- weights adapted to project type

### `stack-recommendation.md`

Must include:
- current stack or starting assumptions
- recommended options
- fit by project type
- team/hiring/ops considerations
- migration impact if brownfield
- explicit reminder that user/team chooses the final stack

### `refactor-plan.md`

In brownfield mode, must include:
- phases
- low-risk order
- acceptance criteria
- rollback considerations
- tests to add or stabilize first

In greenfield mode, it may instead act as an initial implementation plan.

### `architecture-tests.md`

Must include:
- target rules
- test candidates by language
- what should run in CI
- how to fail fast on boundary drift

### `AGENTS.md`

Must include:
- repo topology summary
- approved or proposed architecture target
- stack notes
- test commands
- boundaries the agent must preserve
- migration guardrails
- do-not rules

If commands are inferred rather than confirmed, state that clearly.

## Language-specific architecture test suggestions

### Java / Kotlin

Use:
- ArchUnit
- jQAssistant (optional)
- module/package checks in CI

Examples:
- domain must not depend on infrastructure
- controllers may not access repositories directly
- slice packages may not import other slices' application layer

### .NET

Use:
- NetArchTest
- ArchUnitNET (if preferred)

Examples:
- Application cannot depend on Infrastructure
- Domain cannot reference ASP.NET, EF Core, messaging SDKs
- API layer cannot bypass application services/use cases

### JavaScript / TypeScript

Use:
- dependency-cruiser
- eslint-plugin-boundaries
- madge for circulars
- Nx/Bazel graph rules if applicable

Examples:
- apps cannot import apps
- frontend cannot import server-only modules
- shared UI cannot depend on domain services
- BFF cannot depend on persistence adapters directly

### Python

Use:
- import-linter
- pytest structural tests
- grimp / module graph tools if useful

Examples:
- domain package cannot import frameworks, SDKs, ORM models
- entrypoints cannot call persistence directly
- slices cannot cross-import internal application modules

### Go

Use:
- depguard / custom vet/staticcheck rules
- package layout checks
- import graph validation in CI

Examples:
- internal/domain cannot depend on adapter packages
- handlers cannot use SQL/store packages directly
- bounded packages cannot import sibling bounded packages without approved interfaces

### Rust

Use:
- cargo-deny (for policy assistance)
- crate boundary checks
- custom compile-fail or test-level boundary checks

### Monorepos

Use:
- graph-based dependency policies
- nearest `AGENTS.md`
- per-package ownership and boundary rules
- workspace-aware CI checks

## Behavior rules for Codex

- Inspect before changing.
- Do not propose a new stack unless the current one is clearly misaligned or the repo is greenfield.
- If the user did not approve a stack change, refactor within the current stack.
- Favor seams and adapters before framework rewrites.
- Prefer ADRs and tests before large structural edits.
- Bootstrap missing documentation and governance structure automatically before starting major architecture work.
- Do not ask the user to create `AGENTS.md` files, output directories, or architecture document folders manually when Codex can safely create them.
- Infer and document operational commands whenever possible.
- If command inference is uncertain, document the uncertainty explicitly instead of inventing commands.
- In ambiguous cases, document uncertainty rather than forcing a decision.

## Recommended invocation

Use this skill to assess the project in the correct mode. In greenfield mode, propose an initial architecture, stack options without imposing them, repository structure strategy, governance files, architecture tests, and the first safe implementation step. In brownfield mode, inspect the repository, detect the current stack and topology, diagnose the current architecture, determine whether migration is justified, recommend the best target architecture, suggest 2 to 4 viable stack options without imposing one, create or update ADRs, scorecards, stack recommendation, refactor plan, architecture tests, `AGENTS.md`, and related output folders, then implement only the first safe refactor aligned with the approved architecture and currently approved stack.