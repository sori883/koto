---
type: Decision
title: 状況の拾い直しは、recallが報告、Session pickupが再開を受け持ち、どちらもKnowledgeを読まない
description: recallは何も書き換えず現在地と次の一手を返す。Session pickupは1件を引き継いでrunningに戻す
tags: [recall, tickets]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/recall/**, plugin/skills/koto-mode/playbooks/session-pickup.md]
---

# 状況の拾い直しは、recallが報告、Session pickupが再開を受け持ち、どちらもKnowledgeを読まない

## 結論
`recall`は「どこまでやっていたか」に答え、チケットや会話をまたいで読み、現在地と次の一手を報告して終わる。何も書き換えない。Session pickupは「この作業の続きをやって」に答え、1件を読み、チケットを`running`に戻して、残りを該当するプレイブックへ回す。どちらもKnowledgeは読まない。

## 理由
Knowledgeが持つのは終わった判断と制約で、作業の状況はチケットと会話記録にある。Knowledgeはフックと計画の段で別に届く。
