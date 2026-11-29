---
type: Decision
title: Knowledgeは振り分けの最後の受け皿にする
description: コード・仕組み・スキル・チケット・判断ログのどれにも当たらず、次も知らないと困るものだけを残す
tags: [knowledge]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/knowledge/SKILL.md, plugin/skills/ticket/SKILL.md, plugin/skills/no-comments/**]
---

# Knowledgeは振り分けの最後の受け皿にする

## 結論
情報の行き先は「あとで誰がいつ必要とするか」で決め、コード・Git、仕組み、スキル、チケット、判断ログのどれにも当たらないものだけをKnowledgeに残す。無人の作業でも協働の作業でも同じ基準を使い、変わるのは誰が承認するかだけ。利用者の好みは`my-mode`に置く。作業の途中で、AIの側から残すよう提案はしない。
