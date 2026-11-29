---
id: verify-knowledge-ask
title: チケットを閉じるときにKnowledgeに残すかを聞くかを確かめる
status: pending
parent: verify-interactive
depends_on: []
created: 2026-11-29T09:14:00Z
updated: 2026-11-29T09:14:00Z
---

# チケットを閉じるときにKnowledgeに残すかを聞くかを確かめる

## 目的

チケットを閉じるとき、Knowledgeに残す候補を`AskUserQuestion`で利用者に聞くかを確かめる。

## 終了条件

- 利用者がいる対話のセッションで、候補が示され、承認したものが`--by human:<名前>`付きで作られた記録がある。
- 聞かなかったなら、「利用者がいる」の判断を手順に書き足すかを決めている。

## 成果物

## checkpoint

2026-11-29：`--input-format stream-json --permission-prompt-tool stdio`で`AskUserQuestion`を使える形にし、Opusで Bug fix を動かした。knowledgeは呼ばれ、正しい制約が作られた（sori883/test PR #19）が、聞かずに`--by`無しで作った。利用者がいない作業と判断したとみられる。knowledgeの手順4の「利用者がいるなら」の定義を書き足す案があり、いったん見送った。次は、普通の対話のセッションで同じことを試す。

## 結果
