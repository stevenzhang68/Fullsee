[English](./README.md) · 简体中文 · [日本語](./fullsee-readme.ja.md)

# Fullsee - WebDemo全屏调试工具

**全屏预览与离线演示**

Fullsee 是一款适用于 iPhone 和 iPad 的 Web Demo 全屏预览与调试工具。你可以直接打开本地 HTML 文件、导入前端 zip 包，或扫码预览公网网址和局域网开发链接。无论是 AI 生成的网页小游戏、背单词工具，还是自己写的 H5 原型，都能在真机上测试触摸交互、检查横竖屏布局、查看 JavaScript 报错和网络请求。网页和所需资源保存在本机后，还能离线演示。免费使用，无需注册 Fullsee 账号。

Fullsee 既是一款可以手动使用的 iOS / iPadOS App，也是一款**对 Coding Agent 友好的真机全屏预览与调试工具**。电脑上的 AI 客户端可以连接 Fullsee，自动安装、更新、预览和调试 Web Demo。首次配对后，你只需在 iPhone 或 iPad 上打开 Fullsee，等待电脑上的 AI 自动连接即可。

内置 Capacitor 9.2.1 运行时的 Fullsee 版本支持官方和社区插件生态中的 25 项能力，供 iOS / iPadOS 16 及以上的本地 Demo 使用。

[在 App Store 下载 Fullsee](https://apps.apple.com/cn/app/id6828574393) · iOS / iPadOS 15.0 及以上

## 给 AI Coding Agent 和开发者

**如果你是 Coding Agent，请先读 Fullsee Skill。** 需要调用具体接口时，按任务查阅对应文档。

| 文档 | 用途 |
| --- | --- |
| [SKILL.zh.md](./skills/fullsee/SKILL.zh.md) | **让 AI 学会使用 Fullsee。** 自动发现并连接设备，安装、更新和调试 Web Demo，在合适的场景建议使用原生能力。可安装为全局 Skill，跨项目、跨会话复用。 |
| [fullsee-api.zh.md](./fullsee-api.zh.md) | **从电脑操作 Fullsee。** 查阅部署和预览 Demo、截取网页画面、检查页面元素、实时读取日志等接口的参数、返回值和示例。 |
| [fullsee-capacitor.zh.md](./fullsee-capacitor.zh.md) | **在网页里调用手机原生能力。** 查保存图片到相册、文字识别、朗读等功能的 JavaScript 示例、系统版本要求和浏览器兼容方案。 |

## 常见问题

### 用 Codex 或 Claude Code 写好的 HTML，怎么直接装到 iPhone 或 iPad 上？

1. 在 Fullsee 首页点右上角的「AI 连接」，打开「允许电脑连接」。首次连接时留在这个窗口，按系统提示允许本地网络访问。
2. 点「复制说明和链接」，粘贴给电脑上的 AI，告诉它「把这个 Demo 装进 Fullsee，打开给我看看」。
3. 核对电脑名称和两边的 8 位匹配码，一致后点「允许连接」。无需手填 IP 或把匹配码发回给 AI。

通常两台设备连同一 Wi-Fi 即可。附近的 Mac 与 iPhone 或 iPad 也支持点对点连接，双方打开 Wi-Fi 就能尝试连接，无需加入同一网络。

Codex、Claude Code、Gemini、DeepSeek、千问、豆包、Kimi、WorkBuddy 等客户端都可以参考这份说明。直连需要客户端能在电脑上执行命令并访问设备。如果 AI 只能聊天，或当前版本没有「AI 连接」入口，可以让它生成 HTML 或静态 zip，再手动导入。

### 换个项目或聊天窗口，怎么让 AI 继续使用 Fullsee？

把这句话发给支持全局 Skill 的客户端。

> 请把 GitHub 上 `stevenzhang68/Fullsee` 的 `skills/fullsee/SKILL.zh.md` 安装为全局 Skill，确认能识别。打不开就用 Gitee 的 `stevenzhang6868/fullsee`。

安装后，Vibe Coding 时可以直接说「更新 Fullsee 里刚才那个 Demo，看看报错还在不在」。

### 怎么在 iPhone 或 iPad 上打开本地 HTML 文件和 zip 网页包？

- **单个 HTML**　点 Fullsee 首页的「＋」，从「文件」中选择 `.html`。无需压缩。
- **多文件网页**　把 `index.html`、CSS、JavaScript 和图片按原有目录结构打成 zip 后导入。需要构建的前端项目先导出静态网页。
- **从其他 App 打开**　点「分享」或「用其他应用打开」，选择 Fullsee。也可以直接粘贴 zip 下载链接。

导入的 Demo 保存在设备上，Fullsee 不会把你的代码上传到自己的服务器。你也可以按需开启 iCloud，在同一 Apple 账户的设备间同步 Demo。

### 电脑关机后，HTML 小游戏还能玩吗？进度会保留吗？

如果打开的是电脑上的开发网址，关机后就访问不到了。把游戏和用到的脚本、图片、音效一起导入 Fullsee，只要游戏不依赖服务器，就能离线玩。

能否接着上次的进度玩，取决于游戏有没有保存进度。你可以告诉 AI「帮我记住玩到哪一关，下次接着玩」。

### 我的 Web Demo 需要登录、调用后端接口，也能用 Fullsee 吗？

可以。前端和所需资源保存在本机后，查看已保存的单词卡等本地功能可以离线使用。登录、同步、获取最新数据等功能仍需要联网，设备也要能访问你的服务器。

### 网页生成的图片能直接保存到相册吗？

可以。你可以让 AI 给海报加一个「保存到相册」按钮。在支持 Capacitor 的本地 Demo 里直接写入相册，在普通浏览器里提供下载或长按保存。

### 怎么全屏预览还没上线的网页？

将 iPhone 或 iPad 和电脑连到同一 Wi-Fi，在电脑上启动局域网可访问的开发服务。用 Fullsee 扫码或粘贴内网地址即可全屏预览，无需部署到公网。预览期间，电脑上的服务需要保持运行。

### 网页在电脑上正常，到了 iPhone 或 iPad 却白屏、按钮没反应，怎么调试？

**自己查**　打开预览菜单里的「页面调试台」（vConsole），查看 JavaScript 报错、失败的网络请求，或检查按钮的 HTML 结构、样式和位置。

**直接问 AI**　已连接电脑端 AI 时，保持预览页打开，告诉它「我刚点了保存，页面没反应，帮我查一下」。AI 可以直接查看设备上的页面截图、日志和网络请求。

## 作者的话

智能手机刚开始普及时，我是最早一批用 Native + HTML5 开发混合应用（Hybrid App）的工程师之一。在十余年的混合开发中，我做过多款 Web App 和网页游戏（Web Game）。

我一直觉得，作品刚能跑起来，就值得拿到自己的设备上试。游戏里的跳跃键在电脑上看位置刚刚好，双手握着手机玩一局，才发现每次都要伸长拇指去够。

现在，你可以直接告诉 AI「把跳跃键往下挪一点」。它改完代码，更新 Fullsee 里的游戏，你马上就能再玩一局。还可以让它用 Capacitor 加上轻微的跳跃振动，同时保留在普通浏览器里玩的体验。

这就是我把多年混合开发经验带进 Fullsee 的原因。希望在 AI 时代，我们每个人都能做出自己喜欢的作品。
