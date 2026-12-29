[English](./fullsee-capacitor.md) · [简体中文](./fullsee-capacitor.zh.md) · 日本語

# Fullsee 内蔵 Capacitor プラグイン一覧と JavaScript の使い方

[Fullsee トップ](./fullsee-readme.ja.md) · [AI からの操作と API](./fullsee-api.ja.md) · [Fullsee Skill](./skills/fullsee/SKILL.ja.md)

HTML で作ったポスターを「写真」に保存したり、単語帳を読み上げたり、レシートをスキャンして文字を読み取り PDF に出力したりできます。**Fullsee はローカルの Web Demo 用に Capacitor iOS 9.2.1 を内蔵し、公式・コミュニティの 25 の機能に対応しています。** 内訳はネイティブプラグイン 24 個と、JavaScript イベントを使う Motion です。以下はこのランタイムの一覧です。別のバージョンでは端末の対応状況を確認してください。

## 使い方

- **単一の HTML**　ファイルを取り込み、起動ページと同一オリジンのメイン文書から `window.Capacitor.Plugins` を呼び出します。npm、Vue、React、Ionic、Xcode や AI との接続は不要です。
- **既存の Capacitor・フロントエンドプロジェクト**　必要な npm パッケージを読み込み、パソコンでビルドします。`index.html` と素材を含む静的ファイルを zip にして取り込みます。Swift コード、ネイティブ設定、追加のネイティブプラグインは zip からインストールできません。
- **パソコンの AI**　ペアリング後に `GET /v1/capabilities` で `localRuntime`、`capacitor`、`plugins` を取得し、各項目の `name`、`methods`、`call`、`result`、`browser` を確認します。`GET /v1/runtime` で現在のページが `kind=local` かを確認します。AI は Fullsee API で転送やデバッグを行い、ページの JavaScript がプラグインを呼び出します。
- **利用条件**　iOS / iPadOS 16 以降のローカル Demo が対象です。URL のプレビュー、LAN 内の開発サーバー、iOS 15 では Web API を使います。別オリジンへの移動後や iframe 内ではブリッジを前提にしないでください。

## ブラウザでは自動で切り替わりますか？

単一の HTML を Fullsee の外でも使うには、ブラウザ用の処理を自分で用意します。npm でビルドした場合、パッケージに Web 実装があり、Web 環境で必要な条件を満たしたときにその実装が使われます。iOS でプラグインがないと `UNIMPLEMENTED` が返る場合があります。登録済みでも、権限やハードウェアの状態によっては利用できません。各表の右端には Web 版の動作、必要な設定、別途実装する代替手段を記載しています。

## 単一 HTML の例 · 写真に保存するか、ダウンロードする

HTML ファイルとして保存して試せます。環境に応じてボタンの表示が変わり、操作をキャンセルした場合や許可しなかった場合も画像が残ります。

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
      result.textContent = 'ダウンロードを要求しました。画像の長押しもできます。'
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

## 目的別に探す 25 の機能

表の呼び出し例では `await window.Capacitor.Plugins.` を省略しています。プラグインとメソッドの有無を確認し、引数を置き換えてください。`image.uri` は撮影または選択した画像、`t` は `Date.now()` などの時刻、`handler` はイベント処理関数です。各パッケージ名の末尾にバージョンを記載しています。

### カメラ・写真・文字認識・スキャン

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **撮影・写真の選択**<br>`@capacitor/camera@9.0.2` | `Camera.takePhoto({})`<br>表示には webPath、別のプラグインには uri を使用。写真の選択は chooseFromGallery。 | ファイル入力または PWA Elements を使用。動画撮影や編集は別途対応します。 |
| **写真に保存**<br>`@capgo/capacitor-media-saver@9.0.3` | `MediaSaver.savePhoto({path:image.uri})`<br>画像 URI または PNG のデータ URL を渡して完了を待ちます。動画は saveVideo。 | ダウンロードに切り替わります。「写真」への保存は確認できないので長押し用の画像も残します。 |
| **写真の文字認識**<br>`@capgo/capacitor-ocr@9.0.3` | `Ocr.recognizeText({path:image.uri})`<br>isSupported を確認し、同じプロジェクトの画像 URI を渡して text を取得します。 | Web 版は未対応。貼り付けと手入力を用意します。 |
| **QR コードの読み取り**<br>`@capacitor/barcode-scanner@4.1.0` | `CapacitorBarcodeScanner.scanBarcode({hint:0})`<br>QR は hint を 0 に指定。ScanResult を参照します。 | html5-qrcode、スタイル、カメラの設定が必要。手入力にも対応します。 |
| **書類をスキャン**<br>`@capgo/capacitor-document-scanner@9.0.1` | `DocumentScanner.scanDocument({})`<br>status を確認してから scannedImages を読み、キャンセルも処理します。 | 写真撮影や画像アップロードを用意します。 |

### ファイル・PDF・共有・クリップボード

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **ファイルの選択**<br>`@capawesome/capacitor-file-picker@9.0.0` | `FilePicker.pickFiles({limit:1,readData:false})`<br>files と各 name を参照。readData は小さなファイルだけに使います。 | ファイル入力を使用。フォルダ選択や形式変換には違いがあります。 |
| **PDF 作成**<br>`@capgo/capacitor-pdf-generator@9.0.3` | `PdfGenerator.fromData({data:'<p>Fullsee</p>',type:'share',fileName:'demo.pdf'})`<br>共有後は completed を確認。内容の取得は type に base64 を指定します。 | 印刷用 CSS と window.print() を使うか、PDF を生成してダウンロードします。 |
| **共有**<br>`@capacitor/share@9.0.3` | `Share.share({text:'Hello'})`<br>canShare で確認後、share の結果を確認します。 | Web Share が必要。Web 版は files を無視するため navigator.canShare({files}) で別途確認します。 |
| **文字をコピー**<br>`@capacitor/clipboard@9.0.3` | `Clipboard.write({string:'Hello'})`<br>write の完了を待ちます。読み取りは read。 | navigator.clipboard と権限やユーザー操作が必要。選択できる文字も残します。 |

### 読み上げ・音声認識・録音

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **読み上げ**<br>`@capacitor-community/text-to-speech@9.0.1` | `TextToSpeech.speak({text:'こんにちは',lang:'ja-JP'})`<br>speak で開始、stop で停止。 | speechSynthesis が必要。音声は環境によって異なります。本文も表示します。 |
| **音声入力**<br>`@capacitor-community/speech-recognition@9.0.0` | `SpeechRecognition.start({language:'ja-JP',maxResults:1,partialResults:false})`<br>available と権限を確認し、matches から候補を取得します。 | ブラウザの音声認識に別途対応し、文字でも入力できるようにします。 |
| **録音**<br>`@capgo/capacitor-audio-recorder@9.0.2` | `CapacitorAudioRecorder.stopRecording()`<br>許可後に startRecording({}) を呼び、停止後に uri を取得します。 | getUserMedia と MediaRecorder が必要。Blob を再生できます。 |

### 触覚フィードバック・通知・位置情報・モーション

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **タップ時の振動**<br>`@capacitor/haptics@9.0.0` | `Haptics.impact({style:'LIGHT'})`<br>処理の完了を待ち、振動は実機で確認します。 | 振動対応が必要。見た目でも操作結果を伝えます。 |
| **リマインダー**<br>`@capacitor/local-notifications@9.0.1` | `LocalNotifications.requestPermissions()`<br>display の許可を確認してから schedule を実行。ID はプロジェクトごとに管理します。 | ページを閉じるとタイマーが止まる場合があります。予定ファイルも用意します。 |
| **位置の取得**<br>`@capacitor/geolocation@9.0.1` | `Geolocation.getCurrentPosition({timeout:15000})`<br>coords.latitude と coords.longitude を参照。追跡終了時は clearWatch。 | セキュアコンテキストと許可が必要。住所の手入力にも対応します。 |
| **加速度の検出**<br>`@capacitor/motion@9.0.3` | `Motion.addListener('accel',handler)`<br>handler でイベントを受信。終了時にリスナーの remove() を呼びます。 | どちらも JS イベントを使用。iOS ではタップ時にセンサーの許可が必要な場合があります。 |

### 設定・ローカルデータベース

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **設定を保存**<br>`@capacitor/preferences@9.0.3` | `Preferences.get({key:'settings'})`<br>set で文字列を保存。get の value は文字列または null。 | 接頭辞付きの localStorage を使用。端末のデータは自動移行されません。 |
| **データを検索**<br>`@capacitor-community/sqlite@9.0.0` | `CapacitorSQLite.query({database:'main',readonly:false,statement:'SELECT 1 AS n',values:[]})`<br>createConnection、open の順に実行。query の values に結果が入ります。 | jeep-sqlite、sql.js、WASM と保存処理の設定が必要。IndexedDB への自動変換はありません。 |

### カレンダー・連絡先・他アプリの起動・本人認証

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **予定を追加**<br>`@capacitor/calendar@2.0.0` | `Calendar.createEventInteractively({title:'Demo',startDate:t,endDate:t+600000})`<br>t はミリ秒。システム画面でユーザーに確認してもらいます。 | 読み込み用の ICS ファイルを用意します。 |
| **連絡先を選択**<br>`@capacitor/contacts@2.0.1` | `Contacts.pickContact()`<br>選択した連絡先の名前など、取得できた項目を確認します。 | 名前と電話番号の手入力を用意します。 |
| **リンクやアプリを開く**<br>`@capacitor/app-launcher@9.0.3` | `AppLauncher.openUrl({url:'https://www.apple.com/'})`<br>completed を確認。file、data、javascript スキームは使用できません。 | ポップアップが制限される場合があります。アプリの有無は確認できません。 |
| **生体認証**<br>`@aparajita/capacitor-biometric-auth@11.0.0` | `BiometricAuthNative.checkBiometry()`<br>isAvailable と reason を確認。認証には npm 版の BiometricAuth.authenticate を使います。 | Web 版の模擬画面では本人確認できません。適切なログイン手段を用意します。 |

### 端末・ネットワーク・アプリの状態

| 用途とパッケージ | JavaScript 呼び出しと結果 | ブラウザの動作・代替手段 |
| --- | --- | --- |
| **端末情報**<br>`@capacitor/device@9.0.3` | `Device.getInfo()`<br>model、osVersion などを参照します。 | 一部の情報は取得できません。必要な機能を直接検出します。 |
| **接続状態**<br>`@capacitor/network@9.0.3` | `Network.getStatus()`<br>connected と connectionType を取得。networkStatusChange を監視できます。 | オンライン表示は目安です。実際の通信エラーも処理します。 |
| **アプリの状態**<br>`@capacitor/app@9.0.3` | `App.getState()`<br>isActive を取得。appStateChange、pause、resume を監視できます。 | ページの表示状態を使用。getInfo は未対応です。 |

## データの保存範囲・権限・制限

- **Web データ**　既存の localStorage、IndexedDB、OPFS を継続して使えます。Fullsee の iCloud プロジェクト同期を有効にすると、コードとこの 3 種類の Web データが対象になります。Preferences、SQLite、一時メディアは対象外です。iOS 16 ではプロジェクトごとにポートが異なりますが、Cookie を共有する場合があります。iOS 17 以降は WebKit の永続ストレージがプロジェクトごとに分かれます。
- **プラグインのデータ**　Preferences と SQLite はプロジェクトごとに独立しています。それぞれ `main` というデータベース名を使用でき、接続には `encrypted: false`、`mode: 'no-encryption'` を指定します。任意のパス、別のデータベースの接続、共有鍵は使えません。通知 ID もプロジェクトごとに管理します。
- **メディアと権限**　現在のプロジェクトで取得した URI を渡します。表示には `webPath` または `Capacitor.convertFileSrc(uri)` を使用します。一時パスは失効する場合があります。Fullsee が必要に応じてシステムに権限を要求し、有効な許可を再利用します。写真、連絡先、予定はシステムが管理します。録音と音声認識は別々に使用し、終了後はリスナーを解除します。
- **環境による違い**　`methods` はエクスポート名の一覧です。iOS で未実装の項目もあります。Android 用の通知チャンネル、正確なアラームの設定、FilePicker の権限メソッド、TextToSpeech.openInstall には依存しないでください。生体認証のブリッジ名は BiometricAuthNative です。認証にはパッケージの公開 API を使います。ファイル選択では任意のパスにアクセスできません。全画面表示、画面の向き、キーボードは Fullsee が管理します。ウィジェットのインストールには対応していません。

[Capacitor プラグイン](https://capacitorjs.com/docs/plugins) · [JavaScript の実行環境を判定する](https://capacitorjs.com/docs/basics/utilities)
