# Codex Harness

リポジトリ、ドメイン、反復ワークフロー向けの Codex ネイティブなハーネスビルダーです。

[English](README.md) | [한국어](README_KO.md) | 日本語

## 概要

Codex Harness は Codex 向けのメタスキルです。プロジェクトを分析し、適切な協業パターンを選び、プロンプトパック、ランブック、再利用可能なスキルなどの軽量な運用成果物を生成します。

このプロジェクトは Claude 専用の `.claude/agents` や `.claude/skills` の構造をそのまま複製するものではありません。同じ考え方を Codex に合う形へ移し替えています。

- 再利用可能な振る舞いを定義する `SKILL.md`
- リポジトリ内で使える blueprint / runbook
- 役割ベースのプロンプトパック
- 反復作業のためのネストしたスキルパッケージ

## 生成できるもの

依頼内容に応じて、次のようなファイルを生成できます。

- `.codex-harness/blueprint.md`
- `.codex-harness/runbook.md`
- `.codex-harness/prompts/<role>.md`
- `.codex-harness/skills/<skill-name>/`

代表的な役割は次の通りです。

- `orchestrator`
- `analyst`
- `builder`
- `reviewer`

## 主な機能

- パイプライン、ファンアウト/ファンイン、スペシャリストプール、ドラフト-レビュー、スーパーバイザー、階層委譲から最適な協業パターンを選択
- 反復作業向けの役割別プロンプトパック生成
- 後続の Codex 実行でも再利用しやすい repo-local ランブック生成
- 複数リポジトリで使い回せる Codex スキルパッケージ化
- Codex の制約を前提にし、未対応のエージェント機能を既定では仮定しない設計

## ワークフロー

1. 実際のワークスペースを調査します。
2. 最小で十分な協業パターンを選びます。
3. リポジトリローカルの成果物を生成します。
4. 再利用できるプロンプトとハンドオフ契約を文書化します。
5. 設計が Codex の制約に合っているかを検証します。

## インストール

### 方法 1: このリポジトリから直接使う

このリポジトリをそのまま保持し、必要なときに Codex からリポジトリルートを参照します。

### 方法 2: ローカル Codex スキルとしてインストールする

このリポジトリ全体を `codex-harness` という名前でローカルの Codex スキルディレクトリへコピーします。

```bash
cp -R harness "${CODEX_HOME:-$HOME/.codex}/skills/codex-harness"
```

その後、Codex がメタデータからスキルを自動検出できます。

## 使用例

次のようなプロンプトで使えます。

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

## アーキテクチャパターン

Codex Harness は次のパターンから選択します。

- `Pipeline`: 手順が順序依存の作業
- `Fan-Out/Fan-In`: 並列分析して最後に統合する作業
- `Specialist Pool`: ルーターが専門家を選ぶ作業
- `Draft-Review`: 草案生成と明示的レビューが必要な作業
- `Supervisor`: 動的な調整が必要な作業
- `Layered Delegation`: 多層の責務分担が必要な作業

詳しくは [references/architecture-patterns.md](references/architecture-patterns.md) を参照してください。

## リポジトリ構成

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

## 出力例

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

## 注意点

- このプロジェクトは Claude Code プラグイン内部ではなく、Codex 向けに設計されています。
- ユーザーが明示的に委譲や並列エージェント作業を求めない限り、ライブのマルチエージェントオーケストレーションは前提にしません。
- 既定の成果物は文書とプロンプト基盤であり、後続の Codex 実行でも安定して再利用できることを重視しています。

## ライセンス

このリポジトリは Apache 2.0 ライセンスです。詳細は [LICENSE](LICENSE) を参照してください。
