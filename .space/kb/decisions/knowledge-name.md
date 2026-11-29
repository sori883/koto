---
type: Decision
title: 機能の名前はMemoryでなくKnowledgeとする
description: Claude Codeの自動メモリーや/memoryと取り違えないため
tags: [knowledge]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/knowledge/SKILL.md]
---

# 機能の名前はMemoryでなくKnowledgeとする

## 結論
知識の継承を扱う機能の名前はKnowledgeとする。kotoからClaude Codeの自動メモリーには書かず、自動メモリーは利用者が自由に使う。

## 理由
Memoryにすると、Claude Codeの自動メモリーや`/memory`コマンドと取り違える。

## 見送った案
- 名前をMemoryにする。
