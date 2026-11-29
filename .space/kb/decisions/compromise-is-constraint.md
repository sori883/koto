---
type: Decision
title: 受け入れた妥協は、独立した種類にせず制約にまとめる
description: 理想ではないと分かって受け入れたものは、AIに取ってほしい態度が制約と同じ
tags: [knowledge]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/knowledge/SKILL.md]
---

# 受け入れた妥協は、独立した種類にせず制約にまとめる

## 結論
受け入れた妥協（既存のコード、範囲、時間など内側の事情）は、外から来た制約と同じ`Constraint`にまとめる。妥協を生んだ制約があれば、妥協の「出所」からその制約へリンクする。コードへの参照も種類にせず、`code_refs`で表す。

## 理由
妥協も、その場では変えず、見直す条件を満たしたときにだけ変える提案をしてほしい。態度が制約と同じである。
