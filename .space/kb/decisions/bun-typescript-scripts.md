---
type: Decision
title: スクリプトは外部依存のないBunのTypeScriptで書き、テストは配らない
description: シェルスクリプトを使わず、bun <パス>だけで動かす。テストはtests/に置く
tags: [scripts, tests, bun]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/*/scripts/**, tests/**, bunfig.toml]
---

# スクリプトは外部依存のないBunのTypeScriptで書き、テストは配らない

## 結論
スキルが使うスクリプトは、外部パッケージに依存しないBunのTypeScriptで書き、`bun <パス>`だけで動かす。シェルスクリプトは使わない。テストはpstackから写したものも含めて`tests/`に置き、配らない。`statechart`のテストはNodeのテストランナー用なので、`tests/statechart/`でNodeで動かす。

## 理由
利用先でインストールの手順なしに動かすため。
