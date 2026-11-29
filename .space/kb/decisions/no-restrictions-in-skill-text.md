---
type: Decision
title: スキルの本文で操作を制限しない
description: MCPや外部への操作をスキルの本文で止めず、止めるのは権限設定などプラグインの外に任せる
tags: [skills, permissions]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/*/SKILL.md, plugin/skills/koto-mode/playbooks/**]
---

# スキルの本文で操作を制限しない

## 結論
スキルには、できるだけ自由に進める働き方を書く。MCPツールの利用や外部への操作を、スキルの本文で制限しない。止めるべき操作は、権限設定、組織の管理設定、MCPを接続しないことなど、プラグインの外で止める。
