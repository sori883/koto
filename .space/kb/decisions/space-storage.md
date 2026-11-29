---
type: Decision
title: kotoが利用先に残すファイルは.space/にまとめ、すべてコミットする
description: setupが.space/を作り、何度実行しても上書き・削除しない。.gitignoreは作らない
tags: [space, setup]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/setup/**]
---

# kotoが利用先に残すファイルは.space/にまとめ、すべてコミットする

## 結論
kotoが利用先に残すファイルは、プロジェクトのルートの`.space/`にまとめる。`setup`が作り、何度実行しても既存のファイルを上書き・削除しない。`tickets/`も`kb/`もすべてコミットし、`setup`は`.gitignore`を作らない。

## 理由
セッションや作業ツリーより長く残す記録で、利用者やチームが共有し、あとからレビューする。
