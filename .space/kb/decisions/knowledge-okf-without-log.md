---
type: Decision
title: KnowledgeはOKF v0.2の形に従い、更新履歴のlog.mdは持たない
description: 1件1ファイルのfrontmatterとMarkdown本文。kotoはcode_refsとreview_whenを足す
tags: [knowledge, okf]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/knowledge/**]
---

# KnowledgeはOKF v0.2の形に従い、更新履歴のlog.mdは持たない

## 結論
1件は[OKF v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)の形式で、YAMLのfrontmatterとMarkdownの本文を持つ1ファイルとする。kotoは`code_refs`と`review_when`を足す。OKFの更新履歴（`log.md`）は持たない。

## 理由
更新履歴はGitの履歴で足りる。
