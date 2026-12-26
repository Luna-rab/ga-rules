# Grand Archive ルール Q&A 用 MCP サーバー 設計書

## 目的

Grand Archive TCG のルールとカードについての質問に、利用者が自分の Claude / ChatGPT で答えを得られるようにする。推論は利用者側の LLM が行い、こちらは LLM を動かさない。

### 要件

- 非エンジニアが URL を貼るだけで使い始められる
- ルールの質問・「こんなカードある？」・カード同士の関係に答えられる
- 1 分以内に答える
- 正解が 1 通りに定まるゲームなので、答えを外さない。外しそうなときは「見つからない」と言わせる

### この設計の中心にある判断

サーバーは「答えるもの」ではなく「原文を出典つきで返すもの」にする。どの原文をどこまで返すかの判断を検索エンジンの当たり外れに任せず、目次とテーブルの結合で決まる形にする。

## 前提となる実測値（2026-09 時点）

| 対象                                                | 値                                                                                                                                             |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| ルール文書                                          | [weebsoftheshore/gitbook-rules](https://github.com/weebsoftheshore/gitbook-rules)。英語の Markdown 111 ファイル、368KB                         |
| ルールページ（用語集・変更履歴・目次を除く 104 枚） | 中央値 374 / 90% 1,402 / 最大 3,232 トークン                                                                                                   |
| 用語集                                              | `glossary/keywords-and-abilities.md` 64 節・`glossary/game-terms.md` 65 節。1 ファイル 1 万トークン前後、1 節は中央値約 120・最大 546 トークン |
| 目次 `SUMMARY.md`                                   | 2,714 トークン                                                                                                                                 |
| カード                                              | `api.gatcg.com` で 2,495 枚（edition 4,941）。英語版のみ                                                                                       |
| 公式裁定                                            | 478 枚に計 642 件                                                                                                                              |
| カード間の参照                                      | 257 枚から 372 本。最大 2 ホップ、閉路なし                                                                                                     |
| 索引一式                                            | SQLite 1 ファイル、約 4.4MB                                                                                                                    |

トークン数は英文 4 文字 ≒ 1 トークンで見積もった。

## 全体構成

```mermaid
flowchart LR
    subgraph ビルド["ビルド（docker build の 1 段目）"]
        G[gitbook-rules] --> B[取り込みスクリプト]
        A[api.gatcg.com] --> B
        B --> DB[(index.sqlite<br/>約 4.4MB)]
    end
    subgraph 実行["実行（Cloud Run・us-central1・最大 1 台）"]
        DB --> S[MCP サーバー<br/>Streamable HTTP stateless]
    end
    U1[Claude<br/>無料プランから] -->|Anthropic のクラウドから| S
    U2[ChatGPT<br/>Plus 以上 + Developer Mode] -->|OpenAI のクラウドから| S
```

## 配布とホスティング

- HTTPS のリモート MCP サーバーを 1 台置く。ChatGPT は手元で動く stdio のサーバーに接続できないため。
- 転送方式は Streamable HTTP の stateless モード。Cloud Run は台数 0 まで縮み、別の台が起き上がることもあるので、サーバーはセッションの状態を持たない。SSE は旧仕様なので使わない。
- 認証は付けない。OAuth を挟むと「URL を貼るだけ」の手順が成り立たない。
- `index.sqlite` をコンテナイメージに焼き込む。永続ボリュームも外部 DB も持たない。
- 置き場所は Google Cloud Run。リージョンは無料枠の対象になる米国（`us-central1` など）にする。サーバーを呼ぶのは利用者の PC ではなく Anthropic / OpenAI のクラウドなので、日本のリージョンにしても速くならない。
- 採らなかった置き場所
  - Render の無料プラン: 15 分リクエストが無いと停止し、起き上がりに約 1 分かかる。1 分要件を破る。
  - Fly.io: 新規アカウントに無料枠が無く月 $2〜4。Cloud Run より高いだけ。
  - Cloudflare Workers + D1: SQLite の拡張を載せられない。
- 濫用への備えは 3 段。Cloud Run は CPU・メモリのほかに、リクエスト数（100 万件 $0.40）と外向きの転送量にも課金し、この 2 つは台数と関係なく捌いた件数だけ増える。手元の計測で `get_game_overview` は 1 秒 3,400 件・1 件 25KB を返せるので、最大 1 台でも叩き続けられると月数千ドルになる。
  1. 最大インスタンス数を 1 にする。CPU とメモリの料金が 1 台分（月 $60 前後）に収まり、メモリで数える回数制限が全リクエストを数えられる。
  2. サーバーで回数を制限する（`src/server/presentation/http/rate-limit.ts`）。IP ごとに 1 分 120 件、全体で 1 秒 10 件。断った応答は約 100 バイトなので、外向きの転送量の料金がほぼ消える。リクエストは Anthropic / OpenAI のクラウドのわずかな IP から全利用者分が届くので、IP ごとの枠は緩くし、全体の枠で抑える。IP は `X-Forwarded-For` の右端（Cloud Run の前段が足す値）から取る。左側は送信元が自由に書ける。
  3. 予算 ¥1,000 を超えたら止める。予算の通知（Pub/Sub）を Eventarc が受け、Workflows が Cloud Run の ingress を内部だけに切り替える。コンテナに届いたリクエストは断っても課金されるので、リクエスト数の料金はここでしか止まらない。予算の集計は数時間遅れるので、止まるまでの分は掛かる。予算の通貨は請求先アカウントの通貨（JPY）と揃えないと作れない。
- 採らなかった備え
  - Cloudflare の無料プランのレート制限: 送信元 IP ごとにしか数えられず、全利用者を 1 つの枠にまとめてしまう。
  - Cloud Armor: 前段にロードバランサが要り、それだけで月 $18 前後掛かる。
  - 予算を超えたらプロジェクトの課金を無効にする（Google の公式例）: 止めたままにすると Artifact Registry のイメージなども消えることがある。ingress の切り替えなら、deploy.yml を流し直すだけで戻る。

### デプロイ

インフラは Pulumi（TypeScript、`runtime: bun`）で書き、状態は GCS バケットに置く。Pulumi のプロジェクトは 2 つに分ける。IAM と WIF（GitHub Actions が鍵ファイルなしで GCP に入る仕組み）を作る権限を CI に渡さないため。人が手元で 1 回やる手順は [`infra/README.md`](infra/README.md) に書いた。

| プロジェクト      | 適用する人                                       | 作るもの                                                                                      |
| ----------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| `infra/bootstrap` | 人が手元で、自分の gcloud の認証で               | API の有効化、WIF、デプロイ用と実行用のサービスアカウント、予算アラートと超えたら止める仕組み |
| `infra/app`       | GitHub Actions（`deploy.yml`）がデプロイ用 SA で | Artifact Registry、イメージのビルドと push、Cloud Run サービス（最大 1 台・認証なし）         |

```mermaid
flowchart LR
    P[main への push<br/>または手動実行] --> C[ci.yml の check]
    C --> U[pulumi up<br/>infra/app]
    U -->|docker build + push| AR[(Artifact Registry)]
    AR -->|digest で指定| CR[Cloud Run]
    CR --> S[スモークテスト<br/>tools/list]
```

- ルールとカードの取り直しは、main への push と手動実行のときだけ行う。定時には動かさない。`pulumi up` のたびに `DATA_VERSION` が変わるので、イメージは毎回作り直す。
- `DATA_VERSION` がイメージの履歴に残るので、データが変わらなくても digest は毎回変わり、デプロイのたびに新しいリビジョンができる。
- Artifact Registry は新しい 3 版だけを残し、無料枠 0.5GB に収める。

### 費用（1 日 100 質問 × 最大 8 回 = 月 2.4 万リクエストの場合）

| 項目                                                                                                                                      | 月額                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Cloud Run（無料枠: 200 万リクエスト・18 万 vCPU 秒・36 万 GiB 秒・北米向け転送 1GB。この負荷は 1 リクエスト 1 秒と見ても 2.4 万 vCPU 秒） | $0                                   |
| Artifact Registry（無料枠 0.5GB、イメージは 100MB 前後）                                                                                  | $0                                   |
| GitHub Actions（毎日 2 分のビルドで月 60 分）                                                                                             | $0                                   |
| 独自ドメイン（任意。`*.run.app` で足りる）                                                                                                | $0（付けるなら年 $10〜15）           |
| LLM の推論                                                                                                                                | $0（利用者のサブスクリプション持ち） |

- 利用者の手順
  - Claude: Customize > Connectors > + > Add custom connector に URL を貼る。無料プランでもコネクタを 1 つ追加できる。
  - ChatGPT: Developer Mode を有効にしてからコネクタに URL を貼る。Plus 以上の有料プランでしか使えない。

## 実装基盤

取り込みもサーバーも TypeScript + Bun で書く。引用 ID の組み立て（取り込み）と解釈（サーバー）、テーブル定義を同じコードで共有し、両者の食い違いを型で防ぐ。SQLite は Bun 同梱の `bun:sqlite` を使う。Bun 1.4.2 同梱の SQLite 3.53.2 で `fts5(tokenize='porter unicode61')` が動くことを確かめた。

### リポジトリ構成

リポジトリ直下を 1 パッケージにする。

```
package.json      packageManager: "bun@1.4.2"
Dockerfile
.dockerignore     .git・.devcontainer・node_modules などを除く
src/
  server/         Hono + MCP。イメージの 2 段目に入る
  build/          取得 → index.sqlite。イメージの 1 段目だけで動く
  shared/         テーブル定義・引用 ID・用語のキー。両方の段に入る
```

テストは各ディレクトリの `__tests__/` に置く。

- Bun のバージョンは `package.json` の `packageManager` を正とし、CI の `setup-bun` と Dockerfile の `oven/bun` のタグを合わせる。
- 採らなかった構成: Bun workspaces で 3 パッケージに分ける。取り込みは `fetch` と `bun:sqlite` で書け、分ける依存がほぼ無い。設定ファイルが 3 組になるだけ。

### コードの層

`src/build/`・`src/server/`・`src/shared/` の中を、次の層に分ける。ライブラリを使ってよい層を決め、処理の手順とゲームの規則をライブラリから切り離す。取得元・データベース・自然言語処理のライブラリ・MCP の SDK を替えるとき、直すのを `infrastructure/`・`presentation/` と組み立て役に限る。

| 層                | 置くもの                                                              | lint が禁じる import                                 |
| ----------------- | --------------------------------------------------------------------- | ---------------------------------------------------- |
| `domain/`         | ルール文書・カードの型と、データを受け取ってデータを返す関数          | bun・Node・ライブラリすべて・ほかの層                |
| `application/`    | 処理の手順（ユースケース）と、入出力の型（`ports.ts`）                | bun・Node・ライブラリすべて・外側の層                |
| `infrastructure/` | `ports.ts` の実装。ファイル・SQLite・HTTP での取得・compromise        | `presentation/`                                      |
| `presentation/`   | MCP のツール定義・HTTP・Markdown への整形                             | `bun:sqlite`・drizzle・compromise・`infrastructure/` |
| 組み立て役        | `build/index.ts`・`server/compose.ts`。実装を作り、ユースケースに渡す | なし                                                 |

- 層はパッケージごとに要るものだけ置く。`build/` は `presentation/` を持たず（コマンドの入口は組み立て役が兼ねる）、`shared/` は `domain/` と `infrastructure/` だけを持つ。`shared/` には手順が無いので、ポートの型は `domain/` に置く（`domain/inflector.ts`）。
- 「ライブラリすべて」は drizzle・zod・hono・MCP SDK・compromise。`infrastructure/` と `presentation/` は、上の表で禁じたもの以外を使ってよい。

```mermaid
flowchart LR
    M[組み立て役] --> P[presentation/]
    M --> I[infrastructure/]
    P --> A[application/]
    I --> A
    A --> D[domain/]
    P --> D
    I --> D
```

- 依存は図の矢印の向きだけ。`build/` と `server/` からは、`shared/` の同じ層とそれより内側も import してよい（`server/infrastructure/` → `shared/infrastructure/sqlite/schema.ts` など）。表で禁じた import は、oxlint の `no-restricted-imports`（`.oxlintrc.json` の `overrides`）で `bun run check` が失敗する。禁じた import が本当に落ちることは `src/shared/__tests__/lint-boundary.test.ts` が確かめる。分けたつもりでも、守らせる仕組みが無いと崩れる。
- `domain/` と `application/` では、グローバルの `Bun`・`process`・`fetch` も `no-restricted-globals` で禁じる。import の制限では止まらない。動的な `import()` と `require()` はどちらでも止まらないので使わない。
- パッケージの間でも、`shared/` は `build/`・`server/` を、`build/` と `server/` は互いを import しない。Docker の段に入れるファイルを `build/`・`server/`・`shared/` の単位で選んでいるので、逆向きの import は段に要るファイルを欠けさせる。
- `__tests__/` は層の制限から外す。テストは実装をつないで確かめる。パッケージの間の制限はテストにもかける。`domain/` のテストは DB を通さず、データを直接渡す。
- ポートは関数の型か、関数を並べたオブジェクトの型にする。実装を作るのに引数が要るもの（DB・出力先のパス）は `create〜` の関数が返す。クラスと DI コンテナは使わない。実装は今どれも 1 つで、テストも実データで回すので差し替えはしないが、ライブラリの呼び出しが処理の途中に紛れ込まないよう境界を置く。
- 用語のキー（単数形・原形にそろえた語）は、索引ビルドとサーバーが同じものを使わないと、ビルドがまとめた用語に `get_term` の入力が当たらない。両方とも `src/shared/infrastructure/nlp/compromise-inflector.ts` の `termKeys` を使う。
- 採らなかった構成: `src/` の最上位を層にする（`src/domain/build/` など）。Docker の 1 段目と 2 段目に入れるファイルを `build/`・`server/`・`shared/` の単位で選んでいる。最上位を層にすると、`drizzle-kit` のようなビルドだけの依存がサーバーの段に混ざらないよう、選び方を作り直すことになる。

### 索引ビルドのコード構成

誤りの修正・条文への分解・用語の照合・結び付きの生成は `domain/` の関数にし、取得元やデータベースから切り離して文字列だけでテストできるようにする。

```
src/build/
  domain/                 純粋な関数と型だけ
    model.ts              Page / Section / Clause / Term / Card / Ruling などの型
    errors.ts             DataError
    corrections/          修正の一覧（データ）と適用
    errata/               効果テキストに当たっていない ERRATA の検出
    rules/                ページ・節・条文への分解、リンクの解決と書き換え
    terms/                用語・別名・定義の場所の抽出、照合器
    faces.ts              両面カードの裏面を card の行に並べる
    relate.ts             条文・カード・裁定と、用語・カード名を結ぶ
  application/
    ports.ts              RawSource（data/ を読む）・IndexWriter（索引を書く）
    build-index.ts        読む → 直す → 分解する → 結ぶ → 書く の手順
  infrastructure/
    fetch/                GitHub と api.gatcg.com からの取得
    raw-store/            data/ の読み出し（RawSource の実装）と、カードの JSON の検査
    sqlite/               drizzle で index.sqlite に書き、FTS5 を作る（IndexWriter の実装）
  index.ts                組み立て役。bun run build:index
  fetch-data.ts           bun run fetch:data
src/shared/
  domain/                 引用 ID・公式サイトの URL・用語のキー・hint のラベル・概要のページ ID
  infrastructure/
    sqlite/schema.ts      drizzle のテーブル定義（索引ビルドとサーバーが使う）
    sqlite/fts.ts         FTS5 の仮想テーブルの SQL
    nlp/                  compromise で語形を変える Inflector の実装と、それで作った termKeys
```

- drizzle のスキーマはテーブルの形でありインフラの関心事なので、`domain/` は参照しない。`domain/` の型から行への変換は `infrastructure/sqlite/index-writer.ts` で行う。
- 結び付きは TypeScript でメモリ上に作ってから書き込む。データはカード 1.8MB・ルール 0.7MB でメモリに載る。照合の規則（長い語から先に当てる・複数形・単語境界・別名）は SQL では書きにくく、FTS の語幹照合では「`Element Bonus` の中の `Element` を数えない」を表せない。
- テーブルを作る SQL は、ビルドのたびに `drizzle-kit/api` の `generateSQLiteMigration` で、空の状態から現在のスキーマまでの差分として作る。索引は毎回作り直すのでマイグレーションの履歴は意味を持たず、SQL のファイルを持たなければ生成し忘れも起きない。`drizzle-kit/api` はコマンドラインほど文書化されていないので、生成した SQL でテーブルが作れることをテストで確かめる。`drizzle-kit` は開発用の依存なので、Docker の 1 段目だけ開発用の依存も入れる。
- FTS5 の仮想テーブルは drizzle が扱えないので、SQL を手で書く（`src/shared/infrastructure/sqlite/fts.ts`）。
- 異常は最初の 1 件で `DataError` を投げて止め、`index.sqlite` は書き込まない。`buildIndex` は検査をすべて済ませてから `IndexWriter.write` を呼ぶ。
- クラスは照合器の 1 つだけ（組み立てた正規表現を持ち回す）。ほかは関数と型で組む。

### サーバーのコード構成

サーバーは書き込まない。1 回のツール呼び出しでするのは「入力を読み解く → DB から読む → Markdown に整える」。

```
src/server/
  domain/
    model.ts        読み出した結果の型（CardDetail・PageNode・Catalog など）
    *.ts            入力を読み解く純粋な関数（カード名の類似度・検索語の分解・属性の値の照合・用語の照合）
  application/
    ports.ts        RuleRepository・CardRepository・ToolCallLogger
    context.ts      ツールが受け取るもの（リポジトリ・catalog・用語のキー）
    usecases/       1 ツール 1 ファイル。結果を kind で分けたオブジェクトで返し、文言は作らない
  infrastructure/
    sqlite/         リポジトリの実装・起動時に読む catalog・FTS5 の MATCH の式
    logging/        1 呼び出し 1 行の JSON を標準出力に書く
  presentation/
    mcp/            McpServer の組み立てと、ツールの名前・説明文・zod の入力スキーマ・結果の文言
    markdown/       結果 → Markdown の純粋な関数
    http/           Hono の /mcp と回数の制限
  compose.ts        組み立て役。DB を読み取り専用で開き、リポジトリ・catalog・用語のキーをつなぐ
  index.ts          起動。compose.ts の結果とログの出力先を Hono に渡す
```

- 利用者に返す英語の文言と Markdown は `presentation/` で作る。案内にツール名（「Find slugs with find_cards」）が入り、MCP の都合で決まるため。ユースケースは結果の種類とデータだけを返す。
- ツールの説明文にある件数（「up to 7 rule clauses」）は、ユースケースの定数から作る。説明文と実際の件数がずれない。
- FTS5 の `MATCH` の式は `infrastructure/sqlite/fts-query.ts` だけが作る。`domain/` は検索語を語の並びにして返す。リポジトリは空の並びと `"` を含む語を自分で処理し、FTS5 の構文の誤りにしない。
- データはプロセスが動いている間変わらないので、カード名の一覧（`find_cards` の類似度）・属性の値の一覧（`search_cards` の照合と候補）・用語と別名・目次と概要は起動時に `catalog` へ読み、全リクエストで使い回す。作り直す仕組みは要らない。
- `presentation/markdown/` は複数のツールで共有する。「条文に引用 ID を付けて並べる」は `get_rules_page`・`get_term`・`get_card`・`get_game_overview` が、「カードを 1 行にする」は `search_cards`・`find_cards` が使う。
- 読み出しは drizzle で書き、FTS5 の `MATCH`・`bm25`・`snippet` だけ `sql` のテンプレートで書く。
- ツールを 1 回呼ぶごとに、ツール名・引数・件数・所要時間を JSON 1 行で標準出力に書く。Cloud Run が Cloud Logging に取り込むので、件数 0 で絞れば該当なしの呼び出しが集まる（「検証」の運用）。
- 採らなかった構成
  - ツールごとのディレクトリ（`tools/get-card/{read,render}.ts`）。整形の半分以上が複数のツールで共有され、結局共有の置き場が要る。
  - ツール 1 ファイルに SQL も整形も書く。「条文に ID を付けて並べる」が 4 か所に書かれ、表記がずれていく。

### データの取得と焼き込み

ルール文書もカードも頻繁に更新されるので、リポジトリに置かない。イメージを作るたびに最新を取得して焼き込む。

取得（`bun run fetch:data`）と索引の作成（`bun run build:index`）を分ける。取得した原本は `data/` に置き、手元でも Docker の 1 段目（`/app/data`）でも同じ構成にする。手元では 1 度取得すれば、ネットワークなしで索引を何度でも作り直せる。`data/` と `index.sqlite` は git の管理外にする。

```
data/
  rules/        gitbook-rules の .md だけ（リポジトリと同じ木構造。.gitbook/ の画像は展開しない）
                直下の README.md（変更履歴）と table-of-contents.md（SUMMARY.md と同じ目次）は捨てる
  cards/        <slug>.json に 1 枚ずつ。「カードの取り込み」の列だけを整形して書く（2,495 ファイル・計 1.8MB）
  source.json   取り込んだルールのコミット SHA・カード枚数・取得日時
```

```mermaid
flowchart LR
    subgraph S1["1 段目"]
        GH[gitbook-rules の tarball] --> F[bun run fetch:data]
        API[api.gatcg.com] --> F
        F --> D[/data/]
        D --> I[bun run build:index]
        I --> DB[(index.sqlite)]
    end
    subgraph S2["2 段目（実行用）"]
        SV[src/server + src/shared]
        DB2[(index.sqlite)]
    end
    DB -->|COPY --from| DB2
```

- 取得は Dockerfile の中で行う。`docker build` 1 回で「最新を取得してイメージを作る」が済み、手元・CI・Cloud Build のどこでも同じものができる。
- 取得の直前に `ARG DATA_VERSION` を置き、ビルドごとに値を変える。レイヤーキャッシュが効くと、古いデータのまま新しいイメージができる。
- ルール文書は `git clone` ではなく GitHub の tarball で取る。`oven/bun` のイメージに `git` が無く、`tar` はある。ブランチの先頭の SHA を先に API で決めてから、その SHA の tarball を取る。ブランチ名で取ると、その間に push が入ったとき `source.json` の SHA と中身がずれる。
- 採らなかった方法: CI で `index.sqlite` を作って Dockerfile で `COPY` する。手元の `docker build` だけでは DB が無いか古くなる。

### MCP の実装

公式 SDK `@modelcontextprotocol/sdk` の `WebStandardStreamableHTTPServerTransport` を Hono の `/mcp` から呼ぶ。`sessionIdGenerator: undefined` で stateless にし、リクエストごとに server と transport を作る。ツールの入力スキーマは zod で書く。

- SDK の transport は仕様どおり、POST の `Accept` に `application/json` と `text/event-stream` の両方が無いと 406 を返す。curl で試すときは両方を付ける。Claude・ChatGPT が両方を送るかは実機で確かめ、送らなければ Hono のミドルウェアで補う。
- 採らなかった方法: `@hono/mcp`。SDK を包むのではなく transport を独自に書き直したもの（0.3.2 で 560 行）で、仕様の改定への追従が SDK より遅れうる。利点は OAuth の補助と `Accept` の緩い判定だが、認証は付けず、利用者は仕様どおりのクライアントなので使わない。使わない認証のモジュールも無条件に読み込まれ、`hono-rate-limiter` が必須の peer として入る。

### 検査

| 検査         | ツール                                             |
| ------------ | -------------------------------------------------- |
| フォーマット | `oxfmt --check`（既定の設定）                      |
| リント       | `oxlint` + `oxlint-tsgolint`（型情報を使うルール） |
| 型           | `tsc --noEmit`                                     |
| テスト       | `bun test`（索引ビルド）・`bun run test:server`    |

- 4 つを `bun run check` にまとめ、GitHub Actions で PR と main への push のたびに実行する。手元では devcontainer の `oxc.oxc-vscode` で保存時に整形する。pre-commit フックは置かない。
- サーバーのテストは CI で回さず、手元で `bun run test:server` を実データの `index.sqlite` に対して回す。CI には `data/` が無く、取得すると外部につなぐ 40 秒が毎回かかり、取得先の更新で結果が変わる。`index.sqlite` が無ければ飛ばさずに失敗させ、`fetch:data` と `build:index` を案内する。黙って飛ばすと通ったと思い込む。フォーマット・リント・型はサーバーのコードにも CI でかける。
- サーバーのテストは主に `presentation/mcp/tools/` の handler を直接呼んで返る文字列を確かめ、HTTP を通すテストは配線の確認に 1〜2 本だけ置く。テストは出力を索引と突き合わせるので、`openTestContext` はツールが受け取るものに加えて `db` も返す。
- Bun は型を見ずに実行し、oxlint・oxfmt も型を検査しないので、`tsc` を別に回す。
- `oxlint-tsgolint` を入れるのは `no-floating-promises` などを動かすため。`await` を書き忘れると、取得のエラーが握りつぶされて件数の足りない DB ができる。

## ビルド

### ルール文書の取り込み

1. 先頭の YAML（`---` で囲まれた GitBook のページ設定。3 ページにある）を捨てる。
2. `{% hint style="..." %}` ブロックを、直前の条文の続きとして本文に残す。`warning` / `danger` は「Exception:」、`info` / `success` は「Example:」を頭に付ける。ルール文書は英語なので、ラベルも英語にする。**hint には条文を打ち消す例外が入っている**（例: `game-mechanics-damage.md` の規則 13 と、その直後の Immortality の例外）。捨てたり条文と切り離したりすると誤答になる。
   - hint の本文は 1 行にまとめる。`search_rules` は条文を 1 行で見せるので、行頭の「Example:」「Exception:」で hint を見分け、「Example:」は外し「Exception:」は ` / Exception: ...` と区切って残す。ラベルはビルドとサーバーで食い違わないよう `src/shared/domain/hint.ts` の定数を両方が使う。
   - 本文頭の `E.g.,` は消す（「Example: E.g.,」と重ねない）。画像と斜体の説明文だけの hint は、画像を消すと説明する相手が無いので捨てる。
3. GitBook と Markdown の記法を消す。条文の本文はモデルがそのまま読むので、記法が残ると文の一部に見える。
   - `<img>` タグ・Markdown の画像（`![](...)`）・`<br>`・`&#x20;`・行末の `\`（強制改行）・エスケープの `\`。画像はモデルに渡さない。
   - 強調の `**` と単語の両端の `_` はすべて消す。原文には `sid**e**`・`"_may"_` のように崩れた強調がある。
   - 番号の無い箇条書きは `- ` に揃え、行を分けたまま直前の条文に入れる。
   - ページ題の下のパンくず `General Rules:` と、子ページへの案内（「The following pages discuss these topics:」とリンクだけの箇条書き）は条文にしない。子ページは目次が示す。
   - 画像を消して空になった `####` 見出しは節として扱わず、その下の条文は直前の節に含める（`game-mechanics-mastery.md:88` の `Shifting Currents` の図）。条文が 1 つも無い節（`#### List of restriction abilities`）も出さない。
   - 一般の規則で直せない文の崩れ（消えた図を指す「as shown below」など）は「データの誤りの修正」に `rule-text` として 1 件ずつ書く。
4. ページを **ページ → 節 → 条文** の 3 層に分ける。
   - 節は `####` 見出し 1 つ。`General Rules:` のような全般の決まりの節と、`Bulwark` のように 1 つの概念を定義する節がある。同じページに同じ見出しは無い（実測）。
   - 条文は番号付きの項目 1 つ（約 1,500）。入れ子の番号は GitBook の表示に合わせて `10.a.i` と書く。ルール本文の中の相互参照（「rule 10.a.i」）がこの書式で、ページ内を指している。番号は節ごとに 1 から振り直され、ルール文書に通し番号はない。
   - hint は直前の条文に含める（手順 2）。
5. 節と条文に**引用 ID**（回答で出典として示す識別子）を振る。節は `ページID#見出し`、条文は `ページID#見出し:番号`。例: `game-mechanics-damage#General Rules:10.a.i`。
6. 本文中のリンク（`SUMMARY.md` を除き約 190 本）を引用 ID に書き換え、結び付き（`clause_link`）としても記録する。
   - `[inner lineage](../game-mechanics/.../game-zones-object-specific-zones.md#inner-lineage)` → `[inner lineage](game-zones-object-specific-zones#Inner Lineage)`。相対パスのままではモデルがどのツールで開けばよいか分からない。
   - リンクは書き手が示した結び付きなので、同じ名前の定義が複数ある用語（`Lineage (term)` と `Lineage (Keyword)`）でも、どちらを指すかが確定する。
   - `#` の後は GitBook が見出しから作るアンカー（小文字・記号除去・空白をハイフン）か、見出しに埋め込まれた `<a id="...">`。リンク先の節が無いリンクが 3 本ある（見出しの名前が変わってリンクが古いまま）。「データの誤りの修正」で直す。
   - 画像へのリンク（`.gitbook/assets/`）は捨てる。
   - リンクの文字列の前後の空白はリンクの外に出す（`[Loaded Cards ](...)zone` → `[Loaded Cards](...) zone`）。文字列がファイル名のリンク（GitBook のページへの mention、`[game-terms.md](...)`）は、文字列をリンク先のページ題にする。
7. ページ・節・条文に並び順（`position`）を振る。ページの順と親子は目次 `SUMMARY.md` の入れ子から取り、`rule_page.parent_page_id` に持つ。`get_game_overview` の目次と、`get_rules_page` が条文からページを組み立て直すのに使う。条文の番号を文字列で並べると `10` が `2` より前に来るので、番号では並べない。
8. ページの原文は持たない。`get_rules_page` は条文から組み立て直し、条文ごとに引用 ID を付けて返す。原文の行は、手順 3 で捨てるものを除いてすべて条文か節の見出しに入る（太字の小見出し `**1.1 Announcing Activation**` も節になる）ことを全 108 ページで確かめた。
   - ページと節に公式サイト（rules.gatcg.com）の URL を作り、`rule_page.url`・`rule_section.url` に持つ。ページは `data/rules` のパスから `.md` を外したもの（`.../README.md` はディレクトリのパス）。`####`・`###` の節はページ URL + `#anchor`（見出しの `<a id>` の先頭、無ければ `gitbookAnchor(見出し)`）。太字の小見出しの節と、最初の見出しより前の lead 節は、サイト上にこれらの anchor が無いので `#` なしのページ URL にする。条文は属する節の URL を使う。組み立ては `src/shared/domain/site-url.ts`。
9. 概要に抜き出す 5 ページ（「最初に渡すゲームの概要」）のどれかが無ければビルドを止める。

### カードの取り込み

- `GET https://api.gatcg.com/cards/search?page_size=50&page=N` を `total_pages`（約 50）まで呼ぶ。`page_size` の上限は 50。
- 1 ページに約 2.5 秒かかる。順に呼ぶと 1 分 40 秒、5 本ずつ並べると 40 秒。10 本並べても 1 本あたりが遅くなるだけなので、取得先の負担を考えて 5 本にする。
- 連結した件数が応答の `total_cards` と一致しなければ失敗させる。ページの取りこぼしは HTTP のエラーにならない。
- 既定の User-Agent では 403 が返る（Python の `urllib` で確認）。User-Agent を明示する。
- 保存する列: `slug`, `name`, `types`, `subtypes`, `classes`, `elements`, `cost`, `level`, `power`, `life`, `durability`, `speed`, `effect_raw`, `rule`, `references`, `legality`, `back`。API の応答は 1 枚約 12KB あるが、残すのは 1 枚 1KB 未満。
  - 元素は `elements` だけを残す。`element` は 1 つしか持たず、84 枚で `elements` と食い違う。
    - Exalted のカード 80 枚: `element` は `EXALTED` だけで、`elements` は `["EXALTED", "FIRE"]` など。Exalted のカードは他の元素も併せ持ち、プレイには両方が要る（`game-mechanics-special-elements.md` の Exalted 2・3）。`element` を渡すと Fire などの条件が抜けて誤答する。
    - マスタリー 4 枚: `element` は `NORM` で、`elements` は `[]`。マスタリーはプレイしない（`game-mechanics-mastery.md` の 3）ので、元素なしで正しい。
  - コストは `cost`（`{type, value}`）を使う。`cost_reserve` / `cost_memory` は X コストを `-1` で表し（`sidereal-spellshot` など）、そのまま渡すと「コスト −1」と誤答する。
  - `legality` はフォーマット（STANDARD / PANTHEON / DRAFT）ごとの禁止で、178 枚にある。学習データの古い禁止リストで答えさせないために残す。
    - 禁止は `{"limit": 0}` で来る。値が `null` のフォーマット（`dielectric-prelate` の `{"DRAFT": null}`）は制限が書かれていないものとみなし、キーごと落とす。
- 捨てる列
  - `editions` / `result_editions`: 印刷ごとの情報（セット・レアリティ・画像・foil）で、応答の 9 割以上を占める。印刷面の効果テキストは 209 枚で上の `effect_raw` と違う（古い印刷や注釈文の省略。71 枚は ERRATA の裁定あり）。答えの根拠は `effect_raw` と裁定にする。
    - 両面カードの裏面だけは `editions[].other_orientations[]` から `back` として残す（`slug` から `effect_raw` までの列）。裏面は版ごとに繰り返し載り、中身が版で食い違えばどれを正とするか決められないので取得を止める。
  - `effect` / `effect_html`: `effect_raw` と同じ内容の Markdown 版（カード名が `CARDNAME`）と HTML 版。太字は用語の抽出に使わない。
  - `element`: 上記のとおり `elements` で足り、Exalted のカードで条件が落ちる。
  - `referenced_by`: `references` の逆向き。索引では結合で引ける。`references` にあって `referenced_by` に無い組が 5 件あるので、`references` を正とする。
  - `flavor`, `uuid`, `created_at`, `last_update`。
- `rule`（公式裁定）と `references`（`kind` が SUMMON / STATUS / MASTERY / GENERATE / REFERENCE / BREW）は別テーブルに展開する。
- 裁定に引用 ID `カードslug#ruling:日付:n` を振る（例: `beguiling-coup#ruling:2025-06-27:1`）。n は同じカード・同じ日付の中での順番で、取得元が返した順に 1 から振る。
  - API に裁定ごとの ID は無く、「カード + 日付」も 91 組で重なる。`card_ruling.ruling_id` はビルドのたびに振り直す連番なので出典に使えない。
  - 裁定は日付付きで後から足されるので、日付を含めれば既存の ID はビルドをまたいでも変わりにくい。通し番号だけ（`#ruling:n`）だと、取得元の並びが変わったときに別の裁定を指す。
  - 裁定を返すツールが 3 か所あるので、サーバーで数えずにビルドで列に入れる。

### 用語の抽出（リンクを張る処理）

条文・カード・裁定と、用語やカード名とを結ぶ。すべてビルド時の文字列照合で、実行時には計算しない。

- **語彙**: 全ページの `####` 見出しと、ページ題の最後の区切り（`# Game Zones - Intent` → `Intent`）から作る。約 310 語。用語集の見出しだけでは足りない。`Omen` は `game-mechanics-counters.md` の節に、`Intent` は 1 ページ丸ごとに定義があり、用語集には無い。
  - `General Rules` / `General Rules:` の節（80 個）は用語にしない。
  - 見出しから機械的に名前を作る。`<a id>` を外し、末尾の ` N`（`Critical N`）と括弧の補足（`Lineage (term)`）を外す。`/` と `and` で並んだ語（`Activate/Activating`・`Died/Dies and Kills/Killed`）は別名として持つ。
  - `###`・行頭の太字の見出し（`Deleveling`）も用語にする。`Delevel` の定義はここにしか無い。番号付きの手順（`1.1 Announcing Activation`）と末尾が `:` の前置き（`Masteries:`）は外す。
  - 見出しでなく条文に名前がある用語も拾う。`Label Keywords` の箇条書き（`Deluge`・`Upkeep`）と、機能サブタイプのページで小見出しの役をする条文（`Siegeable`・`Gun / Bow / Aetherwing`）。
  - 複数形・ハイフン・空白・`X Counters` の Counters を落としたキー（`src/shared/domain/term-key.ts` の `createTermKeys` が作る `termKey`）が同じ見出しは 1 語にまとめる。`Buff` と `Buff Counters`、`Token` と `Tokens`（ページ）は同じものの定義が別の場所にあり、分けると片方しか返らない。動詞の活用は原形に戻さない。`Load` と `Loaded`、`Negate` と `Negated`、`Link` と `Linked` は別の用語。
- **名前と定義の場所を分ける**: 同じ名前の定義が複数の場所にある。`Bulwark`（カウンターとキーワード能力）・`Durability`（ステータスとカウンター）・`Lineage`（用語とキーワード能力）は意味が違い、`Redirect`・`Last-Known Information` は詳しい説明と用語集の要約。本文の「Bulwark」がどちらの意味かは文字列の照合では決められないので、本文の語は名前（`term`）に結び、`get_term` は定義（`term_definition`）をすべて返して、文脈からモデルに選ばせる。定義を 1 つに絞ると、カウンターとしての意味などが消える。
- **当たったものはすべて記録する**: 1 枚あたり中央値 7 語、上位 10% で 10 語当たり、大半は `Champion`（942 枚）・`Target`（773 枚）のような基本語。索引には事実をすべて持たせ、何を見せるか（当たるカードが少ない順に上位 N 語など）はツールの側で決める。除外リストやしきい値を索引に埋め込むと、使ってみて変えたいときに取り込みからやり直しになる。
- **記録する単位**: ルール文書は条文単位で結ぶ（`clause_term`・`clause_card`）。ページ単位では「どの条文か」を後から復元できず、モデルが最大 3,000 トークンのページを丸ごと読むことになる。ページ単位が欲しいときは条文からたどる。
- **照合規則**
  - 大文字小文字を無視し、単語境界を付ける。
  - 複数形（末尾の `s`）も当てる。本文は `omens` と書く。
  - 長い語から先に当てる。短い語から当てると `Element Bonus` の中の `Element` を別の用語として二重に数える。
  - `effect` の太字（`**...**`）は使わない。`Class Bonus` は 906 枚に出るのに一度も太字になっておらず、逆に `On Enter:` のようにコロン込みで太字になった語が混ざる。
- **目で確かめる語**: `Link`・`Command`・`Brew`・`Vigor` のように一般語と紛れる短い語は、抽出結果を一度目視で確かめる。
- **カード名**: 条文と裁定にカード名が出る箇所も結ぶ。2 語以上かつ 8 文字以上の名前に限る（2,392 / 2,495 件）。短い名前は一般語と衝突する。いまのルール文書では 59 枚・31 ページに出る。`Divine Comedy` などのマスタリーは、効果の説明が `game-mechanics-mastery.md` にしか無い。
- **照合器**: 用語約 316 語・カード名 2,392 語を、条文約 1,500・カード 2,495 枚・裁定 642 件に当てる規模なので、正規表現の選択（`|`）に長い語から並べれば足りる。Aho-Corasick のライブラリは入れない。
- **カード同士の参照**は API の `references` だけを使う。効果テキストからカード名は拾わない。

### データの誤りの修正

取得元のデータに誤りと思われるものがあれば、推測で補正せず、リポジトリの修正の一覧（`src/build/domain/corrections/`）に 1 件ずつ明示して直す。

- 1 件ごとに、どのデータの・どの値を・何に直すか・なぜ直すかを書く。
- 修正は `build:index` で適用する。`data/` は取得した原本のままにし、何を直したかがコードを読めば分かるようにする。
- 一覧に無い異常（参照先のカードが無い・リンク先の節が無いなど）が見つかったらビルドを止める。人が確かめて一覧に足してから、もう一度ビルドする。止まっても、動いているサーバーは前の索引のまま動き続ける。
- 一覧の項目が当たらなくなったら（取得元で直った、または別の値に変わった）、その項目を名指ししてビルドを止める。後者を見逃さないため、人が確かめてから一覧から消す。
- 2026-12 時点で一覧に入れるもの
  - カード参照の slug `crystal-mastery` → `fractured-memories`（5 本。参照の `name` は `Fractured Memories` で、API に `crystal-mastery` は無く 404）。
  - リンク先の節が無いリンク 4 本: `game-mechanics-counters.md#aria`、`game-terms.md#negated`、`game-terms.md#have-gain-get-become-are`、`general-rules-card-characteristics/#changing-characteristics-type-overwriting-and-type-setting`。
  - 効果テキストに当たっていない ERRATA（62 枚）。`card-text` として `src/build/domain/corrections/errata.ts` に置く。
  - 題が空の ERRATA 1 件（`archon-broadsword`）。`ruling-title` で題を直す。
- ERRATA を効果テキストに当てる
  - API の効果テキスト（`effect_raw`）は、ERRATA を反映済みのカードと未反映のカードが混ざっている。未反映のまま出すと、モデルが直す前の文面を引用する。
  - ERRATA の文面は断片で（`your -> their owner's` の `your` が効果テキストに 3 か所ある）、句読点や表記（`’`、`pay 2`、`power`）も効果テキストと揃わない。自動では置き換えず、置き換える箇所と文面をカードごとに `card-text` で書く。
  - ビルドは、ERRATA の左側（直す前）が効果テキストに残り右側（直した後）が無いカードを探し、あればビルドを止める。取得し直して増えた ERRATA に気付くため。比べる前に引用符・大文字小文字・空白・`(2)` の括弧をそろえる。
    - 語を消す ERRATA（`sacrifice another ally you control. -> sacrifice another ally.`）は、当てたあとも右側が左側の中に見つかるので、左側が残っているかだけで決める。
    - 大文字小文字だけを変える ERRATA（`Token -> token`）は、大文字小文字を区別して比べる。
    - 両面カードは裏面の効果テキストも確かめる。裁定は表に付くが、裏面の文を直すもの（`fabled-sapphire-fatestone` の `+X life -> +X♥`）や両面に同じ文があるもの（`huaji-of-heavens-rise` の `can attack using -> wield`。裏面の slug `huaji-of-abyssal-fall` に `card-text` を置く）がある。
    - `♥` は `LIFE`、`[POWER]` は `POWER` と読む。効果テキストはアイコンを `POWER`・`LIFE` と書く。
    - 矢印の無い ERRATA（直した後の文全体を書いたもの、`Added 'Specter' subtype.` など）は、どこを直すかが決まらないので確かめない。2026-10 時点の 10 件は、効果テキストか API の列に当たっていることを人が確かめた。
  - 題が空の `archon-broadsword#ruling:2026-08-16:1` は、`ruling-title` で題を `ERRATA` に直す。題が空で矢印のある裁定をすべて ERRATA にする規則は採らない。普通の裁定が矢印を含むと、検索から消える。
  - Type・cost・speed を直す ERRATA は API の列に反映済みなので扱わない。
- 採らなかった方法: slug で見つからなければ名前で探す、のような自動の補正。どのデータをどう直したかがコードに残らず、別の壊れ方も黙って通してしまう。

## データベース

SQLite 1 ファイル。通常のテーブルと結合と FTS5（全文検索）だけを使う。

```mermaid
erDiagram
    rule_page ||--o{ rule_page : "parent"
    rule_page ||--o{ rule_section : ""
    rule_section ||--o{ rule_clause : ""
    rule_clause ||--o{ clause_term : ""
    rule_clause ||--o{ clause_card : ""
    rule_clause ||--o{ clause_link : "from"
    rule_page ||--o{ clause_link : "to"
    term ||--o{ term_alias : ""
    term ||--o{ term_definition : ""
    rule_page ||--o{ term_definition : ""
    term ||--o{ clause_term : ""
    term ||--o{ card_term : ""
    term ||--o{ ruling_term : ""
    card ||--o{ card_term : ""
    card ||--o{ card_ruling : ""
    card ||--o{ card_reference : "from / to"
    card ||--o{ clause_card : ""
    card ||--o{ ruling_card : ""
    card_ruling ||--o{ ruling_term : ""
    card_ruling ||--o{ ruling_card : ""

    rule_page {
        text page_id PK "例 game-mechanics-damage"
        text title
        text url "rules.gatcg.com 上の URL"
        text parent_page_id FK "目次の親。最上位なら NULL"
        int position "目次の中の順番"
    }
    rule_section {
        text section_id PK "例 game-mechanics-damage#General Rules"
        text page_id FK
        text heading
        text url "ページ URL + #anchor。太字の節・lead 節は anchor が無くページ URL"
        int position "ページの中の順番"
    }
    rule_clause {
        text clause_id PK "例 game-mechanics-damage#General Rules:10.a.i"
        text section_id FK
        text number "10.a.i"
        text text "hint を含む・リンク書き換え済み"
        int position "節の中の順番"
    }
    clause_link {
        text clause_id FK
        text page_id FK "リンク先のページ"
        text section_id FK "リンク先の節。ページ全体なら NULL"
    }
    term {
        int term_id PK
        text name "例 Activate"
    }
    term_alias {
        int term_id FK
        text alias "例 Activating"
    }
    term_definition {
        int term_id FK
        text page_id FK
        text section_id FK "ページ全体の定義なら NULL"
    }
    card {
        text slug PK
        text name "ほかは「カードの取り込み」の列"
        text front_slug FK "両面カードの裏面なら表の slug。ほかは NULL"
    }
    card_ruling {
        int ruling_id PK
        text cite_id UK "例 beguiling-coup#ruling:2025-06-27:1"
        text card_slug FK
        text date_added
        text title "ERRATA など"
        text description
    }
    card_reference {
        text from_slug FK
        text to_slug FK
        text kind
    }
```

- `clause_term` / `card_term` / `ruling_term` は（相手, `term_id`）、`clause_card` / `ruling_card` は（相手, `card_slug`）の組だけを持つ。
- 裁定はカード 1 枚に対して複数（1 対多）で持つ。642 件の文面は 424 種類しかなく、43 枚に同じ文面が付く裁定もある（「Cards in banishment with omen counters on them are omens.」）が、文面でまとめない。取得元が裁定をカードごとに持ち、日付もカードごとに違い（Cardistry の裁定は 2025-06-27 と 2025-12-04）、ERRATA はカードごとの文面の修正だから。同じ文面が検索結果に並ぶのは、返すときに 1 件にまとめて「付いているカード: 43 枚」と添えて防ぐ。
- 裁定はカード名を知らなくても見つかるようにする。上の omen の裁定は、効果テキストにもルール文書にも無く、裁定の中にしか無い。
- 配列の列（`types`・`classes`・`elements` など）と `cost`・`legality` は JSON の文字列で `card` に持つ。名前の一覧で、それ自体に何かを結ぶことが無い。
- 外部キーの制約を付ける。参照先が無い行は「データの誤りの修正」で直すか、ビルドを止める。
- 両面カードの裏面（22 枚）は、自分の slug で `card` の 1 行にし、`front_slug` で表を指す。`search_cards` の種別・ステータスの条件と全文検索、`find_cards` の名前の照合が裏面にもそのまま当たる。「Seiryuu のパワーは？」に答えるため。
  - 裏面にしか無いサブタイプがある（`SHENJU` など 6 つ）。
  - 裏面の行には表の `legality` を写す。API の裏面に禁止の列は無く、空のままだと表が禁止のカードの裏面だけが合法に見える。
  - `search_cards` の `legal_in`・`banned_in` は裏面を外す。デッキに入れるかを問う条件で、裏面はデッキに入らない。
  - 裁定と参照先は表の slug に付けたままにする。`get_card` は裏面の slug でも表の裁定と参照先を返す。
  - 採らなかった方法: 裏面を別テーブルに置き、表のカードに付属させる。デッキに入るカードだけが行になるが、種別・ステータスの条件を裏面に当てるには検索の SQL を 2 つのテーブルにまたがらせることになる。

`rule_clause`・`card`・`card_ruling` に FTS5 の仮想テーブルを並べる。トークナイザは既定の `unicode61` に porter stemmer を足す。本文が英語なので日本語のトークナイザは要らない。`search_rules` が条文単位で返すので、全文検索も条文単位にする。

graph DB は使わない。参照は最大 2 ホップで閉路が無く、結合 1〜2 回で辿れる。将来深くなっても SQLite の `WITH RECURSIVE` で辿れる。

## ツール

### 共通の決まり

- 戻り値は `content` の Markdown のテキスト 1 つ。`structuredContent` は使わない。モデルに確実に届くのはテキストで、JSON にするとキー名が件数ぶん繰り返されて 1.5〜2 倍に膨らむ。
- すべての条文・裁定に `[引用ID]` を前置する。ID の組み立てをモデルに任せると、組み立て違いがそのまま出典になる。
- ルールの URL は引用 ID の代わりではなく、横に並べる。モデルが `[ID](URL)` と書けば、利用者は原文を開ける。
  - 節の見出しは `#### 見出し (URL)` と 1 回だけ付ける。条文の行は `[clause_id] 本文` のままにする。条文の URL は節の URL と同じで、条文ごとに繰り返すと増えるだけだから。
  - `search_rules` の条文と `get_card` の条文・用語は、節の見出しが無いので `[ID](URL)` の形にする。URL が引けなければ `[ID]` のまま出す。
  - 太字の節と lead 節の URL は `#` なしのページ URL。サイト上にこれらの anchor が無く、作った anchor はページの先頭に飛ぶだけだから。
  - 条文の本文にあるページへのリンクは、DB には `[文言](pageId#節見出し)` のまま持ち、表示のときに `[文言](URL) [pageId#節見出し]` に書き換える（`rewriteRuleLinks`）。`search_rules` の本文は FTS5 の抜粋で、端がリンクの途中ならリンクが丸ごと入るまで抜粋を広げてから書き換える。
- カードと裁定の URL は `https://index.gatcg.com/card/<slug>`（`cardUrl`、`src/shared/domain/site-url.ts`）。
  - 裁定の URL は、cite_id の `#ruling:` より前の slug から作る（`rulingUrl`）。裁定の行は `[cite_id](URL) 題 (日付): 本文`。裏面の slug で `get_card` を呼んでも、裁定は表のカードに付いているので表の slug の URL になる。
  - `get_card` のカード名の見出しは `## 名前 (slug) (URL)`、裏面の見出しは `### Back face: 名前 (slug) (URL)` と、それぞれ自分の slug の URL を付ける。
  - `search_cards`・`find_cards` のカードの行には URL を付けない。1 行が長くなるだけで、詳しく見るなら `get_card` を呼ぶから。
- モデルへの指示（`initialize` の `instructions`）は、出典を `[ID](URL)` の Markdown リンクで書かせ、条文の行に URL が無いとき（`get_rules_page`・`get_term` など）は、その条文が入っている節の見出し `#### 見出し (URL)` の URL を使わせる。どこにも URL が出ていない ID は `[ID]` のまま書かせる。
- 呼び方の誤り（存在しない ID・slug・属性の値、引数が 1 つも無い）は `isError: true` にして、直し方を書く。モデルは呼び直す。
- 呼び方は正しく該当が無いだけなら、`isError` にせず「該当なし」だけを返す。推測の材料は付けない。言い換えての呼び直しを繰り返させず、利用者に「見つからない」と伝えさせる。
- 変更履歴の `README.md`（8,738 トークン）はどのツールからも返さない。

### 一覧

| ツール                    | 返すもの                                                                                | 大きさ                      |
| ------------------------- | --------------------------------------------------------------------------------------- | --------------------------- |
| `get_game_overview()`     | ゲームの概要（次節）と、目次をインデント付きの「題 \| ページID」にしたもの              | 約 6,100 トークン           |
| `get_rules_page(page_id)` | ページ丸ごと。条文から組み立て、条文ごとに引用 ID                                       | 最大約 4,000                |
| `get_term(term)`          | 1 語の定義すべて（節もページも全文）                                                    | 典型 100〜1,500・最大 3,000 |
| `search_rules(query)`     | 条文最大 7 件と裁定最大 3 件の引用 ID・題・該当する 1 行                                | 約 500                      |
| `find_cards(name)`        | 名前の似たカードを最大 10 件、1 枚 1 行（slug 付き）                                    | 約 350                      |
| `search_cards(...)`       | 1 枚 1 行を最大 20 件と総件数                                                           | 20 件で約 700               |
| `get_card(slugs)`         | 最大 5 枚。保存した列・裁定全件・用語・参照先カード・カード名が出る条文と他カードの裁定 | 1 枚約 400                  |

### get_rules_page

- 条文ごとに完全な引用 ID を付ける。ページ全体で約 23% 増える（`game-mechanics-counters` で本文 6,417 字に ID 1,499 字）。節の見出しに節 ID を 1 回だけ書く案は、ID の組み立てをモデルに任せるので採らない。
- `#` を含む引数は `#` より前をページ ID とみなす。モデルは `search_rules` で得た条文 ID をそのまま渡してくる。節だけを返すと、ページ冒頭の一般則や隣の節の例外が落ちる。
- 用語集の 2 ページ（`keywords-and-abilities` 約 1 万トークン・`game-terms` 約 9 千トークン）は、本文の代わりに用語名の一覧と「`get_term` で引く」を返す。

### get_term

- 1 語だけ受け付ける。モデルは条文の見出しや検索結果から語を写すので、書き方の違いで外さないよう、3 段で探す。
  1. `termKey` が用語名か別名と同じ。見出しの表示どおり（`Ranged N`）、単数・複数、ハイフン・空白の違いが当たる。
  2. 無ければ、活用を原形に戻し、末尾の ` Phase` も落とした `looseKey` で比べる（`Imbued` → `Imbue`、`Recollection` → `Recollection Phase`）。
  3. 無ければ、派生語の表（`src/shared/domain/term-key.ts` の `TERM_SYNONYMS`。`destroy` → `Destruction`、`Owner` → `Control and Ownership`）。
  - 単数化と原形への戻しは、英語の辞書を持つ `compromise` に任せる（`src/shared/infrastructure/nlp/compromise-inflector.ts`）。語尾を規則で削ると、`Status` と `Statuses` が合わず、`States` と `Stats` が重なる。
  - 2・3 の書き方は索引の別名に入れない。別名は本文との照合にも使うので、`Control`・`destroy` を入れるとほぼすべての条文とカードに用語が結ばれる。
  - `and` で並んだ題を語に分けては比べない。`Card` が `Card and Object Information` に当たってしまう。
  - `/` で並んだ入力（`Died/Dies and Kills/Killed`・`Gun / Bow / Aetherwing`）は、全体で当たらなければ各部分の当たりを合わせる。
  - 2 語以上に当たったら（`waking up` → `Wake Up`・`Wake Up Phase`）、候補の名前を返して 1 語に絞って呼び直させる。
  - `TERM_SYNONYMS` の行き先の用語と、`Label Keywords` の箇条書きが無くなったら、ビルドを `DataError` で止める。どちらも名前を名指ししているので、ルール文書の改訂で黙って効かなくなる。
- 定義は節もページも全文で返す。節かページかで大きさは決まらず（用語集の節は中央値 107・最大 523 トークン、ページの定義は中央値 366・最大 3,037 トークン。`Memory` のページは 93 トークン）、どちらを持つかは語ごとにばらばら（節だけ 193 語・ページだけ 102 語・両方 5 語）で、モデルは呼ぶ前に知らない。サマリーと詳細にツールを分けると、モデルが呼び分けを当てられず空振りする。
- 用語集のページそのものを指す語（`Keywords and Abilities`・`Game Terms`）には、用語名の一覧を返す。

### search_rules

- 検索語を英数字の単語に分け、どれか 1 語を含むものを FTS5 の関連度順に返す。全単語を含むものだけにすると、文の形の問い合わせ（「activate ability during opponent turn」）が 0 件になる。文字列を FTS5 の式として渡すと、`last-known information` や `Class Bonus (2)` が構文エラーになる。ほぼ必ず何かが返るので、該当なしの判断はモデルがする。説明文に「上位が質問に答えていなければ該当なしとして扱う」と書く。
- 条文と裁定は見出しを分けて最大 7 件と 3 件。FTS5 の関連度は索引ごとに語の珍しさを数えるので比べられず、混ぜて並べると片方が 0 件になりうる。裁定にしか答えが無い質問に枠を残す。
- 同じ文面の裁定は 1 件にまとめ、付いているカードの枚数と 3 枚までの名前を添える。
- ERRATA（167 件）は検索から外す。中身は `using -> with` のような書き換えの差分で、カードの文面と並べないと意味が取れない。効果テキストを直すものは効果テキストに当て済みで、`get_card` では全件返す。

### find_cards と get_card

- `get_card` は slug の完全一致だけを受け付ける。名前で受けると、揺れた名前で別のカードを返して出典を取り違える。
- `find_cards` は名前の揺れを吸収して候補を返す。名前を小文字にし記号を外したうえで、入力の語がすべて名前の語の先頭に一致するか、綴りの類似度（編集距離から）が 0.75 以上のものを、類似度順に最大 10 件。`Aella` → `Aella, Zephyr's Hand`、`Beguilling Coup` → `Beguiling Coup`、`Fire Ball` → `Fireball`。同名のカード（`Nameless Champion` は 18 枚）もここで slug で見分ける。
- `get_card` は裁定を必ず同梱する。効果テキストを直す ERRATA は効果テキストに当て済みで（「データの誤りの修正」）、何が変わったかの記録として返す。Beguiling Coup では `Command` と `Taunt` の扱いが効果テキストには無く、裁定にしか無い。
- `get_card` は用語を全部（名前と定義の引用 ID）返す。基本語を省く基準を決めると、それを調整し続けることになる。14 語でも 200 トークン前後。
- `get_card` は、カード名が出てくる条文（59 枚・86 条、最多 5 条・約 300 トークン）と、他のカードの裁定でカード名が出てくるものを全文で返す。`Divine Comedy` などのマスタリーは効果の説明がルール文書にしか無く、検索の当たり外れに任せない。
- 参照先カードは名前・slug・種類（SUMMON など）を返す。

### search_cards

- 引数はすべて省略でき、指定したものを全部満たすカードを返す。DB にある値はすべて検索できる。

| 引数                                                                | 照合                                                                                |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `text`                                                              | 名前か効果テキストに全語を含む。総件数の意味を保つため、`search_rules` と違って全語 |
| `type` / `subtype` / `class` / `element`                            | 値を 1 つ。大文字小文字を区別しない完全一致                                         |
| `cost_type`                                                         | reserve / memory / aria / none                                                      |
| `cost` / `level` / `power` / `life` / `durability` の `_min` `_max` | 範囲。値を持たないカードは外れる                                                    |
| `speed`                                                             | fast / slow                                                                         |
| `legal_in` / `banned_in`                                            | STANDARD / PANTHEON / DRAFT                                                         |

- 属性は複数の値を受けない。「MAGE と CLERIC」が「どちらか」か「両方」かが曖昧になる（カードは複数のクラスを持てる）。モデルが 2 回呼べば済む。
- 属性の値は入力スキーマに `enum` で並べず自由文字列で受け、サーバー側で照合する。合わなければ `isError` で正しい値の一覧を返す。Claude Desktop はリモートコネクタのツールのうち、入力スキーマが 16,384 バイトを超えるものをエラーなしで一覧から落とす。
- 20 件で打ち切り、「906 件中 20 件。条件を足してください」のように総件数を添える。打ち切らないと `Class Bonus` 持ちだけで 3 万トークンを超え、claude.ai の上限（約 15 万字）に届く。
- `text` があれば関連度順にし、行には当たった語の前後（FTS5 の `snippet`）を載せる。冒頭だけを載せると、なぜ当たったかが行に見えない（「draw」で当たった `Dewy Slime` の冒頭は `Intercept (Whenever your champion is attacked...`）。`text` が無ければ名前順にし、効果の冒頭 100 字を載せる。

質問 1 つあたりの総量は、`get_game_overview` を含めて 5,000〜1 万トークンになる見込み。

## 最初に渡すゲームの概要

このゲームはモデルの学習データにほとんど含まれていない。ルールを 1 つ調べる前に、ゲームの全体像を渡す。

### 届け方

| 置き場所                     | 書くこと                                                                                                                                                                                                          |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| サーバーの `instructions`    | 先頭 512 字に「Grand Archive TCG の質問では、答える前に `get_game_overview` を呼び、原文を引いてから答える」。ChatGPT はこれを使う。claude.ai / Claude Desktop が使うかは確認できていないので、ここだけに頼らない |
| 各ツールの説明文             | `get_game_overview` の説明に「Grand Archive の話題では最初に呼ぶ」。どのクライアントでも説明文はモデルに届く                                                                                                      |
| `get_game_overview` の戻り値 | 概要の本文                                                                                                                                                                                                        |

本文を説明文に入れない。説明文はゲームと関係ない会話でも毎回読み込まれ、利用者の文脈を無駄に使う。MCP の prompt / resource は利用者が画面で選んで添付しない限り入らないので使わない。

### 本文

ルール文書から原文を抜き出して作り、ビルドのたびに作り直す。手書きの要約にしない。概要の誤りはすべての回答に染みる。抜き出すページは `get_rules_page` と同じく条文から組み立てて引用 ID を付ける。手書きの部分は `src/server` に定数で置き、直すときに索引を作り直さずに済ませる。

| 抜き出すページ                              | 大きさ | 分かること                                                 |
| ------------------------------------------- | ------ | ---------------------------------------------------------- |
| `general-rules-objectives.md`               | 286    | 勝利条件                                                   |
| `game-mechanics-turn-order/README.md`       | 560    | フェイズの順番と、先攻・後攻が最初のターンに飛ばすフェイズ |
| `general-rules-starting-the-game/README.md` | 901    | ゲームの準備                                               |
| `game-mechanics-game-zones/README.md`       | 964    | 領域                                                       |
| `general-rules-card-types/README.md`        | 117    | カード種別                                                 |

手書きするのは次のものだけ。手書きの行には調べる先（`get_term` の語、ページ ID・節 ID・条文 ID）を添え、それが索引にあることをテストで確かめる。

1. 固有名詞（カード名・キーワード・用語・ゾーンとフェイズの名前）を他の言語に訳さない指示。概要の先頭に置く。「素材デッキ」のように訳すと、モデルも利用者もその語でツールを引けなくなる。
2. このゲームが何かを 1〜2 文。「Magic: The Gathering などに似ているが別のゲームで、あなたが元から持っている知識は当てにならない」と書く。
3. 「この概要は全体を見渡すためのもの。これを根拠に答えない。答える前に該当ページを引いて引用する」。
4. 他のゲームの言葉とこのゲームの語の対応表（exile → Banish、priority → Opportunity、block → Intercept・Taunt・Retaliation など）。利用者は他のゲームの言葉で尋ね、その語ではツールが何も返さない。ブロックやマナのように、このゲームに無い仕組みは「無い」と書く。
5. 基本のルール用語の 1 行の定義（Champion・Lineage・Memory・Materialize・Recollection・Intent など）。モデルは知らない語を似たゲームの知識で埋めようとするので、ここで止める。
6. ゲームの流れ（準備・ターンのフェイズ・コストの払い方・level up・勝ち方）。抜き出す 5 ページは、ダメージで champion が死ぬ仕組みも、コストの払い方も書いていない。開始の手札の枚数はルール文書に無く、Lv 0 champion のカードにしか無い。
7. エレメントの一覧。ルール文書は advanced element を列挙していないので、カードデータから集める。索引のカードにあるエレメントと一致することをテストで確かめ、新しいエレメントが出たら気づけるようにする。

## 採らなかった技術

| 技術                           | 採らない理由                                                                                                                                                                                                  |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 埋め込みとベクトル検索         | 「手札に戻す」と「デッキに戻す」、コスト 2 と 3 のような、意味が近くて答えが違う文を区別できない。質問文の埋め込みを作るモデルを同梱すると配布物が 100MB を超え、API を使うと利用者に鍵を設定させることになる |
| ページのチャンク分割           | hint の例外と条文が切り離される。ページは最大 3,232 トークンで分割しなくても収まる                                                                                                                            |
| graph DB                       | 参照が最大 2 ホップで閉路が無い。JVM などが増え、「SQLite 1 ファイルを焼き込むだけ」の形が崩れる                                                                                                              |
| 手元で動く `.mcpb` を主にする  | ChatGPT が stdio のサーバーに接続できない。データ更新のたびに配り直しになる                                                                                                                                   |
| OpenAI Secure MCP Tunnel       | 利用者が手元で `tunnel-client` を動かし続ける必要があり、非エンジニア向けでない                                                                                                                               |
| ファインチューニング           | 配布できず、カードが増えるたびに作り直しになる                                                                                                                                                                |
| ルールを全部プロンプトに入れる | ルールとカードで 35 万トークン前後あり、1 回の文脈に入らない                                                                                                                                                  |
| 手書きの用語対応表             | 用語集とページの見出しが語彙そのもの。カード名もキーワード名も英語でしか存在しないので、利用者の入力も英語の固有名詞になる                                                                                    |

## 検証

- **質問と正解の組を 100 問作り、自動で採点する。**正解が 1 通りのゲームなので採点できる。`search_rules` が本当に要るのか、目次を辿るだけで足りるのかはここで決める。
- 100 問には、**MTG の常識で答えると間違える問題**を混ぜる。概要の「紛らわしい用語の一覧」が効いているかを確かめるには、これしか方法が無い。
- **裁定にしか答えが無い問題**を混ぜる（例: Beguiling Coup で Command 持ちの攻撃 omen を選んだときの扱い）。`get_card` が裁定を同梱していることを確かめる。
- 運用中は、サーバーのアクセスログから、該当なしを返した質問を集める。語彙の抜けと、目次からモデルが辿れなかったページはここで見つかる。

## 未決事項

- **ルール文書とカードデータを再配布してよいか。**`gitbook-rules` にはライセンスの記載が無い（GitHub の API で `license: null`）。`api.gatcg.com` の利用条件も確かめていない。公開サーバーで原文を返す前に、Weebs of the Shore に確認する。
- **claude.ai / Claude Desktop が `instructions` をモデルに渡すか。**渡さなくても説明文で誘導できる設計にしてあるが、実機で確かめる。
- **取得したデータが壊れていたときにビルドを止める条件。**イメージのたびに外から取得するので、取得先の異常がそのまま本番に出る。件数の下限・概要に使う 5 ページの有無・引用 ID の重複などを、取り込みの実装時に決める。
