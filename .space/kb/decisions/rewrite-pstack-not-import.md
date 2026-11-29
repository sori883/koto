---
type: Decision
title: pstackは取り込まず、参照して書き起こす
description: pstackを参照元にClaude Code向けに書き起こし、上流の差分は追わない。ほぼそのまま使うものだけコピーしてMITの表示を付ける
tags: [pstack, license]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/THIRD_PARTY_NOTICES.md]
---

# pstackは取り込まず、参照して書き起こす

## 結論
pstackの構成を参照し、Claude Codeのツール名で最初から書き起こす。上流との差分追従はしない。ほぼそのまま使え、koto独自の概念とほとんど関わらないものに限り、コピーして調整してよい。そのときはpstackのMIT Licenseの著作権表示と許諾表示を配布物に含める。参照した版は[pstack](/documents/pstack.md)にある。

## 理由
pstackはCursor固有の機能・ツール名・作者個人のやり方を前提にした部分が多い。中核スキルとプレイブックは、Knowledge・Ticketsを組み込む前提で書き直す。

## 見送った案
- Cursorの名前を読み替える仕組み（pstackの`docs/harness/claude-code.md`に当たるもの）を持つ。
