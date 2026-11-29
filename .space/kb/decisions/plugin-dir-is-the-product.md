---
type: Decision
title: 配るのはplugin/だけで、ほかは開発用
description: plugin/が配布物の正本。tests/・.space/・CLAUDE.mdなどこのリポジトリの作業用のものは配らない
tags: [layout, distribution]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [.claude-plugin/marketplace.json, plugin/.claude-plugin/plugin.json]
---

# 配るのはplugin/だけで、ほかは開発用

## 結論
`plugin/`が配布物の正本で、ここにあるファイルだけが利用先へ届く。`.claude-plugin/marketplace.json`は`plugin/`を`koto`プラグインとして載せる。`tests/`、`.space/`、`CLAUDE.md`・`.claude/`・`.vscode/`・`.mcp.json`は、このリポジトリで作業するためのもので、配らない。

## 理由
利用先には`plugin/`しか届かない。届かないものに依存すると、このリポジトリの中でだけ動く。
