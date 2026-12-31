[English](./README.md) · 简体中文 · [日本語](./fullsee-readme.ja.md)

# Fullsee - WebDemo全屏调试工具

**全屏预览与离线演示**

Fullsee 是一款 WebDemo 全屏预览与调试工具。无论是 AI 编程助手生成的代码，还是你亲手写的 WebApp/WebGame Demo 代码，都能在手机上运行，方便你检查布局、触摸交互和横竖屏体验。手动使用 App 全免费，无需注册 Fullsee 账号。**在手机上预览和测试 Web Demo 时，Fullsee 是 Harness 生态的完美搭档，也是一款人和 Agent 都能独立使用的 App。**

你可以自己在 iPhone 或 iPad 上预览和调试网页，也可以通过 [Fullsee Skill](./skills/fullsee/SKILL.zh.md) 让电脑上的 AI 客户端连接 Fullsee App，自动安装 Demo、发现并修复 Bug，再自动更新并在真机上复测。

无论是大人还是孩子，无论有无编程基础，都可以在 Fullsee 的帮助下，独立完成 Web Demo 的测试、调试与修改。

**连接电脑上的 AI**　开启「允许 AI 连接」，在电脑的 AI 对话框里输入 Fullsee 显示的那句话。首次连接时核对匹配码。配对后，保持开关开启，使用时让 Fullsee 留在前台，AI 就能自动找到设备并连接。更新同一个本地 Demo 时，Fullsee 会保留原有网页存档，方便用之前的数据复测。

**支持打开链接，立即测试**　扫码或粘贴公网网址、局域网开发链接，即可在 iPhone 或 iPad 上全屏预览。还在开发中的网页，无需部署到公网，也能直接在真机上测试。用 AI 做的网页游戏、背单词工具或 H5 原型，都能在真机上测试触摸交互和横竖屏布局，查看 JavaScript 报错和网络请求。

**支持单 HTML 和 zip 包，本地运行，离线演示**　直接打开单个 HTML 文件，或把网页和所需资源一起打包成 zip 导入。即使电脑关机，也能在手机上演示。登录、在线查询等依赖服务器的功能仍需联网。

**查看文件与分享项目**　导入 zip 后，在预览菜单里点「查看文件」，就能浏览项目目录、查看源码或单独导出文件。同一 Wi-Fi 下，iPhone 和 iPad 之间可以扫码分享单个 Demo 或整个文件夹。

**支持 Three.js 和 Unity Web Demo**　在真机上全屏预览用 Three.js 制作的 3D 场景，或试玩适配移动浏览器的 Unity Web Demo，看看画面是否流畅、触控是否跟手。支持 WebGL，也可在兼容的设备和网页环境中使用 WebGPU。

**调用原生功能**　从 iOS 和 iPadOS 16 起，本地 Demo 可以通过 JavaScript 调用 Fullsee 内置的 **Capacitor 9.2.1** 官方和社区插件，使用保存图片到相册、扫描文档、朗读文字等 25 项能力。查看[插件清单与 JavaScript 示例](./fullsee-capacitor.zh.md)。

[在 App Store 下载 Fullsee](https://apps.apple.com/cn/app/id6828574393) · iOS / iPadOS 15.0 及以上

## 给 AI Coding Agent 和开发者

**如果你是 Coding Agent，请先读 [Fullsee Skill](./skills/fullsee/SKILL.zh.md)。** 如果当前客户端尚未安装这份 Skill，请在首次使用后主动询问用户是否需要全局安装。用户同意后，帮他安装并确认客户端已识别。

[Fullsee Skill](./skills/fullsee/SKILL.zh.md) 提供三份**英文伪代码**，供 AI 按需参考，分别涵盖[设备连接与重连](./skills/fullsee/references/connect.md)、[项目部署与更新](./skills/fullsee/references/deploy.md)和[真机调试与验证](./skills/fullsee/references/debug.md)。其中也写明了遇到连接被拒、预览失败或截图不完整时该怎么处理。

**更新 Skill**　从 1.2.6 起，AI 会在你每天第一次使用 Fullsee Skill 时查看[公开版本](./version.json)，每个新版只提醒一次，确认后再更新。旧版用户可以直接告诉 AI「帮我更新 Fullsee Skill」。检查和更新都无需连接手机。

| 文档 | 用途 |
| --- | --- |
| [SKILL.zh.md](./skills/fullsee/SKILL.zh.md) | **让 AI 学会使用 Fullsee。** 发现并连接设备，按用户需求完成预览、安装和调试，判断何时建议使用原生功能。 |
| [fullsee-api.zh.md](./fullsee-api.zh.md) | **从电脑操作 Fullsee。** 查阅部署、预览、截图、页面检查和实时日志等接口的参数、返回值与示例。 |
| [fullsee-capacitor.zh.md](./fullsee-capacitor.zh.md) | **从网页调用原生能力。** 查阅各插件的 JavaScript 用法、系统要求和普通浏览器中的替代方案。 |

## 常见问题

### **01 · 如何让 AI 连接 Fullsee 并部署 Web Demo？**

通常两台设备连同一 Wi-Fi 即可。Mac 与附近的 iPhone 或 iPad 也可以通过点对点 Wi-Fi 连接，无需加入同一网络。

**首次连接**　点 Fullsee 首页右上角的 AI 连接入口，开启「允许 AI 连接」。在电脑的 AI 对话框里输入下面这句话。

“请阅读 GitHub 或 Gitee 上的 Fullsee Skill，自动连接这台设备的 Fullsee。”

核对电脑名称和匹配码后，点「允许连接」。配对成功后就可以关掉这个窗口。

**配对后**　保持 Fullsee 在前台，直接告诉 AI「把这个 Demo 装到 Fullsee」或「刚才页面卡住了，帮我查查哪里有 Bug」。AI 会自动发现并连接设备。如果只要求安装或更新，AI 会保存 Demo，留给你自己打开。

Codex、Claude Code、Gemini、DeepSeek、千问、豆包、Kimi、WorkBuddy 等电脑端 AI 客户端，只要能执行本地命令并访问你的设备，就可以连接 Fullsee。

---

### **02 · AI 和 Fullsee 能自主协作到什么程度？**

**从自动安装 Demo 到真机复测，都可以交给 AI。** 当你让 AI 排查问题时，电脑上的 AI 客户端可以通过 Fullsee Skill 连接 Fullsee App，直接查看 Demo 在 iPhone 或 iPad 上的实际画面、页面元素和运行状态，实时获取日志、网络请求和报错信息。

AI 可以结合这些信息，在电脑上的项目源码中找到并修复 Bug。随后，它会自动更新同一个 Demo，在真机上重复出错时的操作，确认问题是否解决。对于 AI 能自动复现的网页问题，全程无需你手动参与。

---

### **03 · 我的 Demo 会被上传吗？**

Fullsee 默认在本机保存和运行 Demo，不会将代码或存档上传到 Fullsee 的服务器。打开 iCloud 自动同步后，只有单独开启「代码同步」的 Demo 才会同步到你自己的 iCloud，存档还需开启「数据同步」。

Demo 自身的联网请求由网页代码决定。连接 AI 调试时，你授权的电脑可以读取当前页面和运行日志。

---

### **04 · 前端代码和网页存档能同步吗？**

可以。在每台设备上登录同一个 Apple 账户，打开 Fullsee「设置」中的「iCloud 自动同步」。在「同步详情」中为同一个 Demo 开启「代码同步」，需要同步网页存档时再开启「数据同步」。关闭代码同步也会关闭数据同步。支持 iOS / iPadOS 16 及以上版本。

代码同步会同步本地 Demo 的前端代码。数据同步支持 localStorage、IndexedDB（IDB）和 OPFS 中的网页存档。

「从 iCloud 删除」会移除云端副本。各台设备收到这个变更后，会停止同步这个 Demo，保留各自的本机内容。

---

### **05 · Demo 可以离线运行吗？**

可以。将网页和所需资源一起导入 Fullsee，就能离线打开。依赖服务器接口或在线资源的功能仍需联网。

---

### **06 · 如何用 Fullsee 在真机上调试网页、定位 Bug？**

- **手动调试**　打开预览菜单里的「页面调试台」（vConsole），查看页面元素、JavaScript 报错和网络请求。
- **AI 调试**　保持预览页打开，告诉已连接的 AI 你遇到了什么问题。它可以结合真机画面、页面状态、运行日志和源码定位并修复 Bug，再自动更新同一个 Demo，在真机上复测。

---

### **07 · Fullsee 支持用 Three.js 开发的 3D Demo 吗？**

支持。iOS / iPadOS 26 起，系统的 WebKit 支持 [WebGPU](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)，无需在 Fullsee 中手动开启。实际能否使用取决于设备、网页的运行环境和 Demo 采用的渲染方式。

---

### **08 · 什么是 Capacitor 增强？**

在 iOS / iPadOS 16 及以上版本，开发者可以通过 Fullsee 内置的 [Capacitor 插件](./fullsee-capacitor.zh.md)，用 JavaScript 为本地 Demo 添加保存图片到相册、文字识别、语音朗读等原生功能。

你不用自己挑选插件。AI 读过 Fullsee Skill 后，会根据你的需求推荐合适的插件，并说明如何兼容普通浏览器。

---

### **09 · 如何给 Demo 配上图标？**

Fullsee 会在打开 Demo 时读取网页图标。入口 HTML 的 `<head>` 支持 `apple-touch-icon` 和 `rel="icon"`。如果你已自定义图标，Fullsee 会保留你的选择。

zip 项目请把图标图片一起打包。单个 HTML 文件可以直接嵌入 PNG 图标。

---

### **10 · 能在手机桌面上为单个 Demo 添加快捷入口吗？**

目前还不支持通过主屏幕小组件直接打开指定的 Demo。你可以先把常用的 Demo 加入 Fullsee 收藏夹。

---

### **11 · 如何避免页面顶部与灵动岛重叠？**

背景可以铺满屏幕。标题、按钮等重要内容放在屏幕安全区内，横竖屏下都要避开灵动岛、刘海和底部手势区域。

如果双击时页面意外放大，或长按时误选文字，可以只在相应控件上关闭双击缩放或文字选择。

## 作者的话

智能手机刚开始普及时，我是最早一批用 Native + HTML5 开发混合应用（Hybrid App）的工程师之一。在十余年的混合开发中，我做过多款 Web App 和网页游戏（Web Game）。

我一直觉得，作品刚能跑起来，就值得拿到自己的设备上试。游戏里的跳跃键在电脑上看位置刚刚好，双手握着手机玩一局，才发现每次都要伸长拇指去够。

现在，你可以直接告诉 AI「把跳跃键往下挪一点」。它改完代码，更新 Fullsee 里的游戏，你马上就能再玩一局。还可以让它用 Capacitor 加上轻微的跳跃振动，同时保留在普通浏览器里玩的体验。

这就是我把多年混合开发经验带进 Fullsee 的原因。希望在 AI 时代，我们每个人都能做出自己喜欢的作品。
