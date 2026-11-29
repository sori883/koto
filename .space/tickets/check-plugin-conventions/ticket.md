---
id: check-plugin-conventions
title: 配布物の決まりをテストで確かめる
status: pending
parent:
depends_on: []
created: 2026-11-29T09:36:38Z
updated: 2026-11-29T09:36:38Z
---

# 配布物の決まりをテストで確かめる

## 目的

Knowledgeの判断にある配布物の決まりを、文章ではなく`tests/`のテストで確かめるようにする。今の実装は、次の点で決まりから外れている。

- `plugin/skills/{control-cli,control-ui,deslop,verify-this}/SKILL.md`に`disable-model-invocation: false`が無い（[判断](../../kb/decisions/skills-are-model-invocable.md)）。
- `plugin/skills/recall/SKILL.md`が`../koto-mode/playbooks/session-pickup.md`をパスで指している（[判断](../../kb/decisions/call-skills-by-bare-name.md)）。
- `plugin/skills/statechart/scripts/statechart`が`#!/bin/sh`の起動用ラッパーである（[判断](../../kb/decisions/bun-typescript-scripts.md)）。

## 終了条件

- frontmatterの行、ほかのスキルへのパスでの参照、シェルスクリプトを確かめるテストが`tests/`にあり、`bun test tests`で通る。
- 上の外れは直すか、例外としてテストと判断の本文に書かれている。

## 成果物

## checkpoint

## 結果
