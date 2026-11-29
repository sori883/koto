# koto

koto（コト）は、Claude Code で開発するときの作業スタイルをまとめたプラグインです。深く調べてから、小さく確かな変更を行います。名前は **Knowledge-Oriented Task Orchestration** の略です。

koto を入れると、Claude Code は次のように動きます。

- 依頼を作業の種類（不具合の修正、機能の追加、リファクタリングなど）に振り分け、種類ごとの手順で進める。
- セッションをまたぐ仕事を、チケットとしてプロジェクトに残す。中断しても、別のセッションから続きを始められる。
- コードにもGitの履歴にも残らない判断や制約を、Knowledgeとしてプロジェクトに残す。関係するファイルを読むと、その記録が自動でAIに届く。

## 必要なもの

- [Claude Code](https://code.claude.com/docs)
- [Bun](https://bun.sh/)：koto のスクリプトとフックは Bun で動きます。
- Git
- [GitHub CLI](https://cli.github.com/)（`gh`）：PR を開く・見守る作業で使います。

## 導入

Claude Code で、次のコマンドを実行します。

```text
/plugin marketplace add sori883/koto
/plugin install koto@koto
```

koto を使うプロジェクトでは、最初に保存領域を作ります。

```text
/koto:setup
```

プロジェクトのルートに `.space/` ができます。中身はコミットしてください。チケットと Knowledge を、チームで共有するためです。

## 使い方

依頼の先頭に `/koto:koto-mode` を付けます。

```text
/koto:koto-mode ログイン後に一覧が空になる不具合を直して、PR まで出して
```

koto-mode は依頼を次のプレイブック（作業の種類ごとの手順）に当てはめ、手順をタスクリストに写してから進めます。

| 依頼の例 | プレイブック |
| --- | --- |
| 「どう動いているか調べて」 | Investigation |
| 「この不具合を直して」 | Bug fix |
| 「この機能を足して」 | Feature |
| 「振る舞いは変えずに整理して」 | Refactoring |
| 「遅いので速くして」 | Perf issue |
| 「この指標を目標まで上げて」 | Hillclimb |
| 「動いているプロセスで原因を調べて」 | Runtime forensics |
| 「このログ・トレースから原因を調べて」 | Trace forensics |
| 「試しに作ってみて」 | Prototype |
| 「見た目を変えずに置き換えて」 | Visual parity |
| 「スキルを作って」 | Authoring a skill |
| 「どちらが良いか、実験で比べて」 | Eval |
| 「終わるまで進めて」 | Autonomous run |
| 「何回かの PR に分けて計画して」 | Multi-phase plan |
| 「計画した PR をまとめて進めて」 | Autopilot-full（マージまで）、Autopilot-stack（マージしない） |
| 「PR を見守って」「通った PR を取り込んで」 | Babysit、Shipping |
| 「この作業の続きをやって」 | Session pickup |
| 「いったん止めて」 | Pause safely |
| 「worktree を片付けて」 | Worktree cleanup |

コードを変えるプレイブックは、最後に Opening a PR の手順で PR を開きます。Investigation と 2 つの forensics は調べた結果を返すだけで、コードを変えません。

大きい作業や、どれにも当てはまらない作業は、`figure-it-out` スキルが専用の手順を組み立てます。

### チケット

チケットは、セッションをまたいで残る仕事の単位です。不具合の修正や機能の追加などのプレイブックは、最初にチケットを作り、PR を開いた時点で閉じます。

- 置き場所は `.space/tickets/<チケットのID>/` です。
- `ticket.md` に、目的、終了条件、状態、再開するときの現在地と次の操作を書きます。
- 同じフォルダの `decisions.tsv` に、作業中の判断を 1 行ずつ残します。
- 状態は `pending`、`running`、`paused`、`done`、`cancelled` の 5 つです。

「どこまでやってたっけ」と聞くと、`recall` スキルがチケット、会話記録、Git と PR から現在地をまとめます。

### Knowledge

Knowledge は、次に作業するときに知らないと困ることの記録です。コードやGitの履歴を読めばわかることは残しません。

| 種類 | 入れるもの |
| --- | --- |
| 判断（Decision） | 設計の判断、見送った案 |
| 制約（Constraint） | 契約やほかのチームとの取り決めなど外から来た制約、受け入れた妥協 |
| 参照（Reference） | 資料への参照 |

- 置き場所は `.space/kb/` です。1 件を 1 ファイルとし、[OKF](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) の形式で書きます。
- チケットを閉じるときに、残すものがあるかを確かめます。「残して」「覚えておいて」と頼んだときにも残します。
- 会話を始めると、Knowledge の目次が AI に届きます。判断や制約に結びついたファイルを読むか編集すると、その本文が届きます。

## 単体で使えるスキル

koto-mode を通さずに、直接呼べるスキルもあります。呼ぶときは `/koto:<名前>` とします。

**調べる・説明する**

- `how`：仕組みがどう動くかを説明する。
- `why`：なぜそうなっているかを、Gitの履歴や PR から調べる。
- `teach`：`how` と `why` を合わせて、理解できるように説明する。
- `recall`：最近の作業の現在地と、次の一手をまとめる。
- `ketchup`：前回のメッセージ以降に変わったことを伝える。
- `bro`：直前の返答を、専門用語を使わずに言い直す。

**考える・レビューする**

- `architect`：コードの前に、型やモジュールの構成を描く。
- `interrogate`：複数のモデルで、差分や設計を厳しくレビューする。
- `arena`：同じ仕事を複数の候補に並行で解かせ、良い部分を組み合わせる。
- `blast-radius`：変更が、差分の外のどこを壊しうるかを調べる。
- `verify-this`：主張を、手元で取った証拠で確かめる。

**記録する・直す**

- `knowledge`：Knowledge を残す・探す・見直す。
- `ticket`：チケットを作る・一覧する・状態を変える。
- `reflect`：会話を振り返り、koto のスキルを直す案を出す。承認を受けてから、プロジェクトに写したスキルを直します。
- `correct`：AI が繰り返している間違いを、型・lint・テストなどの仕組みで防ぐ。
- `automate-me`：毎回言っている頼みごとと訂正を、`.claude/skills/my-mode/` のスキルにまとめる。
- `no-comments`：コメントを整理し、残す価値のある制約を Knowledge に移す。

このほかの単体スキルは、`/koto:` まで入力すると一覧で出ます。

## koto のスキルを差し替える

koto のスキルどうしは、名前だけで呼び合います。プロジェクトの `.claude/skills/<名前>/` か、ユーザーの `~/.claude/skills/<名前>/` に同じ名前のスキルがあれば、そちらが使われます。

koto のスキルを自分用に直したいときは、スキルのフォルダごとそこへ写して、写した方を直します。`reflect` スキルは、この形で直します。写したスキルは、koto を更新しても変わりません。

## 合わせて入れたいスキル

日本語の文章を書く・直すときは、次の 2 つのスキルをユーザー単位で入れることを勧めます。開発以外の文章でも使えます。

- [yomiyasu](https://github.com/nanaism/yomiyasu)：AI が書いた日本語を、意味を変えずに読みやすく推敲する。
- [natural-japanese](https://github.com/coji/natural-japanese)：仕事の日本語の文書を、自然で読みやすく書く・直す。

```bash
npx skills add nanaism/yomiyasu -g -a claude-code
```

```bash
npx skills add coji/natural-japanese -g -a claude-code
```

ほかの入れ方は、それぞれの README を見てください。koto のスキルからは呼びません。どちらを使うかは、依頼の内容に合わせて Claude Code が選びます。入れない場合は、koto の `unslop` と `technical-writing` が文章を整えます。

## ライセンス

koto の一部は、[pstack](https://github.com/cursor/plugins/tree/main/pstack) を元にしています。pstack のライセンスは [THIRD_PARTY_NOTICES.md](plugin/THIRD_PARTY_NOTICES.md) にあります。
