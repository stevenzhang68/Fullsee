[English](./fullsee-capacitor.md) · 简体中文 · [日本語](./fullsee-capacitor.ja.md)

# Fullsee 内置 Capacitor 插件清单与 JavaScript 用法

[Fullsee 首页](./fullsee-readme.zh.md) · [AI 操作与 API](./fullsee-api.zh.md) · [Fullsee Skill](./skills/fullsee/SKILL.zh.md)

在 iOS / iPadOS 16 及以上，Fullsee 的本地 Web Demo 可以用 JavaScript 调用 iPhone 和 iPad 的原生功能。单个 HTML 文件就能把生成的海报保存到相册、朗读单词卡，或把练习记录导出为 PDF。

本页介绍 **Fullsee 内置的 Capacitor 9.2.1 运行时**所提供的 25 项能力，包括 24 个原生插件和通过 JavaScript 事件实现的 Motion。不同版本的可用能力以设备返回的清单为准。

## 如何在本地 HTML 或前端项目中调用插件

- **单个 HTML**　导入手机，在入口同源的主页面用 `window.Capacitor.Plugins` 调用。无需安装 npm、Vue、React、Ionic 或 Xcode，也无需先连接 AI。
- **已有 Capacitor 或前端工程**　按需导入下表对应的 npm 包，在电脑构建，把含 `index.html` 和资源的静态目录打成 zip 导入。Fullsee 运行构建产物。项目附带的 Swift 代码、其他原生插件及原生工程配置不会随 zip 安装。
- **电脑端 AI**　配对后用 `GET /v1/capabilities` 查 `localRuntime`、`capacitor` 和 `plugins`，逐项看 `name`、`methods`、`call`、`result`、`browser`。用 `GET /v1/runtime` 确认当前页面是 `kind=local`。电脑端通过 Fullsee API 部署和调试，原生插件由网页 JavaScript 调用。
- **哪些地方能用**　运行时要求 iOS / iPadOS 16 及以上的本地 Demo。普通网址、局域网开发服务和 iOS 15 使用网页能力。不要依赖跨域跳转页或 iframe 获取原生接口。

## 离开 Fullsee 后，网页还能在普通浏览器里运行吗？

可以，前提是网页为需要原生能力的操作保留了浏览器用法。例如，同一个海报生成器在 Fullsee 里可以保存到相册，放到普通浏览器里可以下载图片。

单个 HTML 直接调用 `window.Capacitor.Plugins` 时，需要自己检测插件并编写浏览器分支。通过 npm 引入插件时，只有插件提供 Web 实现且浏览器满足相应条件，才能自动使用该实现。设备缺少插件时，调用可能返回 `UNIMPLEMENTED`。下方各表的最后一列说明每项能力在浏览器里如何实现。

## 单个 HTML 示例 · 保存到相册或下载图片

保存为 HTML 即可运行。按钮按环境显示，系统拒绝或用户取消时保留原图。

```html
<!doctype html>
<html lang="zh-CN">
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
button.textContent = saver?.savePhoto ? '保存到相册' : '下载图片'
button.onclick = async () => {
  button.disabled = true
  result.textContent = ''
  try {
    if (saver?.savePhoto) {
      await saver.savePhoto({ path })
      result.textContent = '已保存到相册'
    } else {
      const a = document.createElement('a')
      a.download = 'Fullsee.png'
      a.href = path
      a.click()
      result.textContent = '已请求下载，也可以长按上方图片'
    }
  } catch (error) {
    result.textContent = error?.message || '没有保存，请检查权限或重试'
  } finally {
    button.disabled = false
  }
}
</script>
</html>
```

## 按用途查找 25 项能力

下表的方法写法省略了 `await window.Capacitor.Plugins.`。调用前按示例检查插件与方法，替换示例参数。`image.uri` 来自相机或选图，`t` 可取 `Date.now()`，`handler` 是事件回调。每个包名后标有对应版本。

### 相机、相册、识字与扫描

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **拍照或选图**<br>`@capacitor/camera@9.0.2` | `Camera.takePhoto({})`<br>takePhoto 返回 webPath 或 uri。选图用 chooseFromGallery。 | 需文件输入或 PWA Elements，录像和编辑另做兼容。 |
| **保存到相册**<br>`@capgo/capacitor-media-saver@9.0.3` | `MediaSaver.savePhoto({path:image.uri})`<br>传图片 URI 或 PNG 数据 URL，等待写入完成。视频用 saveVideo。 | 包内改为下载。不能确认写入相册，可保留原图供长按。 |
| **照片识字**<br>`@capgo/capacitor-ocr@9.0.3` | `Ocr.recognizeText({path:image.uri})`<br>先查 isSupported，再传当前项目图片 URI，读 text。 | Web 包报告不支持，保留粘贴与手动输入。 |
| **识别二维码**<br>`@capacitor/barcode-scanner@4.1.0` | `CapacitorBarcodeScanner.scanBarcode({hint:0})`<br>hint 为 0 时扫描二维码，读取 ScanResult。 | 需配置 html5-qrcode、样式和摄像头，允许手输。 |
| **扫描纸质文档**<br>`@capgo/capacitor-document-scanner@9.0.1` | `DocumentScanner.scanDocument({})`<br>检查 status，再读 scannedImages，区分成功和取消。 | 提供拍照或图片上传。 |

### 文件、PDF、分享与剪贴板

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **选择文件**<br>`@capawesome/capacitor-file-picker@9.0.0` | `FilePicker.pickFiles({limit:1,readData:false})`<br>读取 files 和每个文件的 name。只为小文件打开 readData。 | 使用文件输入，目录选择和格式转换有差异。 |
| **生成 PDF**<br>`@capgo/capacitor-pdf-generator@9.0.3` | `PdfGenerator.fromData({data:'<p>Fullsee</p>',type:'share',fileName:'demo.pdf'})`<br>分享时检查 completed。需要内容时用 type 为 base64 的方式。 | 另写打印样式配合 window.print()，或生成 PDF 下载。 |
| **系统分享**<br>`@capacitor/share@9.0.3` | `Share.share({text:'Hello'})`<br>先查 canShare，再调用 share，核对实际操作结果。 | 需 Web Share。包的 Web 实现忽略 files，另测 navigator.canShare({files})。 |
| **复制文字**<br>`@capacitor/clipboard@9.0.3` | `Clipboard.write({string:'Hello'})`<br>等待 write 完成。读取用 read。 | 依赖 navigator.clipboard、用户操作和权限，保留可选文字。 |

### 朗读、语音识别与录音

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **朗读**<br>`@capacitor-community/text-to-speech@9.0.1` | `TextToSpeech.speak({text:'你好',lang:'zh-CN'})`<br>speak 朗读，stop 停止。 | 需 speechSynthesis，语音可能不同。保留可见文字。 |
| **语音转文字**<br>`@capacitor-community/speech-recognition@9.0.0` | `SpeechRecognition.start({language:'zh-CN',maxResults:1,partialResults:false})`<br>先查 available 并请求权限，再从 matches 取候选。 | 另做兼容，检测浏览器语音识别，保留键盘输入。 |
| **录音**<br>`@capgo/capacitor-audio-recorder@9.0.2` | `CapacitorAudioRecorder.stopRecording()`<br>获准后调用 startRecording({})，停止后读取 uri。 | 需 getUserMedia 和 MediaRecorder，可用 Blob 回放。 |

### 触感、通知、定位与运动传感器

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **轻触反馈**<br>`@capacitor/haptics@9.0.0` | `Haptics.impact({style:'LIGHT'})`<br>等待调用完成，手感需真机确认。 | 需振动支持，保留按钮或动画反馈。 |
| **定时提醒**<br>`@capacitor/local-notifications@9.0.1` | `LocalNotifications.requestPermissions()`<br>检查 display 权限，获准后再 schedule，以项目内编号管理。 | 网页定时器在关页后无法保证提醒，可提供日历文件。 |
| **获取位置**<br>`@capacitor/geolocation@9.0.1` | `Geolocation.getCurrentPosition({timeout:15000})`<br>读取 coords.latitude 和 coords.longitude。连续定位结束后 clearWatch。 | 需要安全上下文与授权，允许手填地址。 |
| **感应加速度**<br>`@capacitor/motion@9.0.3` | `Motion.addListener('accel',handler)`<br>handler 接收事件。结束时调用监听句柄的 remove()。 | 两端均为 JS 事件。iOS 可能要求在点击中申请传感器权限。 |

### 设置与本地数据库

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **保存设置**<br>`@capacitor/preferences@9.0.3` | `Preferences.get({key:'settings'})`<br>用 set 写字符串。get 返回 value 或 null。 | 随包可用，改用带前缀的 localStorage，原生数据不会自动迁移。 |
| **查询结构化数据**<br>`@capacitor-community/sqlite@9.0.0` | `CapacitorSQLite.query({database:'main',readonly:false,statement:'SELECT 1 AS n',values:[]})`<br>先 createConnection 再 open，query 返回 values。 | 需配置 jeep-sqlite、sql.js、WASM 和保存流程。不会自动转为 IndexedDB。 |

### 日历、联系人、打开其他应用与身份验证

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **加入日历**<br>`@capacitor/calendar@2.0.0` | `Calendar.createEventInteractively({title:'Demo',startDate:t,endDate:t+600000})`<br>t 是毫秒时间戳。让用户在系统界面确认事件。 | 另做兼容，提供 ICS 文件导入。 |
| **选择联系人**<br>`@capacitor/contacts@2.0.1` | `Contacts.pickContact()`<br>检查用户选择的联系人及可用姓名字段。 | 提供手填姓名和号码。 |
| **打开链接或其他应用**<br>`@capacitor/app-launcher@9.0.3` | `AppLauncher.openUrl({url:'https://www.apple.com/'})`<br>检查 completed。不能用 file、data、javascript 协议。 | 打开新窗口可能被拦截，无法据此判断应用已安装。 |
| **生物识别**<br>`@aparajita/capacitor-biometric-auth@11.0.0` | `BiometricAuthNative.checkBiometry()`<br>检查 isAvailable 和 reason。认证使用 npm 包的 BiometricAuth.authenticate。 | Web 包的模拟确认不可作为真实认证。保留适当的登录方式。 |

### 设备、网络与应用状态

| 用途与包版本 | JavaScript 调用与结果 | 浏览器行为或替代方式 |
| --- | --- | --- |
| **设备信息**<br>`@capacitor/device@9.0.3` | `Device.getInfo()`<br>读取 model 和 osVersion 等字段。 | 部分信息缺失，判断功能时直接检测对应 API。 |
| **网络状态**<br>`@capacitor/network@9.0.3` | `Network.getStatus()`<br>读取 connected、connectionType，监听 networkStatusChange。 | 在线状态仅供参考，请直接处理接口请求失败。 |
| **页面前后台**<br>`@capacitor/app@9.0.3` | `App.getState()`<br>读取 isActive，监听 appStateChange、pause、resume。 | 依据页面可见性，getInfo 不可用。 |

## 项目数据、权限和使用边界

- **存档**　原有 localStorage、IndexedDB、OPFS 可以继续用。开启 Fullsee 的 iCloud 项目同步时，范围是项目代码与这三类网页数据。Preferences、SQLite 和临时媒体不在其中。iOS 16 的本地项目按端口区分网页存储，Cookie 可能共享。iOS 17 起每个项目有独立的持久化 WebKit 存储。
- **插件数据**　Preferences 和 SQLite 按项目独立。不同项目都可使用库名 `main`，用普通连接 `encrypted: false`、`mode: 'no-encryption'`。不支持任意路径、跨库挂接或共享密钥。通知编号也按项目区分。
- **媒体与授权**　接续使用当前项目返回的 URI。显示图片可用 `webPath` 或 `Capacitor.convertFileSrc(uri)`。临时路径会失效。Fullsee 在操作时按需申请系统权限，可复用有效授权。照片、联系人、日历等结果由系统管理。录音和语音识别分开进行，用完移除监听。
- **平台差异**　`methods` 是导出清单，包含部分 iOS 未实现的跨平台方法。不要依赖 Android 通知渠道、精准闹钟设置、FilePicker 的权限方法或 TextToSpeech.openInstall。生物识别的桥名是 BiometricAuthNative，认证走包提供的公开接口。文件选择不提供任意文件系统访问。全屏、方向和键盘由 Fullsee 管理，没有开放小组件安装能力。

[Capacitor 插件体系](https://capacitorjs.com/docs/plugins) · [JavaScript 环境检测](https://capacitorjs.com/docs/basics/utilities)
