# koto (Knowledge-Oriented Task Orchestration)

koto（コト）は、Claude Code で開発するときの作業スタイルをまとめたプラグインです。

koto は [pstack](https://github.com/cursor/plugins/tree/main/pstack) を土台にしています。
pstack の作業スタイル（作業の種類ごとの手順、原則、サブエージェントへの任せ方、確かめ方）を Claude Code 向けに書き起こし、その上にチケットと Knowledge の機能を加えました。

kotoは次のように動きます。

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

## スキル

koto のスキルは、中核スキル、単体スキル、原則の 3 種類です。人が呼ぶときは `/koto:<名前>` とします。

### 中核スキル

| スキル | できること |
| --- | --- |
| `koto-mode` | 依頼をプレイブックに振り分け、手順をタスクリストに写して進める。必要な単体スキル、原則、エージェントを呼ぶ |

### 単体スキル

koto-mode から呼ばれるほか、人が直接呼ぶこともできます。

どのスキルも AI が呼べますが、次の 3 つは、人が頼んだときだけ使います。AI が自分から使うことはありません。

| スキル | 使う場面 |
| --- | --- |
| `reflect` | 「振り返って」「今回の学びをスキルに入れて」と頼んだとき |
| `correct` | 「同じ間違いをさせないようにして」と頼んだとき |
| `automate-me` | 「自分の進め方をスキルにして」「my-mode を更新して」と頼んだとき |

`tdd` は、頼んだときのほか、安く試せるテストで再現できる不具合では、AI が自分から使います。

| 分類 | スキル | できること |
| --- | --- | --- |
| 調べる・説明する | `how` | 仕組みがどう動くかを説明する |
| 調べる・説明する | `why` | なぜそうなっているかを、Gitの履歴や PR から調べる |
| 調べる・説明する | `teach` | `how` と `why` を合わせて、理解できるように説明する |
| 調べる・説明する | `recall` | 最近の作業の現在地と、次の一手をまとめる |
| 調べる・説明する | `ketchup` | 前回のメッセージ以降に変わったことを伝える |
| 調べる・説明する | `bro` | 直前の返答を、専門用語を使わずに言い直す |
| 依頼を整える | `sharpen` | 作業を大きくではなく深くしてから、依頼文を書き直す |
| 依頼を整える | `reframe` | 作っているものを専門家が呼ぶ語を教え、その語で説明を書き直す |
| 依頼を整える | `in-your-own-words` | 利用者の目的と解こうとしている問題を、自分の言葉で言い直す |
| 設計する・レビューする | `architect` | コードの前に、型やモジュールの構成を描く |
| 設計する・レビューする | `interrogate` | 複数のモデルで、差分や設計を厳しくレビューする |
| 設計する・レビューする | `arena` | 同じ仕事を複数の候補に並行で解かせ、良い部分を組み合わせる |
| 設計する・レビューする | `blast-radius` | 変更が、差分の外のどこを壊しうるかを調べる |
| 設計する・レビューする | `verify-this` | 主張を、手元で取った証拠で確かめる |
| 設計する・レビューする | `statechart` | 状態を移るシステムを TLA+ で検査し、Mermaid の図にする |
| 進め方 | `figure-it-out` | どのプレイブックにも合わない大きな作業の手順を組み立てる |
| 進め方 | `swarm` | 複数の担当を並行で動かし、結果を一つの報告にまとめる |
| 進め方 | `show-me-your-work` | 長い作業や無人の作業で、判断を 1 行ずつ記録に残す |
| コードを書く・確かめる | `tdd` | 不具合を、先に失敗するテストで再現してから直す |
| コードを書く・確かめる | `deslop` | AI が書いたコードの冗長な書き方を取り除く |
| コードを書く・確かめる | `typescript-best-practices` | TypeScript のファイルを読む・書くときの決まり |
| コードを書く・確かめる | `benchmark-checklist` | 測った性能の数値を、報告や判断に使う前に点検する |
| コードを書く・確かめる | `control-cli` | 対話型の CLI や TUI を、手元で操作・検査する仕組みを作る |
| コードを書く・確かめる | `control-ui` | Web・IDE・Electron の UI を、手元のブラウザで操作・検査する仕組みを作る |
| 検証スキルを作る | `create-verification-skill` | 利用者と同じやり方でアプリを操作する、プロジェクト専用の検証スキルを作る |
| 検証スキルを作る | `maintain-verification-skill` | 検証スキルを、今のコードに合わせて直す |
| 検証スキルを作る | `create-formal-verification-skill` | 不具合の損害が大きいコードを形式検証する、プロジェクト専用のスキルを作る |
| 検証スキルを作る | `maintain-formal-verification-skill` | 形式検証を、今のコードに合わせて直す |
| 文章 | `unslop` | 文章から、AI が書いたと分かる癖を取り除く |
| 文章 | `technical-writing` | README、設計書、PR の説明などを、読む人と目的に合う構成で書く |
| 記録する・直す | `knowledge` | Knowledge を残す・探す・見直す |
| 記録する・直す | `ticket` | チケットを作る・一覧する・状態を変える |
| 記録する・直す | `reflect` | 会話を振り返り、koto のスキルを直す案を出す。承認を受けてから、プロジェクトに写したスキルを直す |
| 記録する・直す | `correct` | AI が繰り返している間違いを、型・lint・テストなどの仕組みで防ぐ |
| 記録する・直す | `automate-me` | 毎回言っている頼みごとと訂正を、`.claude/skills/my-mode/` のスキルにまとめる |
| 記録する・直す | `no-comments` | コメントを整理し、残す価値のある制約を Knowledge に移す |
| 準備 | `setup` | プロジェクトに、保存領域の `.space/` を作る |

### 原則

1 つの原則を 1 つのスキルにまとめたものです。koto-mode が場面に合わせて読みます。人が直接呼ぶものではありません。

| 分類 | スキル | 使う場面と中身 |
| --- | --- | --- |
| 中心 | `principle-laziness-protocol` | 差分の大きさや、抽象を増やすかに迷うとき。削除と最小の変更を優先する |
| 中心 | `principle-foundational-thinking` | ロジックを書く前。中心となる型とデータ構造を先に決める |
| 中心 | `principle-redesign-from-first-principles` | 既存の設計に新しい要件を入れるとき。最初からの前提だったように設計し直す |
| 中心 | `principle-attack-the-premise` | 同じ前提に立つ修正が続けて失敗したとき。前提そのものを確かめる |
| 中心 | `principle-subtract-before-you-add` | 追加や書き直しの前。不要なものを先に消す |
| 中心 | `principle-minimize-reader-load` | 追いにくいコードを整理するとき。層の数と隠れた状態を減らす |
| 中心 | `principle-outcome-oriented-execution` | 計画した書き直しや移行。目標の構成へまっすぐ近づける |
| 中心 | `principle-experience-first` | 使い勝手と実装の都合が食い違うとき。使う人の体験を選ぶ |
| 中心 | `principle-exhaust-the-design-space` | 前例のない設計の判断。試作を 2〜3 個比べてから決める |
| 中心 | `principle-build-the-lever` | 簡単ではない作業。手作業ではなく、作業や確認をする道具を作る |
| 構成 | `principle-model-the-domain` | 状態や分岐の多いコード。散らばった条件分岐ではなく、構造でドメインを表す |
| 構成 | `principle-boundary-discipline` | 検証やエラー処理を組むとき。確認はシステムの境界に置く |
| 構成 | `principle-type-system-discipline` | 型を設計するとき。ありえない状態を表せないようにする |
| 構成 | `principle-make-operations-idempotent` | 再試行される処理。何度動いても同じ結果にする |
| 構成 | `principle-migrate-callers-then-delete-legacy-apis` | 新しい内部 API を入れるとき。呼び出し元の移行と古い API の削除を一度に行う |
| 構成 | `principle-separate-before-serializing-shared-state` | 並行して動くものが同じ場所に書くとき。まず共有をなくす |
| 検証 | `principle-prove-it-works` | 完了と言う前。実物で確かめる |
| 検証 | `principle-fix-root-causes` | デバッグ。最初に誤った場所までたどって直す |
| 検証 | `principle-sequence-verifiable-units` | 複数段階の作業。確かめられる小さな単位に分けて、順に進める |
| 検証 | `principle-test-behavior-not-implementation` | テストを書くとき。使う側から見える振る舞いを確かめる |
| 検証 | `principle-explain-the-number` | 測った数値を信じる・報告する前。何が数値を決めているかを突き止める |
| 委任 | `principle-guard-the-context-window` | コンテキストが埋まってきたとき。大量の作業はサブエージェントに任せる |
| 委任 | `principle-never-block-on-the-human` | 元に戻せる作業で許可を求めたくなったとき。進めて結果を見せる |
| 仕組み | `principle-encode-lessons-in-structure` | 同じ指示を 2 回書いたとき。lint やスクリプトなどの仕組みにする |

### エージェント

koto が仕事を任せるサブエージェントです。

| エージェント | 役割 |
| --- | --- |
| `koto-agent` | koto-mode が、コードの作成や補助作業を任せる |
| `comment-sicko` | `no-comments` が呼び出し、コメントを厳しく整理する |

## koto のスキルを差し替える

koto のスキルどうしは、名前だけで呼び合います。プロジェクトの `.claude/skills/<名前>/` か、ユーザーの `~/.claude/skills/<名前>/` に同じ名前のスキルがあれば、そちらが使われます。

koto のスキルを自分用に直したいときは、スキルのフォルダごとそこへ写して、写した方を直します。`reflect` スキルは、この形で直します。写したスキルは、koto を更新しても変わりません。

## 合わせて入れたいスキル

日本語の文章を書く・直すときは、次の 2 つのスキルをユーザー単位で入れることを勧めます。開発以外の文章でも使えます。入れ方は、それぞれの README を見てください。

| スキル | できること |
| --- | --- |
| [yomiyasu](https://github.com/nanaism/yomiyasu) | AI が書いた日本語を、意味を変えずに読みやすく推敲する |
| [natural-japanese](https://github.com/coji/natural-japanese) | 仕事の日本語の文書を、自然で読みやすく書く・直す |

koto のスキルからは呼びません。どちらを使うかは、依頼の内容に合わせて Claude Code が選びます。入れない場合は、koto の `unslop` と `technical-writing` が文章を整えます。

## ライセンス

koto は [MIT License](LICENSE) です。

koto の一部は、[pstack](https://github.com/cursor/plugins/tree/main/pstack) を元にしています。pstack のライセンスは [THIRD_PARTY_NOTICES.md](plugin/THIRD_PARTY_NOTICES.md) にあります。
