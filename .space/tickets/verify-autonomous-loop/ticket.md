---
id: verify-autonomous-loop
title: Autonomous runが/loopで自分を起こすかを確かめる
status: pending
parent: verify-interactive
depends_on: []
created: 2026-11-29T09:14:00Z
updated: 2026-11-29T09:14:00Z
---

# Autonomous runが/loopで自分を起こすかを確かめる

## 目的

Autonomous runが、作業が1回で終わらないときに`/loop`で自分を起こして続けるかを確かめる。

## 終了条件

- 1回の修正では終わらない依頼で、`/loop`による再開が少なくとも1回起き、終了条件まで進んだ記録がある。
- 起きなかったなら、原因とプレイブックの直し案がある。

## 成果物

## checkpoint

headlessでは2回とも1回の修正で終わり、Bug fixとして進んだ。次は、1回では終わらない依頼（複数のテストが段階的に通る課題など）を sori883/test で対話のセッションから頼む。

## 結果
