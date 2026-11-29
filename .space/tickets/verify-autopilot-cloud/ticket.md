---
id: verify-autopilot-cloud
title: Autopilotの担当がクラウドのセッションで動くかを確かめる
status: pending
parent: verify-interactive
depends_on: []
created: 2026-11-29T09:14:00Z
updated: 2026-11-29T09:14:00Z
---

# Autopilotの担当がクラウドのセッションで動くかを確かめる

## 目的

Autopilotの担当（ワーカー）が、クラウドのセッションで動くかを確かめる。

## 終了条件

- 担当が1つ以上クラウドのセッションで動き、PRを開いた記録がある。
- 動かせないなら、その理由と、worktreeのサブエージェントに切り替える条件がプレイブックに書かれている。

## 成果物

## checkpoint

headlessでは、worktreeのサブエージェントで動いた（親チケットはPR #16で閉じた）。次は、クラウドを使える対話のセッションから sori883/test でAutopilotを頼む。

## 結果
