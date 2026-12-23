# LangDict MCP サーバー

AI とのチャットに出てきた単語や表現を、[LangDict](https://mibuki.dev/ja/langdict) の単語カードとして保存できます。

[English](README.md)

LangDict は、iPhone と Android で使う語学学習の単語帳アプリです。
17言語に対応し、どの2言語の組み合わせでも学べます。復習のタイミングは LangDict AI が決めます。

このリモートの MCP サーバーを使うと、Claude・ChatGPT・Grok・Muse などの AI が、LangDict のデッキを作ったり、カードを足したりできます。
「今の会話で出てきた単語を LangDict に保存して」と送ると、その単語がカードになり、アプリで復習できます。

このリポジトリには説明だけを置いています。サーバーは mibuki が運用しているので、インストールするものはありません。

## サーバー

| | |
| --- | --- |
| URL | `https://langdict.api.mibuki.dev/mcp` |
| 通信方式 | Streamable HTTP |
| 認証 | OAuth。LangDict アプリで使っている Google か Apple のアカウントでログインします。 |
| 公式 MCP Registry | [`dev.mibuki/langdict`](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.mibuki/langdict) |
| Glama | [glama.ai/mcp/connectors/dev.mibuki/langdict](https://glama.ai/mcp/connectors/dev.mibuki/langdict) |

## ツール

| ツール | できること |
| --- | --- |
| `list_decks` | デッキの一覧と、それぞれの言語の組み合わせを返します。 |
| `get_quota` | AI 連携であと何枚カードを作れるかを返します。 |
| `create_deck` | 1つの言語の組み合わせ（学ぶ元の言語から学ぶ言語）で新しいデッキを作り、カードを入れます。 |
| `add_items` | 今あるデッキにカードを足します。 |

カードには、表（元の言語）と裏（学ぶ言語）の文と、それぞれの発音が入ります。
各ツールの入力・出力・副作用・エラー・上限は、[ツールの詳細](#ツールの詳細) にあります。

ツールのほかに、プロンプトが2つあります。`create_deck_from_words` は単語や表現の一覧から新しいデッキを作り、`add_words_to_deck` は今あるデッキに足します。

## ツールの詳細

接続先: `https://langdict.api.mibuki.dev/mcp`（本番。Streamable HTTP で、JSON-RPC を POST で送ります）。
認証: OAuth 2.1 の認可コードフローで、PKCE（S256）を使う公開クライアントです。scope は `decks` です。クライアントは Dynamic Client Registration（`/oauth/register`）で登録します。4つのツールすべてを1つの scope で扱い、読み取りだけの scope はまだありません。

| ツール | 分類 | 入力 | 出力 | 副作用 |
| --- | --- | --- | --- | --- |
| `list_decks` | Read（読み取り） | なし | `{decks: [{deck_id, name, source_language, target_language}]}`。カードの文や枚数は含みません。LangDict の無料プランでは、AI 連携で作ったデッキだけを返します。 | デッキとカードは変えません。内部の記録（接続の最終利用日時と、Premium かどうかのキャッシュ。Premium ではデッキ一覧のキャッシュも）を更新します。有効な Premium の状態がキャッシュになければ RevenueCat に問い合わせます。RevenueCat に顧客の記録がなければ、このとき RevenueCat 側で作られます。 |
| `get_quota` | Read（読み取り） | なし | 無料: `{plan: "free", unlimited: false, card_limit, used_cards, remaining_cards, max_cards_per_request: 40}`。Premium: `{plan: "premium", unlimited: true, max_cards_per_request: 200}`。 | デッキとカードは変えません。内部の記録（接続の最終利用日時と、Premium かどうかのキャッシュ）を更新します。有効な Premium の状態がキャッシュになければ RevenueCat に問い合わせます。RevenueCat に顧客の記録がなければ、このとき RevenueCat 側で作られます。 |
| `create_deck` | Write（書き込み。Sensitive write ではない） | `name`（1〜100文字）、`source_language`、`target_language`、`cards`（1〜200枚。無料は40枚）、任意で `request_id` | `{deck_id, name, cards_added}`。無料では `remaining_cards` も返します。発音を作れなかったカードがあれば `cards_without_pronunciation` も返します。 | 利用者のアカウントに、カードを入れた新しいデッキを作ります。無料では枠を使います。空の発音を補うため、カードの文を Google の Gemini API に送ることがあります。 |
| `add_items` | Write（書き込み。Sensitive write ではない） | `deck_id`（`list_decks` で得たもの）、`cards`（1〜200枚。無料は40枚）、任意で `request_id` | `{deck_id, cards_added}`。`remaining_cards` と `cards_without_pronunciation` は上と同じです。 | デッキにカードを足します。ほかは上と同じです。 |

カードは `{front, back, front_pronunciation, back_pronunciation}` です。`front` と `back` は1〜500文字、発音は500文字までです。言語: en, ja, ko, zh, zh-TW, es, fr, de, it, pt, ru, ar, hi, th, vi, id, sv。

Sensitive write に当たるツールはありません。支払い、メッセージの送信、内容の共有・公開、データの削除をするツールはないためです。これらのツールでは、デッキやカードの編集・削除はできません。

書き込みの結果と再送: 書き込みは、すべてのカードを保存するか、1枚も保存しないかのどちらかです。返ってきた結果が、保存できたことの確認になります。書き込みのたびに、ほかと重ならない `request_id` を付けてください。タイムアウトしたら、同じ `request_id` で送り直します。最初の送信が保存されていれば、サーバーはもう一度保存せず、そのときの結果を返します。最初の送信に `request_id` がなかった場合は、自動で送り直さないでください。カードが2回保存されることがあります。別の書き込みには、新しい `request_id` を使ってください。同じ ID を使い回すと、サーバーは入力を比べずに前の結果を返します。新しいカードは、クラウド同期でアプリに届きます。無料でクラウド同期をつないでいない場合は、次にアプリを開いたときに届きます。

エラー: ツールのエラーは `isError: true` で返り、テキストの中身に `{error, message}` が入ります。

| `error` | 意味 | 対処 |
| --- | --- | --- |
| `invalid_input` | 入力がスキーマに合わない | 入力を直す |
| `deck_not_found` | デッキがない、またはこのプランでは使えない | `list_decks` を呼び、一覧にあるデッキを選ぶ |
| `free_card_limit_reached` | 無料の残りの枠より多いカードを頼んだ。何も保存していない（`remaining_cards` つき） | `remaining_cards` 以下で送るか、Premium にする |
| `too_many_cards` | 無料で、1回に40枚より多いカードを頼んだ。何も保存していない | 40枚以下に分けて送る |
| `sync_not_connected` | Premium の利用者がクラウド同期をつないでいない | アプリでクラウド同期をつないでから、もう一度送る |
| `account_deleted` | アカウントを削除している途中。何も保存していない | なし |

トークンがない・無効・期限切れのときは、HTTP 401 と `WWW-Authenticate: Bearer resource_metadata="..."` を返します。プロトコルの誤りは、JSON-RPC のエラー（-32700、-32601、-32602、-32603）で返します。

上限: 無料プランでは、AI 連携で作ったカードを40枚まで持てます。友達を紹介すると1人につき40枚（5人まで）、アプリ内のアンケートに答えると40枚増えます。1回の依頼は40枚までです。クラウド同期をつないでいれば、アプリでそのカードを消すと枠が空きます。つないでいなければ、作ったカードはすべて数えます。Premium は合計の上限がなく、1回の依頼は200枚までです。利用者ごとの回数制限や1日の上限はありません。サーバーの処理能力には限りがあるため、混み合うと HTTP 429 で失敗することがあります。

## つなぎ方

始める前に、次を済ませておきます。

- LangDict アプリに Google か Apple でログインする。ゲストのままでは連携できません。
- Premium の場合は、先に LangDict アプリでクラウド同期をつなぐ。つないでいないと、カードを作れません。

LangDict のログイン画面が出たら、LangDict アプリと同じアカウント（Google か Apple）でログインし、「許可する」を押します。
違うアカウントでログインすると、作ったカードがアプリに表示されません。

### Claude

まず、Claude のコネクタ一覧（Connectors directory）からつなぎます。一覧に LangDict が出ないときは、[URL で追加](#url-で追加する)します。
画面の名前は、英語表示のものです。

1. コネクタ一覧の LangDict の掲載ページ [claude.ai/directory/langdict](https://claude.ai/directory/langdict) を開く。一覧から検索する場合は、claude.ai（[claude.ai/customize/connectors](https://claude.ai/customize/connectors)）か Claude Desktop でコネクタ一覧を開き、「Discover」があれば選んで、`LangDict` で検索する。Claude Desktop のコネクタ一覧は、サイドバーの「Customize」→「Connectors」にある（サイドバーに「Plugins」と出ていれば、そちら）。
2. LangDict のページが表示されたら、「Connect to Claude」か「Add」のうち、画面に出ている方を押す。
3. LangDict のログイン画面が出たら、LangDict アプリと同じ Google か Apple のアカウントでログインし、「許可する」を押す。
4. チャットの入力欄の「+」を開き、「Connectors」（または「Plugins」）で LangDict がオンになっているか確かめる。そのうえで、たとえば次のように送る。

   ```text
   「駅はどこですか？」と「これはいくらですか？」を、日本語→英語のカードにして LangDict に保存して
   ```

   LangDict のツールを使う前に Claude が確認してきたら、「Allow once」か「Always allow」を選ぶ。
5. LangDict アプリを開き、増えたカードで復習する。LangDict の無料プランでクラウド同期をつないでいない場合は、次にアプリを開いたときに届く。

claude.ai か Claude Desktop でつないだコネクタは、スマホの Claude アプリでも使えます。
Team と Enterprise のプランでは、先に組織の Owner がコネクタを追加し、そのあとメンバーが各自のアカウントでつなぎます。

#### URL で追加する

コネクタ一覧に LangDict が出ないときは、URL `https://langdict.api.mibuki.dev/mcp` を入れて、カスタムコネクタとして追加します。
Claude の無料プランでも、カスタムコネクタを1つ追加できます。Team と Enterprise のプランでは、組織の Owner が追加します。

claude.ai か Claude Desktop では、コネクタ一覧で「Add」→「Add custom connector」を選び、URL を入れます。詳しくは Anthropic の案内 [Add a connector that isn't in the directory](https://claude.com/docs/connectors/custom/add-unlisted) を見てください。

スマホの Claude アプリ（英語表示）では、次のとおりです。

1. Claude の設定を開き、「Connectors」を押す。
2. 右上の「+」を押し、「Add custom connector」を選ぶ。
3. Name に `LangDict`、MCP server URL に `https://langdict.api.mibuki.dev/mcp` を入れ、「Continue」を押す。
4. 認証の設定（「Sign in now」と「Register automatically」）は自動で選ばれているので、そのまま画面の下までスクロールし、「Add」を押す。
5. LangDict にログインし、「許可する」を押す。

追加できたら、上のコネクタ一覧の手順の4と5で試します。

画像つきの手順: [Claude と連携](https://mibuki.dev/ja/langdict/docs/claude)

#### Claude Code

Claude Code には、LangDict をつないだ Claude と同じ、Claude のサブスクリプションのアカウントでログインします。そのアカウントのコネクタが、Claude Code にも読み込まれます。
Claude で LangDict をつないだあと、Claude Code で `/mcp` を実行して、LangDict が一覧にあり、接続できているか確かめます。Claude Code をすでに開いていた場合は、先に `/reload-plugins` を実行するか、新しいセッションを始めます。

Claude Code を API キーで使っているとき、Amazon Bedrock などのクラウド事業者経由で使っているとき、`claude setup-token` で発行したトークンを `CLAUDE_CODE_OAUTH_TOKEN` で使っているときは、Claude のコネクタは読み込まれません。どのログインが有効かは `/status` で確かめられます。
その場合は、次のコマンドで URL を指定して追加し、`/mcp` から LangDict にログインします。

```sh
claude mcp add --transport http langdict --scope user https://langdict.api.mibuki.dev/mcp
```

> Claude Code 2.1.329 で、URL を指定して追加し LangDict にログインしたあと、`list_decks` と `get_quota` で読み取れることを確かめました。コネクタ一覧からつないで使う方法、カードの保存、アプリでの復習は、Claude Code では確かめていません。

### ChatGPT

無料プランでも連携できます。PC の ChatGPT（Web 版かデスクトップアプリ）を使います。スマホの ChatGPT アプリからは追加できません。スマホでは、ブラウザで chatgpt.com を開き、「PC版サイトを表示」に切り替えます。

1. ChatGPT の設定を開き、左の「Plugins」（日本語表示では「プラグイン」）を選ぶ。
2. 右上の「Browse directory」を押し、開いた画面の右上の「Add」から「Add custom MCP server」を選ぶ。
3. Name に `LangDict` を入れる。Connection で「Server URL」を選んで `https://langdict.api.mibuki.dev/mcp` を入れ、Authentication は `OAuth` を選ぶ。
4. 「I understand and want to continue」にチェックを入れ、「Create as a plugin」を押す。
5. LangDict にログインし、「許可する」を押す。

画像つきの手順: [ChatGPT と連携](https://mibuki.dev/ja/langdict/docs/chatgpt)

### Grok と Muse

設定画面を開く必要はありません。チャットで次のように送ると、接続が進みます。

```text
LangDict につないで。URL: https://langdict.api.mibuki.dev/mcp
```

手順: [Grok と連携](https://mibuki.dev/ja/langdict/docs/grok) · [Muse と連携](https://mibuki.dev/ja/langdict/docs/muse)

## 無料プランの上限

| | 無料 | Premium |
| --- | --- | --- |
| AI 連携で作れるカード | 合計40枚まで | 合計の上限なし |
| 1回の依頼で作れるカード | 40枚まで | 200枚まで |

無料プランで、AI が一覧を見てカードを足せるのは、AI 連携で作ったデッキだけです。アプリで作ったデッキには足せません。

無料プランの合計は、友達を紹介すると1人につき40枚（5人まで）、アプリ内のアンケートに1回答えると40枚増えます。
詳しくは [紹介とアンケートで枠を増やす](https://mibuki.dev/ja/langdict/docs/referral-survey) と [無料と Premium](https://mibuki.dev/ja/langdict/docs/plans) を見てください。

## AI に渡るデータ

AI が読めるのは、デッキの名前と言語の組み合わせだけです。カードの中身と学習履歴は渡りません。

連携を解除するときは、LangDict アプリの「設定」→「AIと連携」で連携済みの行を押し、「解除する」を押します。

## リンク

- アプリ: [App Store](https://apps.apple.com/jp/app/id6744624064) · [Google Play](https://play.google.com/store/apps/details?id=tech.mibuki.langdict)
- サイト: [mibuki.dev/ja/langdict](https://mibuki.dev/ja/langdict)
- [プライバシーポリシー](https://mibuki.dev/ja/langdict/privacy)
- [サポート](https://mibuki.dev/ja/support)

## ライセンス

このリポジトリの文章は [CC BY 4.0](LICENSE) で公開しています。
