このファイルは knowledge.ts index で作り直す。手で編集しない。

# 判断（Decision）

* [AIが書いた1件もstableにし、人の確認を確定の条件にしない](decisions/ai-written-is-stable.md) - draftは中身に自信がなく後で確かめたいときだけ。人が確かめた記録はverifiedに残す
* [利用者の進め方は、プロジェクトの.claude/skills/my-mode/に置く](decisions/automate-me-writes-my-mode.md) - automate-meは会話記録から傾向をまとめ、承認後にmy-modeへ保存してコミットする。koto-modeが最初に読む
* [Autopilotの親チケットは、ルートが小さなPRで閉じる](decisions/autopilot-parent-closed-by-root.md) - 子がすべて終わり、親自身の終了条件も満たしたときに閉じる
* [スクリプトは外部依存のないBunのTypeScriptで書き、テストは配らない](decisions/bun-typescript-scripts.md) - シェルスクリプトを使わず、bun <パス>だけで動かす。テストはtests/に置く
* [スキルどうしは名前だけで呼ぶ](decisions/call-skills-by-bare-name.md) - koto:を付けずに名前で呼び、パスでほかのスキルを読まない。利用先の同名スキルで差し替えられるようにする
* [PRで出す仕事のチケットは、PRを開いた時点で閉じる](decisions/close-ticket-at-pr-open.md) - doneへの更新をPRに含め、レビュー対応やマージでは触れない。差し戻されたらpendingに戻す
* [受け入れた妥協は、独立した種類にせず制約にまとめる](decisions/compromise-is-constraint.md) - 理想ではないと分かって受け入れたものは、AIに取ってほしい態度が制約と同じ
* [correctの決まりと仕組みの対応表は、KnowledgeでなくCLAUDE.mdに置く](decisions/correct-rule-table-in-claude-md.md) - 繰り返す間違いを防ぐ決まりはAI向けの決まりなのでCLAUDE.mdへ。reflectの後でやることは受け取らない
* [図はMermaidかHTMLで描く](decisions/diagrams-mermaid-or-html.md) - ketchupの/visualizeとteachの画像生成は使わない
* [日本語の文章はunslopとtechnical-writingのまま。yomiyasuとnatural-japaneseは利用者が別に入れる](decisions/japanese-writing-skills.md) - 二つはkotoに含めずREADMEで勧めるだけにし、kotoのスキルからは呼ばない
* [Knowledgeは、計画の段とRead直後に効かせ、編集直前のフックは予備にする](decisions/knowledge-delivery-by-hooks.md) - PreToolUseの追加の文脈は編集を止められないため。編集を一度断る形は採らない
* [Knowledgeは振り分けの最後の受け皿にする](decisions/knowledge-last-resort.md) - コード・仕組み・スキル・チケット・判断ログのどれにも当たらず、次も知らないと困るものだけを残す
* [機能の名前はMemoryでなくKnowledgeとする](decisions/knowledge-name.md) - Claude Codeの自動メモリーや/memoryと取り違えないため
* [KnowledgeはOKF v0.2の形に従い、更新履歴のlog.mdは持たない](decisions/knowledge-okf-without-log.md) - 1件1ファイルのfrontmatterとMarkdown本文。kotoはcode_refsとreview_whenを足す
* [kotoはClaude Codeで開発するときの作業スタイルを配る](decisions/koto-purpose.md) - 作業の進め方・原則・委任・確かめ方を、Claude Code専用のプラグインとして配る。軸はKnowledgeとTickets
* [モデルは役割ごとにAgentのmodel・effortで指定し、Fableは指定されたときだけ使う](decisions/model-per-role.md) - 検討の席はOpus high・Sonnet xhigh・Sonnet high。setup-pstackとpoteto-helpは作らない
* [スキルの本文で操作を制限しない](decisions/no-restrictions-in-skill-text.md) - MCPや外部への操作をスキルの本文で止めず、止めるのは権限設定などプラグインの外に任せる
* [配るのはplugin/だけで、ほかは開発用](decisions/plugin-dir-is-the-product.md) - plugin/が配布物の正本。tests/・.space/・CLAUDE.mdなどこのリポジトリの作業用のものは配らない
* [pstackのうち、Cursor専用と個人環境向けのものは採らない](decisions/pstack-parts-not-adopted.md) - ketchup-video・make-bot-ui・automations/benny・poteto-help・setup-pstackは作らない
* [状況の拾い直しは、recallが報告、Session pickupが再開を受け持ち、どちらもKnowledgeを読まない](decisions/recall-vs-session-pickup.md) - recallは何も書き換えず現在地と次の一手を返す。Session pickupは1件を引き継いでrunningに戻す
* [reflectはkotoのスキルを利用先にコピーしてから直す](decisions/reflect-copies-skills.md) - プラグインの中は書き換えず、.claude/skills/<名前>/にフォルダごとコピーし、承認された箇所だけを直す
* [pstackは取り込まず、参照して書き起こす](decisions/rewrite-pstack-not-import.md) - pstackを参照元にClaude Code向けに書き起こし、上流の差分は追わない。ほぼそのまま使うものだけコピーしてMITの表示を付ける
* [すべてのスキルをモデルが呼べるようにする](decisions/skills-are-model-invocable.md) - frontmatterにdisable-model-invocation: falseを書く
* [kotoが利用先に残すファイルは.space/にまとめ、すべてコミットする](decisions/space-storage.md) - setupが.space/を作り、何度実行しても上書き・削除しない。.gitignoreは作らない
* [チケットはticket.mdが正本で、台帳を持たない](decisions/ticket-md-is-source-of-truth.md) - ticket.tsは作成・一覧・状態の書き換えだけを行い、ファイルの外に状態を持たない。判断の経緯はdecisions.tsvに任せる
* [機能の名前はTicketsとし、タスクリストと呼び分ける](decisions/tickets-name.md) - 名前の由来のTaskとは別にし、Claude Codeのタスクリスト（セッション内の手順）と取り違えないようにする
* [チケットを作るかはプレイブックごとに決め、関わらないものには何も書かない](decisions/tickets-per-playbook.md) - 作る・使う・関わらないの3つに分け、関わらないプレイブックにはチケットの記述を入れない

# 制約（Constraint）

（なし）

# 参照（Reference）

* [pstack（kotoの参照元）](documents/pstack.md) - kotoが参照したpstackの版（cursor/pluginsの41e4009、0.15.48）と、その開き方
