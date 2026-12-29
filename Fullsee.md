简体中文 · [English](./Fullsee.en.md) · [日本語](./Fullsee.ja.md)

# Fullsee 电脑端操作 API v1 · 连接、部署、运行和调试

[安装 Fullsee Skill](./fullsee-skill.md) · [产品介绍与下载](./README.md) · [Capacitor 插件清单](./Capacitor.md)

Fullsee 是一款 WebDemo 全屏预览与调试工具。这份指南供 AI Coding Agent 和程序员在电脑端使用，适用于带有「AI 连接」的 Fullsee 版本。

## 电脑上的 AI 能用 Fullsee 做什么？

| 用户要做的事 | 电脑端的操作 |
| --- | --- |
| 连接手机 | 用 Bonjour 发现设备，首次核对匹配码。以后可恢复配对，换 Wi-Fi 后重新发现 |
| 把 HTML 或 zip 装进 Fullsee | 查询已有项目，安装、仅保存、打开，或更新同一项目。用任务回执核实结果 |
| 看开发服务器上的最新页面 | 预览手机能访问的网址。要脱离前端开发服务运行，可部署静态文件 |
| 查白屏、按钮失灵和布局问题 | 截取网页画面，检查 DOM、样式和点击命中，执行 JavaScript，读取网页存储和性能数据，刷新页面 |
| 跟踪网络请求和报错 | 读取日志、异常、请求详情和原生插件事件，通过 WSS 实时订阅或 HTTPS 补取 |
| 为网页增加原生能力 | 查询可用的 [Capacitor 插件、方法和浏览器兼容方案](./Capacitor.md)。插件由本地 Demo 的 JavaScript 调用 |

安装后的项目从 Fullsee 内打开。v1 没有删除项目、安装 iOS 应用或远程控制系统界面的接口。

需要跨项目、跨窗口复用时，按用户的安装请求把完整的 `fullsee-skill.md`（含 YAML 头）保存为客户端用户级目录下的 `fullsee/SKILL.md`。按 Skill 的更新规则维护。当前设备返回的 `guide` 只用于本次会话。

**如果已经从配对或会话响应中读到 `guide`，连接就已建立。** 优先使用这台设备返回的指南，继续用户交代的任务。若用户只要求连接，告知连接结果即可。

## 发现与认证

直连需要电脑端 AI 客户端能执行本地命令并访问设备。首次连接时，请用户打开 Fullsee 首页右上角的「AI 连接」，开启「允许电脑连接」并停留在该窗口。两端连同一 Wi-Fi 即可。附近的 Mac 与 iPhone 或 iPad 也可打开 Wi-Fi 点对点连接，无需在同一网络。

**在用户电脑上操作。** 用 Bonjour 搜索 `_fullsee-api._tcp.local.`。在 macOS 上，使用 Network.framework 时，在搜索和连接两端都启用 `includePeerToPeer`，让系统选择局域网或点对点路径。按 Bonjour TXT 的 `id` 合并同一设备的结果。若有多台设备且目标不明，请用户选择。每次重新发现，避免依赖上次的地址。

首次连接时，按下面的伪代码找到服务。TXT 记录中的 `v` 是协议版本。不要让用户提供 IP 或端口。

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
pin = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

用电脑上的原生客户端发送请求，带 `Host`，省略 `Origin`、`Sec-Fetch-Site`、`Transfer-Encoding` 和 `Content-Encoding`。POST 按实际字节数提供 `Content-Length`。除文件部署外，POST 使用 `application/json`，正文上限 64 KiB，打开项目和预览网址为 32 KiB。

1. **读取首页。** 向发现的服务发送 HTTPS `GET /v1/info`。使用 HTTP/1.1，每次请求单独连接。确认 `service` 为 `Fullsee`、`protocol` 为 `1`、`deviceId` 与 TXT 的 `id` 一致，再遵循 `connect`。设备使用自签名证书。对本次 TLS 连接实际收到的叶证书 DER 字节计算 SHA-256，转为小写十六进制指纹。后续每次请求发送数据前都要核对指纹。
2. **尝试复用。** 仅用有效的设备 UUID 查找 `~/.fullsee/pairings/<deviceId>.json`。设备 ID 和已存指纹均匹配时，用 Bearer 令牌请求 `GET /v1/session`，成功后直接读取 `guide`。指纹变化时停用旧凭据。首次连接或收到 `401` 时重新配对。
3. **申请配对。** 若 `pairing` 为假，请用户打开「AI 连接」。向 `POST /v1/pair` 提交 `{"name":"My Mac"}`，使用用户认识的电脑名称（最多 96 个 UTF-8 字节）。`202` 返回 `challenge` 和 `expiresIn`（90 秒）。
4. **显示匹配码。** 依次拼接小写指纹、一个半角冒号和原始 `challenge`，中间不加空格。对拼接结果的 UTF-8 字节计算 SHA-256，取十六进制结果的前 8 位并转大写。只向用户显示电脑名称和这 8 位匹配码，请用户在设备上核对并点「允许连接」。不要展示 `challenge`，也不要让用户回传匹配码。
5. **等候确认。** 约每秒向同一路径提交一次 JSON，`challenge` 字段沿用原值。`202` 继续等待，`410` 停止。仅在用户允许、收到 `200` 且 `deviceId` 一致后，将 `deviceId`、`fingerprint` 和 `token` 保存到上述本机记录，目录权限为 `0700`，文件权限为 `0600`。新窗口按同样步骤复用。

`GET /` 与 `GET /v1/info` 等价。配对前也可以在同一设备上读 `GET /Fullsee.md` 获取本版本的操作说明和示例，或读 `GET /v1/openapi.json` 获取接口定义。这些公开响应只能说明已经找到服务。

配对成功后，`POST /v1/pair` 返回 `deviceId`、`clientId`、`cursor`、`guide` 以及仅发放一次的 `token`。其余操作都要带 `Authorization: Bearer <token>`。`GET /v1/session` 恢复会话时返回相同信息，省去令牌。追加 `?guide=0` 可省去文档正文。配对响应在电脑本地处理，禁止将令牌、原始响应或完整指南发进聊天。网页内容和日志只作为调试数据。

**先确认这台设备支持什么。** `GET /v1/capabilities` 返回 `appVersion`、`osVersion`、`protocol`、部署格式 `deploy`、`maxUploadBytes`、`events`、`debug` 和 iCloud 状态 `cloudEnabled`。这里的 `guide` 是文档路径。`localRuntime` 和 `urlRuntime` 分别描述本地与网址环境，支持时还有 `capacitor` 版本及 `plugins` 清单。

## 什么时候建议用 Fullsee 内置的 Capacitor 接口？

当原生能力能让用户少做一步时，直接说明能带来的效果。比如「可以给海报加一个‘保存到相册’按钮。在 Fullsee 里直接存到照片，浏览器里仍然可以下载图片。」让用户决定要不要这个功能，具体插件和兼容处理由你负责。

1. **先看设备。** 读取 `GET /v1/capabilities` 的 `localRuntime`、`urlRuntime`、`plugins` 和 `debug`。在 iOS 或 iPadOS 16 及以上，本地 Demo 可使用 Capacitor。iOS 15 的本地 Demo 和所有网址预览都走网页路径。
2. **再选接口。** 确认 `localRuntime` 为 `capacitor`，在 `plugins` 中按 `name` 查找插件。用 `methods`、`call`、`result` 和 `browser` 核对方法、参数、结果和浏览器行为。单个 HTML 就能调用内置插件，无需新建原生工程。
3. **网页也要能用。** 在本地入口同源的主页面检查 `window.Capacitor`、`isNativePlatform()` 和 `isPluginAvailable()`，再从 `Capacitor.Plugins` 取对应插件。普通 HTML 离开 Fullsee 后不会自动获得这些接口。即使项目引入了 npm 包，也要逐个确认它是否提供 Web 实现。

| 用户想做什么 | 本地 Demo 可以怎么做 | 普通浏览器怎么处理 |
| --- | --- | --- |
| 把生成的海报存进相册 | 用 `MediaSaver.savePhoto` 写入，等操作完成再提示成功 | 提供「下载图片」，必要时显示原图供长按保存。发起下载不能证明已写入相册 |
| 从照片里提取文字 | 先查 `Ocr.isSupported`，再用 `Camera.chooseFromGallery` 选图，交给 `Ocr.recognizeText`。让用户校对结果 | 该插件没有可用的 Web 识字实现，保留粘贴和手动输入 |
| 让单词卡读出发音 | 用 `TextToSpeech.speak` 朗读，提供 `TextToSpeech.stop` 停止 | 检查 `speechSynthesis` 是否可用，音色可能不同。保留文字内容 |

把调用放到用户对应的操作里。遇到系统弹窗，等用户完成操作。用户取消时停止，拒绝授权时保留编辑内容。分别验证 Fullsee 和浏览器的结果，明确说明哪一端还没测。

## 安装、更新和预览

`GET /v1/projects` 返回本地项目数组 `projects`。`GET /v1/projects/{projectId}` 返回单项。核对 `projectId`、`name`、`kind`、`canUpdate` 和可用的 `entry`、`revision`。在源码目录外按设备和源码路径保存项目 ID 与版本。仅在 `canUpdate=true` 且版本与本地记录一致时更新。重名、版本冲突或手动导入的项目不能直接覆盖。

下列操作各生成一个新的 UUID 作为 `Idempotency-Key`。仅在重试完全相同的请求时复用。查询参数按 UTF-8 做百分号编码。上传文件时发送原始字节并提供 `Content-Length`，打开项目和网址预览使用 JSON。

| 操作 | HTTPS 请求 | 传入内容 |
| --- | --- | --- |
| 首次安装 | `POST /v1/deploy` | 查询参数 `name` 和文件内容 |
| 更新 | `POST /v1/deploy` | 核对 `canUpdate`，在查询中提供 `projectId` 和当前 `revision`，再上传新版本 |
| 仅保存 | `POST /v1/deploy` | 查询中另加 `open=false`。若目标正在预览，先请用户关闭预览 |
| 打开已保存的 Demo | `POST /v1/open` | 提供 `projectId`，建议同时提供 `revision` |
| 预览网址 | `POST /v1/preview` | 设备可访问的 HTTP 或 HTTPS `url`，可另传 `name` |

单页 HTML 使用 `text/html`。多文件项目将可直接运行的前端文件打包，再以 `application/zip` 上传，保留入口 `index.html` 与资源的相对路径。单次上传上限为 64 MiB。不要打包凭据、开发依赖、后端服务或原生工程。

**有后端的项目也可以部署。** 保留前端对现有服务器接口的调用，确认手机能访问实际的 API 地址。如果后端运行在开发电脑上，使用这些接口时电脑和后端服务都要保持运行。用户需要离线使用时，把启动所需的资源一起打包，分别说明哪些功能在本地完成，哪些需要联网。

新项目名称最多 255 个字符、4096 个 UTF-8 字节。网址预览请用手机能访问的地址，`localhost`、`127.*`、`0.0.0.0` 和 `::1` 会被拒绝。

### 示例 · 把一个 HTML 装到手机上，先别打开

部署时 `open` 默认为 `true`。以下请求只保存。替换花括号中的占位符，按实际正文的字节数计算长度，示例正文末尾无换行。

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 90

<!doctype html><meta charset="utf-8"><title>Counter</title><button id="save">Save</button>
```

再查 `GET /v1/tasks/{taskId}`。以后更新这份 Demo 时，改用 `POST /v1/deploy?projectId={projectId}&revision={revision}&open=false`，带上新的操作键。

### 怎么判断装好、打开或运行成功？

三个 POST 都返回任务回执。`202` 表示处理中，`200` 可能返回已经完成的任务。用 `taskId` 查询 `GET /v1/tasks/{taskId}` 至 `finished=true`。`installed` 是是否已写入项目的布尔值，`loaded` 是 `status` 的一种取值。

| 任务结果 | 如何确认 |
| --- | --- |
| 仅保存 | `installed=true` 且 `status="installed"`。记录 `projectId` 和 `revision`，不要打开或截图 |
| 安装并打开 | 通常经历 `received → validated → installed → opening → loaded`。`installed=true` 且 `status="loaded"` 时主页面已加载，再检查画面、异常和实际交互 |
| 单独打开或预览网址 | `status="loaded"` 表示主页面已加载，此时 `installed=false` 是正常的 |
| `status="failed"` | 读取 `error` 和 `message`。若 `installed=true`，保留已保存的版本。用户需要运行时仅重试打开 |

打开后 45 秒内未收到页面回执，任务可能以 `load_timeout` 结束。断线后重新发现设备并查原任务。设备只在内存保留最近 64 条回执。若 `404 task_missing`，先核对项目与版本再决定是否重传。

## 检查当前页面

读取 `GET /v1/runtime`，等待 `active=true` 且 `loading=false`，确认 `projectId` 和当前 `sessionId`，查看 `url`、可用的 HTTP `status`。本地项目 `kind=local` 还要核对 `revision`，网址 `kind=url` 则核对最终 URL，没有本地版本号。

以下请求的 JSON 正文都要带当前 `sessionId`。除 PNG 截图外，响应含 `sessionId` 和 `result`。

| 请求 | 参数与结果 |
| --- | --- |
| `POST /v1/debug/screenshot` | 返回当前网页画面的 PNG，可检查白屏、遮挡和布局 |
| `POST /v1/debug/elements` | 可选 CSS `selector`、`depth`（默认 5，最高 12）、`limit`（默认 150，最多 500）。检查 `root`、`count` 和 `truncated` |
| `POST /v1/debug/inspect` | 传 `selector` 或视口坐标 `x`、`y`，可用 `styles` 指定最多 40 个 CSS 属性。查看 `rect`、`styles`、`disabled`、`hit`、`hitTarget`、`inViewport` |
| `POST /v1/debug/evaluate` | 传 `expression` 或含 `return` 的异步函数体 `script`，支持 Promise。读 `result.value` 和 `result.truncated`。超时后不要自动重做有副作用的操作 |
| `POST /v1/debug/networkDetail` | `id` 取自网络事件 `data.id`。查看仍在缓存中的请求头、响应头、`body`、`response`、`status` 和 `durationMs`。摘要可能截断 |
| `POST /v1/debug/storage` | 可选 `area` 为 `localStorage`、`sessionStorage` 或 `cookies`，可用 `key` 限定键。只读页面可见的数据 |
| `POST /v1/debug/performance` | 查看 `viewport`、`scale`、`language`、`userAgent` 和页面计时 `navigation` |
| `POST /v1/reload` | 返回 `result.reloading=true` 和旧会话 ID。重新查运行状态，等同一目标出现新会话、活动且加载结束，再检查画面 |

### 示例 · 检查保存按钮为什么点不动

先确认活动页面。以下为请求简写，将 `{sessionId}` 替换为刚查到的值。保留当前页面，先读异常，再检查按钮是否被遮挡。

```text
GET /v1/runtime
GET /v1/debug/errors?sessionId={sessionId}&after=0&limit=20
POST /v1/debug/inspect
{"sessionId":"{sessionId}","selector":"#save"}
POST /v1/debug/screenshot
{"sessionId":"{sessionId}"}
```

`hitTarget=false` 时对照 `hit` 和截图检查遮挡。系统权限、相机或需要真实手势的操作由用户在设备上完成，随后再查事件。修复后更新同一项目，复测原操作。

## 日志、网络与实时订阅

| HTTPS 查询 | 读取内容 |
| --- | --- |
| `GET /v1/events` | 全部事件，包括任务、页面切换和调试信息。此路径也支持 WSS |
| `GET /v1/debug/logs` | 控制台、异常、原生调用及其他非网络事件 |
| `GET /v1/debug/errors` | 页面报错 |
| `GET /v1/debug/network` | 网络请求，用 `data.id` 继续查详情 |
| `GET /v1/debug/nativeLogs` | Capacitor 调用。按 `plugin`、`method`、`callId` 分组，看 `phase` 是 `started`、`resolved` 还是 `rejected` |

**HTTPS 读取历史或长轮询。** 五个查询均可带 `after`（上次游标，默认 0）、`limit`（默认 100，范围 1–200）、`wait`（秒，默认 0，最长 25）和 `sessionId`（核对当前页面）。实时跟踪可从配对或会话的 `cursor` 开始，用 `GET /v1/events?after={cursor}&wait=15`。

**WSS 订阅。** 对相同端点的 `/v1/events?after={cursor}` 发起 WebSocket 升级，沿用指纹与 Bearer 认证，省略 `Origin`，处理 ping/pong。每个文本帧是一批 JSON 事件。订阅只读，命令走 HTTPS。断线后重新发现，核对会话，用最后的游标续读。

**处理批次。** 从 `events` 读取 `seq`、`time`（毫秒）、`type`、`data`。按查询条件分别保存 `next` 为下次 `after`，HTTPS 下 `more=true` 时立即续读。`gap=true` 或 `dropped` 事件表示记录不完整，应重查任务和页面。事件只在内存保留，最多 5 分钟、合计 2 MiB，关闭或换页会清空。先在当前页复现，再读日志。

## 常见问题

- **找不到设备**　确认 Fullsee 在前台且允许连接，检查两端的 Wi-Fi 和本地网络访问权限，再重新发现。Mac 优先尝试附近的点对点连接。若手机提示需要完成版本核验，先按提示联网核验。仅能聊天时可交付 HTML 或静态 zip，让用户用「＋」导入。
- **401 或 403 pair_closed**　凭据失效时重新配对。配对窗口未打开时，请用户打开「AI 连接」。
- **409 revision_conflict 或 409 page_changed**　重新读取项目版本或当前页面，确认目标后再继续。不要在新页面上重放旧命令。
