[English](./fullsee-api.md) · [简体中文](./fullsee-api.zh.md) · 日本語

# Fullsee API v1 · パソコン向け API リファレンス

[Fullsee Skill](./skills/fullsee/SKILL.ja.md) · [Capacitor プラグイン](./fullsee-capacitor.ja.md) · [トップ](./fullsee-readme.ja.md)

Fullsee API を使うと、パソコンから端末に接続して Web Demo をデプロイし、デバッグできます。インストールや更新は第 03 節、画面が真っ白になる場合やボタンが反応しない場合は第 04・05 節、ログをリアルタイムで確認する方法は第 06 節をご覧ください。プロジェクトの削除、iOS アプリのインストール、システム画面の操作には対応していません。

**リクエストの共通仕様**　各パスの接続先は Bonjour で検出した端末です。HTTPS で HTTP/1.1 を使い、リクエストごとに接続を開いて `Host` を送ります。第 01 節の API とペアリングだけは認証不要です。それ以外は `Authorization: Bearer <token>` を付けます。ネイティブクライアントを使い、`Origin`、`Sec-Fetch-Site`、`Transfer-Encoding`、`Content-Encoding` は送信しません。

**例の読み方**　`P`、`R`、`T`、`S` は、それぞれ実際の `projectId`、`revision`、`taskId`、`sessionId` に置き換えます。クエリの値は UTF-8 でパーセントエンコードします。POST では本文の実際のバイト数を `Content-Length` に指定します。ファイルのアップロード以外は `application/json` で送ります。上限は 64 KiB、プロジェクトを開く場合と URL をプレビューする場合は各 32 KiB です。失敗したらまず `error` と `message` を確認します。

## 01 · 端末の検出とドキュメント

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/info` | 端末が見つかったら、目的の端末の Fullsee かどうか、新しいペアリングを開始できるかを確認します。 | なし。Bonjour の TXT レコードの `id` と `v` を照合に使います。 | `service="Fullsee"`、`protocol=1`、`deviceId` を確認します。`pairing` は新規ペアリングの受付中かどうかを示します。`connect` の手順に従います。 |
| `GET /` | サービスのアドレスしか分からないときに、ルートから接続手順を取得します。Skill をまだ導入していないクライアントでも使えます。 | なし。`/v1/info` とどちらか一方を使います。 | どちらも同じ JSON を返します。この段階で分かるのはサービスにアクセスできたことまでです。接続の成立は第 02 節のセッション情報で確認します。 |
| `GET /Fullsee.md` | 公開ドキュメントと端末のバージョンが異なる場合や、初めての接続で例が必要な場合に、端末に付属のガイドを読みます。 | なし。検出した端末にこのパスでリクエストします。 | `text/markdown` の本文に、このバージョンの接続例と呼び出し例があります。セッションの `guide` を取得済みなら省略できます。 |
| `GET /v1/openapi.json` | クライアントの実装時やパラメーターの確認時に、このバージョンで使えるパス、メソッド、リクエスト本文の構造を調べます。 | なし。 | `application/json` 形式の OpenAPI 3.0.3 定義です。`paths` の下でパスとメソッドを選び、パラメーターとレスポンスの定義を確認します。 |

**例 · Wi-Fi が変わった端末をもう一度見つける**

接続するたびに端末を検出し直します。以下は擬似コードです。Mac で Network.framework を使う場合は、検出時と接続時の両方で `includePeerToPeer` を有効にします。

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
fingerprint = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Fullsee は自己署名証明書を使います。`deviceId` でペアリング記録を探し、認証情報を送る前に毎回証明書のフィンガープリントを照合します。変わっていたら古いトークンの使用を中止します。初回のペアリングと再接続の手順は [Fullsee Skill](./skills/fullsee/SKILL.ja.md) をご覧ください。

## 02 · ペアリング、セッション、端末の機能

初回はペアリングを行います。端末 ID と証明書のフィンガープリントが保存済みの記録と一致すれば、`pairing=false` でも先にセッションの復元を試します。ペアリングまたはセッションの復元に成功したら、端末が返す `guide` を読みます。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `POST /v1/pair` | このパソコンを初めて承認するときや、トークンが無効になって再ペアリングするときに使います。端末でパソコン名とペアリングコードを照合してもらってからトークンを受け取ります。 | 初回は `{"name": "My Mac"}`。名前は UTF-8 で 96 バイト以内です。<br>以降はほぼ毎秒 `{"challenge": "<元の値>"}` を送信します。 | 初回の `202` で `challenge` と `expiresIn=90`（秒）を受け取ります。以降は `202` なら待機を続け、`410` なら中止します。`200` でセッション情報と一度だけ発行される `token` が返ります。 |
| `GET /v1/session` | 別のプロジェクトや新しいチャットに移った後、または端末のネットワークが変わった後に再接続します。これからの操作だけを調べる場合は、イベントの開始位置を取得できます。 | 保存済みのトークンを使います。通常はガイドも返りますが、`?guide=0` で本文を省略できます。 | `200` なら `deviceId` を照合し、`clientId`、`cursor`、返っていれば `guide` を読みます。`401` なら再ペアリングします。 |
| `GET /v1/capabilities` | アップロード前に、端末が受け取れるファイル形式を調べます。ローカルの Web ページに「写真に保存」を追加する場合は、対応プラグインの有無も確認します。 | なし。 | `appVersion`、`osVersion`、`protocol`、`deploy`、`maxUploadBytes` を確認します。<br>実行環境は `localRuntime` と `urlRuntime`、プラグインは `capacitor` と `plugins` で調べます。ほかに `debug`、`events`、`cloudEnabled` があります。ここの `guide` はパスです。 |

画像を保存できるか調べるには、まず `localRuntime="capacitor"` を確認し、`plugins` で `MediaSaver` の `methods` に `savePhoto` が含まれるかを調べます。最後に第 04 節の手順で、プレビュー中のプロジェクトがローカルのものか確認します。URL プレビューは Web 環境で動作します。

**例 · 初めてパソコンを接続する**

1. `403 pair_closed` が返ったら、ユーザーに Fullsee の「AI 接続」を開いてもらいます。`challenge` を受け取ったら、次の式でペアリングコードを計算します。パソコン名とコードだけをユーザーに表示し、端末の表示と照合して「許可」をタップしてもらいます。
2. ポーリングには受け取った `challenge` をそのまま使います。`200` が返ったら `deviceId` を照合し、端末 ID、フィンガープリント、トークンをパソコンの `~/.fullsee/pairings/<deviceId>.json` に保存します。権限はディレクトリを `0700`、ファイルを `0600` に設定します。トークンやレスポンス全文はチャットに送らないでください。

```text
fingerprint = hexLower(SHA256(leafCertificateDER))
code = hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]
```

## 03 · プロジェクト、デプロイ、タスク

HTML や静的サイトの zip を端末に保存するには `deploy`、インストール済みのプロジェクトを開くには `open`、パソコンで稼働中の開発サーバーをプレビューするには `preview` を使います。これら三種類の POST では、リクエストごとに新しい UUID を生成し、`Idempotency-Key` に指定します。同じキーを再利用するのは、パス、クエリ、コンテンツタイプ、本文がすべて同じリクエストを再試行するときだけです。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/projects` | 「前回の Demo を更新して」と頼まれたら、まず端末に保存されているローカルプロジェクトを探します。 | なし。 | `projects[]` にはサンプルと手動で読み込んだプロジェクトも含まれます。URL は含まれません。名前だけで判断せず、保存済みの `projectId` で対象を特定します。 |
| `GET /v1/projects/{projectId}` | 端末側で更新された内容を上書きしないように、更新前にバージョンを照合します。 | `/v1/projects/P` のようにパスに `projectId` を指定します。 | `projectId`、`name`、`kind`、取得できれば `entry` を確認します。`canUpdate=true` で、かつ `revision` が前回の記録と一致するときだけ更新します。 |
| `POST /v1/deploy` | Web ページを端末に初めてインストールするときや、修正を同じプロジェクトに反映するときに使います。通常はインストール後に開きますが、開かずに保存することもできます。 | 新規なら `?name=Counter`、更新なら `?projectId=P&revision=R`。`open` の既定値は `true` です。<br>本文には HTML または zip のバイト列をそのまま送ります。 | `202` なら `taskId` で進捗を調べ、`200` ならその場で結果を読みます。`installed=true` を確認したら `projectId` と新しい `revision` を記録します。 |
| `POST /v1/open` | 保存だけ済ませて後から開くときや再度デモを見せるとき、またはインストール済みで前回のプレビューに失敗したときに、保存済みのバージョンを開きます。 | JSON `{"projectId": "P", "revision": "R"}`。`revision` は省略可能です。指定すればバージョンを照合します。 | `202` または `200` が返ります。`status="loaded"` ならメインページの読み込みが完了しています。ファイルを書き込まないため `installed=false` が正常です。 |
| `POST /v1/preview` | パソコンの開発サーバーで最新の変更を実機から確認するときや、公開中の Web ページを直接開くときに使います。 | JSON `{"url": "https://example.org/", "name": "Preview"}`。`name` は任意です。`url` には端末からアクセスできるアドレスを使い、`localhost` は避けます。 | `202` または `200` が返ります。読み込み後に `/v1/runtime` で最終 URL を確認します。URL プレビューは Web 環境で動作し、ローカルの `revision` はありません。 |
| `GET /v1/tasks/{taskId}` | 送信したタスクの最終結果を確認します。接続が切れた場合も、二重にアップロードしないよう先に元のタスク ID で照会します。 | `/v1/tasks/T` のようにパスに `taskId` を指定します。 | `finished=true` になったら `status`、`installed`、`projectId`、`revision` を読みます。HTTP `200` でもタスクが失敗している場合があるため、`error` と `message` も確認します。 |

**アップロードの条件**　`text/html` または `application/zip` を使います。ファイルは空でなく、64 MiB 以下であることが条件です。新しい名前は 255 文字以内かつ UTF-8 で 4096 バイト以内です。`name_conflict`、`unlinked_project`、`revision_conflict` が返った場合は、上書きする前に対象プロジェクトとソースの対応、バージョンを確認し直します。

**例 · HTML ファイルを 1 つだけ保存し、まだ開かない**

波括弧内を実際の値に置き換えます。この HTML 本文は UTF-8 で 90 バイトです。末尾に改行はありません。本文を変更した場合は `Content-Length` を計算し直してください。

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 90

<!doctype html><meta charset="utf-8"><title>Counter</title><button id="save">Save</button>
```

`finished=true`、`installed=true`、`status="installed"` を確認したら、プロジェクト ID とバージョンを記録して終了します。次回も保存だけなら、`?projectId=P&revision=R&open=false` と新しい `Idempotency-Key` を使います。更新対象をプレビュー中なら先に閉じます。

**例 · インストール後にページが開かなかったら、もう一度アップロードする？**

```json
{
  "taskId": "T",
  "finished": true,
  "status": "failed",
  "installed": true,
  "projectId": "P",
  "revision": "R",
  "error": "preview_busy"
}
```

- この応答は、ファイルの保存には成功したものの、別の画面が開いていたためプレビューできなかったことを示します。その画面を閉じてから、上の `open` でプロジェクト `P` のバージョン `R` を開きます。`load_timeout` は 45 秒以内に読み込み完了の応答が届かなかったことを示します。まず現在のページを確認します。
- 端末に残るタスクの結果は直近 64 件です。`404 task_missing` の場合はプロジェクト一覧とバージョンを確認してから、再送するか判断します。

## 04 · 現在のページとデバッグ

まず現在のページを確認し、その `sessionId` をデバッグ用の各 POST の JSON 本文に指定します。第 04・05 節の POST で JSON が返る場合、成功時の形式は `{sessionId, result}` です。表には `result` 内の項目を示します。スクリーンショットは PNG で直接返ります。`409 page_changed` が返ったら、対象ページを確認し直します。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/runtime` | デバッグ前や再読み込み後、ユーザーがプロジェクトを切り替えた後に、調べたいページが端末に表示されているか確認します。 | なし。 | `active=true`、`loading=false` になるまで待ちます。ローカルページ（`kind="local"`）なら `projectId` と `revision`、URL プレビュー（`kind="url"`）なら最終的な `url` を照合します。`status` を確認し、このページの `sessionId` を取得します。 |
| `POST /v1/debug/screenshot` | 画面が真っ白になったり、レイアウトが崩れたり、下部のボタンが見切れたりしたら、まず実機での表示を確認します。 | JSON `{"sessionId": "S"}` | バイナリのレスポンスを `image/png` として保存します。写るのは Web ページだけで、システムのダイアログは含まれません。対応するノードは `elements` で探します。 |
| `POST /v1/debug/elements` | 画面にボタンが見当たらないときに、要素が生成されたかを調べます。ダイアログやフォームの内部だけに絞って DOM を確認することもできます。 | `sessionId` を指定します。CSS セレクター `selector`、`depth`（既定 5、上限 12）、`limit`（既定 150、上限 500）は任意です。 | `root` の子ノードと `count` を確認します。`truncated=true` の場合は、対象をより小さな部分木に絞ってから要素の有無を判断します。 |
| `POST /v1/debug/inspect` | ボタンが見えているのにタップできないときに、無効になっていないか、表示領域の外に出ていないか、別の要素が重なっていないかを調べます。 | `sessionId` を指定し、`selector` またはビューポートの CSS ピクセル座標 `x`、`y` で要素を選びます。任意で `styles` 配列に最大 40 項目を指定できます。 | `disabled`、`inViewport`、`rect`、`styles` を確認します。`hitTarget` は表示されている部分の中心で、その要素自身か子孫要素にヒットするかを示します。実際にヒットした要素は `hit` で分かります。 |
| `POST /v1/debug/evaluate` | ページに古いデータが表示されるときに、現在のページで JavaScript を実行し、ページの状態を読み取ったり、非同期処理の結果を待ったりします。 | JSON `{"sessionId": "S", "expression": "document.title"}`。複数の処理を行う場合は `script` に `return` を含む非同期関数の本体を渡します。 | `value` を読みます。`truncated=true` なら返す範囲を絞ります。タイムアウトしたら先にページの状態を確認し、データを書き換えるスクリプトの二重実行を避けます。 |
| `POST /v1/debug/storage` | 再読み込みで進捗が消える場合に、保存の前後と再読み込み後に同じキーを読み、ページが実際に書き込んだ値を比較します。 | `sessionId` を指定します。`area`（`localStorage`、`sessionStorage`、`cookies`）と `key` は任意です。 | `result.localStorage.level` のように、保存領域とキーの順に値を参照します。現在のページから参照できる値だけが対象です。 |
| `POST /v1/debug/performance` | 特定の端末だけでレイアウトが崩れたり初期表示が遅くなったりするときに、ビューポート、ピクセル比、ページの読み込み時間を比較します。 | JSON `{"sessionId": "S"}` | `viewport` は CSS ピクセル単位の幅と高さ、`scale` はピクセル比です。`language` と `userAgent` で環境を比較し、`navigation` で読み込みの各段階を調べます。 |
| `POST /v1/reload` | 開発サーバーのページを修正した後に読み込み直したり、再読み込み後も進捗が残るかを確認したりします。 | JSON `{"sessionId": "S"}` | `reloading=true` は再読み込みの開始を示します。外側の `sessionId` はまだ古い ID です。実行状態を再取得し、対象ページの読み込みが終わったら新しい ID を使います。 |

**例 · 「保存」ボタンの上に何かが重なっている？**

再読み込みの前に `runtime` で表示中のページを確認し、`errors` を調べます。次に `inspect` でボタンを調べ、`screenshot` で取得した画面と照らし合わせます。

```http
POST /v1/debug/inspect

{
  "sessionId": "S",
  "selector": "#save",
  "styles": [
    "pointer-events",
    "z-index"
  ]
}
```

```json
{
  "sessionId": "S",
  "result": {
    "disabled": false,
    "inViewport": true,
    "hitTarget": false,
    "hit": {
      "id": "mask"
    }
  }
}
```

ボタンは表示領域内にあり、無効にもなっていません。それでも中心でヒットしたのは `#mask` です。次は同じ API で `#mask` の位置と `pointer-events` を調べます。`hitTarget=true` でも、分かるのはその位置でボタン自身か子孫要素にヒットすることまでです。クリックハンドラーが動いたかどうかはログで確認します。

**ボタンをタップできて、エラーも出ないときは？**　第 03 節の HTML はボタンを表示するだけで、クリック時の処理がありません。Demo を開いてタップしても保存されません。保存処理を追加して同じプロジェクトを更新し、実機でもう一度タップして保存された値を確認します。システムのダイアログや実際のジェスチャーが必要な操作は、ユーザーに端末上で行ってもらいます。

## 05 · ログ、例外、ネットワーク

問題を再現する前に `/v1/session?guide=0` から `cursor` を取得し、その後でユーザーに一度操作してもらいます。以下の GET はすべて、クエリに `after`、`limit`、`wait`、`sessionId` を任意で指定できます。既定値は第 06 節を参照してください。例では再現前のカーソルを `42` とします。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | タップ後に反応がない場合に、コンソール、例外、ネイティブ呼び出しなど、ネットワーク以外のイベントを時系列で追い、処理がどこで止まったかを調べます。 | `?after=42&sessionId=S`。`limit`、`wait` も指定できます。 | `events[].type` と `data` を順に確認します。コンソールの記録には `level`、`message`、`args` があります。通信は `network` で別途確認します。 |
| `GET /v1/debug/errors` | 画面が真っ白になったり操作が途中で止まったりしたら、まずページが報告したエラーだけに絞り込みます。 | `?after=42&limit=20&sessionId=S`。`wait` も指定できます。 | `events[].data.message` を読みます。エラーが記録されていなくても、HTTP ステータスとプラグインの呼び出し結果は別途確認します。 |
| `GET /v1/debug/nativeLogs` | 「写真に保存」をタップしても反応がないときに、呼び出しが Capacitor に届いたか、どのプラグインが受け取ったか、最終的に拒否されたかを確認します。 | `?after=42&wait=5&sessionId=S`。`limit` も指定できます。 | `data.callId` で同じ `plugin`、`method` の呼び出しを特定し、`phase` を `started` から `resolved` または `rejected` まで追います。失敗時は `code` と `message` を確認します。 |
| `GET /v1/debug/network` | フォームの送信後に読み込み中の表示が消えないときに、リクエストの有無、送信先、所要時間を調べます。 | `?after=42&sessionId=S`。`limit`、`wait` も指定できます。 | `events[].data.id` が同じ更新をまとめ、`method`、`url`、`readyState`、`status`、`durationMs` を確認します。途中で `status=0` が出ても、まだ失敗とは判断できません。 |
| `POST /v1/debug/networkDetail` | 失敗したリクエストを特定した後、フォームが実際に送信した内容とサーバーの応答を詳しく調べます。 | JSON `{"sessionId": "S", "id": "N"}`。`id` には上の行の `data.id` をそのまま使います。 | `id`、`url`、`method`、`status`、`durationMs` を確認します。`requestHeaders`、`body` を `responseHeaders`、`response` と照合します。`truncated` は応答のスナップショットが途中で切り詰められたかを示します。 |

**例 · 送信したのにデータが保存されなかったのはなぜ？**

```http
GET /v1/debug/network?after=42&sessionId=S
```

イベントの `data` に `{"id": "N", "method": "POST", "url": "/api/save", "status": 422}` が含まれていたら、そのページで `N` を使って詳細を取得します。`result.response` に `title` が足りないと表示されていれば、`result.body` と照らし合わせてフィールド名と値を確認します。詳細の保持は最大 200 件、約 5 分間です。ページが切り替わった場合や保存期間が過ぎた場合はもう一度問題を再現します。

## 06 · イベントの取得とリアルタイム購読

イベントは `seq` 順に並び、`time`（ミリ秒）、`type`、`data` を含みます。クエリパラメーターはすべて任意です。`after` の既定値は 0 で、指定した値より大きい番号のイベントだけを取得します。`limit` の既定値は 100、範囲は 1–200 です。`sessionId` は現在のページの照合に使います。すでに閉じたページの履歴は取得できません。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/events` | 直近の状況を一度だけ調べたい場合や、クライアントで WebSocket を維持しにくい場合に、タスク、ページ、ログ、ネットワークのイベントを HTTPS でまとめて取得します。 | `?after=42&limit=50&wait=15&sessionId=S`。`wait` の既定値は 0、最長 25 秒です。 | `events[]` を処理し、空でも `next` を保存します。`more=true` ならすぐに続きを取得します。`gap=true` は記録の一部を取得できないことを示します。 |
| `WSS /v1/events` | ときどきしか起きない問題を調べるときに、端末で操作を続けてもらいながら、パソコンでエラーや通信をリアルタイムに追います。 | 同じ端末への接続に Bearer トークンを付けてアップグレードします。クエリは `?after=42&limit=50&sessionId=S` です。 | `101` の後、テキストフレームごとにイベントのまとまりが JSON で届きます。読み取り専用なので、購読や受信確認のメッセージは送りません。切断後は最後の `next` から再開します。`ping/pong` を処理し、操作コマンドは HTTPS で送ります。 |

**例 · 今回の操作で発生した記録だけを AI に調べてもらう**

```json
{
  "events": [],
  "next": 47,
  "more": false,
  "gap": false
}
```

`after=42` でエラーを取得して上の結果が返ったら、次のエラー照会には `after=47` を使います。同じ操作のネットワーク通信も調べる場合、その最初の照会には引き続き `after=42` を使います。別の種類のイベントを取りこぼさないよう、絞り込み条件ごとにカーソルを記録します。

イベントはメモリ内だけに保持されます。保持期間は最長約 5 分、合計容量は 2 MiB までで、種類ごとに件数の上限もあります。再読み込み、ページの切り替え、プレビューの終了で前のページの記録は消去されます。`gap=true` または `type="dropped"` があれば、記録が不完全なことを伝え、必要に応じて問題をもう一度再現します。
