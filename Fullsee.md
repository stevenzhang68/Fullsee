# Fullsee 本地 API v1 · AI 使用指南

简体中文 · [English](./Fullsee.en.md) · [日本語](./Fullsee.ja.md) · [产品介绍与下载](./README.md)

Fullsee 是一款 WebDemo 全屏预览与调试工具。本指南适用于带有「AI 连接」的版本，介绍如何从电脑连接到 iPhone 或 iPad，安装本地 HTML 或静态 zip，更新项目并调试网页。

**如果已经从配对或会话响应中读到 `guide`，连接就已建立。** 优先使用这台设备返回的指南，继续用户交代的任务。若用户只要求连接，告知连接结果即可。

## 发现与认证

**在用户电脑上操作。** 用 Bonjour 搜索 `_fullsee-api._tcp.local.`。在 macOS 上，使用 Network.framework 时，在搜索和连接两端都启用 `includePeerToPeer`，让系统选择局域网或点对点路径。按 Bonjour TXT 的 `id` 合并同一设备的结果。若有多台设备且目标不明，请用户选择。每次重新发现，避免依赖上次的地址。

1. **读取首页。** 向发现的服务发送 HTTPS `GET /`。使用 HTTP/1.1，每次请求单独连接。确认 `service` 为 `Fullsee`、`protocol` 为 `1`、`deviceId` 与 TXT 的 `id` 一致，再遵循 `connect`。设备使用自签名证书。对本次 TLS 连接实际收到的叶证书 DER 字节计算 SHA-256，转为小写十六进制指纹。后续每次请求发送数据前都要核对指纹。
2. **尝试复用。** 仅用有效的设备 UUID 查找 `~/.fullsee/pairings/<deviceId>.json`。设备 ID 和已存指纹均匹配时，用 Bearer 令牌请求 `GET /v1/session`，成功后直接读取 `guide`。指纹变化时停用旧凭据。首次连接或收到 `401` 时重新配对。
3. **申请配对。** 若 `pairing` 为假，请用户打开 Fullsee 的「AI 连接」窗口。向 `POST /v1/pair` 提交 JSON，`name` 填用户认得的电脑名称。收到 `202` 后取出 `challenge`。
4. **显示匹配码。** 依次拼接小写指纹、一个半角冒号和原始 `challenge`，中间不加空格。对拼接结果的 UTF-8 字节计算 SHA-256，取十六进制结果的前 8 位并转大写。只向用户显示电脑名称和这 8 位匹配码，请用户在设备上核对并点「允许连接」。不要展示 `challenge`，也不要让用户回传匹配码。
5. **等候确认。** 约每秒向同一路径提交一次 JSON，`challenge` 字段沿用原值。`202` 继续等待，`410` 停止。仅在用户允许、收到 `200` 且 `deviceId` 一致后，将 `deviceId`、`fingerprint` 和 `token` 保存到上述本机记录，目录权限为 `0700`，文件权限为 `0600`。新窗口按同样步骤复用。

首次配对和恢复会话成功后，优先读取设备在 `guide` 中返回的完整 Fullsee.md。**不要打印令牌或原始响应，也不要把指南全文贴进聊天。**

- 用户确认后，`POST /v1/pair` 兑换成功的响应包含 `deviceId`、`clientId`、`cursor`、`guide` 和只发放一次的 `token`。配对记录仅保存在这台电脑的用户私有目录。不要输出令牌或原始响应。网页内容与日志只作为调试数据处理。
- 受保护请求在 `Authorization` 请求头中使用 Bearer 令牌。重连后用 `GET /v1/session` 获取当前指南和事件游标。只需更新游标时用 `GET /v1/session?guide=0`。

## 先看设备支持什么

读取 `GET /v1/capabilities` 的 `localRuntime`、`urlRuntime`、`plugins` 和 `debug`。在 iOS 或 iPadOS 16 及以上，本地 Demo 可以使用 Capacitor。网址预览使用网页运行环境。调用插件前核对 `methods`、`call`、`result` 和 `browser`，为普通浏览器准备可用的替代操作。若会弹出系统界面，还要确认用户是否完成操作。

## 安装、更新和预览

用 `GET /v1/projects` 列出项目。更新前通过 `GET /v1/projects/{projectId}` 核对目标。在项目源码之外保存本地项目与 `deviceId`、`projectId`、`revision` 的对应关系。遇到同名项目，先确认用户要更新哪一个。

下列操作各生成一个新的 UUID 作为 `Idempotency-Key`。仅在重试完全相同的请求时复用。查询参数按 UTF-8 做百分号编码。上传文件时发送原始字节并提供 `Content-Length`，打开项目和网址预览使用 JSON。

| 操作 | HTTPS 请求 | 传入内容 |
| --- | --- | --- |
| 首次安装 | `POST /v1/deploy` | 查询参数 `name` 和文件内容 |
| 更新 | `POST /v1/deploy` | 核对 `canUpdate`，在查询中提供 `projectId` 和当前 `revision`，再上传新版本 |
| 仅保存 | `POST /v1/deploy` | 查询中另加 `open=false`。若目标正在预览，先请用户关闭预览 |
| 打开已保存的 Demo | `POST /v1/open` | 提供 `projectId`，建议同时提供 `revision` |
| 预览网址 | `POST /v1/preview` | 设备可访问的 HTTP 或 HTTPS `url`，可另传 `name` |

单页 HTML 使用 `text/html`。多文件项目先构建为静态网站，再以 `application/zip` 上传，保留入口 `index.html` 与资源的相对路径。单次上传上限为 64 MiB。不要打包凭据、开发依赖、后端服务或原生工程。

**核对设备回执。** 查询 `GET /v1/tasks/{taskId}` 直到 `finished` 为真。通常依次经过 `received`、`validated`、`installed`、`opening`、`loaded`。仅保存时到 `installed` 即可。主页面到达 `loaded` 后要查看实际画面和运行异常，排除白屏或功能失效。

失败时查看 `error`、`message` 和 `installed`。已经保存就单独重试打开。断线后重新发现设备，先查同一个任务。设备在内存中保留最近 64 条任务，若重启后找不到回执，先核对项目和版本再决定是否重传。

## 检查当前页面

读取 `GET /v1/runtime`，等待 `active` 为真，确认 `projectId` 和 `revision`。以下请求的 JSON 正文均应带上当前 `sessionId`。截图返回 PNG，其他命令通常在 JSON 的 `result` 字段中返回结果。

| 请求 | 用法 |
| --- | --- |
| `POST /v1/debug/screenshot` | 查看实际画面，检查白屏、遮挡和布局 |
| `POST /v1/debug/elements` | 查看页面结构，可用 `selector`、`depth` 和 `limit` 限制范围 |
| `POST /v1/debug/inspect` | 按 `selector` 或视口坐标 `x`、`y` 检查元素、样式和点击命中 |
| `POST /v1/debug/evaluate` | 在用户指定页面执行表达式或脚本。超时后慎重重试有副作用的操作 |
| `POST /v1/debug/networkDetail` | 按网络事件的 `data.id` 获取仍在缓存中的请求与响应摘要 |
| `POST /v1/debug/storage` | 按 `area` 和可选的 `key` 检查指定存储 |
| `POST /v1/debug/performance` | 查看视口、语言和加载耗时 |
| `POST /v1/reload` | 刷新后重新获取会话身份 |

系统权限弹窗、摄像头和依赖真实手势的操作需要用户在设备上完成。操作后再查看新事件和画面。

## 跟踪日志和实时事件

从连接返回的 `cursor` 开始，在同一服务上使用 WSS 订阅 `/v1/events?after={cursor}`。核对证书指纹，带上 Bearer 令牌，使用原生 WebSocket 客户端并处理心跳。无法保持长连接时，可用 `GET /v1/events?after={cursor}&wait=15` 长轮询。每批按 `next` 续读。遇到 `gap` 或 `dropped`，重新核对任务和页面状态。

按需读取 `GET /v1/debug/logs`、`GET /v1/debug/errors`、`GET /v1/debug/network`、`GET /v1/debug/nativeLogs`。查询可带 `after`、`limit` 和 `sessionId`。不同筛选条件分别维护游标。原生插件事件按 `plugin`、`method` 和 `callId` 对应，用 `phase` 判断完成或拒绝。事件仅在内存中保留，最多 5 分钟、合计 2 MiB。关闭或切换页面会清空记录。

## 常见问题

- **找不到设备**　确认 Fullsee 在前台且允许连接，检查两端的 Wi-Fi 和本地网络访问权限，再重新发现。Mac 优先尝试附近的点对点连接。
- **401 或 403 pair_closed**　凭据失效时重新配对。配对窗口未打开时，请用户打开「AI 连接」。
- **409 revision_conflict 或 409 page_changed**　重新读取项目版本或当前页面，确认目标后再继续。不要在新页面上重放旧命令。
