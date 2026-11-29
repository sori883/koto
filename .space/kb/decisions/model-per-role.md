---
type: Decision
title: モデルは役割ごとにAgentのmodel・effortで指定し、Fableは指定されたときだけ使う
description: 検討の席はOpus high・Sonnet xhigh・Sonnet high。setup-pstackとpoteto-helpは作らない
tags: [models, subagents]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/koto-mode/SKILL.md, plugin/agents/**, plugin/skills/arena/**, plugin/skills/interrogate/**, plugin/skills/swarm/**]
---

# モデルは役割ごとにAgentのmodel・effortで指定し、Fableは指定されたときだけ使う

## 結論
モデルは`Agent`ツールの`model`・`effort`で役割ごとに指定し、既定は中核スキルとエージェント定義に書く。検討の席（`arena`と`interrogate`の3人）は、Opus（`high`）、Sonnet（`xhigh`）、Sonnet（`high`）。Fableは、検討の席も含め、利用者が指定したときだけ使う。役割ごとの設定を書き出すスキルと使い方の案内のスキルは作らない。

## 理由
pstackの1席はGeminiだが、Claude Codeからは呼べない。Fableは費用が高い。

## 見送った案
- 検討の席で`model`を省き、セッションのモデルで動かす（pstackのClaude Code版の形）。
