---
type: Decision
title: すべてのスキルをモデルが呼べるようにする
description: "frontmatterにdisable-model-invocation: falseを書く"
tags: [skills, frontmatter]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/*/SKILL.md]
---

# すべてのスキルをモデルが呼べるようにする

## 結論
すべてのスキルのfrontmatterに`disable-model-invocation: false`を書く。

## 理由
Claude Codeでは`true`のスキルをモデルがSkillツールで呼べず、中核スキルからほかのスキルや原則へ進めなくなる。委任用エージェントが定義の`skills`で読み込む`knowledge`も同じ。

## 見送った案
- pstackと同じく、ほぼすべてを`true`にする。
