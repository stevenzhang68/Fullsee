[English](./fullsee-capacitor.md) · [简体中文](./fullsee-capacitor.zh.md) · 日本語

# Fullsee に内蔵されている Capacitor プラグインと JavaScript での使い方

[Fullsee トップ](./fullsee-readme.ja.md) · [パソコンから操作するための API](./fullsee-api.ja.md) · [Fullsee Skill](./skills/fullsee/SKILL.ja.md)

iOS / iPadOS 16 以降では、Fullsee に取り込んだローカル Demo から、JavaScript で iPhone や iPad の機能を呼び出せます。HTML ファイルが 1 つあれば、作成したポスターを「写真」に保存したり、単語カードの読み上げ機能を付けたり、練習記録を PDF に書き出したりできます。

このページでは、**Fullsee 内蔵の Capacitor 9.2.1 ランタイム**で使える 25 の機能を紹介します。内訳はネイティブプラグイン 24 個と、JavaScript のイベントを利用する Motion です。対応する機能はバージョンによって異なるため、実際に使えるものは端末から取得した一覧で確認してください。

## HTML ファイルやフロントエンドのプロジェクトでプラグインを使うには？

- **HTML ファイルが 1 つの場合**　ファイルを Fullsee に取り込み、起動時の URL と同じオリジンのメインページから `window.Capacitor.Plugins` を使って呼び出します。npm、Vue、React、Ionic、Xcode は不要です。AI に接続する必要もありません。
- **既存の Capacitor やフロントエンドのプロジェクトを使う場合**　下の表から必要な npm パッケージを選んで読み込み、パソコンでビルドします。`index.html` と関連ファイルを含む出力フォルダの中身を zip にまとめ、Fullsee に取り込みます。Fullsee が実行するのはビルドした Web ページです。Swift コードや追加のネイティブプラグイン、ネイティブ側の設定は zip からインストールできません。
- **パソコンの AI から操作する場合**　ペアリング後に `GET /v1/capabilities` で `localRuntime`、`capacitor`、`plugins` を取得し、各プラグインの `name`、`methods`、`call`、`result`、`browser` を確認します。`GET /v1/runtime` で現在のページが `kind=local` であることも確認します。AI は Fullsee API でデプロイやデバッグを行い、プラグインはページ内の JavaScript から呼び出します。
- **利用条件**　対象は iOS / iPadOS 16 以降のローカル Demo です。URL を開いた場合や LAN 内の開発サーバーをプレビューする場合、また iOS 15 では Web API を使います。別のオリジンに移動した後や iframe 内では、ネイティブ機能を呼び出せるとは限りません。

## 通常のブラウザでも同じページを使えますか？

はい。端末の機能を使う部分に、ブラウザでも使える方法を用意しておきます。たとえばポスター作成ツールなら、Fullsee では「写真」に保存し、ブラウザでは画像をダウンロードできるようにします。

HTML ファイルから `window.Capacitor.Plugins` を直接使う場合は、プラグインが使えるかどうかを確認し、ブラウザ用の処理を自分で用意します。npm パッケージを使う場合、Web 版の実装があり、ブラウザがその要件を満たしていれば、自動的に Web 版に切り替わります。端末にプラグインがない場合は `UNIMPLEMENTED` が返ることがあります。各表の右端にブラウザでの動作と代替方法をまとめました。

## HTML ファイル 1 つで試す例 · 「写真」に保存する、または画像をダウンロードする

以下のコードを HTML ファイルとして保存し、開いてください。環境に応じてボタンの表示が変わります。操作をキャンセルしたり、保存を許可しなかったりしても、画像は画面に残ります。

```html
<!doctype html>
<html lang="ja-JP">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Fullsee · PNG</title>
<img id="preview" width="260" alt="Fullsee"><br>
<button id="save" type="button"></button>
<p id="result" role="status"></p>
<script>
const canvas = document.createElement('canvas')
canvas.width = 520
canvas.height = 200
const ctx = canvas.getContext('2d')
ctx.fillStyle = '#153c46'
ctx.fillRect(0, 0, 520, 200)
ctx.fillStyle = 'white'
ctx.font = 'bold 68px sans-serif'
ctx.fillText('Fullsee', 48, 127)
const path = canvas.toDataURL('image/png')
document.querySelector('#preview').src = path

const cap = window.Capacitor
const saver = cap?.isNativePlatform?.() && cap.isPluginAvailable?.('MediaSaver')
  ? cap.Plugins?.MediaSaver : null
const button = document.querySelector('#save')
const result = document.querySelector('#result')
button.textContent = saver?.savePhoto ? '写真に保存' : '画像をダウンロード'
button.onclick = async () => {
  button.disabled = true
  result.textContent = ''
  try {
    if (saver?.savePhoto) {
      await saver.savePhoto({ path })
      result.textContent = '写真に保存しました'
    } else {
      const a = document.createElement('a')
      a.download = 'Fullsee.png'
      a.href = path
      a.click()
      result.textContent = 'ダウンロードできない場合は、上の画像を長押しして保存してください。'
    }
  } catch (error) {
    result.textContent = error?.message || '保存できませんでした。権限を確認してもう一度お試しください。'
  } finally {
    button.disabled = false
  }
}
</script>
</html>
```

## 用途別に探す 25 の機能

表の呼び出し例では `await window.Capacitor.Plugins.` を省略しています。上の例と同じように、プラグインとメソッドが使えることを確認し、引数を実際の値に置き換えてください。`image.uri` には撮影または選択した画像の URI、`t` には `Date.now()` などで取得した時刻、`handler` にはイベントを受け取る関数を指定します。各パッケージ名の末尾にバージョンを記載しています。

### カメラ・写真・文字認識・スキャン

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **写真を撮る・選ぶ**<br>`@capacitor/camera@9.0.2` | `Camera.takePhoto({})`<br>表示には `webPath`、別のプラグインに渡すときは `uri` を使います。既存の写真は `chooseFromGallery` で選びます。 | ファイル選択欄か PWA Elements を使います。動画撮影や編集には別途対応が必要です。 |
| **「写真」に保存する**<br>`@capgo/capacitor-media-saver@9.0.3` | `MediaSaver.savePhoto({path:image.uri})`<br>画像の URI か PNG のデータ URL を渡し、保存の完了を待ちます。動画には `saveVideo` を使います。 | Web 版ではダウンロードに切り替わります。「写真」に保存できたかは確認できないため、長押しで保存できるよう画像を残しておきます。 |
| **画像から文字を読み取る**<br>`@capgo/capacitor-ocr@9.0.3` | `Ocr.recognizeText({path:image.uri})`<br>`isSupported` で対応状況を確認し、同じプロジェクトで取得した画像の URI を渡します。結果は `text` に入ります。 | Web 版は未対応です。貼り付けや手入力ができるようにします。 |
| **QR コードを読み取る**<br>`@capacitor/barcode-scanner@4.1.0` | `CapacitorBarcodeScanner.scanBarcode({hint:0})`<br>`hint` に 0 を指定し、`ScanResult` から結果を取得します。 | html5-qrcode、表示スタイル、カメラへのアクセスを設定します。手入力もできるようにします。 |
| **書類をスキャンする**<br>`@capgo/capacitor-document-scanner@9.0.1` | `DocumentScanner.scanDocument({})`<br>`status` でキャンセルされていないことを確認し、`scannedImages` から画像を取得します。 | 写真を撮るか、画像をアップロードできるようにします。 |

### ファイル・PDF・共有・クリップボード

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **ファイルを選ぶ**<br>`@capawesome/capacitor-file-picker@9.0.0` | `FilePicker.pickFiles({limit:1,readData:false})`<br>`files` の各要素から `name` を取得します。`readData` は小さなファイルに限って有効にします。 | ファイル選択欄を使います。フォルダ選択や形式変換の動作は環境によって異なります。 |
| **PDF を作成する**<br>`@capgo/capacitor-pdf-generator@9.0.3` | `PdfGenerator.fromData({data:'<p>Fullsee</p>',type:'share',fileName:'demo.pdf'})`<br>共有後に `completed` を確認します。PDF のデータを取得するには `type` に `base64` を指定します。 | 印刷用の CSS と `window.print()` を使うか、PDF を生成してダウンロードできるようにします。 |
| **共有メニューを開く**<br>`@capacitor/share@9.0.3` | `Share.share({text:'Hello'})`<br>`canShare` で共有できることを確認し、`share` を呼び出して結果を確認します。 | Web Share API が必要です。Web 版は `files` を無視します。ファイルを共有できるかどうかは、別途 `navigator.canShare({files})` で確認します。 |
| **テキストをコピーする**<br>`@capacitor/clipboard@9.0.3` | `Clipboard.write({string:'Hello'})`<br>`write` の完了を待ちます。読み取りには `read` を使います。 | `navigator.clipboard` の利用にはユーザーの操作や許可が必要な場合があります。テキストを選択してコピーする方法も残します。 |

### 読み上げ・音声認識・録音

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **文章を読み上げる**<br>`@capacitor-community/text-to-speech@9.0.1` | `TextToSpeech.speak({text:'こんにちは',lang:'ja-JP'})`<br>`speak` で読み上げを開始し、`stop` で停止します。 | `speechSynthesis` が必要です。利用できる音声は環境によって異なるため、本文も表示しておきます。 |
| **音声を文字に変換する**<br>`@capacitor-community/speech-recognition@9.0.0` | `SpeechRecognition.start({language:'ja-JP',maxResults:1,partialResults:false})`<br>`available` で利用できるか確認し、許可を求めます。認識結果の候補は `matches` から取得します。 | ブラウザの音声認識機能が使えるかを別途確認し、キーボードでも入力できるようにします。 |
| **音声を録音する**<br>`@capgo/capacitor-audio-recorder@9.0.2` | `CapacitorAudioRecorder.stopRecording()`<br>許可を得てから `startRecording({})` を呼び出します。停止後に `uri` を取得します。 | `getUserMedia` と `MediaRecorder` が必要です。録音した Blob を再生できます。 |

### 触覚フィードバック・通知・位置情報・モーション

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **タップ時に振動させる**<br>`@capacitor/haptics@9.0.0` | `Haptics.impact({style:'LIGHT'})`<br>呼び出しが完了したら、実機で振動の強さを確認します。 | 振動に対応した環境が必要です。ボタンの表示やアニメーションでも操作結果を伝えます。 |
| **通知を予約する**<br>`@capacitor/local-notifications@9.0.1` | `LocalNotifications.requestPermissions()`<br>`display` の許可を確認してから `schedule` を呼び出します。通知 ID はプロジェクトごとに管理します。 | ページを閉じるとタイマーが止まることがあります。カレンダーに取り込めるファイルを用意する方法もあります。 |
| **現在地を取得する**<br>`@capacitor/geolocation@9.0.1` | `Geolocation.getCurrentPosition({timeout:15000})`<br>`coords.latitude` と `coords.longitude` を取得します。位置情報の継続的な取得を終了するときは `clearWatch` を呼び出します。 | セキュアコンテキストとユーザーの許可が必要です。住所の手入力にも対応します。 |
| **加速度を検出する**<br>`@capacitor/motion@9.0.3` | `Motion.addListener('accel',handler)`<br>`handler` でイベントを受け取ります。終了時にリスナーの `remove()` を呼び出します。 | どちらも JavaScript のイベントを使います。iOS ではタップをきっかけにセンサーの利用許可を求める必要がある場合があります。 |

### 設定・ローカルデータベース

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **設定を保存する**<br>`@capacitor/preferences@9.0.3` | `Preferences.get({key:'settings'})`<br>`set` で文字列を保存します。`get` が返す `value` は文字列または `null` です。 | Web 版では localStorage のキーに接頭辞が付きます。ネイティブ側のデータは自動では移行されません。 |
| **データベースを検索する**<br>`@capacitor-community/sqlite@9.0.0` | `CapacitorSQLite.query({database:'main',readonly:false,statement:'SELECT 1 AS n',values:[]})`<br>`createConnection`、`open` の順に呼び出します。`query` の結果は `values` に入ります。 | jeep-sqlite、sql.js、WebAssembly とデータの永続化の設定が必要です。IndexedDB には自動で切り替わりません。 |

### カレンダー・連絡先・他アプリの起動・本人認証

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **予定を追加する**<br>`@capacitor/calendar@2.0.0` | `Calendar.createEventInteractively({title:'Demo',startDate:t,endDate:t+600000})`<br>`t` はミリ秒単位のタイムスタンプです。システムの編集画面でユーザーに予定を確認してもらいます。 | カレンダーに読み込める ICS ファイルを用意します。 |
| **連絡先を選ぶ**<br>`@capacitor/contacts@2.0.1` | `Contacts.pickContact()`<br>選択した連絡先の氏名など、取得できた項目を確認します。 | 氏名や電話番号を手入力できるようにします。 |
| **リンクや他のアプリを開く**<br>`@capacitor/app-launcher@9.0.3` | `AppLauncher.openUrl({url:'https://www.apple.com/'})`<br>`completed` を確認します。`file`、`data`、`javascript` スキームは使えません。 | ポップアップがブロックされる場合があります。ウインドウが開いても、アプリがインストールされているかは判断できません。 |
| **生体認証の可否を調べる**<br>`@aparajita/capacitor-biometric-auth@11.0.0` | `BiometricAuthNative.checkBiometry()`<br>`isAvailable` と `reason` を確認します。実際の認証には npm パッケージの `BiometricAuth.authenticate` を使います。 | Web 版の模擬画面では本人確認ができません。別のログイン方法を用意します。 |

### 端末・ネットワーク・アプリの状態

| 用途とパッケージのバージョン | JavaScript での呼び出し方と結果 | ブラウザでの動作と代替方法 |
| --- | --- | --- |
| **端末情報を取得する**<br>`@capacitor/device@9.0.3` | `Device.getInfo()`<br>`model` や `osVersion` などを取得します。 | 取得できない項目もあります。必要な API が利用できるかを直接確認します。 |
| **接続状態を確認する**<br>`@capacitor/network@9.0.3` | `Network.getStatus()`<br>`connected` と `connectionType` を取得します。状態の変化は `networkStatusChange` で受け取れます。 | オンライン表示は目安です。個々の通信が失敗した場合にも対応します。 |
| **アプリの状態を確認する**<br>`@capacitor/app@9.0.3` | `App.getState()`<br>`isActive` を取得します。`appStateChange`、`pause`、`resume` を監視できます。 | ページの表示状態を使います。`getInfo` には対応していません。 |

## プロジェクトごとのデータ管理、権限、利用上の制限

- **Web ページのデータ**　既存の localStorage、IndexedDB、OPFS はそのまま使えます。「iCloud同期」をオンにすると、コードとこの 3 種類のデータが同期されます。Preferences、SQLite、一時的なメディアファイルは同期されません。iOS 16 ではプロジェクトごとにポートが異なりますが、Cookie は共有される場合があります。iOS 17 以降ではプロジェクトごとに独立した WebKit の永続ストレージを使います。
- **プラグインのデータ**　Preferences と SQLite のデータはプロジェクトごとに分かれています。複数のプロジェクトでそれぞれ `main` という名前のデータベースを使用できます。接続時には `encrypted: false` と `mode: 'no-encryption'` を指定します。任意のパスの指定、別のデータベースのアタッチ、鍵の共有には対応していません。通知 ID もプロジェクトごとに管理します。
- **メディアと権限**　現在のプロジェクトで取得した URI を使ってください。画像の表示には `webPath` または `Capacitor.convertFileSrc(uri)` を使えます。一時ファイルのパスは無効になることがあります。Fullsee は必要なときにシステムの許可を求めます。すでに許可されている場合はそのまま利用できます。写真、連絡先、カレンダーの予定はシステムが管理します。録音と音声認識は別々に行い、使い終わったリスナーは解除してください。
- **環境による違い**　`methods` の一覧には iOS で未実装のメソッドも含まれます。Android の通知チャンネルや正確なアラームの設定、FilePicker の権限関連メソッド、`TextToSpeech.openInstall` を前提にしないでください。生体認証のブリッジ名は `BiometricAuthNative` です。認証にはパッケージの公開 API を使います。ファイル選択機能でファイルシステム全体にアクセスすることはできません。全画面表示、画面の向き、キーボードは Fullsee が管理します。ウィジェットを追加する機能は提供していません。

[Capacitor プラグイン](https://capacitorjs.com/docs/plugins) · [JavaScript で実行環境を判定する](https://capacitorjs.com/docs/basics/utilities)
