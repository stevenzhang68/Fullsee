简体中文 · [English](./Fullsee.en.md) · [日本語](./Fullsee.ja.md)

# Fullsee API v1 · 电脑端接口参考

[连接与操作示例](./Guide.md) · [Fullsee Skill](./fullsee-skill.md) · [Capacitor 插件](./Capacitor.md) · [首页](./README.md)

## 01 · 设备发现与文档

| 请求 | 用途 | 输入参数 | 返回值 |
| --- | --- | --- | --- |
| `GET /v1/info` | 识别设备 | — | `service`, `protocol`, `deviceId`, `pairing`, `connect` |
| `GET /` | 读取服务首页 | — | 与 `/v1/info` 相同 |
| `GET /Fullsee.md` | 获取当前版本的指南 | — | `text/markdown` |
| `GET /v1/openapi.json` | 获取接口定义 | — | OpenAPI 3.0.3 · `application/json` |

## 02 · 配对、会话与能力

| 请求 | 用途 | 输入参数 | 返回值 |
| --- | --- | --- | --- |
| `POST /v1/pair` | 请求配对或领取令牌 | JSON · `name` 或 `challenge` | `202` 等待确认，首次返回 `challenge`, `expiresIn`。`200` 会话和一次性签发的 `token` |
| `GET /v1/session` | 恢复会话 | 查询 · `guide=0` 可省略正文 | `deviceId`, `clientId`, `cursor`, `guide` |
| `GET /v1/capabilities` | 查询设备能力 | — | `appVersion`, `osVersion`, `protocol`<br>`deploy`, `maxUploadBytes`<br>`localRuntime`, `urlRuntime`, `capacitor`, `plugins`<br>`debug`, `events`, `cloudEnabled`, `guide` |

## 03 · 项目、部署与任务

| 请求 | 用途 | 输入参数 | 返回值 |
| --- | --- | --- | --- |
| `GET /v1/projects` | 列出本地项目 | — | `projects[]` |
| `GET /v1/projects/{projectId}` | 核对项目和版本 | 路径 · `projectId` | `projectId`, `name`, `kind`, `canUpdate`, `revision`, `entry` |
| `POST /v1/deploy` | 安装或更新本地 Demo | 查询 · 新建 `name`，更新 `projectId` + `revision`，可选 `open`（默认 `true`）<br>正文 · HTML 或 zip 原始字节 | `202` / `200` · 任务回执 |
| `POST /v1/open` | 打开已保存的项目 | JSON · `projectId`，可选 `revision` | `202` / `200` · 任务回执 |
| `POST /v1/preview` | 预览网址 | JSON · `url`，可选 `name` | `202` / `200` · 任务回执 |
| `GET /v1/tasks/{taskId}` | 查询任务结果 | 路径 · `taskId` | `taskId`, `status`, `finished`, `installed`<br>`projectId`, `revision`, `error`, `message` |

## 04 · 当前页面与调试

| 请求 | 用途 | 输入参数 | 返回值 |
| --- | --- | --- | --- |
| `GET /v1/runtime` | 获取当前页面与会话 | — | `active`, `projectId`, `kind`, `revision`<br>`sessionId`, `loading`, `url`, `status` |
| `POST /v1/debug/screenshot` | 截取网页画面 | JSON · `sessionId` | `image/png` |
| `POST /v1/debug/elements` | 读取 DOM 结构 | JSON · `sessionId`，可选 `selector`、`depth`（默认 5，上限 12）、`limit`（默认 150，上限 500） | `root`, `count`, `truncated` |
| `POST /v1/debug/inspect` | 检查样式与点击命中 | JSON · `sessionId`，`selector` 或坐标 `x`、`y`，可选 `styles[]`（最多 40 项） | `rect`, `styles`, `disabled`, `hit`, `hitTarget`, `inViewport` |
| `POST /v1/debug/evaluate` | 执行 JavaScript | JSON · `sessionId`，`expression` 或含 `return` 的异步函数体 `script` | `value`, `truncated` |
| `POST /v1/debug/storage` | 读取网页存储 | JSON · `sessionId`，可选 `area`, `key` | `localStorage`, `sessionStorage`, `cookies` |
| `POST /v1/debug/performance` | 读取页面性能信息 | JSON · `sessionId` | `viewport`, `scale`, `language`, `userAgent`, `navigation` |
| `POST /v1/reload` | 刷新页面 | JSON · `sessionId` | `reloading=true`，外层仍为旧 `sessionId` |

## 05 · 日志、异常与网络

| 请求 | 用途 | 输入参数 | 返回值 |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | 读取非网络日志 | 查询 · `after`, `limit`, `wait`, `sessionId` | 事件批次 · 控制台、异常、原生调用及其他 |
| `GET /v1/debug/errors` | 读取页面报错 | 查询 · `after`, `limit`, `wait`, `sessionId` | 事件批次 · `events[].data.message` |
| `GET /v1/debug/nativeLogs` | 跟踪 Capacitor 调用 | 查询 · `after`, `limit`, `wait`, `sessionId` | 事件批次 · `plugin`, `method`, `callId`, `phase` |
| `GET /v1/debug/network` | 读取网络请求 | 查询 · `after`, `limit`, `wait`, `sessionId` | 事件批次 · `events[].data.id` |
| `POST /v1/debug/networkDetail` | 查询单次请求详情 | JSON · `sessionId`, `id` | `id`, `url`, `method`, `status`<br>`requestHeaders`, `responseHeaders`, `body`, `response`, `truncated`, `durationMs` |

## 06 · 事件与实时订阅

| 请求 | 用途 | 输入参数 | 返回值 |
| --- | --- | --- | --- |
| `GET /v1/events` | 读取全部事件或长轮询 | 查询 · `after`, `limit`, `wait`, `sessionId` | `events[]`, `next`, `more`, `gap` |
| `WSS /v1/events` | 订阅只读事件流 | 查询 · `after`, `limit`, `sessionId` | `101` 升级后逐帧推送 JSON 事件批次 |

## 通用约定

- **连接**　支持「AI 连接」的 Fullsee 版本使用 HTTPS 和 HTTP/1.1，每次请求独立建连。第 01 组和配对接口可匿名访问。其余请求使用 `Authorization: Bearer <token>`。指纹核对和首次配对步骤见[连接指南](./Guide.md)。
- **参数**　`—` 表示无需业务参数。查询值用 UTF-8 百分号编码。POST 提供实际字节数 `Content-Length`。JSON 上限 64 KiB，打开项目和预览网址各 32 KiB。部署接受 `text/html` 或 `application/zip`，上限 64 MiB。
- **部署**　为第 03 组每次新提交生成独立的 `Idempotency-Key`，只在重试相同请求时复用。更新前核对 `canUpdate=true` 和当前版本。新项目名称最多 255 个字符、4096 个 UTF-8 字节。仅保存传 `open=false`，此时若目标正在预览，先关闭预览。
- **任务回执**　提交返回 `202` 表示处理中，`200` 可返回已完成的任务。凭 `taskId` 查至 `finished=true`。以 `installed` 判断是否写入，以 `status="loaded"` 判断主页面是否加载。失败任务也可能查到 HTTP `200`，检查 `status` 和 `error`。
- **页面结果**　第 04、05 组的 JSON POST 响应使用 `{sessionId, result}`，表内列出 `result` 的主要字段。截图直接返回 PNG。刷新后重新获取 `sessionId`。网址预览没有本地 `revision`。存储值按区域和键读取，如 `result.localStorage[key]`。
- **事件批次**　事件查询参数均可选。`after` 默认 0，`limit` 默认 100（1–200），HTTPS 的 `wait` 默认 0 秒（最长 25 秒）。每批包含 `events[]`、`next`、`more`、`gap`。按筛选条件分别记录 `next`，断线后用它作为 `after` 续读。
- **错误**　请求失败时读取 `error` 和 `message`。返回字段取决于设备版本和运行状态。
