[English](./fullsee-api.md) · 简体中文 · [日本語](./fullsee-api.ja.md)

# Fullsee API v1 · 电脑端接口参考

[Fullsee Skill](./skills/fullsee/SKILL.zh.md) · [Capacitor 插件](./fullsee-capacitor.zh.md) · [首页](./fullsee-readme.zh.md)

电脑上的 Coding Agent 或开发者可以用 Fullsee API 连接设备、部署和调试 Web Demo。安装与更新看第 03 组，排查白屏或按钮失灵看第 04、05 组，实时观察日志看第 06 组。API 不提供删除项目、安装 iOS App 或控制系统界面的操作。

**请求约定**　路径相对于 Bonjour 发现的设备。通过 HTTPS 使用 HTTP/1.1，每次请求独立建连，带 `Host`。第 01 组和配对接口可匿名访问，其余请求带 `Authorization: Bearer <token>`。使用原生客户端，省略 `Origin`、`Sec-Fetch-Site`、`Transfer-Encoding` 和 `Content-Encoding`。

**示例约定**　`P`、`R`、`T`、`S` 分别替换为实际的 `projectId`、`revision`、`taskId`、`sessionId`。查询值按 UTF-8 做百分号编码。POST 按正文实际字节数填写 `Content-Length`。除文件上传外，发送 `application/json`，上限 64 KiB，打开项目和预览网址各 32 KiB。请求失败时先读 `error` 和 `message`。

## 01 · 设备发现与文档

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/info` | 发现一台或多台设备后，确认当前服务就是用户要连接的那台 Fullsee，并判断能否发起新配对。 | 无。用 Bonjour TXT 的 `id` 和 `v` 做对照。 | 核对 `service="Fullsee"`、`protocol=1` 和 `deviceId`。`pairing` 表示新配对窗口是否打开。按 `connect` 继续。 |
| `GET /` | 只知道服务地址时，从根路径获取连接步骤，适合还没安装 Skill 的客户端。 | 无。与 `/v1/info` 任选其一。 | 两者返回相同的 JSON。成功只说明服务可达，连接成功还需第 02 组的会话回执。 |
| `GET /Fullsee.md` | 公开文档与手机版本不同，或首次接入需要示例时，读取这台设备随附的指南。 | 无。向发现的设备请求该路径。 | `text/markdown` 正文包含当前版本的连接与调用示例。会话里已拿到 `guide` 时可跳过。 |
| `GET /v1/openapi.json` | 编写客户端或检查参数时，查询当前版本支持的路径、请求方法和请求体结构。 | 无。 | `application/json`，OpenAPI 3.0.3。按 `paths` 下的路径和方法查看参数与响应定义。 |

**示例 · 设备换了 Wi-Fi，如何重新找到它？**

每次连接都重新发现设备。以下是伪代码，Mac 使用 Network.framework 时，在搜索和连接两端都启用 `includePeerToPeer`。

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
fingerprint = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Fullsee 使用自签名证书。用 `deviceId` 查找配对记录，每次发送凭据前核对证书指纹。指纹有变就停用旧令牌。首次配对与恢复流程见 [Fullsee Skill](./skills/fullsee/SKILL.zh.md)。

## 02 · 配对、会话与能力

首次连接用配对接口。已有匹配的设备 ID 和证书指纹时，先恢复会话，即使 `pairing=false` 也可以尝试。配对或恢复会话成功后读取设备返回的 `guide`。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `POST /v1/pair` | 首次授权这台电脑，或旧令牌失效时重新配对。先让用户在设备上核对电脑名称和匹配码，再领取令牌。 | 首次发 `{"name": "My Mac"}`，名称最多 96 个 UTF-8 字节。<br>之后约每秒发 `{"challenge": "<原值>"}`。 | 首次 `202` 返回 `challenge` 和 `expiresIn=90` 秒。后续 `202` 继续等，`410` 停止。`200` 返回会话及仅签发一次的 `token`。 |
| `GET /v1/session` | 换项目、重开聊天或设备换网后复用授权。若只想观察接下来的操作，可单独取事件起点。 | 使用已存令牌。默认返回指南，查询 `?guide=0` 可省略正文。 | `200` 核对 `deviceId`，读取 `clientId`、`cursor` 和可选的 `guide`。`401` 时重新配对。 |
| `GET /v1/capabilities` | 上传前确认设备能接收什么文件。要给本地网页加「保存到相册」时，先查这台设备有没有相应插件。 | 无。 | 查看 `appVersion`、`osVersion`、`protocol`、`deploy`、`maxUploadBytes`。<br>运行环境见 `localRuntime`、`urlRuntime`，插件见 `capacitor`、`plugins`。另有 `debug`、`events`、`cloudEnabled`。这里的 `guide` 是路径。 |

要确认能否保存图片，先看 `localRuntime="capacitor"`，再检查 `plugins` 中 `MediaSaver` 的 `methods` 是否包含 `savePhoto`。最后用第 04 组确认正在预览本地项目。网址预览走 Web 环境。

**示例 · 第一次连接电脑**

1. 如遇 `403 pair_closed`，请用户打开 Fullsee 的「AI 连接」。收到 `challenge` 后，按下式计算匹配码。只向用户显示电脑名称和匹配码，请他在设备上核对并点「允许连接」。
2. 轮询时提交原始 `challenge`。收到 `200` 后核对 `deviceId`，将设备 ID、指纹和令牌保存在电脑的 `~/.fullsee/pairings/<deviceId>.json`，目录权限 `0700`，文件权限 `0600`。避免把令牌或原始回执发进聊天。

```text
fingerprint = hexLower(SHA256(leafCertificateDER))
code = hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]
```

## 03 · 项目、部署与任务

把 HTML 或静态 zip 存到设备用 `deploy`，重看已安装的项目用 `open`，查看电脑上正在运行的开发服务用 `preview`。三种 POST 各生成一个新的 UUID 作为 `Idempotency-Key`。仅在重试完全相同的路径、查询、内容类型和正文时复用。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/projects` | 用户说「更新上次那个 Demo」时，先找出设备上已有的本地项目。 | 无。 | `projects[]` 包括示例和手动导入的项目，不含网址。用已保存的 `projectId` 定位，不能只靠名称判断。 |
| `GET /v1/projects/{projectId}` | 覆盖之前核对设备上的版本，避免把手机上较新的内容替换掉。 | 路径传 `projectId`，如 `/v1/projects/P`。 | 核对 `projectId`、`name`、`kind` 和可用的 `entry`。仅当 `canUpdate=true` 且 `revision` 与上次记录一致时更新。 |
| `POST /v1/deploy` | 第一次把网页装到手机，或把修改后的文件更新到同一个项目。默认安装后打开，也可以只保存。 | 新建 `?name=Counter`，更新 `?projectId=P&revision=R`。`open` 默认 `true`。<br>正文发 HTML 或 zip 原始字节。 | `202` 凭 `taskId` 查进度，`200` 直接读回执。`installed=true` 后记下 `projectId` 和新的 `revision`。 |
| `POST /v1/open` | 只保存后想打开、重新演示，或文件已装好但上次打开失败时，直接打开已有版本。 | JSON `{"projectId": "P", "revision": "R"}`。`revision` 可省略，指定后会检查版本。 | `202` 或 `200`。以 `status="loaded"` 判断主页面已加载。这次没有写入文件，`installed=false` 是正常结果。 |
| `POST /v1/preview` | 电脑上的开发服务还在运行，想在真机看最新改动，或直接打开线上网页。 | JSON `{"url": "https://example.org/", "name": "Preview"}`。`name` 可选。`url` 必须能从设备访问，避免 `localhost`。 | `202` 或 `200`。加载后到 `/v1/runtime` 核对最终网址。网址预览使用 Web 环境，没有本地 `revision`。 |
| `GET /v1/tasks/{taskId}` | 提交后确认任务最终结果。连接中断时，也先用原任务号查询，避免重复上传。 | 路径传 `taskId`，如 `/v1/tasks/T`。 | 查到 `finished=true` 再读 `status`、`installed`、`projectId` 和 `revision`。HTTP `200` 也可能是失败回执，查看 `error`、`message`。 |

**上传要求**　使用 `text/html` 或 `application/zip`，文件非空且不超过 64 MiB。新名称最多 255 个字符、4096 个 UTF-8 字节。遇到 `name_conflict`、`unlinked_project` 或 `revision_conflict` 时，先重新核对项目归属和版本，避免直接覆盖。

**示例 · 只安装一个 HTML，暂时不打开**

把花括号里的占位符换成实际值。这个请求的 HTML 正文是 90 个 UTF-8 字节，末尾无换行。修改正文后重新计算 `Content-Length`。

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 90

<!doctype html><meta charset="utf-8"><title>Counter</title><button id="save">Save</button>
```

查到 `finished=true`、`installed=true` 且 `status="installed"` 后，记下项目 ID 和版本即可。下次只更新文件时用 `?projectId=P&revision=R&open=false`，换一个新的 `Idempotency-Key`。如果该项目还在预览，先关闭预览。

**示例 · 安装后没看到页面，还要再传一次吗？**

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

- 这份回执表示文件已保存，打开预览时被其他界面占用。关闭占用的界面后，用上面的 `open` 请求打开 `P` 的 `R` 版本。若出现 `load_timeout`，说明 45 秒内未收到加载回执，先核对当前页面。
- 设备只保留最近 64 条任务回执。收到 `404 task_missing` 时先查项目列表，核对版本后再决定是否重传。

## 04 · 当前页面与调试

先确认当前页面，再把它的 `sessionId` 放进每个调试 POST 的 JSON 正文。第 04、05 组的 JSON POST 成功时返回 `{sessionId, result}`，表内列出 `result` 中的字段。截图直接返回 PNG。遇到 `409 page_changed` 时重新核对页面。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/runtime` | 调试前、刷新后或用户切换项目后，确认手机上显示的是要检查的页面。 | 无。 | 等 `active=true`、`loading=false`。本地页（`kind="local"`）核对 `projectId` 和 `revision`，网址页（`kind="url"`）核对最终 `url`。查看 `status`，取本页 `sessionId`。 |
| `POST /v1/debug/screenshot` | 用户看到白屏、布局错位或底部按钮被裁切时，先看设备实际显示的网页画面。 | JSON `{"sessionId": "S"}` | 按 `image/png` 保存二进制响应。画面限于网页，不含系统弹窗。要定位对应节点，继续查 `elements`。 |
| `POST /v1/debug/elements` | 画面少了某个按钮时，检查它有没有生成。也可以只查看弹窗或表单内部的 DOM。 | 传 `sessionId`，可选 CSS `selector`、`depth`（默认 5，上限 12）、`limit`（默认 150，上限 500）。 | 查看 `root` 的子节点和 `count`。若 `truncated=true`，改查更小的子树后再判断元素是否缺失。 |
| `POST /v1/debug/inspect` | 按钮看得见却点不动时，检查它是否被禁用、移出视口或被其他元素挡住。 | 传 `sessionId`，用 `selector` 或视口 CSS 像素坐标 `x`、`y` 选元素。可选 `styles` 数组，最多 40 项。 | 读 `disabled`、`inViewport`、`rect`、`styles`。`hitTarget` 表示可见部分中心是否命中自身或子元素。`hit` 给出实际命中的元素。 |
| `POST /v1/debug/evaluate` | 页面有内容却显示旧数据时，在当前网页执行 JavaScript，直接读取页面状态或等待异步结果。 | JSON `{"sessionId": "S", "expression": "document.title"}`。多步操作改用含 `return` 的异步函数体 `script`。 | 读 `value`。`truncated=true` 时缩小返回范围。超时后先检查页面，避免重复执行会修改数据的脚本。 |
| `POST /v1/debug/storage` | 进度刷新后消失时，在保存前后和刷新后分别读取同一个键，对比页面实际写入的值。 | 传 `sessionId`，可选 `area`（`localStorage`、`sessionStorage`、`cookies`）和 `key`。 | 结果按区域和键分层，如 `result.localStorage.level`。只能读到当前网页可见的值。 |
| `POST /v1/debug/performance` | 只在某台手机上排版异常或首屏慢时，对照视口、像素比例和导航耗时。 | JSON `{"sessionId": "S"}` | `viewport` 是 CSS 宽高，`scale` 是像素比。用 `language`、`userAgent` 对比环境，用 `navigation` 查加载阶段。 |
| `POST /v1/reload` | 修改开发服务的页面后重新加载，或检查刷新后进度是否还在。 | JSON `{"sessionId": "S"}` | `reloading=true` 表示已发起刷新，外层仍是旧 `sessionId`。重查运行状态，等目标页加载结束并换用新 ID。 |

**示例 · 「保存」按钮是不是被遮住了？**

刷新前用 `runtime` 核对页面，先看 `errors`，再用 `inspect` 检查按钮，结合 `screenshot` 对照画面。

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

**如果按钮能点，也没有报错呢？**　第 03 组的 HTML 只画了按钮，没有绑定点击事件。打开这个 Demo 后，点击也不会保存。给按钮绑定保存逻辑，更新同一项目，再在真机上点一次，核对保存的值。系统弹窗和需要真实手势的操作由用户在设备上完成。

## 05 · 日志、异常与网络

准备复现问题时，先从 `/v1/session?guide=0` 取 `cursor`，再让用户操作一次。下列 GET 都支持可选查询参数 `after`、`limit`、`wait`、`sessionId`，默认值见第 06 组。示例假设复现前的游标为 `42`。

| 请求 | 用途 | 输入参数 | 返回值与判断 |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | 点击后没有反馈时，按时间顺序看控制台、异常、原生调用和其他非网络事件，找出流程停在哪里。 | `?after=42&sessionId=S`。可加 `limit`、`wait`。 | 依次看 `events[].type` 和 `data`。控制台记录有 `level`、`message`、`args`。要看请求另查 `network`。 |
| `GET /v1/debug/errors` | 白屏或操作中断时，先筛出页面上报的错误，减少普通日志的干扰。 | `?after=42&limit=20&sessionId=S`。可加 `wait`。 | 读 `events[].data.message`。没有错误记录时，仍需单独检查 HTTP 状态和插件调用结果。 |
| `GET /v1/debug/nativeLogs` | 网页点击「保存到相册」后没反应，确认调用是否到达 Capacitor、哪个插件收到了调用、最终是否被拒绝。 | `?after=42&wait=5&sessionId=S`。可加 `limit`。 | 按 `data.callId` 串起同一 `plugin`、`method` 的 `phase`。从 `started` 追到 `resolved` 或 `rejected`，失败时查看 `code`、`message`。 |
| `GET /v1/debug/network` | 表单提交后一直转圈时，确认页面是否发出了请求、发往哪里、耗时多久。 | `?after=42&sessionId=S`。可加 `limit`、`wait`。 | 按 `events[].data.id` 合并同一请求的更新。检查 `method`、`url`、`readyState`、`status` 和 `durationMs`。中途的 `status=0` 还不能判定失败。 |
| `POST /v1/debug/networkDetail` | 已经找到失败的请求，想进一步确认表单实际提交了什么、服务端返回了什么。 | JSON `{"sessionId": "S", "id": "N"}`。`id` 使用上一行 `data.id` 的原值。 | 核对 `id`、`url`、`method`、`status`、`durationMs`。对照 `requestHeaders`、`body` 与 `responseHeaders`、`response`。`truncated` 标记响应快照是否截断。 |

**示例 · 点了提交，为什么记录没有保存？**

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

**示例 · 让 AI 只看这次操作产生的记录**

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
