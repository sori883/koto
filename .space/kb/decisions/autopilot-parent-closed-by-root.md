---
type: Decision
title: Autopilotの親チケットは、ルートが小さなPRで閉じる
description: 子がすべて終わり、親自身の終了条件も満たしたときに閉じる
tags: [tickets, autopilot]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/koto-mode/playbooks/autopilot-full.md, plugin/skills/koto-mode/playbooks/autopilot-stack.md]
---

# Autopilotの親チケットは、ルートが小さなPRで閉じる

## 結論
Autopilotの親チケットは、子チケットがすべて終わり、親チケット自身の終了条件も満たしたときに、ルートが閉じる。閉じる変更は、ルートが小さなPRで出す。

## 理由
閉じるのはすべてのPRがマージされた後なので、`main`へ直接コミットしないよう、別のPRにする。
