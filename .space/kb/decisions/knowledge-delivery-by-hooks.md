---
type: Decision
title: Knowledgeは、計画の段とRead直後に効かせ、編集直前のフックは予備にする
description: PreToolUseの追加の文脈は編集を止められないため。編集を一度断る形は採らない
tags: [knowledge, hooks]
status: stable
generated: { by: claude-code, at: 2026-11-29T09:45:51Z }
sources:
  - { resource: "https://github.com/sori883/koto/blob/56ce9cd/docs/architecture.md" }
code_refs: [plugin/hooks/**, plugin/skills/knowledge/scripts/**, plugin/skills/koto-mode/playbooks/bug-fix.md, plugin/skills/koto-mode/playbooks/feature.md, plugin/skills/koto-mode/playbooks/refactoring.md, plugin/skills/koto-mode/playbooks/perf-issue.md, plugin/agents/koto-agent.md]
---

# Knowledgeは、計画の段とRead直後に効かせ、編集直前のフックは予備にする

## 結論
会話とサブエージェントの始まりに目次を渡し、ファイルを読んだ直後に`code_refs`が一致する判断・制約を渡す。修正や実装の計画の段でも確かめる。編集の直前のフックは、読まずに書く場合の予備とする。

## 理由
- `PreToolUse`の`additionalContext`は、ツールの実行後に結果と一緒に届くので、その編集を止められない。
- `SessionStart`の`additionalContext`はメインの会話にだけ届き、サブエージェントには`SubagentStart`で届く。
- `Read`の直後のフックは読むたびに呼ばれるが、1回0.01〜0.02秒（300件で測定）で、文脈が足されるのは一致したときだけ。

## 見送った案
- 編集を一度断る（`permissionDecision: "deny"`）：読ませるために拒否を使うことになり、断った記録の管理も要る。
