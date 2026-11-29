---
type: Reference
title: pstack（kotoの参照元）
description: kotoが参照したpstackの版（cursor/pluginsの41e4009、0.15.48）と、その開き方
tags: [pstack, license]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
resource: "https://github.com/cursor/plugins/tree/41e400932eca14f289e7db717a70455256b6d388/pstack"
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/pstack/reference.md" }
---

# pstack（kotoの参照元）

## 要点
- 参照した版は、`cursor/plugins`の`pstack/`、コミット`41e400932eca14f289e7db717a70455256b6d388`（2026-11-24、0.15.48）。MIT License（Copyright (c) 2026 Lauren Tan）。
- `deslop`・`control-ui`・`control-cli`・`verify-this`は、同じコミットの`cursor-team-kit/`（MIT License、Copyright (c) 2026 Cursor）から書き起こした。
- 名前の対応：`poteto-mode`→`koto-mode`、`agents/poteto-agent.md`→`koto-agent`。
- コピーしたのは`poteto-mode/scripts/`と`statechart/scripts/`。コピーの後で変えた点：
  - パッケージ名と会話記録の場所を、Claude Code向けにした。
  - `worktree-audit.sh`はBunの`worktree-audit.ts`に書き直し、`jq`・`rg`・`stat`・`date`への依存をなくした。
  - `watch-pr`の`--status-only`は、チェックが1件も無いPRでやり直し続けず、CIの欄を「no checks」として返す。
- `recall`・`reflect`・`automate-me`・`correct`は、同じ名前でkoto独自に作った。
- `how`・`why`・`teach`にKnowledgeの検索・参照を加える案があったが、まだ入れていない。
- 方針は[pstackは参照して書き起こす](/decisions/rewrite-pstack-not-import.md)、採らなかったものは[採らないもの](/decisions/pstack-parts-not-adopted.md)。

## 読む場面
pstackの新しい版を参照するとき、kotoのスキルがpstackのどれに当たるかを調べるとき、ライセンス表示（`plugin/THIRD_PARTY_NOTICES.md`）を見直すとき。

## 開き方
GitHubで公開されている。`resource`のURLで、参照したコミットの版を開ける。

## 目次
- `pstack/skills/`：中核スキル、プレイブック、原則、単体スキル
- `pstack/agents/`：委任用エージェント
- `cursor-team-kit/`：`deslop`などの共通スキル
