---
name: codex-harness
description: Design and scaffold a Codex-native harness for a repository, domain, or repeated workflow. Use when asked to create a Codex version of a Claude-style harness, define multi-role execution flows, generate prompt packs or runbooks for repeated work, or package a reusable Codex skill from a project workflow. Trigger on requests such as "Codex용 하네스 만들어줘", "이 프로젝트용 역할 분담 구조 설계해줘", "반복 작업을 Codex skill로 만들고 싶어", or "Claude harness를 Codex 방식으로 옮겨줘".
---

# Codex Harness

Build a reusable operating model for Codex work inside the current workspace.
Translate a project goal into concrete artifacts such as a blueprint, prompt pack, runbook, and optional reusable skill folder.

## Delivery Modes

Choose the lightest artifact set that solves the request:

- `Prompt pack`
Create role prompts and handoff instructions for repeated manual use.

- `Project runbook`
Create a repo-local operating guide such as `.codex-harness/blueprint.md`, `.codex-harness/runbook.md`, and `.codex-harness/prompts/`.

- `Reusable skill package`
Create a skill folder when the workflow will be reused across repositories or by repeated future prompts.

- `Automation spec`
Only propose automation when the user explicitly asks for recurring execution.

Default to repo-local artifacts first. Do not install into `~/.codex/skills` or change automations unless the user asks.

## Workflow

### 1. Inspect the actual workspace

Use `find`, `grep -r`, `ls`, and targeted file reads to understand.
If `rg` (ripgrep) is available, prefer it for speed, but do not depend on it:

- project type and stack
- repeated tasks or bottlenecks
- existing scripts, docs, prompts, or process gaps
- whether the user wants a one-off scaffold or an installable skill

If a specific external doc or repo page is referenced, read it before designing the harness.

### 2. Choose the collaboration shape

Read [architecture-patterns.md](references/architecture-patterns.md) and select the smallest pattern that fits:

- pipeline
- fan-out/fan-in
- specialist pool
- draft-review
- supervisor
- layered delegation

Respect Codex constraints while choosing:

- Do not spawn sub-agents unless the user explicitly asks for delegation or parallel agent work.
- If delegation is not explicitly allowed, encode the team as prompts, handoff files, and runbooks instead of live agents.
- Prefer one clear orchestrator document over many loosely defined files.

### 3. Generate concrete artifacts

Read [output-blueprints.md](references/output-blueprints.md) and create only the files needed for the chosen mode.

Common artifact set:

- `.codex-harness/blueprint.md`
- `.codex-harness/runbook.md`
- `.codex-harness/prompts/<role>.md`
- optional `.codex-harness/skills/<skill-name>/...`

Each role prompt should define:

- mission
- inputs
- outputs
- constraints
- handoff contract
- verification checklist

### 4. Encode decisions that survive future turns

Make the harness useful without hidden context:

- write absolute or repo-rooted paths when helpful
- spell out trigger phrases the user can reuse
- include entry prompts for common scenarios
- keep role boundaries crisp to reduce overlap
- prefer artifacts that a future Codex run can pick up cold

### 5. Validate before finishing

Check that:

- the chosen pattern matches the task shape
- files do not assume unsupported Codex features
- automation is only proposed when explicitly requested
- global skill installation is opt-in
- the prompt pack is usable by someone opening the repo later

## Default Output Shape

Use this shape unless the request clearly needs less:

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

## Trigger Examples

Treat prompts like these as strong matches:

- `이 프로젝트용 Codex 하네스 구성해줘`
- `Claude harness를 Codex 방식으로 옮겨줘`
- `반복되는 코드리뷰 흐름을 Codex skill로 패키징해줘`
- `이 저장소에서 역할별 프롬프트 팩을 만들어줘`

## References

- Read [architecture-patterns.md](references/architecture-patterns.md) to choose the workflow shape.
- Read [output-blueprints.md](references/output-blueprints.md) to scaffold the right files with consistent sections.
