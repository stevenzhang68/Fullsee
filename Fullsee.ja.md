[简体中文](./Fullsee.md) · [English](./Fullsee.en.md) · 日本語

# Fullsee API v1 · パソコン向け API リファレンス

[接続手順と実例](./Guide.ja.md) · [Fullsee Skill](./fullsee-skill.ja.md) · [Capacitor プラグイン](./Capacitor.ja.md) · [トップ](./README.ja.md)

## 01 · 端末の検出とドキュメント

| リクエスト | 用途 | 入力 | 戻り値 |
| --- | --- | --- | --- |
| `GET /v1/info` | 端末を識別 | — | `service`, `protocol`, `deviceId`, `pairing`, `connect` |
| `GET /` | サービス情報を取得 | — | `/v1/info` と同じ |
| `GET /Fullsee.md` | 端末のガイドを取得 | — | `text/markdown` |
| `GET /v1/openapi.json` | API 定義を取得 | — | OpenAPI 3.0.3 · `application/json` |

## 02 · ペアリング・セッション・対応機能

| リクエスト | 用途 | 入力 | 戻り値 |
| --- | --- | --- | --- |
| `POST /v1/pair` | ペアリング申請・承認結果の取得 | JSON · `name` または `challenge` | `202` 承認待ち。初回は `challenge`, `expiresIn`。`200` セッションと初回のみ発行される `token` |
| `GET /v1/session` | セッションを再開 | クエリ · `guide=0` で本文を省略 | `deviceId`, `clientId`, `cursor`, `guide` |
| `GET /v1/capabilities` | 対応機能を取得 | — | `appVersion`, `osVersion`, `protocol`<br>`deploy`, `maxUploadBytes`<br>`localRuntime`, `urlRuntime`, `capacitor`, `plugins`<br>`debug`, `events`, `cloudEnabled`, `guide` |

## 03 · プロジェクト・デプロイ・タスク

| リクエスト | 用途 | 入力 | 戻り値 |
| --- | --- | --- | --- |
| `GET /v1/projects` | ローカルプロジェクト一覧 | — | `projects[]` |
| `GET /v1/projects/{projectId}` | プロジェクトと版を確認 | パス · `projectId` | `projectId`, `name`, `kind`, `canUpdate`, `revision`, `entry` |
| `POST /v1/deploy` | ローカル Demo を追加・更新 | クエリ · 新規は `name`、更新は `projectId` + `revision`。任意の `open` は既定で `true`<br>本文 · HTML または zip のバイト列 | `202` / `200` · タスク受付結果 |
| `POST /v1/open` | 保存済みのプロジェクトを開く | JSON · `projectId`、任意で `revision` | `202` / `200` · タスク受付結果 |
| `POST /v1/preview` | URL をプレビュー | JSON · `url`、任意で `name` | `202` / `200` · タスク受付結果 |
| `GET /v1/tasks/{taskId}` | タスク結果を確認 | パス · `taskId` | `taskId`, `status`, `finished`, `installed`<br>`projectId`, `revision`, `error`, `message` |

## 04 · 表示中のページとデバッグ

| リクエスト | 用途 | 入力 | 戻り値 |
| --- | --- | --- | --- |
| `GET /v1/runtime` | 表示中のページを確認 | — | `active`, `projectId`, `kind`, `revision`<br>`sessionId`, `loading`, `url`, `status` |
| `POST /v1/debug/screenshot` | ページを撮影 | JSON · `sessionId` | `image/png` |
| `POST /v1/debug/elements` | DOM ツリーを取得 | JSON · `sessionId`、任意で `selector`、`depth`（既定 5、最大 12）、`limit`（既定 150、最大 500） | `root`, `count`, `truncated` |
| `POST /v1/debug/inspect` | スタイル・タップ位置を確認 | JSON · `sessionId`、`selector` または座標 `x`, `y`。任意で `styles[]`（最大 40 件） | `rect`, `styles`, `disabled`, `hit`, `hitTarget`, `inViewport` |
| `POST /v1/debug/evaluate` | JavaScript を実行 | JSON · `sessionId`、`expression` または `return` を含む非同期関数の本体 `script` | `value`, `truncated` |
| `POST /v1/debug/storage` | Web ストレージを参照 | JSON · `sessionId`、任意で `area`, `key` | `localStorage`, `sessionStorage`, `cookies` |
| `POST /v1/debug/performance` | ページの計測値を取得 | JSON · `sessionId` | `viewport`, `scale`, `language`, `userAgent`, `navigation` |
| `POST /v1/reload` | 再読み込み | JSON · `sessionId` | `reloading=true` と更新前の `sessionId` |

## 05 · ログ・エラー・通信

| リクエスト | 用途 | 入力 | 戻り値 |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | 通信以外のログを取得 | クエリ · `after`, `limit`, `wait`, `sessionId` | イベントの一覧 · コンソール、エラー、ネイティブ呼び出しなど |
| `GET /v1/debug/errors` | ページエラーを取得 | クエリ · `after`, `limit`, `wait`, `sessionId` | イベントの一覧 · `events[].data.message` |
| `GET /v1/debug/nativeLogs` | Capacitor 呼び出しを追跡 | クエリ · `after`, `limit`, `wait`, `sessionId` | イベントの一覧 · `plugin`, `method`, `callId`, `phase` |
| `GET /v1/debug/network` | 通信履歴を取得 | クエリ · `after`, `limit`, `wait`, `sessionId` | イベントの一覧 · `events[].data.id` |
| `POST /v1/debug/networkDetail` | 通信の詳細を取得 | JSON · `sessionId`, `id` | `id`, `url`, `method`, `status`<br>`requestHeaders`, `responseHeaders`, `body`, `response`, `truncated`, `durationMs` |

## 06 · イベント取得・リアルタイム購読

| リクエスト | 用途 | 入力 | 戻り値 |
| --- | --- | --- | --- |
| `GET /v1/events` | 全イベントを取得・ロングポーリング | クエリ · `after`, `limit`, `wait`, `sessionId` | `events[]`, `next`, `more`, `gap` |
| `WSS /v1/events` | 読み取り専用の配信を購読 | クエリ · `after`, `limit`, `sessionId` | `101` 切り替え後、テキストフレームごとに JSON のイベント一覧を受信 |

## 共通仕様

- **接続**　「AI 接続」に対応する Fullsee では HTTPS と HTTP/1.1 を使い、リクエストごとに接続します。01 とペアリングは認証不要です。それ以外は `Authorization: Bearer <token>` が必要です。証明書の照合と初回の手順は[接続ガイド](./Guide.ja.md)をご覧ください。
- **パラメータ**　`—` は個別のパラメータが不要であることを示します。クエリ値は UTF-8 でパーセントエンコードし、POST では本文のバイト数を `Content-Length` に指定します。JSON の上限は 64 KiB、プロジェクトを開く場合と URL のプレビューは 32 KiB です。デプロイは `text/html` または `application/zip` で最大 64 MiB です。
- **デプロイ**　03 の各送信で新しい `Idempotency-Key` を使い、同一リクエストの再試行時のみ再利用します。更新前に `canUpdate=true` と現在の版を確認します。新しい名前の上限は 255 文字かつ UTF-8 で 4,096 バイトです。保存のみの場合は対象のプレビューを閉じて `open=false` を指定します。
- **タスク結果**　送信後、処理中は `202`、完了済みは `200` が返ります。`taskId` で `finished=true` になるまで確認します。保存の有無は `installed`、メイン文書の読み込み完了は `status="loaded"` で判断します。失敗したタスクの照会でも HTTP `200` が返るため、`status` と `error` を確認します。
- **ページの結果**　04 と 05 の POST で JSON が返る場合の形式は `{sessionId, result}` です。表には `result` の主な項目を示します。スクリーンショットは PNG で返ります。再読み込み後は新しい `sessionId` を取得します。URL プレビューにはローカルの `revision` はありません。保存値は `result.localStorage[key]` のように領域とキーで参照します。
- **イベント**　クエリはすべて任意です。既定値は `after=0`、`limit=100`（1～200）、HTTPS の場合は `wait=0` 秒（最大 25 秒）です。応答は `events[]`、`next`、`more`、`gap` を含みます。条件ごとに `next` を記録し、再接続時に `after` に渡します。
- **エラー**　リクエスト失敗時は `error` と `message` を参照します。返却項目は端末のバージョンと実行状態によって異なります。
