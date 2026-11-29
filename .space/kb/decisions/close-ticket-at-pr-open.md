---
type: Decision
title: PRで出す仕事のチケットは、PRを開いた時点で閉じる
description: doneへの更新をPRに含め、レビュー対応やマージでは触れない。差し戻されたらpendingに戻す
tags: [tickets, pr]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/koto-mode/playbooks/opening-a-pr.md, plugin/skills/ticket/SKILL.md]
---

# PRで出す仕事のチケットは、PRを開いた時点で閉じる

## 結論
PRで出す仕事のチケットは、PRを開いた時点で`done`にし、その更新をPRに含める。レビュー対応やマージではチケットに触れず、差し戻されて作業し直すときは`pending`に戻す。

## 理由
チケットは作業ブランチ上のファイルなので、マージ後に閉じると`main`へ直接コミットすることになる。

## 見送った案
- マージした後に閉じる。
