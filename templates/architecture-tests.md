# Architecture Tests / Fitness Functions

## Target Rules
List the architectural rules that must remain true.

Example categories:
- Domain must not depend on infrastructure
- Controllers/handlers/routes may not bypass use cases/application services
- Slices/modules may not import across forbidden boundaries
- BFF may not own domain policy
- Provider SDKs must be isolated behind adapters
- Pipeline stages must communicate via approved contracts

## Language-Specific Suggestions

### Java / Kotlin
- ArchUnit rules for package dependencies
- Optional module-graph enforcement
- CI on every PR

### .NET
- NetArchTest or ArchUnitNET
- Layer dependency assertions
- CI on every PR

### JavaScript / TypeScript
- dependency-cruiser
- eslint-plugin-boundaries
- madge circular dependency checks
- Nx/Bazel graph constraints where applicable

### Python
- import-linter
- pytest structural tests
- optional graph checks

### Go
- package import restrictions
- static analysis / depguard
- CI graph validation

## Example Rule Matrix
| Rule | Why | How to verify | CI gate |
|---|---|---|---|
| Domain isolated from infra | Protect business core | import-linter / ArchUnit / NetArchTest | Required |
| No circular dependencies | Reduce hidden coupling | madge / dep graph tool | Required |
| BFF cannot use persistence adapters directly | Keep BFF thin | boundary test | Required |
| Pipeline stages use approved contracts only | Recoverability/auditability | schema + boundary test | Required |

## Suggested First Tests
Pick 3 to 5 architecture rules that are easy to automate and high value.

## CI Integration
Specify which commands should run and what should fail the build.
