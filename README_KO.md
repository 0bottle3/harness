# Codex Harness

저장소, 도메인, 반복 워크플로우를 위한 Codex 네이티브 하네스 빌더입니다.

[English](README.md) | 한국어 | [日本語](README_JA.md)

## 개요

Codex Harness는 Codex용 메타 스킬입니다. 프로젝트를 분석하고, 적절한 협업 패턴을 고른 뒤, 프롬프트 팩, 런북, 재사용 가능한 스킬 같은 가벼운 운영 산출물을 생성합니다.

이 프로젝트는 Claude 전용 `.claude/agents`, `.claude/skills` 구조를 그대로 복제하지 않습니다. 대신 같은 아이디어를 Codex에 맞는 방식으로 옮깁니다.

- 재사용 가능한 동작을 위한 `SKILL.md`
- 저장소 내부에서 바로 쓸 수 있는 blueprint, runbook 문서
- 역할 기반 프롬프트 팩
- 반복 작업용 중첩 스킬 패키지

## 생성 산출물

요청에 따라 다음과 같은 파일을 생성할 수 있습니다.

- `.codex-harness/blueprint.md`
- `.codex-harness/runbook.md`
- `.codex-harness/prompts/<role>.md`
- `.codex-harness/skills/<skill-name>/`

대표 역할 예시는 다음과 같습니다.

- `orchestrator`
- `analyst`
- `builder`
- `reviewer`

## 핵심 기능

- 파이프라인, 팬아웃/팬인, 전문가 풀, 초안-리뷰, 감독자, 계층형 위임 패턴 중 적절한 협업 구조 선택
- 반복 작업을 위한 역할별 프롬프트 팩 생성
- 이후 Codex 실행에서도 다시 활용할 수 있는 저장소 로컬 런북 생성
- 여러 저장소에서 재사용할 수 있는 Codex 스킬 패키지화 지원
- Codex 제약을 반영해, 기본적으로 지원되지 않는 기능을 전제하지 않도록 설계

## 워크플로우

1. 실제 워크스페이스를 조사합니다.
2. 가장 가벼우면서도 적절한 협업 패턴을 고릅니다.
3. 저장소 로컬 산출물을 생성합니다.
4. 재사용 가능한 프롬프트와 핸드오프 규약을 문서화합니다.
5. 설계가 Codex 제약과 맞는지 검증합니다.

## 설치

### 방법 1: 이 저장소에서 직접 사용

저장소를 그대로 두고 필요할 때 Codex가 저장소 루트를 참조하게 할 수 있습니다.

### 방법 2: 로컬 Codex 스킬로 설치

이 저장소 전체를 `codex-harness` 이름으로 로컬 Codex 스킬 디렉터리에 복사합니다.

```bash
cp -R harness "${CODEX_HOME:-$HOME/.codex}/skills/codex-harness"
```

그 후 Codex가 메타데이터를 통해 스킬을 자동 인식할 수 있습니다.

## 사용 예시

다음과 같은 프롬프트를 사용할 수 있습니다.

```text
이 저장소용 Codex 하네스를 만들어줘.
```

```text
이 Claude 스타일 하네스를 Codex 네이티브 워크플로우로 옮겨줘.
```

```text
이 반복 코드 리뷰 흐름을 재사용 가능한 Codex skill로 만들어줘.
```

```text
이 프로젝트용 역할별 프롬프트 팩을 생성해줘.
```

## 아키텍처 패턴

Codex Harness는 다음 패턴 중에서 선택합니다.

- `Pipeline`: 순차적이고 단계 의존적인 작업
- `Fan-Out/Fan-In`: 병렬 분석 후 결과 통합
- `Specialist Pool`: 라우터가 상황에 따라 전문가 선택
- `Draft-Review`: 초안 생성 후 명시적 품질 검토
- `Supervisor`: 동적인 작업 분배와 조율
- `Layered Delegation`: 다층 구조의 역할 분담

자세한 내용은 [references/architecture-patterns.md](references/architecture-patterns.md)를 참고하세요.

## 저장소 구조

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

## 예시 출력 구조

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

## 참고 사항

- 이 프로젝트는 Claude Code 플러그인 내부 구조가 아니라 Codex를 대상으로 설계되었습니다.
- 사용자가 명시적으로 위임이나 병렬 에이전트 작업을 요청하지 않으면, 라이브 멀티 에이전트 오케스트레이션을 전제하지 않습니다.
- 기본 산출물은 문서와 프롬프트 인프라 중심이며, 이후 Codex 실행에서 안정적으로 재사용할 수 있도록 설계됩니다.

## 라이선스

이 저장소는 Apache 2.0 라이선스를 따릅니다. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
