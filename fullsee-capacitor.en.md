[简体中文](./fullsee-capacitor.md) · English · [日本語](./fullsee-capacitor.ja.md)

# Fullsee built-in Capacitor plugins and JavaScript examples

[Fullsee home](./README.en.md) · [Agent operations and API](./fullsee-api-for-agent.en.md) · [Fullsee Skill](./fullsee-skill.en.md)

Save a poster to Photos, read a flashcard aloud, or scan a receipt, recognize its text and export a PDF. **Fullsee’s local Web Demo runtime includes Capacitor iOS 9.2.1 and 25 capabilities from the official and community ecosystem.** There are 24 native plugins and Motion, implemented with JavaScript events. This page covers that runtime. Check the device catalog for other versions.

## How to use the plugins

- **Single HTML file**　Import the file and call `window.Capacitor.Plugins` in the main document on the entry page’s origin. You can do this without npm, Vue, React, Ionic, Xcode or a connected agent.
- **Existing Capacitor or frontend project**　Import the relevant npm packages, build on your computer and zip the static output with `index.html` and its assets. Fullsee runs the web build. A zip cannot install Swift code, native configuration or additional native plugins.
- **Desktop agent**　After pairing, use `GET /v1/capabilities` to inspect `localRuntime`, `capacitor` and `plugins`. Check each entry’s `name`, `methods`, `call`, `result` and `browser`. Confirm `kind=local` via `GET /v1/runtime`. The agent deploys and debugs through the Fullsee API. JavaScript on the page calls native plugins.
- **Availability**　Use a local Demo on iOS or iPadOS 16 or later. URLs, LAN development servers and iOS 15 use web APIs. Do not rely on bridge access in iframes or after cross-origin navigation.

## Do plugins fall back automatically in a browser?

A standalone HTML file needs an explicit browser path outside Fullsee. With an npm build, a plugin’s web implementation runs only on the web platform when the package includes it and its requirements are met. A missing iOS plugin may return `UNIMPLEMENTED`. Registration cannot guarantee permissions, hardware support or success. Each table identifies web behavior, extra setup or a fallback to implement.

## Single HTML example · Save to Photos or download

Save the example as an HTML file. The button adapts to the environment and the image stays visible if the user cancels or denies access.

```html
<!doctype html>
<html lang="en-US">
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
button.textContent = saver?.savePhoto ? 'Save to Photos' : 'Download image'
button.onclick = async () => {
  button.disabled = true
  result.textContent = ''
  try {
    if (saver?.savePhoto) {
      await saver.savePhoto({ path })
      result.textContent = 'Saved to Photos'
    } else {
      const a = document.createElement('a')
      a.download = 'Fullsee.png'
      a.href = path
      a.click()
      result.textContent = 'Download requested. You can also press and hold the image.'
    }
  } catch (error) {
    result.textContent = error?.message || 'Image was not saved. Check permissions or retry.'
  } finally {
    button.disabled = false
  }
}
</script>
</html>
```

## Find all 25 capabilities by task

Method examples omit `await window.Capacitor.Plugins.`. Check the plugin and method first and substitute your own inputs. Use an image from the camera or picker for `image.uri`, `Date.now()` for `t` and an event callback for `handler`. Package names include their versions.

### Camera, Photos, OCR and scanning

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Take or pick a photo**<br>`@capacitor/camera@9.0.2` | `Camera.takePhoto({})`<br>Use webPath for display or uri for another plugin. Pick with chooseFromGallery. | Use a file input or PWA Elements. Provide separate video and editing support. |
| **Save to Photos**<br>`@capgo/capacitor-media-saver@9.0.3` | `MediaSaver.savePhoto({path:image.uri})`<br>Pass an image URI or PNG data URL. Await the write. Use saveVideo for video. | Falls back to a download. Offer the original image for a long press. A download does not confirm a Photos entry. |
| **Recognize photo text**<br>`@capgo/capacitor-ocr@9.0.3` | `Ocr.recognizeText({path:image.uri})`<br>Check isSupported first. Pass a project image URI and read text. | The web package reports unsupported. Allow paste or manual input. |
| **Read QR codes**<br>`@capacitor/barcode-scanner@4.1.0` | `CapacitorBarcodeScanner.scanBarcode({hint:0})`<br>Use hint 0 for QR. Read ScanResult. | Configure html5-qrcode, styles and camera access. Allow manual entry. |
| **Scan paper documents**<br>`@capgo/capacitor-document-scanner@9.0.1` | `DocumentScanner.scanDocument({})`<br>Check status before reading scannedImages. Handle cancellation. | Allow photo capture or an image upload. |

### Files, PDFs, sharing and the clipboard

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Pick a file**<br>`@capawesome/capacitor-file-picker@9.0.0` | `FilePicker.pickFiles({limit:1,readData:false})`<br>Read files and each name. Use readData only for small files. | Uses a file input. Directory support and conversion differ. |
| **Generate a PDF**<br>`@capgo/capacitor-pdf-generator@9.0.3` | `PdfGenerator.fromData({data:'<p>Fullsee</p>',type:'share',fileName:'demo.pdf'})`<br>Check completed after sharing. Request type base64 for the content. | Supply print styles with window.print() or generate a downloadable PDF. |
| **Share content**<br>`@capacitor/share@9.0.3` | `Share.share({text:'Hello'})`<br>Check canShare first. Confirm the actual share outcome. | Requires Web Share. The web package ignores files. Test navigator.canShare({files}) separately. |
| **Copy text**<br>`@capacitor/clipboard@9.0.3` | `Clipboard.write({string:'Hello'})`<br>Await write. Use read to paste. | Requires navigator.clipboard and suitable permissions or user action. Keep text selectable. |

### Speech, dictation and recording

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Read aloud**<br>`@capacitor-community/text-to-speech@9.0.1` | `TextToSpeech.speak({text:'Hello',lang:'en-US'})`<br>Speak with speak and interrupt with stop. | Requires speechSynthesis. Voices vary. Keep the text visible. |
| **Dictate text**<br>`@capacitor-community/speech-recognition@9.0.0` | `SpeechRecognition.start({language:'en-US',maxResults:1,partialResults:false})`<br>Check available and request permission before start. Read alternatives from matches. | Detect browser speech recognition separately. Keep keyboard input. |
| **Record audio**<br>`@capgo/capacitor-audio-recorder@9.0.2` | `CapacitorAudioRecorder.stopRecording()`<br>After permission, run startRecording({}). Read uri after stopping. | Requires getUserMedia and MediaRecorder. Play the resulting Blob. |

### Haptics, notifications, location and motion

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Tap feedback**<br>`@capacitor/haptics@9.0.0` | `Haptics.impact({style:'LIGHT'})`<br>Wait for completion. Verify the sensation on hardware. | Requires vibration support. Keep visual feedback. |
| **Schedule reminders**<br>`@capacitor/local-notifications@9.0.1` | `LocalNotifications.requestPermissions()`<br>Check display permission before schedule. Use IDs within this project. | Web timers may stop when the page closes. Offer a calendar file. |
| **Find a location**<br>`@capacitor/geolocation@9.0.1` | `Geolocation.getCurrentPosition({timeout:15000})`<br>Read coords.latitude and coords.longitude. End a continuous watch with clearWatch. | Requires a secure context and permission. Allow typed addresses. |
| **Sense acceleration**<br>`@capacitor/motion@9.0.3` | `Motion.addListener('accel',handler)`<br>Provide an event handler. Call remove() on the listener handle when finished. | JavaScript events on both platforms. iOS may require a tap to request sensor access. |

### Settings and local databases

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Store settings**<br>`@capacitor/preferences@9.0.3` | `Preferences.get({key:'settings'})`<br>Write strings with set. Read value or null from get. | Uses prefixed localStorage on the web. Native data stays separate. |
| **Query records**<br>`@capacitor-community/sqlite@9.0.0` | `CapacitorSQLite.query({database:'main',readonly:false,statement:'SELECT 1 AS n',values:[]})`<br>Call createConnection and open first. Read rows from values. | Configure jeep-sqlite, sql.js, WASM and persistence. No automatic conversion to IndexedDB. |

### Calendar, contacts, opening other apps and authentication

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Add a calendar event**<br>`@capacitor/calendar@2.0.0` | `Calendar.createEventInteractively({title:'Demo',startDate:t,endDate:t+600000})`<br>Use milliseconds for t. Let the user confirm in the system editor. | Offer an ICS file for import. |
| **Pick a contact**<br>`@capacitor/contacts@2.0.1` | `Contacts.pickContact()`<br>Check the selected contact and available name fields. | Allow manual entry of name and phone. |
| **Open a link or app**<br>`@capacitor/app-launcher@9.0.3` | `AppLauncher.openUrl({url:'https://www.apple.com/'})`<br>Check completed. The file, data and javascript schemes are blocked. | Pop-ups can be blocked. Opening a window does not prove an app is installed. |
| **Check biometrics**<br>`@aparajita/capacitor-biometric-auth@11.0.0` | `BiometricAuthNative.checkBiometry()`<br>Read isAvailable and reason. Use BiometricAuth.authenticate from the npm package for authentication. | A simulated web prompt cannot authenticate anyone. Provide a suitable sign-in flow. |

### Device, connectivity and app state

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Read device details**<br>`@capacitor/device@9.0.3` | `Device.getInfo()`<br>Read model and osVersion where available. | Some fields are missing. Test each required feature directly. |
| **Check connectivity**<br>`@capacitor/network@9.0.3` | `Network.getStatus()`<br>Read connected and connectionType. Listen for networkStatusChange. | Online status is a hint. Handle request failures directly. |
| **Track app state**<br>`@capacitor/app@9.0.3` | `App.getState()`<br>Read isActive. Listen for appStateChange, pause and resume. | Uses page visibility. getInfo is unavailable. |

## Storage, permissions and limits

- **Web data**　Keep existing localStorage, IndexedDB and OPFS code. Where enabled, Fullsee iCloud project sync covers code and these three web stores. Preferences, SQLite and temporary media stay outside that sync. On iOS 16, local projects use separate ports and can share cookies. On iOS 17 and later each project has a persistent WebKit data store of its own.
- **Plugin data**　Preferences and SQLite are scoped to each project. Each can use a database named `main` with `encrypted: false` and `mode: 'no-encryption'`. Arbitrary paths, attaching other databases and shared keys are unavailable. Notification IDs are project-specific.
- **Media and permissions**　Pass URIs returned for this project. Display images with `webPath` or `Capacitor.convertFileSrc(uri)`. Temporary paths can expire. Fullsee requests system permissions when needed and reuses valid grants. Photos, contacts and calendar entries belong to the system. Use recording and speech recognition separately and remove listeners when finished.
- **Platform differences**　The `methods` list contains exported names, including some cross-platform methods without an iOS implementation. Avoid Android notification channels, exact alarm settings, FilePicker permission methods and TextToSpeech.openInstall. The biometric bridge is BiometricAuthNative. Authenticate with the public package API. File picking gives no general filesystem access. Fullsee manages full screen, orientation and the keyboard. Widget installation is unavailable.

[Capacitor plugins](https://capacitorjs.com/docs/plugins) · [JavaScript platform detection](https://capacitorjs.com/docs/basics/utilities)
