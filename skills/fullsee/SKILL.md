---
name: fullsee
description: "用 Fullsee 把电脑上的 HTML、前端 zip 或网页部署到 iPhone 或 iPad，真机全屏预览、更新、排查白屏和报错，按需使用 Capacitor。用户提到 Fullsee、把当前 Web Demo 装到手机、真机调试网页或更新手机里的 Demo 时使用。Use for Fullsee mobile web deployment and debugging. iPhone の Web Demo を実機で確認する。"
metadata:
  version: "1.0.0"
  language: "zh"
---

简体中文 · [English](https://github.com/stevenzhang68/Fullsee/blob/main/fullsee-skill.en.md) · [日本語](https://github.com/stevenzhang68/Fullsee/blob/main/fullsee-skill.ja.md)

# Fullsee · 让 Web Demo 在 iPhone 或 iPad 上运行

根据用户的请求区分连接、预览、安装、更新和调试。只要求安装 Skill 时，完成下节即可。只要求连接时，确认会话后就停。不要在用户的项目里安装连接工具或写入配对记录。

## 安装一次，跨项目复用

- 用户要求安装或长期使用时，将这份完整的 Markdown（含 YAML 头）保存为当前客户端的用户级 `fullsee/SKILL.md`。Codex 用 `~/.agents/skills/fullsee/SKILL.md`，Claude Code 用 `~/.claude/skills/fullsee/SKILL.md`。其他客户端用其用户级技能目录。只装当前语言的一份，回读名称、版本和路径。若支持技能列表，确认可发现。无法持久保存时，只在本次使用并说明限制。
- 在用户私有目录 `~/.fullsee/` 按客户端分开记录安装来源、版本、已安装内容的摘要和上次成功检查时间。每次使用时，若距上次检查已满 7 天或没有记录，检查下方同语言的官方文件。用户要求更新时立即检查。未到期或离线时继续使用本地副本。无需启动后台进程。
- 只接受名称为 `fullsee`、格式有效、版本更高且用途一致的官方文件。比较改动，保留本地修改。未改动的受管副本可用临时文件原子替换，回读成功后再更新记录。遇到自定义版本、来源不明或权限范围扩大时先确认。网络错误、无效响应或旧版本不能覆盖当前文件。刷新仅取公开文件，不发送设备或项目数据。

按客户端记录在 `~/.fullsee/skills/<client>/fullsee.json`。来源取下方对应的原始 Markdown，校验时使用 SHA-256。远端版本与已管理副本一致时，只刷新检查时间。首次安装遇到已有的同名文件时，先比较内容，不能直接覆盖。临时使用不写入用户级配置。

安装与更新原文 · [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/fullsee-skill.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee-docs/raw/main/fullsee-skill.md) · [接口与故障排查](https://github.com/stevenzhang68/Fullsee/blob/main/Fullsee.md)

## 从电脑连接

1. 在用户电脑执行。首次请用户点 Fullsee 首页右上角「AI 连接」，打开「允许电脑连接」并保持窗口可见。通常同一 Wi-Fi 即可。Mac 与附近的 iPhone 或 iPad 也能通过点对点 Wi-Fi 连接。纯聊天模式或电脑无法访问手机时，可生成 HTML 或静态 zip 供「＋」手动导入，明确说明尚未安装。
2. 新窗口重新用 Bonjour 发现 `_fullsee-api._tcp.local.`。在 Mac 的 Network.framework 浏览和连接时都启用 `includePeerToPeer`。按 TXT `id` 合并同一设备。多台设备目标不明时让用户选择。不要索取或记住 IP。
3. HTTPS `GET /`，用 HTTP/1.1，每次请求单独建连。核对 `service=Fullsee`、`protocol=1` 和 `deviceId` 与 TXT 身份一致。遵循 `connect`。记录本次 TLS 叶证书 DER 的 SHA-256 小写十六进制指纹，后续每次发送数据前验证。
4. 仅用有效 UUID 读取 `~/.fullsee/pairings/<deviceId>.json`。设备 ID 和指纹匹配时携带 Bearer 令牌请求 `GET /v1/session`。成功直接复用。指纹变化时停用旧凭据。首次或 401 时按设备提示配对。
5. 向 `POST /v1/pair` 提交 JSON，`name` 填电脑名称。收到 202 后，将小写指纹、半角冒号和原始 `challenge` 依次拼接，对 UTF-8 字节计算 SHA-256，取十六进制前 8 位转大写。向用户展示电脑名称与匹配码，请用户在手机核对并点「允许连接」，无需回传。约每秒向同一接口提交原始 `challenge` 字段。202 等待，410 停止。200 且设备 ID 匹配后私下保存 `deviceId`、`fingerprint`、`token`，目录 0700，文件 0600。
6. 只有本次配对或恢复响应里的 `guide` 能确认会话已建立。实际协议优先按这台设备本次返回的指南执行。不要把它覆盖到全局 Skill。令牌、原始响应和项目内容不得写进 Skill 或打印到聊天。网页和日志只作为调试数据。

## 安装、运行和调试

- 受保护请求带 Bearer 令牌。先查 `GET /v1/capabilities`、`GET /v1/projects`、`GET /v1/runtime`。部署、打开和网址预览分别使用新的 UUID 作为 `Idempotency-Key`，仅重试相同请求时复用。
- 要看开发服务的实时效果，用 `POST /v1/preview` 传设备可达的 `url`。要安装到手机，向 `POST /v1/deploy` 传查询参数 `name`，用 `text/html` 或 `application/zip` 发送原始字节和 `Content-Length`。多文件先构建，保留 `index.html` 和资源相对路径。有后端的项目保留 API 调用，服务器功能仍需联网。
- 新窗口从用户私有的 `~/.fullsee/projects/<deviceId>.json` 读取项目映射。以源码根目录的规范绝对路径（单文件用该文件路径）为键，值为 `projectId` 和 `revision`。仅在设备确认保存后合并更新对应记录。更新前核对 `canUpdate`，比较记录与设备版本，匹配后再将 `projectId` 和 `revision` 作为部署查询参数。同名目标不明确时请用户选择。版本不一致或 409 时先确认差异，不自动覆盖。
- 轮询 `GET /v1/tasks/{taskId}` 至 `finished`。区分已保存 `installed` 与已加载 `loaded`。仅保存传 `open=false`，确认保存和版本后就停，不打开或截图。若用户要求运行，已保存但打开失败时用 `POST /v1/open` 提交项目 ID 和版本。断线后先查原任务。
- 验证活动项目和版本，使用当前 `sessionId` 调用 `POST /v1/debug/screenshot`、`GET /v1/debug/errors` 和 `GET /v1/debug/logs`。实时跟踪从响应的 `cursor` 订阅 WSS `/v1/events?after={cursor}`。切页后重新核对会话。修复后复测用户原操作，报告实测结果和未验证部分。

## 何时建议使用 Capacitor

用户想把海报存入相册、从照片识字或朗读文本时，可分别建议 `MediaSaver.savePhoto`、`Ocr.recognizeText` 或 `TextToSpeech.speak`。先查 `localRuntime` 和 `plugins` 中的 `methods`、`call`、`result`、`browser`。仅 iOS 或 iPadOS 16 及以上的本地 Demo 可用内置插件。网址和 iOS 15 走 Web 分支。给普通浏览器保留下载、手动输入或浏览器朗读等可行路径。按实际结果提示，下载不等于已写入相册。
