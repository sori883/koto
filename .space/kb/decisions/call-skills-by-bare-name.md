---
type: Decision
title: スキルどうしは名前だけで呼ぶ
description: "koto:を付けずに名前で呼び、パスでほかのスキルを読まない。利用先の同名スキルで差し替えられるようにする"
tags: [skills, override]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/*/SKILL.md, plugin/skills/koto-mode/playbooks/**, plugin/agents/**]
---

# スキルどうしは名前だけで呼ぶ

## 結論
スキルどうしは`koto:`を付けず名前だけで呼び、`../<name>/SKILL.md`のようなパスでほかのスキルを読まない。`subagent_type`（`koto:koto-agent`など）、エージェント定義の`skills`、利用者に案内するスラッシュコマンドは、プラグインの名前のままにする。

## 理由
利用先の`.claude/skills/`か`~/.claude/skills/`に同じ名前のスキルがあれば、名前だけの呼び出しはそちらへ行く（2026-11-28に`claude -p`で確認）。プラグイン本体を直さずに差し替えられる。パスで読むと、差し替えたスキルが使われない。
