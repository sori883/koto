---
type: Decision
title: 利用者の進め方は、プロジェクトの.claude/skills/my-mode/に置く
description: automate-meは会話記録から傾向をまとめ、承認後にmy-modeへ保存してコミットする。koto-modeが最初に読む
tags: [automate-me, my-mode]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/automate-me/**]
---

# 利用者の進め方は、プロジェクトの.claude/skills/my-mode/に置く

## 結論
`automate-me`は、利用者が毎回言う頼みごとと訂正を、利用先の`.claude/skills/my-mode/SKILL.md`にまとめる。承認を受けてから保存し、`.gitignore`に足さずコミットする前提とする。名前は全員`my-mode`で、`koto-mode`が作業の最初に読む。決まった時刻に動く仕組みは作らない。

## 理由
会話記録はそのプロジェクトの分だけを読むので、置き場所もプロジェクトにそろえる。チームのリポジトリでは、ほかの人にも効く。
