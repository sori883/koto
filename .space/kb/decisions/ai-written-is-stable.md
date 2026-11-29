---
type: Decision
title: AIが書いた1件もstableにし、人の確認を確定の条件にしない
description: draftは中身に自信がなく後で確かめたいときだけ。人が確かめた記録はverifiedに残す
tags: [knowledge]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/knowledge/**]
---

# AIが書いた1件もstableにし、人の確認を確定の条件にしない

## 結論
AIが書いた1件も`status: stable`にする。`draft`は、中身に自信がなく後で確かめたいときだけ使う。人が確かめたら`verified`に記録を足す。

## 理由
人がすべてを確かめるのは現実的でない。
