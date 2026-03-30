# Codex Harness

Codex-native harness builder for repositories, domains, and repeated workflows.

English | [한국어](README_KO.md) | [日本語](README_JA.md)

## Overview

Codex Harness is a meta-skill for Codex. It analyzes a project, chooses an appropriate collaboration pattern, and scaffolds lightweight operating artifacts such as prompt packs, runbooks, and optional reusable skills.

Instead of copying Claude-specific `.claude/agents` and `.claude/skills` conventions directly, this project adapts the same idea to Codex-native primitives:

- `SKILL.md` for reusable skill behavior
- repo-local blueprint and runbook files
- role-based prompt packs
- optional nested skill packages for repeatable workflows

## What It Generates

Depending on the request, Codex Harness can generate:

- `.codex-harness/blueprint.md`
- `.codex-harness/runbook.md`
- `.codex-harness/prompts/<role>.md`
- `.codex-harness/skills/<skill-name>/`

Typical roles include:

- `orchestrator`
- `analyst`
- `builder`
- `reviewer`

## Core Features

- Collaboration pattern selection for pipeline, fan-out/fan-in, specialist pool, draft-review, supervisor, and layered delegation flows
- Prompt pack generation for repeated role-based work
- Repo-local runbook generation so future Codex runs can pick up the workflow with low context
- Optional reusable Codex skill packaging for workflows that should survive beyond one repository
- Codex-aware constraints so the harness does not assume unsupported agent-team features by default

## Workflow

1. Inspect the actual workspace.
2. Choose the lightest collaboration pattern that fits.
3. Generate concrete repo-local artifacts.
4. Encode reusable prompts and handoff contracts.
5. Validate that the design matches Codex constraints.

## Installation

### Option 1: Use from this repository

Keep this repository as-is and point Codex to the repository root when needed.

### Option 2: Install as a local Codex skill

Copy this repository into your local Codex skills directory under the folder name `codex-harness`:

```bash
cp -R harness "${CODEX_HOME:-$HOME/.codex}/skills/codex-harness"
```

After that, Codex can auto-discover the skill from its metadata.

## Usage

Use prompts such as:

```text
Create a Codex harness for this repository.
```

```text
Translate this Claude-style harness into a Codex-native workflow.
```

```text
Build a reusable Codex skill for this repeated code review workflow.
```

```text
Generate a role-based prompt pack for this project.
```

## Architecture Patterns

Codex Harness chooses from these patterns:

- `Pipeline` for ordered, step-dependent work
- `Fan-Out/Fan-In` for parallel analysis and synthesis
- `Specialist Pool` for router-based expert selection
- `Draft-Review` for generation plus explicit quality review
- `Supervisor` for dynamic coordination
- `Layered Delegation` for multi-level ownership

See [references/architecture-patterns.md](references/architecture-patterns.md).

## Repository Structure

```text
.
├── SKILL.md
├── README.md
├── README_KO.md
├── README_JA.md
├── agents/
│   └── openai.yaml
└── references/
    ├── architecture-patterns.md
    └── output-blueprints.md
```

## Example Output

```text
<repo>/
└── .codex-harness/
    ├── blueprint.md
    ├── runbook.md
    ├── prompts/
    │   ├── orchestrator.md
    │   ├── analyst.md
    │   ├── builder.md
    │   └── reviewer.md
    └── skills/
        └── <optional-skill>/
            ├── SKILL.md
            └── references/
```

## Important Notes

- This project is designed for Codex, not Claude Code plugin internals.
- It does not assume live multi-agent orchestration unless the user explicitly asks for delegated or parallel agent work.
- The default output is documentation and prompt infrastructure that Codex can reuse reliably in later runs.

## License

This repository is licensed under Apache 2.0. See [LICENSE](LICENSE).
