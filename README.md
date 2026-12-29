# Fullsee · 用 AI 在 iPhone 和 iPad 上运行网页 Demo

简体中文 · [English](./README.en.md) · [日本語](./README.ja.md)

Fullsee 让电脑上的 AI 通过本地连接，把 HTML 或静态 ZIP 安装到 iPhone 或 iPad 上，打开预览、调试并更新同一个 Demo。无需安装插件、输入 IP 或把整份文档发给 AI。

> 用 Bonjour 找 `_fullsee-api._tcp`（内网或 Mac 点对点），按 HTTPS 首页提示连接。

## 第一次使用

1. 打开 Fullsee，点首页右上角的 AI 连接状态，打开「允许电脑连接」。首次配对时留在这个窗口，按系统提示允许本地网络访问。
2. 把上面那句话发给电脑上的 AI，告诉它要安装或调试哪个项目。通常两台设备连上同一 Wi-Fi 即可。iPhone 或 iPad 也能与附近的 Mac 点对点连接，双方打开 Wi-Fi，无需加入同一网络。
3. 核对电脑名称和两边显示的 8 位匹配码。一致后在 Fullsee 点「允许连接」。无需把码发回给 AI。之后让 Fullsee 保持在前台即可。

Codex、Claude、Gemini、DeepSeek、千问、豆包、Kimi、WorkBuddy 等都可以参考这份说明。直连取决于当前模式能否在电脑上执行命令并访问设备。若只能聊天，请 AI 生成 HTML 或静态 ZIP，点 Fullsee 的「＋」手动导入。

## 给 AI 的连接步骤

**在用户电脑上操作。** 用 Bonjour 搜索 `_fullsee-api._tcp.local.`。在 macOS 上，使用 Network.framework 时，在搜索和连接两端都启用 `includePeerToPeer`，让系统选择局域网或点对点路径。按 Bonjour TXT 的 `id` 合并同一设备的结果。若有多台设备且目标不明，请用户选择。每次重新发现，避免依赖上次的地址。

1. **读取首页。** 向发现的服务发送 HTTPS `GET /`。使用 HTTP/1.1，每次请求单独连接。确认 `service` 为 `Fullsee`、`protocol` 为 `1`、`deviceId` 与 TXT 的 `id` 一致，再遵循 `connect`。设备使用自签名证书。对本次 TLS 连接实际收到的叶证书 DER 字节计算 SHA-256，转为小写十六进制指纹。后续每次请求发送数据前都要核对指纹。
2. **尝试复用。** 仅用有效的设备 UUID 查找 `~/.fullsee/pairings/<deviceId>.json`。设备 ID 和已存指纹均匹配时，用 Bearer 令牌请求 `GET /v1/session`，成功后直接读取 `guide`。指纹变化时停用旧凭据。首次连接或收到 `401` 时重新配对。
3. **申请配对。** 若 `pairing` 为假，请用户打开 Fullsee 的「AI 连接」窗口。向 `POST /v1/pair` 提交 JSON，`name` 填用户认得的电脑名称。收到 `202` 后取出 `challenge`。
4. **显示匹配码。** 依次拼接小写指纹、一个半角冒号和原始 `challenge`，中间不加空格。对拼接结果的 UTF-8 字节计算 SHA-256，取十六进制结果的前 8 位并转大写。只向用户显示电脑名称和这 8 位匹配码，请用户在设备上核对并点「允许连接」。不要展示 `challenge`，也不要让用户回传匹配码。
5. **等候确认。** 约每秒向同一路径提交一次 JSON，`challenge` 字段沿用原值。`202` 继续等待，`410` 停止。仅在用户允许、收到 `200` 且 `deviceId` 一致后，将 `deviceId`、`fingerprint` 和 `token` 保存到上述本机记录，目录权限为 `0700`，文件权限为 `0600`。新窗口按同样步骤复用。

首次配对和恢复会话成功后，优先读取设备在 `guide` 中返回的完整 Fullsee.md。**不要打印令牌或原始响应，也不要把指南全文贴进聊天。**

## 安装、更新和调试

仅在用户要求时执行部署。受保护的请求使用 Bearer 令牌。每次部署、打开或网址预览都带上以新 UUID 为值的 `Idempotency-Key` 请求头。只有重试完全相同的请求时才复用该值。

- **安装**　先查 `GET /v1/capabilities` 和 `GET /v1/projects`。向 `POST /v1/deploy` 提供查询参数 `name`，上传 HTML 或含 `index.html` 的静态 ZIP 原始字节，内容类型分别为 `text/html` 和 `application/zip`。
- **更新**　核对 `canUpdate`，再向同一路径提供查询参数 `projectId` 和当前 `revision`。不要凭同名覆盖。
- **预览**　用 `POST /v1/open` 打开已保存的项目，JSON 中提供 `projectId` 和 `revision`。用 `GET /v1/tasks/{taskId}` 跟踪任务直至完成。`installed` 表示已保存，`loaded` 表示主页面已加载。
- **调试**　用 `GET /v1/runtime` 确认活动项目和版本。把当前 `sessionId` 放在 `POST /v1/debug/screenshot` 的 JSON 请求体中查看画面，或作为 `GET /v1/debug/errors` 的查询参数查看异常。页面切换后重新核对会话。修复后再次验证。

[Fullsee 中文协议指南](./Fullsee.md)
