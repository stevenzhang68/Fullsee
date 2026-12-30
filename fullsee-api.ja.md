[English](./fullsee-api.md) · [简体中文](./fullsee-api.zh.md) · 日本語

# Fullsee API v1 · パソコンから iPhone や iPad に Web Demo をデプロイしてデバッグする

[Fullsee Skill](./skills/fullsee/SKILL.ja.md) · [Capacitor プラグイン](./fullsee-capacitor.ja.md) · [Fullsee について](./fullsee-readme.ja.md)

Fullsee API を使うと、開発者や AI コーディングエージェントがパソコンから iPhone や iPad に Web Demo をデプロイできます。端末で Fullsee を開いたままにして、パソコンから Bonjour で接続先を検出します。HTML ファイルや静的サイトの zip ファイルを HTTPS で送って全画面でプレビューし、実機のログを WebSocket でリアルタイムに確認できます。

初めて接続するときは、第 01・02 節の手順で端末を検出し、ペアリングします。インストール、更新、プレビューの手順は第 03 節をご覧ください。第 04〜06 節では、ページを調べて不具合の原因を特定する方法と、イベントをリアルタイムに受信する方法を紹介します。Web ページから写真ライブラリや音声機能を使う場合は、[Capacitor プラグイン一覧](./fullsee-capacitor.ja.md)を参照してください。

**リクエストの共通仕様**　各パスの接続先は Bonjour で検出した端末です。HTTPS で HTTP/1.1 を使い、リクエストごとに新しい接続を開いて `Host` ヘッダーを付けます。第 01 節の API とペアリング用の API は認証不要です。それ以外のリクエストには `Authorization: Bearer <token>` を付けます。ネイティブクライアントを使い、`Origin`、`Sec-Fetch-Site`、`Transfer-Encoding`、`Content-Encoding` は送信しません。

**例の読み方**　`P`、`R`、`T`、`S` は、それぞれ実際の `projectId`、`revision`、`taskId`、`sessionId` に置き換えます。クエリの値は UTF-8 でパーセントエンコードします。POST では本文の実際のバイト数を `Content-Length` に指定します。ファイルのアップロード以外は `application/json` で送信します。本文の上限は通常 64 KiB、プロジェクトを開く場合と URL をプレビューする場合は各 32 KiB です。リクエストが失敗したら、まず `error` と `message` を確認します。

**AIエージェントの操作回数**　ご自身でアプリを操作する場合は、すべての機能が無料です。AIエージェントによる自動操作は端末ごとに100回まで無料で、ペアリングしたすべてのパソコンでこの回数を共有します。VIP5以上なら無期限で何度でも利用できます。ペアリング、再接続、状態の確認、ログの取得、イベントの購読は回数に含まれません。デプロイ、プロジェクトの起動、URLのプレビューは、新しいタスクが受け付けられた時点で1回と数えます。デプロイと同時にプロジェクトを開いても1回です。デバッグ操作は成功した場合のみ数えます。

`402 agent_quota_exhausted` が返ったら再試行を止めてください。引き続き手動ですべての機能を無料で使えることと、「設定」でVIP5の特典を確認できることをユーザーに伝えてください。

## 01 · 端末の検出と接続先の確認

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/info` | 検出したサービスが目的の端末の Fullsee かどうか、新規ペアリングを受け付けているかを確認します。 | なし。Bonjour の TXT レコードにある `id` と `v` を照合に使います。 | `service="Fullsee"`、`protocol=1`、`deviceId` を確認します。`pairing=true` なら新規ペアリングを開始できます。 任意の `skill` は下記を参照。 |
| `GET /` | サービスのルートから、接続先の端末とペアリングの受付状況を確認します。 | なし。`/v1/info` とどちらか一方を使います。 | どちらも同じ JSON を返します。この段階で分かるのは、サービスにアクセスできたことまでです。接続が成立したかどうかは、第 02 節のセッション情報で確認します。 |

**例 · Bonjour で端末を検出し、接続先を確認する**

接続のたびに Bonjour で端末を検出します。ネットワークが変わっても、新しいアドレスで接続できます。Mac で Network.framework を使う場合は、`NWBrowser` と `NWConnection` の両方で `includePeerToPeer` を有効にします。これで、システムがローカルネットワークとピアツーピア接続のどちらを使うか選択できます。ほかのパソコンでは Python の `zeroconf` を使って、ローカルネットワーク上のサービスを検索し、アドレスを解決できます。端末が複数見つかったら、TXT レコードの `id` が同じアドレスをひとまとめにしてから、ユーザーに接続先を選んでもらいます。以下はその疑似コードです。

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
fingerprint = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Fullsee は自己署名証明書を使います。`deviceId` でペアリング記録を検索し、HTTPS または WSS で接続するたびに、その接続で受け取った証明書のフィンガープリントを照合してから認証情報を送信します。フィンガープリントが変わっていたら、古いトークンの使用を中止します。初回のペアリングと再接続の手順は [Fullsee Skill](./skills/fullsee/SKILL.ja.md) をご覧ください。

**Skill の推奨バージョン（任意）**　上の両方の公開エンドポイントで次の項目を返すことがあります。旧版で省略されていても検出とペアリングを続けられます。

```json
{
  "skill": {
    "recommendedVersion": "1.2.7",
    "url": "https://github.com/stevenzhang68/Fullsee",
    "mirrorUrl": "https://gitee.com/stevenzhang6868/fullsee"
  }
}
```

`recommendedVersion` はアプリに同梱された推奨値で、[公開版](./version.json)より古い場合があります。2 つの URL は配布元を示します。ダウンロードには Skill に記載された公式の配布元を使います。パソコン側では端末に接続しなくても、現地の日付で毎日初回の使用時に確認します。端末からの案内も同じ確認履歴と通知履歴を使います。ユーザーから依頼があればすぐに確認します。失敗しても接続やデプロイを妨げません。

## 02 · ペアリング、セッション、端末の対応機能

初めて接続するときは、端末にペアリングをリクエストします。パソコンにその端末のペアリング記録があれば、証明書のフィンガープリントを照合してセッションを復元します。ペアリング済みのパソコンは `pairing=false` でも再接続できます。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `POST /v1/pair` | このパソコンを初めて接続するときや、トークンが無効になって再ペアリングするときに使います。ユーザーが端末でパソコン名とペアリングコードを照合し、接続を許可するとトークンを取得できます。 | 初回は `{"name": "My Mac"}`。名前は UTF-8 で 96 バイト以内です。<br>以降は約 1 秒ごとに `{"challenge": "<受け取った値>"}` を送信します。 | 初回の `202` で `challenge` と `expiresIn=90`（秒）を受け取ります。以降は `202` なら待機を続け、`410` なら中止します。`200` で `deviceId`、`clientId`、`cursor` と、一度だけ発行される `token` が返ります。 |
| `GET /v1/session` | プロジェクトの切り替え、新しいチャットの開始、端末のネットワーク変更後に再接続します。デバッグ前に最新のイベントカーソルを取得することもできます。 | 保存済みのトークンを使います。 | `200` で `deviceId`、`clientId`、`cursor` が返ります。端末 ID を照合してから操作を続けます。`401` なら再ペアリングします。 |
| `GET /v1/capabilities` | アップロード前に、端末が受け取れるファイル形式を確認します。ローカルの Web ページに画像の保存機能を追加する場合は、対応するプラグインの有無も調べます。 | なし。 | `appVersion`、`appBuild`、`buildId`、`osVersion`、`protocol`、`deploy` を確認します。<br>実行環境は `localRuntime` と `urlRuntime`、プラグインは `capacitor` と `plugins` で調べます。ほかに `events`、`cloudEnabled` があります。`deployOpenDefault=false` なら、既定では保存だけ行います。`debug` に `close` があれば、プレビューを閉じられます。旧版ではこの 2 項目がない場合があります。 |

**ビルドの識別**　`appVersion` は Fullsee のバージョン、`appBuild` は文字列形式のビルド番号です。`buildId` はパッケージ作成時に生成される UUID で、再起動しても変わりません。同じバージョンとビルド番号で作り直すと新しい ID になります。ID は一致の確認にだけ使います。デモの版とページのセッションは `GET /v1/runtime` の `revision` と `sessionId` で確認します。旧版や情報を取得できない場合は `appBuild` や `buildId` が省略されることがあります。バージョン番号だけでは同じパッケージかどうかはわかりません。

画像を写真ライブラリに保存できるか調べるには、まず `localRuntime="capacitor"` を確認し、`plugins` で `MediaSaver` の `methods` に `savePhoto` が含まれているかを調べます。最後に第 04 節の手順で、プレビュー中のプロジェクトがローカルにあることを確認します。URL のプレビューには Web 環境が使われます。

**例 · 初めてパソコンを接続する**

1. `403 pair_closed` が返ったら、ユーザーに Fullsee の「AI 接続」を開いてもらいます。`challenge` を受け取ったら、次の式でペアリングコードを計算します。ユーザーにはパソコン名とコードだけを表示し、端末の表示と照合して「許可」をタップしてもらいます。
2. ポーリングには受け取った `challenge` をそのまま使います。`200` が返ったら `deviceId` を照合し、端末 ID、フィンガープリント、トークンをパソコンの `~/.fullsee/pairings/<deviceId>.json` に保存します。権限はディレクトリを `0700`、ファイルを `0600` に設定します。トークンやレスポンス全文はチャットに送らないでください。

```text
fingerprint = hexLower(SHA256(leafCertificateDER))
code = hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]
```

## 03 · プロジェクト、デプロイ、タスク

HTML ファイルや静的サイトの zip ファイルのインストールと更新には `deploy`、インストール済みのプロジェクトを開くには `open`、開発サーバーや公開サイトのプレビューには `preview` を使います。操作ごとに新しい UUID を生成し、`Idempotency-Key` に指定します。同じキーを再利用するのは、パス、クエリ、コンテンツタイプ、本文がすべて同じリクエストを再試行するときだけです。

`projectId` はプロジェクトの識別子です。`revision` で、前回のインストールや更新の後に内容が変わっていないかを確認できます。Fullsee が保持するのは現在インストールされている内容だけです。過去のバージョンの保存や復元には対応していません。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/projects` | 以前の Demo を更新する前に、端末に保存されているローカルプロジェクトを探します。 | なし。 | `projects[]` にはサンプルと手動で読み込んだプロジェクトも含まれます。URL は含まれません。名前だけで判断せず、保存済みの `projectId` で対象を特定します。 |
| `GET /v1/projects/{projectId}` | 端末側の新しい内容を上書きしないように、更新前にバージョンを照合します。 | `/v1/projects/P` のようにパスに `projectId` を指定します。 | `projectId`、`name`、`kind`、返されていれば `entry` を確認します。`canUpdate=true` で、かつ `revision` が前回の記録と一致するときだけ更新します。 |
| `POST /v1/deploy` | Demo をインストールまたは更新します。通常は保存だけ行い、ユーザーが自分で開けるようにします。 | 新規なら `?name=Counter&open=false`、更新なら `?projectId=P&revision=R&open=false`。`open` の既定値は `false` です。旧版では自動的に開く場合があるので、値を明示します。<br>本文には HTML または zip のバイト列をそのまま送ります。 | `202` なら `taskId` で進捗を調べ、`200` ならその場で結果を読みます。`installed=true` を確認したら `projectId` と新しい `revision` を記録します。 |
| `POST /v1/open` | ファイルを再送せずに、インストール済みのプロジェクトを開きます。 | JSON `{"projectId": "P"}`。任意で `revision` を指定すると、端末側のバージョンと一致しない場合に `409 revision_conflict` が返ります。 | `202` または `200` が返ります。`status="loaded"` ならメインページの読み込みが完了しています。ファイルの書き込みは発生しないため、`installed=false` が正常です。 |
| `POST /v1/preview` | 開発サーバーの最新の変更を実機で確認したり、公開中の Web ページを直接開いたりします。 | JSON `{"url": "https://example.org/", "name": "Preview"}`。`name` は任意です。`url` には端末からアクセスできるアドレスを指定します。`localhost` は避けてください。 | `202` または `200` が返ります。読み込み後に `/v1/runtime` で最終 URL を確認します。URL のプレビューには Web 環境を使うため、ローカルの `revision` はありません。 |
| `GET /v1/tasks/{taskId}` | タスクの最終結果を確認します。接続が切れた場合も、二重にアップロードしないよう、先に元のタスク ID で照会します。 | `/v1/tasks/T` のようにパスに `taskId` を指定します。 | `finished=true` になったら `status`、`installed`、`projectId`、`revision` を読みます。HTTP `200` でもタスクが失敗している場合があるため、`error` と `message` も確認します。 |

**ファイルのアップロード**

- 単一の HTML ファイルには `text/html`、静的サイトの zip ファイルには `application/zip` を使います。`Content-Length` にファイルの実際のバイト数を指定し、ファイルを分割して読み込み、バイト列をそのまま送信します。`Transfer-Encoding: chunked` は使いません。
- 大きなファイルを送る場合は、まず `Expect: 100-continue` を付けたヘッダーだけを送り、`100 Continue` を受け取ってから本文を送信できます。トークンが無効な場合や端末の空き容量が足りない場合は、ファイルを送る前にエラーが分かります。
- Fullsee は受信したデータを順次一時ファイルに書き込み、受信が完了すると手動での読み込みと同じ手順でインストールします。アップロードサイズに固定の上限はありませんが、端末にはファイルの受信と展開に十分な空き容量が必要です。`507` が返ったら、`message` に従って空き容量や空きメモリを確認してください。

**プロジェクト名とバージョン**　名前は 255 文字以内かつ UTF-8 で 4096 バイト以内です。前回の結果やパソコン上の記録から元のプロジェクトを特定できないときは、`projectId` と `revision` を省き、`name` を指定して新規作成します。元のプロジェクトと保存データは残ります。同名のプロジェクトがあれば、Fullsee が新しい名前に「家計簿（2）」「家計簿（3）」のように番号を付けます。

未連携のローカルファイル（`canUpdate=false`）は、ID を指定しても別のプロジェクトとして保存されます。名前を省くと元の名前が使われ、バージョンを指定すると一致を確認します。保存結果に含まれる新しい `projectId` と `revision` を記録し、次回からはその値で更新してください。新しい ID で `GET /v1/projects/{projectId}` を呼び出すと、実際の名前がわかります。`404 project_missing` または `409 revision_conflict` が返ったら、操作を止めて対象とバージョンを確認します。

**例 · HTML をインストールして保存を確認する**

インストールや更新だけを依頼された場合は、必ず `open=false` を指定します。`200` ならその場で結果を読みます。`202` なら、返された `taskId` を使って `finished=true` になるまで `GET /v1/tasks/{taskId}` で進捗を確認します。`installed=true` を確認すれば、ページを開く必要はありません。

実行やプレビューを明示的に依頼された場合や、依頼された作業にページの表示が必要な場合に限り、次の例の指定を `open=true` に変更します。その場合は `status="loaded"` も確認します。デバッグする場合は `GET /v1/runtime` で表示中のプロジェクトとページを確認します。

この例では、ボタンをタップするたびに数字が 1 ずつ増えるカウンターをインストールします。波括弧内のプレースホルダーは実際の値に置き換えてください。HTML 本文は UTF-8 で 182 バイトです。末尾に改行はありません。本文を変更したら `Content-Length` を計算し直します。

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 182

<!doctype html><meta charset="utf-8"><meta name="viewport" content="width=device-width"><title>Counter</title><button onclick="this.textContent=Number(this.textContent)+1">0</button>
```

`finished=true`、`installed=true`、`status="installed"` を確認したら、プロジェクト ID とバージョンを記録します。次回もファイルの更新だけなら、`?projectId=P&revision=R&open=false` と新しい `Idempotency-Key` を使います。プレビュー中のプロジェクトは、プレビューが終わってから更新します。切り替え方は第 04 節をご覧ください。

**例 · タスクの結果からインストールとプレビューの成否を読み取る**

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

- この例では、インストールには成功しましたが、別の画面が開いていたためプレビューできませんでした。プレビューを依頼されている場合は、その画面が閉じるのを待ってから `POST /v1/open` でプロジェクト `P` を開きます。`load_timeout` は、45 秒以内に読み込み完了の通知が届かなかったことを示します。まず現在のページを確認します。
- 直近 64 件のタスク結果をメモリに保持します。デプロイの復旧に対応した版では、受け付けた直近 64 件のデプロイも端末のライブラリに記録します。照会や再試行には元のペアリングを使います。別のペアリング、旧版、記録の期限切れでは `404 task_missing` が返ることがあります。再送前にプロジェクトとバージョンを照合してください。
- 再起動後に `deployment_interrupted` と `installed=false` が返った場合、インストールは確定していません。対象を確認後、元のキーと同じ内容でのみ再試行します。`preview_unconfirmed` と `installed=true` なら保存のみ確認済みです。`open` の前に `runtime` を確認してください。`project_missing` または `revision_conflict` では処理を止め、新しい対応情報を維持します。過去の結果を取得しても削除済みのプロジェクトは復元されません。

## 04 · ページのデバッグと不具合の原因調査

画面が真っ白になる、レイアウトが崩れる、タップしても反応しない、データが更新されないといった問題が起きたら、まず実機の画面、ページ内の要素、実行時の状態を調べます。次に第 05 節のログ、例外、ネットワークリクエストと照らし合わせて原因を絞り込みます。操作中の様子を継続して追うには、第 06 節の手順でイベントをリアルタイムに受信します。

`GET /v1/runtime` で表示中のページを確認し、その `sessionId` をデバッグ用の各 POST の JSON 本文に指定します。第 04・05 節の POST で JSON が返る場合、成功時の形式は `{sessionId, result}` です。表には `result` 内の項目を示します。スクリーンショットは PNG で直接返ります。`409 page_changed` が返ったら、対象ページを確認し直します。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/runtime` | デバッグ前や再読み込み後、ユーザーがプロジェクトを切り替えた後に、調べたいページが端末に表示されているか確認します。 | なし。 | `active=true`、`loading=false` になるまで待ちます。ローカルページ（`kind="local"`）なら `projectId` と `revision`、URL プレビュー（`kind="url"`）なら最終的な `url` を照合します。`status` を確認し、このページの `sessionId` を取得します。 |
| `POST /v1/debug/screenshot` | 実機に表示されている Web ページを撮影し、レイアウトや表示範囲をデザインと見比べて、見切れている箇所がないかを確認します。 | JSON `{"sessionId": "S"}` | バイナリのレスポンスを `image/png` として保存します。写るのは Web ページだけで、システムのダイアログは含まれません。対応するノードは `elements` で探します。 |
| `POST /v1/debug/elements` | DOM を調べて、目的の要素が生成されているかを確認します。セレクターでダイアログやフォームの内部に絞ることもできます。 | `sessionId` を指定します。CSS セレクター `selector`、`depth`（既定 5、上限 12）、`limit`（既定 150、上限 500）は任意です。 | `root` の子ノードと `count` を確認します。`truncated=true` の場合は、対象をより小さな部分木に絞ってから要素の有無を判断します。 |
| `POST /v1/debug/inspect` | 要素の位置、スタイル、タップできる範囲を調べます。要素が無効になっていないか、表示領域の外に出ていないか、別の要素に隠れていないかを確認できます。 | `sessionId` を指定し、`selector` またはビューポートの CSS ピクセル座標 `x`、`y` で要素を選びます。任意で `styles` 配列に最大 40 項目を指定できます。 | `disabled`、`inViewport`、`rect`、`styles` を確認します。`hitTarget` は表示されている部分の中心で、その要素自身か子孫要素にヒットするかを示します。実際にヒットした要素は `hit` で分かります。 |
| `POST /v1/debug/evaluate` | 現在のページで JavaScript を実行し、表示内容と実際のデータが一致するかを調べます。実行時の状態を読み取ったり、非同期処理の結果を待ったりできます。 | JSON `{"sessionId": "S", "expression": "document.title"}`。複数の処理を行う場合は `script` に `return` を含む非同期関数の本体を渡します。 | `value` を読みます。`truncated=true` なら返す範囲を絞ります。応答を待つのは最長 12 秒です。タイムアウトしても操作は取り消されません。時間のかかる処理はページ側で開始し、進捗を記録しておき、後から結果を読み取ります。 |
| `POST /v1/debug/storage` | 操作の前後と再読み込み後に同じキーの値を比較し、ページがデータを保存できたか、その値が残っているかを確認します。 | `sessionId` を指定します。`area`（`localStorage`、`sessionStorage`、`cookies`）と `key` は任意です。 | `result.localStorage.level` のように、保存領域とキーの順に値を参照します。現在のページから参照できる値だけが対象です。 |
| `POST /v1/debug/performance` | 端末ごとにビューポート、ピクセル比、ページの読み込み時間を比較して、レイアウトの違いや表示の遅れの原因を調べます。 | JSON `{"sessionId": "S"}` | `viewport` は CSS ピクセル単位の幅と高さ、`scale` はピクセル比です。`language` と `userAgent` で環境を比較し、`navigation` で読み込みの各段階を調べます。 |
| `POST /v1/reload` | 開発サーバーの変更を反映するためにページを再読み込みします。再読み込み後も進捗が残るかを確認するときにも使えます。 | JSON `{"sessionId": "S"}` | `reloading=true` は再読み込みの開始を示します。レスポンス直下の `sessionId` は再読み込み前の ID です。実行状態を再取得し、対象ページの読み込みが終わったら新しい ID を使います。 |
| `POST /v1/close` | 表示中のプレビューを閉じます。事前に `debug` に `close` が含まれることを確かめ、対象ページとセッション ID を照合します。 | JSON `{"sessionId":"S"}`。`Idempotency-Key` は付けません。 | `200` と `{"sessionId":"S","result":{"closed":true}}` が返れば、終了要求は受け付けられています。`409 page_changed` はセッションが無効になった場合、`409 preview_busy` はまだ閉じられない場合に返ります。 |

**プレビューの切り替え**　ページを閉じるのは、ユーザーから依頼されたときか、作業のために自分で開いたプレビューを切り替える必要があるときだけです。先に必要なログを読み取り、終了要求を送ります。`GET /v1/runtime` で `active=false` かつ `closing` が `true` でないことを確認してから次のページを開きます。ユーザーが別のページに移った場合は、そのままにします。

**例 · 要素の重なりとタップできる範囲を確認する**

ページ内の「保存」ボタンを例に説明します。まず `screenshot` で画面上の位置を確認し、次に `inspect` でその位置にあるタップ対象の要素を調べます。以下はリクエストとレスポンスの抜粋です。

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

ボタンは表示領域内にあり、無効にもなっていません。ところが、ボタンの中心でタップを受け取るのは `#mask` です。次は同じ API で `#mask` の位置と `pointer-events` を調べます。`hitTarget=true` でも、分かるのはその位置でボタン自身か子孫要素がタップの対象になることまでです。クリック時の処理が実行されたかどうかはログで確認します。

ほかの要素が重なっていなければ、ソースコードでイベントハンドラーの登録箇所を確認し、ログでハンドラーの実行を追います。修正後は同じプロジェクトを更新し、実機でもう一度同じ操作をして結果を確認します。システムのダイアログや実際のジェスチャーが必要な操作は、ユーザーに端末上で行ってもらいます。

## 05 · ログ、例外、ネットワーク

問題を再現する前に `GET /v1/session` で `cursor` を取得します。リアルタイムで確認する場合は、第 06 節に従ってイベントを購読し、接続を確認してから操作します。以下の GET では、いずれもクエリに `after`、`limit`、`wait`、`sessionId` を任意で指定できます。既定値は第 06 節をご覧ください。例では再現前のカーソルを `42` とします。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | コンソール出力、例外、ネイティブ機能の呼び出しなどを時系列で追い、処理がどこまで進んだかを確認します。 | `?after=42&sessionId=S`。`limit`、`wait` も指定できます。 | `events[].type` と `data` を順に確認します。コンソールの記録には `level`、`message`、`args` があります。通信は `network` で別途確認します。 |
| `GET /v1/debug/errors` | ページが報告したエラーだけを抽出し、発生時刻とエラーメッセージを手がかりに該当するコードを探します。 | `?after=42&limit=20&sessionId=S`。`wait` も指定できます。 | `events[].data.source` と `data.message` を確認します。エラーが記録されていなくても、HTTP ステータスとプラグインの呼び出し結果は別途確認します。 |
| `GET /v1/debug/nativeLogs` | vConsole を開かずに、ページが呼び出した Capacitor のネイティブメソッドとその応答を確認します。 | `?after=42&wait=5&sessionId=S`。`limit` も指定できます。 | `data.source="native"` はプラグインブリッジからの記録です。`data.callId` で同じ `plugin`、`method` の呼び出しを特定し、`phase` を `started` から `resolved` または `rejected` まで追います。失敗時は `code` と `message` を確認します。 |
| `GET /v1/debug/network` | Web ページからのリクエストを一覧で確認し、送信先、レスポンスのステータス、所要時間から通信の失敗や遅延の原因を調べます。 | `?after=42&sessionId=S`。`limit`、`wait` も指定できます。 | `events[].data.id` が同じ更新をまとめ、`method`、`url`、`readyState`、`status`、`durationMs` を確認します。途中で `status=0` が出ても、まだ失敗とは判断できません。 |
| `POST /v1/debug/networkDetail` | リクエスト ID から通信の詳細を取得し、実際に送信したパラメーターとサーバーの応答を照合します。 | JSON `{"sessionId": "S", "id": "N"}`。`id` には上の行の `data.id` をそのまま使います。 | `id`、`url`、`method`、`status`、`durationMs` を確認します。`requestHeaders`、`body` を `responseHeaders`、`response` と照合します。`truncated` は応答のスナップショットが途中で切り詰められたかを示します。 |

**イベントの発生元**　`logs` と `/v1/events`（HTTPS、WSS）でも同じ `data.source` を確認できます。旧版では省略される場合があります。発生元は記録の経路を示します。操作の結果は別途確認してください。

- `type="error"` は `errors` に記録されます。`console` は `console.error` の呼び出し、`exception` は未捕捉の JavaScript 例外、`unhandledRejection` は未処理の Promise の拒否、`resource` は画像やスクリプトなどの読み込み失敗を示します。`unknown` の場合や旧版でフィールドがない場合は発生元を不明とします。
- `type="native"` は `nativeLogs` に記録されます。呼び出し開始時も応答時も発生元は `native` です。拒否は `phase="rejected"` で確認します。ブリッジは拒否を `errors` に重複して記録しません。

リソースの読み込みエラーはウィンドウに届いたものだけが対象です。文書に追加していない `new Image()` の失敗は `resource` に記録されないことがあります。デバッグ用のフレームワークが同じ例外をコンソールにも出力すると、`exception` と `console` の両方が記録されます。記録の件数がそのまま不具合の件数になるとは限りません。

**プラグインの動作確認**　`resolved` はプラグインが正常に応答したことを示します。ユーザーが操作をキャンセルした場合にも返ることがあります。`data.permissions` があれば権限の状態（例 `{"photos":"denied"}`）を確認します。`data.outcome` には、 `cancelled`（キャンセル）、`notCompleted`（未完了）、`permissionDenied`（権限の拒否）、`timeout`（タイムアウト）のいずれかが記録されることがあります。メソッドごとにページが受け取った値と実際の動作を照合します。音や振動などはユーザーが確認するまで、呼び出し結果だけを報告します。

**例 · 送信パラメーターとサーバーの応答から API エラーの原因を特定する**

```http
GET /v1/debug/network?after=42&sessionId=S
```

イベントの `data` に `{"id": "N", "method": "POST", "url": "/api/save", "status": 422}` が含まれていたら、同じページで `N` を使って詳細を取得します。`result.response` に `title` が不足しているとあれば、`result.body` でフィールド名と値を確認します。詳細は最大 200 件、約 5 分間保持されます。ページが切り替わった場合や保存期間が過ぎた場合は、もう一度問題を再現してください。

## 06 · イベントの取得とリアルタイム受信

イベントは `seq` 順に並び、`time`（ミリ秒）、`type`、`data` を含みます。クエリパラメーターはすべて任意です。`after` の既定値は 0 で、指定した値より大きい番号のイベントだけを取得します。`limit` の既定値は 100、範囲は 1–200 です。`sessionId` は現在のページの照合に使います。すでに閉じたページの履歴は取得できません。

| リクエスト | 用途 | パラメーター | レスポンスの見方 |
| --- | --- | --- | --- |
| `GET /v1/events` | 直近の状況を一度だけ調べたい場合や、クライアントで WebSocket を維持しにくい場合に、タスク、ページ、ログ、ネットワークのイベントを HTTPS でまとめて取得します。 | `?after=42&limit=50&wait=15&sessionId=S`。`wait` の既定値は 0、最長 25 秒です。 | `events[]` を処理し、空でも `next` を保存します。`more=true` ならすぐに続きを取得します。`gap=true` は記録の一部を取得できないことを示します。 |
| `WSS /v1/events` | 再現しにくい問題を調べるときに、ユーザーに端末で操作を続けてもらいながら、パソコンでエラーやネットワークリクエストをリアルタイムに追います。 | 同じ端末に Bearer トークン付きのリクエストを送り、接続を WebSocket にアップグレードします。クエリは `?after=42&limit=50&sessionId=S` です。 | `101` の後、1 フレームにつき 1 バッチ分のイベントが JSON 形式のテキストで届きます。読み取り専用なので、購読や受信確認のメッセージは送りません。切断後は最後の `next` から再開します。`ping/pong` を処理し、操作コマンドは HTTPS で送ります。 |

**例 · カーソルを使って今回の操作で発生したイベントを取得する**

```json
{
  "events": [],
  "next": 47,
  "more": false,
  "gap": false
}
```

`after=42` でエラーを検索して上の結果が返ったら、次回のエラー検索には `after=47` を使います。一方、同じ操作で発生したネットワークリクエストを初めて調べるときは、元の `after=42` を使います。別の種類のイベントを取りこぼさないよう、絞り込み条件ごとにカーソルを記録します。

イベントはメモリ内だけに保持されます。保持期間は最長約 5 分、合計容量は 2 MiB までで、種類ごとに件数の上限もあります。再読み込み、ページの切り替え、プレビューの終了で、前のページの記録は消去されます。`gap=true` または `type="dropped"` があれば、記録に抜けがあることをユーザーに伝え、必要に応じてもう一度問題を再現します。
