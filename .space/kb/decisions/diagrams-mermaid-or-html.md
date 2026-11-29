---
type: Decision
title: 図はMermaidかHTMLで描く
description: ketchupの/visualizeとteachの画像生成は使わない
tags: [diagrams]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/ketchup/**, plugin/skills/teach/**]
---

# 図はMermaidかHTMLで描く

## 結論
図はMermaidかHTML（SVGを含む）で描く。pstackの`ketchup`の`/visualize`と、`teach`の画像生成ツールは使わない。

## 理由
Claude Codeに決まった対応物がない。
