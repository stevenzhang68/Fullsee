[English](./fullsee-api.md) · 简体中文 · [日本語](./fullsee-api.ja.md)

# Fullsee API v1 · 从电脑连接 iPhone 或 iPad，部署和调试 Web Demo

[Fullsee Skill](./skills/fullsee/SKILL.zh.md) · [Capacitor 插件](./fullsee-capacitor.zh.md) · [首页](./fullsee-readme.zh.md)

Fullsee API 让电脑上的 Coding Agent 或开发者通过 HTTPS 把 HTML 文件和前端 zip 部署到 iPhone 或 iPad，全屏预览网页，并通过 WebSocket 实时查看真机日志。Fullsee 在设备上保持前台运行，电脑通过 Bonjour 发现它。

首次接入先看第 01、02 组，完成设备发现与配对。第 03 组介绍项目安装、更新和预览。第 04 至 06 组介绍如何检查页面、定位 Bug 和订阅实时事件。网页要调用相册、语音等原生能力，请查 [Capacitor 插件清单](./fullsee-capacitor.zh.md)。

**请求约定**　路径相对于 Bonjour 发现的设备。通过 HTTPS 使用 HTTP/1.1，每次请求独立建连，带 `Host`。第 01 组和配对接口可匿名访问，其余请求带 `Authorization: Bearer <token>`。使用原生客户端，省略 `Origin`、`Sec-Fetch-Site`、`Transfer-Encoding` 和 `Content-Encoding`。

**示例约定**　`P`、`R`、`T`、`S` 分别替换为实际的 `projectId`、`revision`、`taskId`、`sessionId`。查询值按 UTF-8 做百分号编码。POST 按正文实际字节数填写 `Content-Length`。除文件上传外，发送 `application/json`，上限 64 KiB，打开项目和预览网址各 32 KiB。请求失败时先读 `error` 和 `message`。

**Agent 操作次数**　手动使用 App 全免费。每台设备有 100 次免费 Agent 操作额度，所有配对电脑共用。VIP5 以上用户可永久无限量调用。配对、重连、查询状态、读取日志和订阅事件不计次。部署、打开项目或预览网址在新任务受理时计一次，部署后自动打开不重复计次。调试操作按成功次数计算。

收到 `402 agent_quota_exhausted` 时，停止重试，告诉用户仍可免费手动操作，也可以在「设置」中查看 VIP5 权益。

## 01 · 设备发现与身份确认

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/info` | 发现一台或多台设备后，确认当前服务就是用户要连接的那台 Fullsee，并判断能否发起新配对。 | 无。用 Bonjour TXT 的 `id` 和 `v` 做对照。 | 核对 `service="Fullsee"`、`protocol=1` 和 `deviceId`。`pairing=true` 表示设备正在接受新配对。 可选的 `skill` 字段见下方。 |
| `GET /` | 从服务根路径核对设备身份和配对状态。 | 无。与 `/v1/info` 任选其一。 | 两者返回相同的 JSON。成功只说明服务可达，连接成功还需第 02 组的会话回执。 |

**示例 · 通过 Bonjour 发现设备并核对身份**

每次连接都用 Bonjour 重新发现设备，换网后也能找到新的服务地址。Mac 使用 Network.framework 时，在 `NWBrowser` 和 `NWConnection` 上都启用 `includePeerToPeer`，让系统在局域网和点对点连接之间选路。其他电脑可以用 Python 的 `zeroconf` 在局域网内浏览并解析服务。多台设备同时出现时，先按 TXT 中的 `id` 合并同一设备的地址，再请用户选择目标。以下是伪代码。

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
fingerprint = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Fullsee 使用自签名证书。用 `deviceId` 查找配对记录，在每条 HTTPS 或 WSS 连接上，先核对该连接的证书指纹，再发送凭据。指纹有变就停用旧令牌。首次配对和重连步骤见 [Fullsee Skill](./skills/fullsee/SKILL.zh.md)。

**可选的 Skill 推荐信息**　上面两个公开接口都可以返回以下字段。旧版没有该字段时，照常发现设备和配对。

```json
{
  "skill": {
    "recommendedVersion": "1.2.7",
    "url": "https://github.com/stevenzhang68/Fullsee",
    "mirrorUrl": "https://gitee.com/stevenzhang6868/fullsee"
  }
}
```

`recommendedVersion` 随 App 打包，可能落后于[公开版本](./version.json)。两个网址标明仓库位置。下载时沿用 Skill 内的官方来源。电脑端按本地自然日首次使用时检查，无需连接手机。手机提示共用当天的检查记录和同一版本的提醒记录。用户主动要求时可立即检查。检查失败不影响连接或部署。

## 02 · 配对、会话与能力

首次连接时向设备申请配对。如果电脑已保存这台设备的配对记录，核对证书指纹后直接恢复会话。即使 `pairing=false`，已配对的电脑也可以重连。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `POST /v1/pair` | 首次授权这台电脑，或旧令牌失效时重新配对。先让用户在设备上核对电脑名称和匹配码，再领取令牌。 | 首次发 `{"name": "My Mac"}`，名称最多 96 个 UTF-8 字节。<br>之后约每秒发 `{"challenge": "<原值>"}`。 | 首次 `202` 返回 `challenge` 和 `expiresIn=90` 秒。后续 `202` 继续等，`410` 停止。`200` 返回 `deviceId`、`clientId`、`cursor` 和只发放一次的 `token`。 |
| `GET /v1/session` | 换项目、重开聊天或设备换网后恢复连接。调试前也可以用它获取最新的事件游标。 | 使用已保存的令牌。 | `200` 返回 `deviceId`、`clientId` 和 `cursor`。核对设备身份后即可继续操作。`401` 时重新配对。 |
| `GET /v1/capabilities` | 上传前确认设备能接收什么文件。要给本地网页加「保存到相册」时，先查这台设备有没有相应插件。 | 无。 | 查看 `appVersion`、`appBuild`、`buildId`、`osVersion`、`protocol`、`deploy`。<br>运行环境见 `localRuntime`、`urlRuntime`，插件见 `capacitor`、`plugins`。另有 `events`、`cloudEnabled`。`deployOpenDefault=false` 表示默认只安装。`debug` 包含 `close` 时可关闭预览。旧版可能缺少这两项。 |

**核对构建**　`appVersion` 是 Fullsee 版本，`appBuild` 是字符串形式的构建号。`buildId` 是打包时生成的 UUID，同一安装包重启后不变。同版本、同构建号重新打包也会得到新 ID。只比较是否相同，不用它判断新旧。Demo 版本和页面会话分别看 `GET /v1/runtime` 的 `revision` 和 `sessionId`。旧版或信息不可用时可能缺少 `appBuild` 或 `buildId`，此时无法仅凭版本号确认是同一个包。

要确认能否保存图片，先看 `localRuntime="capacitor"`，再检查 `plugins` 中 `MediaSaver` 的 `methods` 是否包含 `savePhoto`。最后用第 04 组确认正在预览本地项目。网址预览走 Web 环境。

**示例 · 第一次连接电脑**

1. 如遇 `403 pair_closed`，请用户打开 Fullsee 的「AI 连接」。收到 `challenge` 后，按下式计算匹配码。只向用户显示电脑名称和匹配码，请他在设备上核对并点「允许连接」。
2. 轮询时提交原始 `challenge`。收到 `200` 后核对 `deviceId`，将设备 ID、指纹和令牌保存在电脑的 `~/.fullsee/pairings/<deviceId>.json`，目录权限 `0700`，文件权限 `0600`。避免把令牌或原始回执发进聊天。

```text
fingerprint = hexLower(SHA256(leafCertificateDER))
code = hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]
```

## 03 · 项目、部署与任务

安装或更新 HTML、静态 zip 用 `deploy`，打开已安装的项目用 `open`，预览开发网址或线上网页用 `preview`。每次操作都生成一个新的 UUID 作为 `Idempotency-Key`。仅在重试完全相同的路径、查询、内容类型和正文时复用。

`projectId` 标识项目，`revision` 用来核对项目自上次安装或更新后是否又被改过。Fullsee 只保留当前安装的内容，不提供历史版本或回退功能。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/projects` | 用户说「更新上次那个 Demo」时，先找出设备上已有的本地项目。 | 无。 | `projects[]` 包括示例和手动导入的项目，不含网址。用已保存的 `projectId` 定位，不能只靠名称判断。 |
| `GET /v1/projects/{projectId}` | 覆盖之前核对设备上的版本，避免把手机上较新的内容替换掉。 | 路径传 `projectId`，如 `/v1/projects/P`。 | 核对 `projectId`、`name`、`kind` 和可用的 `entry`。仅当 `canUpdate=true` 且 `revision` 与上次记录一致时更新。 |
| `POST /v1/deploy` | 安装或更新 Demo。通常只保存，留给用户自己打开。 | 新建 `?name=Counter&open=false`，更新 `?projectId=P&revision=R&open=false`。`open` 默认为 `false`。旧版可能自动打开，请显式传值。<br>正文发送 HTML 或 zip 原始字节。 | `202` 凭 `taskId` 查进度，`200` 直接读回执。`installed=true` 后记下 `projectId` 和新的 `revision`。 |
| `POST /v1/open` | 打开设备上已安装的项目，无需重新上传。 | JSON `{"projectId": "P"}`。可附带 `revision` 核对当前内容，不一致时返回 `409 revision_conflict`。 | `202` 或 `200`。以 `status="loaded"` 判断主页面已加载。这次没有写入文件，`installed=false` 是正常结果。 |
| `POST /v1/preview` | 电脑上的开发服务还在运行，想在真机看最新改动，或直接打开线上网页。 | JSON `{"url": "https://example.org/", "name": "Preview"}`。`name` 可选。`url` 必须能从设备访问，避免 `localhost`。 | `202` 或 `200`。加载后到 `/v1/runtime` 核对最终网址。网址预览使用 Web 环境，没有本地 `revision`。 |
| `GET /v1/tasks/{taskId}` | 提交后确认任务最终结果。连接中断时，也先用原任务号查询，避免重复上传。 | 路径传 `taskId`，如 `/v1/tasks/T`。 | 查到 `finished=true` 再读 `status`、`installed`、`projectId` 和 `revision`。HTTP `200` 也可能是失败回执，查看 `error`、`message`。 |

**上传文件**

- 单页 HTML 用 `text/html`，静态 zip 用 `application/zip`。将 `Content-Length` 设为文件的实际字节数，分块读取文件并发送原始内容。不要使用 `Transfer-Encoding: chunked`。
- 大文件可以先发送带 `Expect: 100-continue` 的请求头，收到 `100 Continue` 再发送文件。这样，令牌失效或设备空间不足时，电脑可以提前收到错误提示。
- Fullsee 边接收边写入临时文件，收齐后按手动导入的规则安装。上传没有固定大小上限，设备需要有足够的空间接收文件和解压项目。收到 `507` 时，根据 `message` 检查设备的可用空间或内存。

**项目名称和版本**　名称最多 255 个字符、4096 个 UTF-8 字节。无法从上次回执或电脑上的记录确定原项目时，传 `name` 新建，省略 `projectId` 和 `revision`。原项目和存档保留。重名时 Fullsee 自动给新项目编号，如「记账本（2）」「记账本（3）」。

对未关联的本地文件（`canUpdate=false`），即使传入它的 ID 也会另存为新项目。省略名称时沿用原项目的名字，传了版本就会校验。保存成功后，记下回执里的新 `projectId` 和 `revision`，以后用它们更新。可用新 ID 查询 `GET /v1/projects/{projectId}` 获取实际名称。收到 `404 project_missing` 或 `409 revision_conflict` 时，先停下核对项目和版本。

**示例 · 安装 HTML 并确认保存结果**

用户只要求安装或更新时，显式传入 `open=false`。收到 `200` 时直接读取回执，收到 `202` 时用 `taskId` 查询 `GET /v1/tasks/{taskId}`，直到 `finished=true`。确认 `installed=true` 即可，无需打开页面。

只有用户明确要求运行、预览，或委托 AI 完成需要打开页面的任务时，才将下面的参数改为 `open=true`。此时还要检查 `status="loaded"`，需要调试时用 `GET /v1/runtime` 核对当前项目和页面。

这个例子会安装一个计数器，每点一次按钮，数字就加一。把花括号里的占位符换成实际值。HTML 正文是 182 个 UTF-8 字节，末尾无换行。修改正文后重新计算 `Content-Length`。

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 182

<!doctype html><meta charset="utf-8"><meta name="viewport" content="width=device-width"><title>Counter</title><button onclick="this.textContent=Number(this.textContent)+1">0</button>
```

查到 `finished=true`、`installed=true` 且 `status="installed"` 后，记下项目 ID 和版本即可。下次只更新文件时用 `?projectId=P&revision=R&open=false`，换一个新的 `Idempotency-Key`。项目仍在预览时，等预览结束再更新。需要切换预览时见第 04 组。

**示例 · 从任务回执区分安装结果和预览结果**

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

- 这份回执表示安装成功，但打开预览时被其他界面占用。如果用户要求预览，等当前界面退出后，可调用 `POST /v1/open` 打开项目 `P`。若出现 `load_timeout`，说明 45 秒内未收到加载回执，先核对当前页面。
- Fullsee 在内存保留最近 64 条任务回执。支持部署恢复的版本还在本机资料库保留最近 64 条受理的部署记录。查询任务或重试时沿用原配对。换用另一份配对、旧版设备或记录过期时，可能收到 `404 task_missing`，先核对项目和版本再决定是否重传。
- 重启后，`deployment_interrupted` 和 `installed=false` 表示没有已提交的安装。核对目标后，才可用原键重传完全相同的请求。`preview_unconfirmed` 和 `installed=true` 仅确认已保存，先检查 `runtime` 再决定是否使用 `open`。收到 `project_missing` 或 `revision_conflict` 时停止操作，保留更新的绑定记录。历史回执不会恢复已删除的项目。

## 04 · 调试与 Bug 定位

遇到页面白屏、布局异常、点击无响应或数据未更新等问题时，可以先检查设备上的实际画面、页面元素和运行状态，再结合第 05 组的日志、异常和网络请求定位原因。需要观察用户操作的全过程时，可按第 06 组订阅实时事件。

用 `GET /v1/runtime` 确认当前页面，再把它的 `sessionId` 放进每个调试 POST 的 JSON 正文。第 04、05 组的 JSON POST 成功时返回 `{sessionId, result}`，表内列出 `result` 中的字段。截图直接返回 PNG。遇到 `409 page_changed` 时重新核对页面。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/runtime` | 调试前、刷新后或用户切换项目后，确认手机上显示的是要检查的页面。 | 无。 | 等 `active=true`、`loading=false`。本地页（`kind="local"`）核对 `projectId` 和 `revision`，网址页（`kind="url"`）核对最终 `url`。查看 `status`，取本页 `sessionId`。 |
| `POST /v1/debug/screenshot` | 截取设备当前显示的网页画面，对照设计检查排版、裁切和可见内容。 | JSON `{"sessionId": "S"}` | 按 `image/png` 保存二进制响应。画面限于网页，不含系统弹窗。要定位对应节点，继续查 `elements`。 |
| `POST /v1/debug/elements` | 查看页面的 DOM 结构，确认目标元素是否生成。可指定选择器，缩小到弹窗或表单内部。 | 传 `sessionId`，可选 CSS `selector`、`depth`（默认 5，上限 12）、`limit`（默认 150，上限 500）。 | 查看 `root` 的子节点和 `count`。若 `truncated=true`，改查更小的子树后再判断元素是否缺失。 |
| `POST /v1/debug/inspect` | 检查元素的位置、样式和点击区域，判断元素是否被禁用、移出视口或被遮挡。 | 传 `sessionId`，用 `selector` 或视口 CSS 像素坐标 `x`、`y` 选元素。可选 `styles` 数组，最多 40 项。 | 读 `disabled`、`inViewport`、`rect`、`styles`。`hitTarget` 表示可见部分中心是否命中自身或子元素。`hit` 给出实际命中的元素。 |
| `POST /v1/debug/evaluate` | 在当前网页执行 JavaScript，读取运行状态或等待异步结果，核对页面显示与实际数据是否一致。 | JSON `{"sessionId": "S", "expression": "document.title"}`。多步操作改用含 `return` 的异步函数体 `script`。 | 读 `value`。`truncated=true` 时缩小返回范围。最多等待 12 秒，超时不会撤销操作。耗时任务可让页面先启动并记录状态，稍后再读结果，避免重复执行。 |
| `POST /v1/debug/storage` | 读取网页存储，比较同一个键在操作前后及刷新后的值，确认数据是否写入和保留。 | 传 `sessionId`，可选 `area`（`localStorage`、`sessionStorage`、`cookies`）和 `key`。 | 结果按区域和键分层，如 `result.localStorage.level`。只能读到当前网页可见的值。 |
| `POST /v1/debug/performance` | 比较不同设备的视口、像素比例和导航耗时，排查布局差异和加载性能问题。 | JSON `{"sessionId": "S"}` | `viewport` 是 CSS 宽高，`scale` 是像素比。用 `language`、`userAgent` 对比环境，用 `navigation` 查加载阶段。 |
| `POST /v1/reload` | 修改开发服务的页面后重新加载，或检查刷新后进度是否还在。 | JSON `{"sessionId": "S"}` | `reloading=true` 表示已发起刷新，外层仍是旧 `sessionId`。重查运行状态，等目标页加载结束并换用新 ID。 |
| `POST /v1/close` | 关闭当前预览。先确认 `debug` 包含 `close`，并核对页面和会话 ID。 | JSON `{"sessionId":"S"}`。不传 `Idempotency-Key`。 | `200` 和 `{"sessionId":"S","result":{"closed":true}}` 表示已接受关闭请求。`409 page_changed` 表示会话已失效，`409 preview_busy` 表示暂时无法关闭。 |

**切换预览**　只在用户要求关闭，或本次任务需要切换你打开的预览时，才关闭页面。先读完需要的日志。关闭后，等 `GET /v1/runtime` 显示 `active=false` 且 `closing` 不为 `true`，再打开下一页。用户若已换页，保留新页面。

**示例 · 检查元素遮挡和点击区域**

以页面上的「保存」按钮为例。先用 `screenshot` 查看它在屏幕上的位置，再用 `inspect` 检查该位置实际命中的元素。下面是请求和返回结果的节选。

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

按钮在视口内，也没有被禁用，但中心位置命中了 `#mask`。下一步用同一接口检查 `#mask` 的位置和 `pointer-events`。如果 `hitTarget=true`，只能确认这一点能命中按钮或子元素，点击处理函数是否运行还要查日志。

排除遮挡后，可以结合源码核对事件绑定，再用日志确认处理函数是否执行。修复后更新同一项目，在设备上重复原操作，核对实际结果。涉及系统弹窗或真实手势时，请用户在设备上操作。

## 05 · 日志、异常与网络

复现问题前，先从 `GET /v1/session` 取 `cursor`。需要实时观察时，按第 06 组订阅事件，连上后再操作。下列 GET 都支持可选查询参数 `after`、`limit`、`wait`、`sessionId`，默认值见第 06 组。示例假设复现前的游标为 `42`。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | 按时间顺序查看控制台输出、异常和原生调用等事件，确定程序执行到了哪一步。 | `?after=42&sessionId=S`。可加 `limit`、`wait`。 | 依次看 `events[].type` 和 `data`。控制台记录有 `level`、`message`、`args`。要看请求另查 `network`。 |
| `GET /v1/debug/errors` | 单独查看网页错误，结合出错时间和错误信息定位对应代码。 | `?after=42&limit=20&sessionId=S`。可加 `wait`。 | 查看 `events[].data.source` 和 `data.message`。没有错误记录时，仍需单独检查 HTTP 状态和插件调用结果。 |
| `GET /v1/debug/nativeLogs` | 追踪网页调用的 Capacitor 原生方法和回调，无需打开 vConsole。 | `?after=42&wait=5&sessionId=S`。可加 `limit`。 | `data.source="native"` 表示来自插件桥。按 `data.callId` 串起同一 `plugin`、`method` 的 `phase`。从 `started` 追到 `resolved` 或 `rejected`，失败时查看 `code`、`message`。 |
| `GET /v1/debug/network` | 查看网页发出的网络请求，对照目标地址、响应状态和耗时定位失败或延迟。 | `?after=42&sessionId=S`。可加 `limit`、`wait`。 | 按 `events[].data.id` 合并同一请求的更新。检查 `method`、`url`、`readyState`、`status` 和 `durationMs`。中途的 `status=0` 还不能判定失败。 |
| `POST /v1/debug/networkDetail` | 按请求 ID 查看请求和响应的详细内容，核对实际发送的参数和服务端返回的结果。 | JSON `{"sessionId": "S", "id": "N"}`。`id` 使用上一行 `data.id` 的原值。 | 核对 `id`、`url`、`method`、`status`、`durationMs`。对照 `requestHeaders`、`body` 与 `responseHeaders`、`response`。`truncated` 标记响应快照是否截断。 |

**事件来源**　`logs` 和 `/v1/events`（HTTPS、WSS）保留相同的 `data.source`。新字段按事件类型读取，旧版可能省略。来源说明记录的产生方式，无法证明操作结果。

- `type="error"` 出现在 `errors` 中。`console` 表示调用了 `console.error`，`exception` 表示未捕获的 JavaScript 异常，`unhandledRejection` 表示未处理的 Promise 拒绝，`resource` 表示图片、脚本等资源加载失败。来源为 `unknown` 或旧版缺少字段时，保留为未知。
- `type="native"` 出现在 `nativeLogs` 中。开始和回调的来源都是 `native`，拒绝看 `phase="rejected"`。插件拒绝不会额外写入 `errors`。

只记录传到窗口的资源错误。未加入文档的 `new Image()` 可能没有 `resource` 记录。调试框架可能把同一次异常再打印到控制台，分别产生 `exception` 和 `console` 两条记录。记录数不能直接当作故障数。

**核实插件效果**　有些插件即使在用户取消操作时也会返回 `resolved`。部分调用会在 `data.permissions` 里列出权限状态（如 `{"photos":"denied"}`），或用 `data.outcome` 标明 `cancelled`（已取消）、`notCompleted`（未完成）、`permissionDenied`（权限被拒绝）或 `timeout`（超时）。逐项对照网页返回值和实际效果。声音、振动等需要用户确认的效果，确认前只报告调用结果。

**示例 · 结合请求参数和服务端响应定位接口错误**

```http
GET /v1/debug/network?after=42&sessionId=S
```

若事件的 `data` 中出现 `{"id": "N", "method": "POST", "url": "/api/save", "status": 422}`，在当前页用 `N` 取详情。假如返回 `result.response` 提示缺少 `title`，就对照 `result.body` 检查字段名和值。详情最多保留 200 条、约 5 分钟，切页或过期后需要重新复现。

## 06 · 事件与实时订阅

事件按 `seq` 排序，包含 `time`（毫秒）、`type` 和 `data`。查询参数均可选。`after` 默认 0，表示只取序号大于该值的事件。`limit` 默认 100，范围 1–200。`sessionId` 用于核对当前页面，不能取回已关闭页面的历史。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/events` | 只查一次最近发生了什么，或客户端不方便保持 WebSocket 时，用 HTTPS 合并读取任务、页面、日志和网络事件。 | `?after=42&limit=50&wait=15&sessionId=S`。`wait` 默认 0，最长 25 秒。 | 处理 `events[]`，即使为空也保存 `next`。`more=true` 时立刻续读。`gap=true` 表示有一段记录不可用。 |
| `WSS /v1/events` | 排查偶发问题时，让用户继续在手机上操作，电脑实时接收报错和网络请求。 | 同一设备上带 Bearer 令牌升级连接，查询 `?after=42&limit=50&sessionId=S`。 | `101` 后直接接收 JSON 文本帧，每帧一个事件批次。只读连接，无需发送订阅或确认消息。断线后用最后的 `next` 续接。客户端处理 `ping/pong`，操作命令走 HTTPS。 |

**示例 · 按游标读取本次操作产生的事件**

```json
{
  "events": [],
  "next": 47,
  "more": false,
  "gap": false
}
```

若从 `after=42` 查询错误时读到上面这批结果，下次查错误就用 `after=47`。如果还要查同一次操作的网络请求，首次仍用 `after=42`。每个筛选条件单独记游标，避免漏掉另一类事件。

事件仅在内存保留，最多约 5 分钟、总量 2 MiB，各类还有条数上限。刷新、切页或关闭预览会清理旧页面记录。遇到 `gap=true` 或 `type="dropped"`，应说明记录不完整，必要时重新复现。
