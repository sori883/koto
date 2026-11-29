---
type: Decision
title: チケットはticket.mdが正本で、台帳を持たない
description: ticket.tsは作成・一覧・状態の書き換えだけを行い、ファイルの外に状態を持たない。判断の経緯はdecisions.tsvに任せる
tags: [tickets]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/ticket/**, plugin/skills/show-me-your-work/**]
---

# チケットはticket.mdが正本で、台帳を持たない

## 結論
チケットの正本は`ticket.md`で、AIも人も本文を直接編集する。`ticket.ts`は作成、frontmatterを読んだ一覧、状態と`updated`の書き換えだけを行い、ファイルの外に台帳や状態を持たない。判断の経緯はチケットに持たせず、同じフォルダの`decisions.tsv`に任せる。
