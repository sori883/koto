---
type: Decision
title: correctの決まりと仕組みの対応表は、KnowledgeでなくCLAUDE.mdに置く
description: 繰り返す間違いを防ぐ決まりはAI向けの決まりなのでCLAUDE.mdへ。reflectの後でやることは受け取らない
tags: [correct]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/correct/**]
---

# correctの決まりと仕組みの対応表は、KnowledgeでなくCLAUDE.mdに置く

## 結論
`correct`が作る、決まりと防いでいる仕組みの対応表は、利用先の`CLAUDE.md`（無ければ`AGENTS.md`）に置く。`reflect`の「後でやること」は受け取らない。`koto-mode`は、訂正されたときに`correct`を勧めるだけで、自分からは呼ばない。

## 理由
Knowledgeは判断と制約の記録で、AIへの決まりではない。`correct`は同じ会話記録を自分で読む。

## 見送った案
- 対応表をKnowledgeに置く。
