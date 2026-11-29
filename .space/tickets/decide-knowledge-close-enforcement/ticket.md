---
id: decide-knowledge-close-enforcement
title: Sonnetがチケットを閉じるときにKnowledgeの手順を飛ばす件の扱いを決める
status: pending
parent:
depends_on: []
created: 2026-11-29T09:14:00Z
updated: 2026-11-29T09:14:00Z
---

# Sonnetがチケットを閉じるときにKnowledgeの手順を飛ばす件の扱いを決める

## 目的

Sonnetが、チケットを閉じるときにKnowledgeの手順（knowledgeスキルで残すものを決める）を飛ばす件の扱いを決める。

## 終了条件

- 手順の文章のままにするか、仕組み（`ticket.ts status ... done`での確認など）で強制するかが決まり、決めた内容がKnowledgeの判断かPRになっている。

## 成果物

## checkpoint

headlessの試験で、Sonnetは6回中6回飛ばし、Opusは2回中2回行った。Opening a PRの要約にknowledgeの手順を明記した（8e12db2）が、Sonnetは再試験でも飛ばした。Sonnetの従い方の限界として、いったん手順の文章のままにしている。

## 結果
