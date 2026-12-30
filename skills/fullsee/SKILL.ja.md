---
name: fullsee
description: "作った Web ページをスマホで試したい、iPhone や iPad で Web Demo を全画面表示したい、オフラインで実演したい、実機でデバッグしたいという依頼に使います。Fullsee に接続し、HTML ファイルやフロントエンドの zip のインストールと更新、開発中のページのプレビュー、不具合の調査を行います。Fullsee で画像を「写真」に保存する、画像から文字を読み取る、文章を読み上げる、PDF を書き出すといった要望には、内蔵の Capacitor プラグインとブラウザでも使える方法を検討します。Fullsee Skill のインストール、更新、複数のプロジェクトでの利用にも対応します。"
metadata:
  version: "1.2.7"
  language: "ja"
---

[English](https://github.com/stevenzhang68/Fullsee/blob/main/skills/fullsee/SKILL.md) · [简体中文](https://github.com/stevenzhang68/Fullsee/blob/main/skills/fullsee/SKILL.zh.md) · 日本語

# Fullsee を使って iPhone や iPad で Web ページを全画面表示し、デバッグする

Fullsee は、Web ページの全画面プレビューとデバッグができる iPhone・iPad 向けのアプリです。

ユーザーがスマートフォンやタブレットに Web Demo を入れたいときは、この Skill を使ってパソコンから端末上の Fullsee を見つけ、接続します。インストールや更新だけなら、Demo は開かずに保存しておきます。実行やプレビューを明示的に依頼された場合、または依頼されたデバッグや動作確認のためにページを開く必要がある場合に限り、AI が Demo を開きます。

開発中のページも実機でプレビューできます。ユーザーが操作している間にページの要素や実行状態を調べ、ログやネットワークリクエストをリアルタイムで確認できます。修正後は同じ Demo を更新すると、ユーザーはその場で動作を確かめられます。

ローカル Demo では「写真」への保存、書類のスキャン、音声読み上げ、ファイルの書き出しなど、端末の機能も利用できます。ユーザーの目的に合う機能があれば、どんな手間を省けるか、通常のブラウザではどう使えるかも併せて提案してください。

ユーザーから Fullsee の使い方を覚えてほしいとだけ頼まれたら、この Skill を読んで、何を手伝えるかを簡潔に伝えます。[Skill のインストールや更新](#fullsee-skill-のインストールと更新)もパソコン上で完了します。いずれも端末への接続は不要です。

**その日初めて使うとき**に、[更新の確認手順](#最新の状態に保つ)に従って、インストール済みの Fullsee Skill を確認します。端末に接続する必要はありません。オフラインでも作業を続けてください。

## 操作別の疑似コード

今の操作に必要な英語の疑似コードだけを読み、手元の実行環境に合わせて実装します。単一ファイルでインストールして資料がない場合は、いずれかのミラーを参照します。

| 状況 | ローカル資料 | ミラー |
| --- | --- | --- |
| 初回ペアリング、重複、接続拒否、毎日の Skill 更新確認 | [接続と再接続](references/connect.md) | [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/references/connect.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/references/connect.md) |
| 既存の Demo の更新、送信の中断、保存後の表示失敗 | [配置と結果の確認](references/deploy.md) | [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/references/deploy.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/references/deploy.md) |
| 今回の操作の追跡、プラグインの効果確認、画像の欠落 | [デバッグと検証](references/debug.md) | [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/references/debug.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/references/debug.md) |

## 端末に接続する

AI クライアントには、パソコン上でコマンドを実行し、ユーザーの端末にアクセスできる環境が必要です。初回は、Fullsee のホーム画面右上の AI ボタンから「AI の接続を許可」をオンにし、コードを確認するまでその画面を開いておくようユーザーに案内します。ペアリング後はこの画面を閉じてかまいません。設定がオンで Fullsee が前面にあれば、`pairing=false` でも必要に応じて端末を探し、セッションを確認して再接続できます。通常は両方の機器を同じ Wi-Fi に接続します。近くの Mac なら、同じネットワークに接続していなくてもピアツーピア Wi-Fi を使えます。

**端末を探す**　Bonjour で `_fullsee-api._tcp.local.` を検索し、TXT レコードの `id` で端末を区別します。Mac で Network.framework を使う場合は、検索時と接続時の両方で `includePeerToPeer` を有効にします。接続先が特定できない場合はユーザーに選んでもらいます。再接続のたびに端末を検索するので、ユーザーに IP アドレスを尋ねる必要はありません。

**接続先を確認する**　パソコンから HTTPS（HTTP/1.1）で `GET /v1/info` を呼び出し、応答が `service=Fullsee`、`protocol=1` であることを確認します。さらに、`deviceId` が Bonjour の `id` と一致することを確かめます。Fullsee は自己署名証明書を使います。TLS のリーフ証明書を DER 形式のバイト列として読み取り、SHA-256 ハッシュを小文字の 16 進数で表したものをフィンガープリントとします。認証情報を送る前に、必ずそのリクエストを送信する接続上でフィンガープリントを照合してください。

**ペアリングと再接続**　端末 ID を使ってパソコン上の `~/.fullsee/pairings/<deviceId>.json` を探します。

- 記録があり、フィンガープリントが一致すれば、`Authorization: Bearer <token>` を付けて `GET /v1/session` を呼び出します。`200` が返り、接続先の端末が正しいと確認できたら次に進みます。フィンガープリントが変わっていたら、古いトークンの使用をやめ、接続先を確認し直します。
- 初回の接続時や `401` が返った場合は、`pairing=true` を確認し、`POST /v1/pair` に `{"name":"パソコン名"}` を送ります。`challenge` を受け取ったら、`hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]` で 8 桁のペアリングコードを生成します。パソコン名とコードをユーザーに示し、端末の表示と一致したら「許可」をタップしてもらいます。
- 確認を待つ間は、約 1 秒ごとに同じエンドポイントに `{"challenge":"受け取った値"}` を送ります。`202` なら待機を続け、`410` なら今回のペアリングは終了です。`200` が返ったら `deviceId` を照合し、`deviceId`、`fingerprint`、`token` を上記のファイルに保存します。読み書きできるのは現在のユーザーだけにします。

**接続できたら**　どの端末につながったかをユーザーに伝えます。接続だけを依頼された場合は、セッションを確認した時点で完了です。Demo のインストールや起動は行いません。

**継続して使う場合**　現在の AI クライアントに Fullsee Skill が入っていなければ、初回の作業を終えたときに一度だけ、グローバルにインストールするか尋ねます。インストールしておくと、別のプロジェクトや新しいチャットでも必要に応じて Fullsee を使えることを説明してください。

ユーザーが同意した場合や、複数のプロジェクトで使うことをすでに希望している場合は、[インストールと更新の手順](#fullsee-skill-のインストールと更新)に従ってインストールし、動作を確認します。利用できる Skill がすでにあれば、そのまま使い、再度確認を求める必要はありません。

チャット専用のクライアントを使っている場合や、端末につながらない場合は、HTML ファイルか静的サイトの zip を用意し、Fullsee のホーム画面の「＋」から手動で取り込む方法を案内します。

**Fullsee API**　[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/fullsee-api.ja.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/fullsee-api.ja.md)　初回の接続は「01」「02」、デプロイは「03」、デバッグは「04」～「06」を参照してください。

## Demo のインストール・更新・プレビュー

| ユーザーの目的 | 操作 |
| --- | --- |
| 開発中のページをプレビューする | 端末からアクセスできる開発用 URL を `POST /v1/preview` で開きます。プレビュー中はパソコンの開発サーバーを起動したままにします。 |
| ローカル Demo をインストールする | `POST /v1/deploy?name=Counter&open=false` で HTML ファイルか静的サイトの zip を送ります。`Counter` は実際のプロジェクト名に置き換えます。 |
| 既存のプロジェクトを更新する | `GET /v1/projects` で元のプロジェクトを探します。`canUpdate=true` で、`revision` が前回の記録と一致することを確認し、`projectId`、`revision`、`open=false` を指定して更新します。 |
| 依頼に応じて実行や動作確認をする | デプロイ時に `open=true` を指定します。インストール済みなら再送せずに `POST /v1/open` で開きます。 |
| 現在のプレビューを閉じる | `GET /v1/capabilities` の `debug` に `close` が含まれていることを確認します。`GET /v1/runtime` で対象のページを確認し、`{"sessionId":"S"}` の `S` をそのページのセッション ID に置き換えて `POST /v1/close` に送ります。`Idempotency-Key` は不要です。 |

記録や前回の結果から元のプロジェクトを特定できない場合や `canUpdate=false` の場合は、`name` と `open=false` だけを指定して新規作成します。元のプロジェクトと保存データは残ります。名前が重複すると、Fullsee が「家計簿（2）」のように番号を付けます。次回からは保存結果の新しい `projectId` と `revision` で更新します。記録済みのプロジェクトが削除された場合やバージョンが変わった場合は、いったん止めて確認します。

プレビューを閉じるのは、ユーザーから頼まれたときか、今回の作業で自分が開いたページを切り替える必要があるときだけです。必要なログは先に確認してください。`result.closed=true` を受け取ったら、`GET /v1/runtime` で `active=false` になり、`closing` が `true` でなくなるまで待ってから切り替えます。ユーザーが別のページに移っていたら、そのページは開いたままにします。

オフラインで実演する場合は、スクリプト、フォント、画像などをまとめて zip に入れ、`index.html` から各ファイルへの相対パスを保ちます。ビルドが必要なプロジェクトでは、フロントエンドのビルド成果物だけを含めます。バックエンドと通信する機能にはネット接続が必要です。

ペアリング後のリクエストには Bearer トークンを付けます。デプロイ時はクエリパラメーターを UTF-8 でパーセントエンコードします。ファイルは元のバイト列のまま `text/html` または `application/zip` で送り、実際のバイト数を `Content-Length` に指定します。

デプロイ時は保存のみが既定の動作です。旧バージョンでも同じ動作になるよう、`open=false` を明示します。`deploy`、`open`、`preview` では毎回新しい UUID を `Idempotency-Key` に指定し、同じリクエストを再試行するときだけ再利用します。`200` ならその場で結果を確認します。`202` なら `GET /v1/tasks/{taskId}` で `finished=true` になるまで進捗を確認し、結果を読み取ります。

- `installed=true` はプロジェクトが保存されたことを示します。インストールや更新だけなら `projectId` と `revision` を記録すれば完了です。依頼されたプレビューに失敗した場合は、原因を調べてから `open` で保存済みのプロジェクトを開きます。
- `status="loaded"` はメインページの読み込みが完了したことを示します。機能が正しく動くかどうかは、ユーザーが試したい操作を実際に行って確認します。

**プロジェクトの対応関係を記録する**　インストールや更新に成功したら、パソコン上の `~/.fullsee/projects/<deviceId>.json` に、ソースディレクトリまたは HTML ファイルの絶対パスと端末上の `projectId` を対応付けて保存します。`revision` は最新の値だけを記録します。次の更新時に記録と端末の `revision` が異なる場合、端末上のプロジェクトに変更があります。上書きしてよいか先に確認してください。

## デバッグと不具合の調査

画面が真っ白になる、レイアウトが崩れる、タップしても反応しない、データが保存されないといった問題が起きたら、Fullsee で実機の画面やページの要素、実行状態、ログを確認します。ソースコードと照らし合わせて原因を特定し、修正します。

まず `GET /v1/runtime` でプレビュー中のプロジェクトまたは URL を確認し、現在のページの `sessionId` を取得します。再読み込みやページ移動でログが消えるため、先に今ある記録を調べてください。

- **画面と要素**　`screenshot` で実際の画面を確認します。`elements` と `inspect` でページの構造や要素のスタイル、位置を調べ、ほかの要素に隠れていないか確かめます。
- **実行状態とデータ**　`evaluate` で JavaScript の状態を読み取り、`storage` で操作前後の保存データを比較します。
- **ログと例外**　`logs` と `errors` でスクリプトの実行状況とエラーを追います。Capacitor プラグインの呼び出し結果は `nativeLogs` で確認します。
- **ネットワーク通信**　`network` でリクエスト先、所要時間、ステータスコードを確認し、`networkDetail` で送信したパラメーターとサーバーの応答を照らし合わせます。

**問題を再現する**　`GET /v1/session` で最新の `cursor` を取得し、`WSS /v1/events` でイベントを購読します。クエリは `after=<cursor>&sessionId=<現在のページの ID>` です。受信を開始してから問題を再現し、システムの確認画面や実機でのジェスチャーはユーザーに操作してもらいます。接続を維持できない場合は `GET /v1/events` で分けて取得し、毎回 `next` の値を次の `after` に指定します。修正後の動作確認を依頼されたら、修正版をデプロイし、保存結果のプロジェクト ID を確認して、新しい `sessionId` を取得して同じ手順で確かめます。

**プラグインを一つずつ確認する**　端末が対象のメソッドに対応しているか調べ、`GET /v1/debug/nativeLogs` でネイティブ側の呼び出しを追います。`permissions` や `outcome` があればページ側の戻り値と照合し、権限不足、ユーザーによるキャンセル、処理の未完了、不具合を区別します。音や振動、通知の到着はユーザーに確認してもらい、それまでは呼び出しの結果だけを報告します。

`evaluate` の待ち時間は最長 12 秒です。ユーザーの操作を待つ場合は、ページ側で処理を開始して進捗を記録し、後から結果を読み取ります。タイムアウトしても操作は取り消されません。二重に書き込まないよう、再試行する前に結果を確認してください。

## ネイティブ機能を提案するタイミング

ファイルを何度も保存し直したり、情報を手入力したり、アプリを行き来したりしている場合は、もっと簡単な方法を提案できます。まずはユーザーの目的に最も合う機能を一つ選び、どの操作を省けるか説明してください。

| ユーザーの目的 | Fullsee で使える機能 | 通常のブラウザでの方法 |
| --- | --- | --- |
| 作ったポスターをスマートフォンに保存する | `MediaSaver` で「写真」に直接保存する | 画像をダウンロードするか、長押しして保存する |
| 紙のレシートを家計簿に入力する | `Ocr` で写真から文字を抽出し、ユーザーに内容を確認してもらう | 写真をアップロードできるようにし、手入力にも対応する |
| 単語カードで発音を練習する | `TextToSpeech` で表示中の単語を読み上げる | `speechSynthesis` が利用できるか確認し、使えない場合も単語を表示する |
| 練習記録をほかの人に送る | `PdfGenerator` で PDF を作成し、共有メニューを開く | 印刷用のスタイルを用意するか、PDF をダウンロードできるようにする |

対応機能についての質問には、下記の一覧を参照して答えます。実装するときは、`GET /v1/capabilities` で `localRuntime="capacitor"` とプラグイン名、メソッドを確認します。`GET /v1/runtime` でプレビュー中のページがローカルプロジェクト（`kind="local"`）であることも確認します。開発サーバーの URL を表示中にネイティブ機能のテストを依頼された場合は、フロントエンドのビルド成果物をローカル Demo としてインストールしてから試します。

プラグインは iOS / iPadOS 16 以降のローカル Demo で、ページ内の JavaScript から呼び出します。URL から開いたページ、iOS 15、通常のブラウザでは Web の機能を使います。Web 向けの実装があるか、代替処理を自分で用意する必要があるかは、プラグインごとに一覧で確認してください。

**Capacitor プラグイン一覧** · 画像の保存、文字認識、読み上げなどの使い方とブラウザでの代替方法　[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/fullsee-capacitor.ja.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/fullsee-capacitor.ja.md)

## Fullsee Skill のインストールと更新

グローバルにインストールすると、AI クライアントは別のプロジェクトや新しいチャットでも `fullsee` を認識できます。ユーザーはスマートフォンで Web ページを試したい、デバッグしたいと伝えるだけで、決まった言い回しを覚える必要はありません。Skill のインストール自体に端末への接続は不要です。

まず、現在のクライアントでユーザー単位の Skill 一覧を確認します。`fullsee` が利用できればそのまま使い、更新が必要なら下記の手順に従います。今回だけ使う場合は、この文書を直接参照できます。

### Skills CLI で日本語版をインストールする

パソコンで Node.js と npx が使える場合は、[Vercel Labs の Skills CLI](https://github.com/vercel-labs/skills) を利用できます。Codex では次の 2 つのコマンドを実行します。Claude Code の場合は、両方の `codex` を `claude-code` に置き換えてください。

```sh
npx skills@latest add https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/SKILL.ja.md -g -a codex
npx skills@latest list -g -a codex
```

`-g` は全プロジェクト共通のインストールを指定し、`-a` は利用するクライアントを指定します。GitHub にアクセスできないときは、最初のコマンドの URL を末尾にある Gitee の日本語版の URL に置き換えます。リポジトリ全体を指定すると、標準の英語版がインストールされます。

### 日本語版を直接保存する

CLI が使えない場合は、末尾のリンクから `SKILL.ja.md` をダウンロードし、冒頭の YAML を含むファイル全体を `SKILL.md` という名前で保存します。保存先は Codex なら `~/.agents/skills/fullsee/SKILL.md`、Claude Code なら `~/.claude/skills/fullsee/SKILL.md` です。ほかのクライアントでは、それぞれのユーザー用 Skill ディレクトリに保存します。

オフラインで使うには、表の英語資料 3 件を元のファイル名のまま `SKILL.md` と同じ階層の `references/` に保存し、更新時にまとめて差し替えます。

### インストール結果を確認する

ファイル内の `name: fullsee` と `language: "ja"` を確認します。次に、AI クライアントの Skill 一覧で `fullsee` がユーザー単位で有効になっていることを確認します。可能なら、別のプロジェクトでも利用できるか試してください。確認できたのがファイルの保存や CLI の一覧への表示だけなら、AI クライアントが認識したかどうかはまだ確認できていないとユーザーに伝えます。

### 最新の状態に保つ

インストール済みファイルの `metadata.version` と `metadata.language` を読みます。同じクライアントの全プロジェクトとチャットで `~/.fullsee/skills/<client>/fullsee.json` を共有します。現地の日付で `lastAttemptDate`（YYYY-MM-DD）を確認し、同時に記録します。当日の記録があれば定期確認を省略します。初回は公式の配布元（[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/version.json) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/version.json)）から `version.json` を取得します。短いタイムアウトを設定し、取得に失敗した場合や、既知の公開版や端末の推奨版より古い場合はもう一方を試します。端末やユーザーの情報は送信しません。両方とも取得できなければ手元の版で続けます。ユーザーが確認や更新を依頼したら、当日でもすぐに確認します。最新版の場合や確認できない場合も結果を伝えます。

バージョンはメジャー、マイナー、パッチの順に数値で比較します。定期確認で新版が見つかったら、バージョンと `changes.ja` の要点を伝え、更新するか尋ねます。`lastNotifiedVersion` を記録し、見送られた場合も同じ版のお知らせは一度だけにします。更新の依頼があればそのまま進め、確認のみの場合はインストール済みのファイルを変更しません。確認に成功するたびに `lastCheckedAt` を記録します。`GET /v1/info` の任意項目 `skill.recommendedVersion` はアプリ同梱の推奨値です。確認と通知の履歴は共通です。古い版への変更や、端末が返す URL からのダウンロードは避けてください。

元の場所と言語を維持して Fullsee Skill だけを更新します。下記の日本語版を `SKILL.md` として一時保存し、インストール済みの英語の参考ファイルもそろえます。名前、言語、バージョン、各ファイルの SHA-256 を公開リストのリポジトリ内パスで照合してからまとめて置き換えます。手元の編集や追加権限があれば先に確認します。ペアリングとプロジェクトの対応関係を保ち、失敗時は旧版を残します。更新後にインストールを確認し、配布元、バージョン、言語、ファイルのハッシュを記録し、確認と通知の履歴を維持します。

**日本語版のインストールと更新**　[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/SKILL.ja.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/SKILL.ja.md)
