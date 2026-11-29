---
type: Decision
title: チケットを作るかはプレイブックごとに決め、関わらないものには何も書かない
description: 作る・使う・関わらないの3つに分け、関わらないプレイブックにはチケットの記述を入れない
tags: [tickets, playbooks]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/koto-mode/playbooks/**]
---

# チケットを作るかはプレイブックごとに決め、関わらないものには何も書かない

## 結論
チケットを作るかどうかは、プレイブックごとに「作る」「使う」「関わらない」で決める。関わらないプレイブックには、チケットについて何も書かない。
