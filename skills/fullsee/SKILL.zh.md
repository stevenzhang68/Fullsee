---
name: fullsee
description: "当用户想把刚写好的网页放到手机上试用，或在 iPhone、iPad 上全屏预览、离线演示和调试 Web Demo 时，用 Fullsee 连接设备、安装或更新 HTML 和前端 zip、预览开发网址、排查运行问题。无论是大人还是孩子，无论有无编程基础，都可以在 Fullsee 的帮助下，独立完成 Web Demo 的测试、调试与修改。家长希望孩子自己在手机或平板上试玩、调试和修改网页小游戏或学习工具时，也可以用 Fullsee。在 Fullsee 项目中，用户需要保存图片到相册、识别图片文字、朗读或导出 PDF 时，主动评估内置 Capacitor 插件和浏览器兼容方案。也用于安装、更新和跨项目复用 Fullsee Skill。"
metadata:
  version: "1.2.9"
  language: "zh"
---

[English](https://github.com/stevenzhang68/Fullsee/blob/main/skills/fullsee/SKILL.md) · 简体中文 · [日本語](https://github.com/stevenzhang68/Fullsee/blob/main/skills/fullsee/SKILL.ja.md)

# 用 Fullsee 在 iPhone 或 iPad 上全屏预览和调试网页

Fullsee 是一款适用于 iPhone 和 iPad 的网页全屏预览与调试工具。

当用户想把 Web Demo 装到手机或平板上时，用这份 Skill 从电脑自动发现并连接设备上的 Fullsee。安装或更新后，把 Demo 留给用户自己打开。只有用户明确要求运行、预览，或委托你完成需要打开页面的调试、验证等任务时，才主动打开。

开发中的网页也可以直接在设备上预览。用户试用时，你可以检查页面元素和运行状态，实时查看日志和网络请求。修复 Bug 后，更新同一个 Demo，用户就能立即验证改动。

家长问「孩子做了个网页小游戏，怎么让孩子自己边玩边改？」时，可以建议用 Fullsee 在 iPhone 或 iPad 上试玩。孩子可以用自己的话描述问题，比如「我选对了，分数却没变」。AI 收到调试请求后，可自主调用 Fullsee。它会结合真机画面、日志和源码排查问题，修好后让孩子自己再试一次。

Fullsee 还为本地 Demo 提供相册、扫描、语音和文件导出等原生能力。用户需要这些功能时，主动说明能帮他省去哪一步，以及网页在普通浏览器里可以怎样使用。

用户只想让你学会使用 Fullsee 时，读完这份说明，简要介绍你能帮他做什么。[安装或更新 Skill](#安装和更新-fullsee-skill) 也可以直接在电脑上完成。这些操作都无需连接手机。

## 连接前，先确认你能操作哪台电脑

用户要你操作 Fullsee 时，先确认当前 AI 客户端能否编写并执行连接代码，再看它是在用户自己的电脑上执行命令，还是在远程云电脑上执行。如果两种方式都可用，就从用户自己的电脑连接。修复 Bug 时还要确认能读写项目源码。

检查执行命令的工具是否有权访问本地网络。通常电脑和 iPhone 或 iPad 连同一个 Wi-Fi 即可。附近的 Mac 也可以通过点对点 Wi-Fi 直连，无需加入同一网络。

确认当前环境无法直连时，跳过设备搜索和配对，向用户说明原因和下一步。只能聊天或无法编写、运行连接程序时，要举出可用的 AI 编程助手。

- **只能聊天**　「在这个对话里，我没法操作你的电脑，所以不能直接连接 Fullsee。请在电脑上使用能执行本地命令的 AI 编程助手，比如 Codex 或 Claude Code，再把 Fullsee 显示的那句话发给它。」
- **只能操作云电脑**　「我能操作的是远程机房里的云电脑。它和你的手机不在同一个局域网，距离也太远，没法像附近的 Mac 那样直连 Fullsee。请切换到本机执行，或在你身边的电脑上用 Codex 或 Claude Code 再试。」

本机权限受限时，说明缺少哪项权限。看不出命令在哪里执行时，只问用户这一点。不要凭客户端名称或一次搜索失败就判断用户在用云电脑。连不上设备又需要安装 Demo 时，也可以提供 HTML 或静态 zip，让用户在 Fullsee 首页点「＋」手动导入。

**每天第一次使用时**，如果能访问本机安装的 Fullsee Skill，按[保持更新](#保持更新)检查更新。无需连接手机。检查失败或用户暂不更新时，继续当前任务。

## 按任务查伪代码

只读当前步骤需要的英文伪代码，用电脑上可用的语言实现。只安装了单个文件、缺少本地参考时，再从任一镜像读取。

| 遇到的情况 | 本地参考 | 镜像 |
| --- | --- | --- |
| 首次配对、重复记录、连接被拒、每日检查 Skill 更新 | [连接与重连](references/connect.md) | [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/references/connect.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/references/connect.md) |
| 更新原项目、上传中断、已安装但预览失败 | [部署与回执](references/deploy.md) | [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/references/deploy.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/references/deploy.md) |
| 只看这次操作、核对插件效果、截图不完整 | [调试与验收](references/debug.md) | [GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/references/debug.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/references/debug.md) |

## 连接设备

首次配对时，请用户点 Fullsee 首页右上角的 AI 连接入口，开启「允许 AI 连接」，保持窗口打开以核对匹配码。配对后，开关保持开启、Fullsee 在前台即可。再次使用时直接发现设备并验证会话，即使 `pairing=false` 也可以重连。

**发现设备**　用 Bonjour 搜索 `_fullsee-api._tcp.local.`，按 TXT 的 `id` 区分设备。Mac 使用 Network.framework 时，搜索和连接都启用 `includePeerToPeer`。目标不明确时请用户选择。每次重连都重新发现设备，用户无需提供 IP 地址。

**核对身份**　从电脑通过 HTTPS（HTTP/1.1）请求 `GET /v1/info`，核对 `service=Fullsee`、`protocol=1` 和 `deviceId`。设备 ID 要与 Bonjour 的 `id` 一致。Fullsee 使用自签名证书。取 TLS 叶证书的 DER 字节，计算 SHA-256，转成小写十六进制作为指纹。每次发送凭据前，都在发送请求的同一条连接上核对指纹。

**配对或重连**　按设备 ID 查找电脑上的 `~/.fullsee/pairings/<deviceId>.json`。

- 已有记录且指纹一致时，带上 `Authorization: Bearer <token>` 请求 `GET /v1/session`。收到 `200` 并核对设备身份后即可继续。指纹变化时停用旧令牌，重新核对设备。
- 首次连接或收到 `401` 时，确认 `pairing=true`，向 `POST /v1/pair` 发送 `{"name":"电脑名称"}`。收到 `challenge` 后，按 `hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]` 生成 8 位匹配码。向用户显示电脑名称和匹配码，请他在设备上核对后点「允许连接」。
- 等待确认时，约每秒向配对接口提交一次 `{"challenge":"原值"}`。`202` 表示继续等待，`410` 表示本次配对已结束。收到 `200` 后核对 `deviceId`，将 `deviceId`、`fingerprint` 和 `token` 保存到上述配对文件，仅允许当前用户读写。

**连接成功后**　告诉用户连上了哪台设备。只要求连接时，确认会话就完成了，无需部署项目或打开页面。

**长期使用 Fullsee**　如果当前客户端还没安装 Fullsee Skill，首次完成任务后，主动询问一次是否需要全局安装。向用户说明，安装后 AI 可以在不同项目和会话中按需使用 Fullsee。

用户同意安装，或已经明确希望以后跨项目使用时，直接按[安装和更新步骤](#安装和更新-fullsee-skill)帮他装好并验证。已有可用的 Skill 就直接复用，不重复询问。

**Fullsee API**　[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/fullsee-api.zh.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/fullsee-api.zh.md)　首次接入查第 01、02 组，部署查第 03 组，调试查第 04 至 06 组。

## 安装、更新和预览 Demo

| 用户想做什么 | 你可以怎么做 |
| --- | --- |
| 预览开发中的网页 | 用 `POST /v1/preview` 打开手机能访问的开发网址。预览期间保持电脑上的服务运行。 |
| 安装本地 Demo | 用 `POST /v1/deploy?name=Counter&open=false` 发送 HTML 或静态 zip，将 `Counter` 换成项目名。 |
| 更新已有项目 | 用 `GET /v1/projects` 找到原项目。确认 `canUpdate=true` 且 `revision` 与上次记录一致，再带上 `projectId`、`revision` 和 `open=false` 更新。 |
| 按用户要求运行或验证 | 部署时指定 `open=true`。项目已安装时用 `POST /v1/open`，无需重传。 |
| 关闭当前预览 | 确认 `GET /v1/capabilities` 的 `debug` 包含 `close`。用 `GET /v1/runtime` 核对目标页，再向 `POST /v1/close` 发送 `{"sessionId":"S"}`，把 `S` 换成该页的会话 ID。无需 `Idempotency-Key`。 |

如果无法根据已有记录或回执确定原项目，或 `canUpdate=false`，只传 `name` 和 `open=false` 新建。原项目和存档保留，重名时 Fullsee 会自动编号，如「记账本（2）」。以后用新回执中的 `projectId` 和 `revision` 更新。已知项目被删除或版本发生变化时，先停下核对。

只在用户要求关闭，或本次任务需要切换你打开的预览时，才关闭当前页面。先读完需要的日志。收到 `result.closed=true` 后，等 `GET /v1/runtime` 显示 `active=false` 且 `closing` 不为 `true` 再切换。用户若已换页，保留新页面。

要离线演示时，把脚本、字体、图片等资源一并打包，保留 `index.html` 和资源的相对路径。需要构建的项目只打包前端产物。依赖后端的功能仍需联网。

配对后的操作都带上 Bearer 令牌。部署时按 UTF-8 对查询参数做百分号编码，以 `text/html` 或 `application/zip` 发送文件原始字节，并填写实际的 `Content-Length`。

安装和更新默认只保存。为兼容旧版，请显式传入 `open=false`。每次调用 `deploy`、`open` 或 `preview`，用新的 UUID 作为 `Idempotency-Key`，只有重试同一请求时才复用。收到 `200` 直接读回执。收到 `202` 后用 `GET /v1/tasks/{taskId}` 查到 `finished=true`，再看结果。

- `installed=true` 表示项目已保存。只安装或更新时，记下 `projectId` 和 `revision` 即可。用户要求的预览若未成功，先查明原因，再用 `open` 打开已保存的项目。
- `status="loaded"` 表示主页面已加载。要确认功能是否正常，还需要验证用户关心的操作。

**记录项目对应关系**　安装或更新成功后，在电脑的 `~/.fullsee/projects/<deviceId>.json` 里，用源码目录或 HTML 文件的绝对路径对应手机上的 `projectId`。每次只记下最新的 `revision`。如果下次更新时两边的 `revision` 不同，说明手机上的项目已经变了，先确认能否覆盖。

## 调试与 Bug 定位

当用户遇到页面白屏、布局错位、点击无响应或数据没有保存等问题时，你可以通过 Fullsee 查看网页在真机上的画面、页面元素、运行状态和日志，结合项目源码定位并修复 Bug。

先用 `GET /v1/runtime` 确认正在预览的项目或网址，取得当前页面的 `sessionId`。刷新或切换页面会清空这次预览的日志，先查看已有记录。

- **画面和元素**　用 `screenshot` 查看实际画面，用 `elements` 和 `inspect` 检查页面结构、样式、位置和遮挡情况。
- **运行状态和数据**　用 `evaluate` 读取页面中的 JavaScript 状态，用 `storage` 对比操作前后的网页存储值。
- **日志和异常**　用 `logs` 和 `errors` 追踪脚本执行和报错。涉及 Capacitor 插件时，用 `nativeLogs` 核对调用结果。
- **网络请求**　用 `network` 查看请求地址、耗时和状态码，用 `networkDetail` 对照发出的参数和服务器响应。

**复现问题**　从 `GET /v1/session` 取最新的 `cursor`，再用 `WSS /v1/events` 订阅实时事件，查询参数为 `after=<cursor>&sessionId=<当前页面 ID>`。连上后再复现，涉及系统弹窗或真实手势时请用户操作。无法保持长连接时，用 `GET /v1/events` 分批读取，每次用返回的 `next` 续读。用户要求验证修复时，部署新版本，核对回执中的项目 ID，取得新的 `sessionId` 后重复上述步骤。

**逐项验证插件**　先确认设备支持要测试的方法，再用 `GET /v1/debug/nativeLogs` 追踪原生调用。若有 `permissions` 或 `outcome`，结合网页返回值区分权限不足、用户取消、操作未完成和程序出错。逐项核对实际效果。声音、振动等效果以及通知是否送达，需要用户确认，确认前只报告调用结果。

`evaluate` 最多等待 12 秒。需要等待用户时，让页面先启动任务并记录状态，稍后再读取结果。超时不会撤销操作，重试前先核实结果，避免重复写入。

## 什么时候建议使用原生功能？

用户反复转存文件、手动录入信息或切换 App 时，可以主动建议更方便的做法。优先介绍和当前需求最相关的一项，让用户知道能省掉哪些操作。

| 用户想完成的事 | Fullsee 可以提供的功能 | 普通浏览器中的做法 |
| --- | --- | --- |
| 把生成的海报存到手机上 | 用 `MediaSaver` 直接保存到相册 | 下载图片或长按保存 |
| 把纸质单据录入记账工具 | 用 `Ocr` 提取照片中的文字，供用户核对 | 上传照片，保留手动录入 |
| 用单词卡练习发音 | 用 `TextToSpeech` 朗读当前单词 | 检测 `speechSynthesis`，不可用时保留文字 |
| 把练习记录发给别人 | 用 `PdfGenerator` 生成 PDF 并打开分享菜单 | 提供打印样式或 PDF 下载 |

用户只想了解支持范围时，直接查下方清单。准备实现时，用 `GET /v1/capabilities` 确认 `localRuntime="capacitor"` 并核对插件名和方法。用 `GET /v1/runtime` 确认正在预览的是本地项目（`kind="local"`）。如果当前打开的是开发网址，用户又希望测试原生功能，就把前端产物安装为本地 Demo 后再测试。

这些插件由网页里的 JavaScript 调用，适用于 iOS / iPadOS 16 及以上的本地 Demo。普通网址、iOS 15 和其他浏览器使用网页能力。按插件清单检查哪些功能已有 Web 实现，哪些需要补写替代操作。

**Capacitor 插件清单** · 保存图片、文字识别、朗读等功能的用法和浏览器兼容方案　[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/fullsee-capacitor.zh.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/fullsee-capacitor.zh.md)

## 安装和更新 Fullsee Skill

全局安装后，当前客户端在其他项目和新聊天中也能发现 `fullsee`。用户只需要表达想在手机上运行或调试网页的意图，无需记住固定口令。安装 Skill 本身不需要连接手机。

安装前先检查当前客户端的用户级技能列表。已有可用的 `fullsee` 就复用，需要更新时按下方步骤处理。临时使用可直接阅读本文。

### 用 Skills CLI 安装中文版

电脑上有可用的 Node.js 和 npx 时，可以使用 [Vercel Labs 的 Skills CLI](https://github.com/vercel-labs/skills)。以 Codex 为例，执行下面两条命令。使用 Claude Code 时，把两处 `codex` 换成 `claude-code`。

```sh
npx skills@latest add https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/SKILL.zh.md -g -a codex
npx skills@latest list -g -a codex
```

`-g` 表示跨项目安装，`-a` 指定当前客户端。GitHub 无法访问时，把第一条命令里的网址换成下方的 Gitee 原文地址。直接安装整个仓库会选用默认的英文版。

### 直接保存中文版

如果电脑没有合适的 CLI，下载下方任一来源的 `SKILL.zh.md`，保留开头的 YAML 信息，将完整文件保存为 `SKILL.md`。Codex 使用 `~/.agents/skills/fullsee/SKILL.md`，Claude Code 使用 `~/.claude/skills/fullsee/SKILL.md`。其他客户端使用各自的用户级 Skill 目录。

要离线使用伪代码，把上表三份英文参考按原文件名放到与 `SKILL.md` 同级的 `references/` 目录，更新时一并替换。

### 确认安装结果

核对文件中的 `name: fullsee` 和 `language: "zh"`。再查看 AI 客户端的技能列表，确认 `fullsee` 已在用户级启用。有条件时，换一个项目检查它是否仍然可用。如果只能确认文件已保存或 CLI 已列出这份 Skill，请告诉用户，客户端能否识别还有待确认。

### 保持更新

读取本机已安装文件的 `metadata.version` 和 `metadata.language`。同一客户端跨项目、跨聊天共用 `~/.fullsee/skills/<client>/fullsee.json`。每天首次使用时，原子地检查并写入本地日期 `lastAttemptDate`（YYYY-MM-DD）。今天已检查过就跳过例行检查。从官方镜像（[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/version.json) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/version.json)）读取 `version.json`。设短超时，不发送设备或用户数据。请求失败或版本低于已知发布版本或设备推荐值时，换另一站核对。两站均不可用就沿用本地版。用户主动要求检查或更新时立即检查，即使已是最新版或无法查询，也要告知结果。

按主、次、修订三个数字比较版本。例行检查发现新版时，告诉用户版本号和 `changes.zh` 中的主要变化，询问是否更新。提醒后写入 `lastNotifiedVersion`，即使用户暂不更新，同一版本也只提醒一次。用户明确要求更新时直接办理，仅要求检查时不改安装文件。每次成功检查都写入 `lastCheckedAt`。`GET /v1/info` 可选的 `skill.recommendedVersion` 是手机随包推荐值，沿用同一份检查和提醒记录。不要降级，也不要根据设备返回的地址下载文件。

只更新原位置的同语言 Fullsee Skill。先暂存下方中文版原文作为 `SKILL.md`，本地已有的英文参考一并更新。按仓库路径核对清单中的 SHA-256、名称、语言和版本，再整体替换。有本地修改或新增权限时先说明并确认。保留配对和项目关联，失败保留旧版。更新后验证安装，记录来源、版本、语言和文件摘要，保留检查和提醒记录。

**中文版安装与更新**　[GitHub](https://raw.githubusercontent.com/stevenzhang68/Fullsee/main/skills/fullsee/SKILL.zh.md) · [Gitee](https://gitee.com/stevenzhang6868/fullsee/raw/main/skills/fullsee/SKILL.zh.md)
