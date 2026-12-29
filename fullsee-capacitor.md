English · [简体中文](./fullsee-capacitor.zh.md) · [日本語](./fullsee-capacitor.ja.md)

# Fullsee’s built-in Capacitor plugins and JavaScript examples

[Fullsee home](./README.md) · [Fullsee API for coding agents](./fullsee-api.md) · [Fullsee Skill](./skills/fullsee/SKILL.md)

On iOS and iPadOS 16 or later, a local web demo in Fullsee can use JavaScript to access native features on iPhone and iPad. Even a single HTML file can save a poster to Photos, read a flashcard aloud, or export a practice log as a PDF.

This guide covers the 25 capabilities available in **Fullsee’s built-in Capacitor 9.2.1 runtime**. They include 24 native plugins and Motion, which uses JavaScript events. Check the list returned by the device to see what its version of Fullsee supports.

## How to use plugins in an HTML file or a front-end project

- **Single HTML file** — Import the file into Fullsee and call `window.Capacitor.Plugins` from the main page, on the same origin as the entry URL. You can do this without npm, Vue, React, Ionic, Xcode, or a connected AI assistant.
- **Existing Capacitor or front-end project** — Import the npm packages you need from the tables below. Build on your computer, zip the static output including `index.html` and its assets, and import the zip. Fullsee runs the web build. The zip can’t install Swift code, additional native plugins, or native project settings.
- **Coding agent on a computer** — After pairing, call `GET /v1/capabilities` and check `localRuntime`, `capacitor`, and `plugins`. Review each plugin’s `name`, `methods`, `call`, `result`, and `browser` fields. Use `GET /v1/runtime` to confirm `kind=local`. The agent uses the Fullsee API to deploy and debug the project. JavaScript on the page calls the plugins.
- **Where plugins are available** — Use a local demo on iOS or iPadOS 16 or later. URL previews, including development servers on your local network, and devices running iOS 15 use web APIs. Don’t rely on the native bridge inside an iframe or after navigating to another origin.

## Will my page still work in a regular browser?

Yes, if you provide a browser alternative for each native feature. For example, a poster maker can save directly to Photos in Fullsee and offer an image download in a browser.

If a single HTML file calls `window.Capacitor.Plugins` directly, check for the plugin and write the browser fallback yourself. With an npm package, the browser can switch automatically to the plugin’s web implementation only if the package includes one and the browser meets its requirements. A call to a missing plugin on the device may return `UNIMPLEMENTED`. The last column of each table explains what works in a browser and what you’ll need to implement.

## Single-file HTML example · Save to Photos or download an image

Save the example as an HTML file and open it. The button changes to match the available action. The image stays visible if the user cancels or denies access.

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

## All 25 features by task

The examples below omit `await window.Capacitor.Plugins.` for brevity. Check that the plugin and method are available, as in the example above, and supply your own arguments. Use the URI of a photo you took or selected for `image.uri`, a timestamp such as `Date.now()` for `t`, and an event callback for `handler`. The version follows each package name.

### Camera, Photos, OCR, and scanning

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Take or pick a photo**<br>`@capacitor/camera@9.0.2` | `Camera.takePhoto({})`<br>Use `webPath` to display the photo or pass `uri` to another plugin. Use `chooseFromGallery` to pick an existing image. | Use a file input or PWA Elements. Video capture and editing need separate handling. |
| **Save to Photos**<br>`@capgo/capacitor-media-saver@9.0.3` | `MediaSaver.savePhoto({path:image.uri})`<br>Pass an image URI or PNG data URL and wait for the save to finish. Use `saveVideo` for videos. | The web plugin downloads the file. It can’t confirm a save to Photos. Keep the image visible so the user can press and hold it. |
| **Extract text from an image**<br>`@capgo/capacitor-ocr@9.0.3` | `Ocr.recognizeText({path:image.uri})`<br>Check `isSupported`, pass an image URI from this project, and read `text`. | The web plugin reports that OCR is unavailable. Let users paste or type the text. |
| **Scan a QR code**<br>`@capacitor/barcode-scanner@4.1.0` | `CapacitorBarcodeScanner.scanBarcode({hint:0})`<br>Set `hint` to 0 for QR codes. Read `ScanResult`. | Set up html5-qrcode, styling, and camera access. Offer manual entry. |
| **Scan paper documents**<br>`@capgo/capacitor-document-scanner@9.0.1` | `DocumentScanner.scanDocument({})`<br>Check `status` for cancellation before reading `scannedImages`. | Let users take a photo or upload an image. |

### Files, PDFs, sharing, and the clipboard

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Pick a file**<br>`@capawesome/capacitor-file-picker@9.0.0` | `FilePicker.pickFiles({limit:1,readData:false})`<br>Read the `name` of each entry in `files`. Enable `readData` only for small files. | Uses a file input. Folder selection and file conversion work differently. |
| **Generate a PDF**<br>`@capgo/capacitor-pdf-generator@9.0.3` | `PdfGenerator.fromData({data:'<p>Fullsee</p>',type:'share',fileName:'demo.pdf'})`<br>Check `completed` after sharing. Set `type` to `base64` to get the PDF data. | Provide print styles and call `window.print()`, or generate a PDF for download. |
| **Open the share sheet**<br>`@capacitor/share@9.0.3` | `Share.share({text:'Hello'})`<br>Check `canShare` first, then call `share` and check the result. | Requires the Web Share API. The web plugin ignores `files`. Check `navigator.canShare({files})` separately for file sharing. |
| **Copy text**<br>`@capacitor/clipboard@9.0.3` | `Clipboard.write({string:'Hello'})`<br>Wait for `write` to finish. Use `read` to paste. | Access to `navigator.clipboard` may require permission or a user action. Keep the text selectable. |

### Speech, dictation, and recording

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Read text aloud**<br>`@capacitor-community/text-to-speech@9.0.1` | `TextToSpeech.speak({text:'Hello',lang:'en-US'})`<br>Call `speak` to start reading and `stop` to interrupt. | Requires `speechSynthesis`. Voices vary by browser. Keep the text visible. |
| **Dictate text**<br>`@capacitor-community/speech-recognition@9.0.0` | `SpeechRecognition.start({language:'en-US',maxResults:1,partialResults:false})`<br>Check `available` and request permission before starting. Read the alternatives from `matches`. | Check for browser speech recognition separately and keep keyboard input available. |
| **Record audio**<br>`@capgo/capacitor-audio-recorder@9.0.2` | `CapacitorAudioRecorder.stopRecording()`<br>After the user grants permission, call `startRecording({})`. Read `uri` after stopping. | Requires `getUserMedia` and `MediaRecorder`. You can play back the resulting Blob. |

### Haptics, notifications, location, and motion

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Give haptic feedback**<br>`@capacitor/haptics@9.0.0` | `Haptics.impact({style:'LIGHT'})`<br>Wait for the call to finish and test how the tap feels on the device. | Requires vibration support. Give visual feedback as well. |
| **Schedule reminders**<br>`@capacitor/local-notifications@9.0.1` | `LocalNotifications.requestPermissions()`<br>Check the `display` permission before calling `schedule`. Manage IDs within each project. | Timers can stop when the page closes. Offer a calendar file instead. |
| **Get the current location**<br>`@capacitor/geolocation@9.0.1` | `Geolocation.getCurrentPosition({timeout:15000})`<br>Read `coords.latitude` and `coords.longitude`. For continuous updates, call `clearWatch` when finished. | Requires a secure context and permission. Let users enter an address manually. |
| **Detect acceleration**<br>`@capacitor/motion@9.0.3` | `Motion.addListener('accel',handler)`<br>Receive events in `handler`. Call `remove()` on the listener handle when done. | Both platforms use JavaScript events. On iOS, you may need to request sensor access in response to a tap. |

### Settings and local databases

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Save settings**<br>`@capacitor/preferences@9.0.3` | `Preferences.get({key:'settings'})`<br>Write strings with `set`. Read the `value` returned by `get`, which may be `null`. | The web plugin uses prefixed keys in localStorage. Native data doesn’t transfer automatically. |
| **Query a database**<br>`@capacitor-community/sqlite@9.0.0` | `CapacitorSQLite.query({database:'main',readonly:false,statement:'SELECT 1 AS n',values:[]})`<br>Call `createConnection`, then `open`. Read the rows from `values`. | Set up jeep-sqlite, sql.js, WebAssembly, and persistence. There’s no automatic conversion to IndexedDB. |

### Calendar, contacts, app links, and authentication

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Add a calendar event**<br>`@capacitor/calendar@2.0.0` | `Calendar.createEventInteractively({title:'Demo',startDate:t,endDate:t+600000})`<br>Supply `t` in milliseconds. Let the user confirm the event in the system editor. | Offer an ICS file to import. |
| **Pick a contact**<br>`@capacitor/contacts@2.0.1` | `Contacts.pickContact()`<br>Check which contact the user selected and which name fields are available. | Let users enter a name and phone number manually. |
| **Open a link or another app**<br>`@capacitor/app-launcher@9.0.3` | `AppLauncher.openUrl({url:'https://www.apple.com/'})`<br>Check `completed`. Fullsee blocks the `file`, `data`, and `javascript` schemes. | Browsers may block pop-ups. Opening a window doesn’t tell you whether the app is installed. |
| **Check biometric availability**<br>`@aparajita/capacitor-biometric-auth@11.0.0` | `BiometricAuthNative.checkBiometry()`<br>Read `isAvailable` and `reason`. Use `BiometricAuth.authenticate` from the npm package to authenticate. | A simulated browser prompt can’t verify identity. Offer another sign-in method. |

### Device, connectivity, and app state

| Task and package version | JavaScript call and result | Browser behavior or fallback |
| --- | --- | --- |
| **Get device details**<br>`@capacitor/device@9.0.3` | `Device.getInfo()`<br>Read fields such as `model` and `osVersion`. | Some fields are unavailable. Test directly for the API you need. |
| **Check connectivity**<br>`@capacitor/network@9.0.3` | `Network.getStatus()`<br>Read `connected` and `connectionType`. Listen for `networkStatusChange`. | Online status is only a hint. Handle request failures as they occur. |
| **Track app state**<br>`@capacitor/app@9.0.3` | `App.getState()`<br>Read `isActive`. Listen for `appStateChange`, `pause`, and `resume`. | Uses page visibility. The web plugin doesn’t support `getInfo`. |

## Project data, permissions, and limits

- **Web data** — Keep using localStorage, IndexedDB, and OPFS. When enabled, iCloud Sync covers the project’s code and these three web stores. It excludes Preferences, SQLite, and temporary media. On iOS 16, local projects use separate ports but may share cookies. On iOS 17 and later, each project has its own persistent WebKit data store.
- **Plugin data** — Each project has its own Preferences and SQLite data. Two projects can each have a database named `main`. Connect with `encrypted: false` and `mode: 'no-encryption'`. Fullsee doesn’t support arbitrary paths, attaching other databases, or shared keys. Notification IDs are also scoped to the project.
- **Media and permissions** — Use URIs returned for the current project. Display images with `webPath` or `Capacitor.convertFileSrc(uri)`. Temporary paths can expire. Fullsee requests system permissions as needed and reuses existing grants while they’re valid. The system manages photos, contacts, and calendar entries. Run audio recording and speech recognition separately, and remove listeners when you’re done.
- **Platform differences** — The `methods` list includes exported methods that have no iOS implementation. Avoid Android notification channels, exact alarm settings, FilePicker permission methods, and `TextToSpeech.openInstall`. The biometric bridge is named `BiometricAuthNative`. Use the package’s public API to authenticate. The file picker doesn’t grant general access to the file system. Fullsee manages full-screen display, orientation, and the keyboard. It doesn’t expose a way to install widgets.

[Capacitor plugins](https://capacitorjs.com/docs/plugins) · [Detect the platform in JavaScript](https://capacitorjs.com/docs/basics/utilities)
