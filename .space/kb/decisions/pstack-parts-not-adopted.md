---
type: Decision
title: pstackのうち、Cursor専用と個人環境向けのものは採らない
description: ketchup-video・make-bot-ui・automations/benny・poteto-help・setup-pstackは作らない
tags: [pstack]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/pstack/reference.md" }
---

# pstackのうち、Cursor専用と個人環境向けのものは採らない

## 結論
次は作らない。
- `ketchup-video`：動画生成の環境に依存する。
- `make-bot-ui`：特定のボットとWebhook向け。
- `automations/benny`：Cursor Automations専用。
- `poteto-help`（使い方の案内）、`setup-pstack`（役割ごとのモデル設定の書き出し）：[モデルの選び方](/decisions/model-per-role.md)を参照。
