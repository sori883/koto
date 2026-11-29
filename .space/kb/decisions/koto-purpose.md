---
type: Decision
title: kotoはClaude Codeで開発するときの作業スタイルを配る
description: 作業の進め方・原則・委任・確かめ方を、Claude Code専用のプラグインとして配る。軸はKnowledgeとTickets
tags: [purpose, distribution]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [.claude-plugin/marketplace.json, plugin/.claude-plugin/plugin.json, README.md]
---

# kotoはClaude Codeで開発するときの作業スタイルを配る

## 結論
kotoは、Claude Codeで開発するときの作業スタイル（作業の進め方、原則、委任の仕方、確かめ方）を、Claude Codeのプラグインとして配る。名前の軸は、知識の継承（Knowledge）と仕事の分割・管理（Tickets）。対象はClaude Codeだけで、Claude Codeにない機能を前提にした手順は作らない。

## 理由
別のプロジェクトへ配って使う道具であり、このリポジトリの中だけで動くことを完成条件にしない。

## 見送った案
- Codex・GitHub Copilot・Cursor向けにも配る。
