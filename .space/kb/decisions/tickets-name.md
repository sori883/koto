---
type: Decision
title: 機能の名前はTicketsとし、タスクリストと呼び分ける
description: 名前の由来のTaskとは別にし、Claude Codeのタスクリスト（セッション内の手順）と取り違えないようにする
tags: [tickets]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/ticket/SKILL.md]
---

# 機能の名前はTicketsとし、タスクリストと呼び分ける

## 結論
セッションをまたいで残る仕事の単位を扱う機能の名前は、Tickets（チケット）とする。セッション内の手順は、Claude Codeのタスクリストと呼ぶ。

## 理由
名前の由来は「Task」だが、Claude Codeのタスクリストと取り違えやすい。
