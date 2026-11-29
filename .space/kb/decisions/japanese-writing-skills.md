---
type: Decision
title: 日本語の文章はunslopとtechnical-writingのまま。yomiyasuとnatural-japaneseは利用者が別に入れる
description: 二つはkotoに含めずREADMEで勧めるだけにし、kotoのスキルからは呼ばない
tags: [writing, japanese]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/unslop/**, plugin/skills/technical-writing/**, README.md]
---

# 日本語の文章はunslopとtechnical-writingのまま。yomiyasuとnatural-japaneseは利用者が別に入れる

## 結論
文章のスキルは`unslop`と`technical-writing`をそのまま使う。旧kotoの`yomiyasu`と`natural-japanese`はkotoに含めず、利用者がユーザー単位で入れることをREADMEで勧める。入れ方はそれぞれのREADMEに任せる。kotoのスキルからは呼ばず、使い分けは各スキルの説明文に任せる。

## 理由
二つは開発以外の文章にも使う。Pythonのスクリプトを持ち、[スクリプトの決まり](/decisions/bun-typescript-scripts.md)にも合わない。勧めても入れない利用者がいるので、`unslop`と`technical-writing`は残す。

## 見送った案
- kotoに同梱する。
- llms.txtなどでAIに自動で入れさせる（AIが勝手にプラグインを入れることになる）。
