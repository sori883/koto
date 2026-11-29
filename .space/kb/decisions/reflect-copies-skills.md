---
type: Decision
title: reflectはkotoのスキルを利用先にコピーしてから直す
description: プラグインの中は書き換えず、.claude/skills/<名前>/にフォルダごとコピーし、承認された箇所だけを直す
tags: [reflect, override]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/skills/reflect/**]
---

# reflectはkotoのスキルを利用先にコピーしてから直す

## 結論
`reflect`がkotoのスキルを直すときは、プラグインの中を書き換えず、フォルダごと利用先の`.claude/skills/<名前>/`（すべてのプロジェクトなら`~/.claude/skills/<名前>/`）にコピーし、コピーの承認された箇所だけを直す。

## 理由
[名前だけの呼び出し](/decisions/call-skills-by-bare-name.md)により、利用先のコピーが優先される。コピーはkotoの更新を受けないので、直す所は少ないほうがよい。
