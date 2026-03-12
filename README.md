# Architecture Stack Advisor

A Codex skill for architecture assessment in both greenfield and brownfield projects.

It helps an agent:
- choose and state the operating mode explicitly
- detect the current stack and repository topology
- diagnose the current architecture
- decide whether migration is justified
- recommend a target architecture with trade-offs
- suggest viable stack options without imposing them
- choose a repository structure strategy
- create governance and architecture docs
- implement only the first safe refactor or setup step

## Included contents

- `SKILL.md`: main skill instructions
- `AGENTS.md`: repository-level guidance for maintaining the skill itself
- `agents/openai.yaml`: UI metadata for Codex skill lists
- `templates/`: reusable ADR and architecture document templates
- `examples/`: example governance content
- `tests/architecture/`: placeholder area for architecture fitness guidance

## Installation

For global Codex usage, place the skill folder under:

```text
C:\Users\pdmas\.codex\skills\architecture-stack-advisor
```

Minimum required files for the installed skill:
- `SKILL.md`
- optional `agents/openai.yaml`
- any supporting folders the skill references, such as `templates/`, `examples/`, or `tests/architecture/`

## Recommended usage

Example prompt:

```text
Use $architecture-stack-advisor to inspect this repository, decide whether it is greenfield or brownfield, recommend the safest target architecture, suggest advisory stack options, choose a repository structure strategy, create the needed governance docs, and implement only the first safe refactor.
```

## Validation

Validate the skill with:

```powershell
python C:\Users\pdmas\.codex\skills\.system\skill-creator\scripts\quick_validate.py D:\Users\pdmas\OneDrive\architecture-stack-advisor
```

## Sharing

- License: `license.txt`
- Publishing example: `docs/publishing-example.md`

## Distribution notes

This repository is intentionally kept minimal and clean:
- no visual branding assets are required
- the skill is usable without extra scripts
- templates and governance files are included only where they support repeated use
