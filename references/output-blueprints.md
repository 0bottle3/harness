# Output Blueprints

Use this file when generating repo-local Codex harness artifacts.

## Table of Contents

1. Blueprint File
2. Runbook File
3. Role Prompt Files
4. Reusable Skill Package
5. Prompt Starters

## Blueprint File

Recommended path:
- `.codex-harness/blueprint.md`

Include these sections:
- goal
- scope
- chosen pattern
- roles
- inputs and outputs
- escalation points
- validation approach

Use this file as the source of truth for the harness design.

## Runbook File

Recommended path:
- `.codex-harness/runbook.md`

Include these sections:
- how to start
- which prompt to use first
- when to switch roles
- how to hand off outputs
- how to verify completion

Keep it procedural and short enough to use mid-task.

## Role Prompt Files

Recommended path:
- `.codex-harness/prompts/<role>.md`

Each prompt file should include:
- role name
- mission
- responsibilities
- allowed tools or evidence sources
- required output format
- handoff requirements
- stop conditions

Suggested starter roles:
- `orchestrator.md`
- `analyst.md`
- `builder.md`
- `reviewer.md`

Only create roles that the workflow actually needs.

## Reusable Skill Package

Create a nested skill package only when the user wants a repeatable Codex capability beyond the current repo.

Recommended path:
- `.codex-harness/skills/<skill-name>/`

Recommended contents:
- `SKILL.md`
- `references/`
- optional `scripts/`

Do not install it globally unless the user explicitly asks to place it in `~/.codex/skills`.

## Prompt Starters

Useful starter prompts to include in `runbook.md` or a dedicated prompt file:

- `이 저장소를 스캔해서 Codex 하네스 청사진을 만들어줘.`
- `이 청사진에 맞춰 역할별 프롬프트 파일을 생성해줘.`
- `반복 작업 하나를 골라 재사용 가능한 Codex skill 패키지로 추출해줘.`
- `이 하네스를 실제 작업에 맞게 더 가볍게 줄여줘.`
