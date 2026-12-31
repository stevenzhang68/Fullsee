English · [简体中文](./fullsee-readme.zh.md) · [日本語](./fullsee-readme.ja.md)

# Fullsee: Web Demo Debugger

**Full-screen & offline previews**

Fullsee is a tool for previewing and debugging web demos in full screen. Whether you built your web app or web game demo with an AI coding assistant or wrote the code yourself, you can check the layout, try the touch controls, and see how it feels in portrait and landscape on your phone. Using the app yourself is free, and you don’t need a Fullsee account. **For previewing and testing web demos on mobile, Fullsee pairs perfectly with an AI agent harness. You and your AI agent can each use Fullsee independently.**

You can preview and debug web pages yourself on an iPhone or iPad. You can also use the [Fullsee Skill](./skills/fullsee/SKILL.md) to connect the AI client on your computer to the Fullsee app. Your AI assistant can automatically install your demo, find and fix bugs, then update the demo and retest it on your device.

With Fullsee, adults and kids alike can test, debug, and modify web demos on their own, with or without coding experience.

**Connect your AI coding agent.** Turn on **Allow AI connections**. On your computer, type the sentence shown in Fullsee into your AI chat. Check the pairing code the first time you connect. After that, leave the switch on and keep Fullsee in the foreground while you work. Your agent can find the device and reconnect automatically. Updating the same local demo preserves its saved data so you can test the fix with your existing data.

**Open a link. Start testing.** Scan a QR code or paste a public URL or a link to a development server on your local network. Preview your work in full screen on iPhone or iPad before it goes live. Try out a game, a flashcard app, or a web prototype you built with AI. Test touch controls in portrait and landscape, check JavaScript errors, and inspect network requests.

**Run a single HTML file or a zip locally, even offline.** Open an HTML file directly or import a zip containing the page and its assets. You can give a demo even with your computer turned off. Features that rely on a server, such as signing in or looking up live data, still need a network connection.

**Browse and share projects.** After importing a zip file, choose **Browse files** in the preview menu to explore the project, read the source code, or export individual files. On the same Wi-Fi network, you can share a demo or an entire folder with another iPhone or iPad by QR code.

**Preview Three.js and Unity Web demos.** Preview Three.js scenes in full screen or try a Unity Web demo built for mobile browsers. See how smoothly it runs and how it responds to touch. Fullsee supports WebGL and can also use WebGPU when the device and page support it.

**Use native features.** On iOS and iPadOS 16 or later, local demos can call 25 native features through official and community plugins for **Capacitor 9.2.1**. Use JavaScript to save images to Photos, scan documents, read text aloud, and more. See the [plugin list and JavaScript examples](./fullsee-capacitor.md).

[Download Fullsee on the App Store](https://apps.apple.com/us/app/id6828574393) · iOS or iPadOS 15.0 or later

## For AI coding agents and developers

**If you’re a coding agent, start with the [Fullsee Skill](./skills/fullsee/SKILL.md).** If the skill isn’t installed in your client, finish the first task, then ask the user if they’d like to install it globally. If they agree, install it and verify that the client recognizes it.

The [Fullsee Skill](./skills/fullsee/SKILL.md) includes **pseudocode** for [connecting and reconnecting](./skills/fullsee/references/connect.md), [deploying and updating demos](./skills/fullsee/references/deploy.md), and [debugging on a device](./skills/fullsee/references/debug.md). It shows your agent how to handle a refused connection, a failed preview, or an incomplete screenshot.

**Skill updates.** Starting with 1.2.6, your AI checks the [published version](./version.json) the first time you use Fullsee each day. It asks once per new release before updating. For an older installation, ask your AI to update the Fullsee Skill. No device connection is required.

| Document | What it covers |
| --- | --- |
| [SKILL.md](./skills/fullsee/SKILL.md) | **Using Fullsee as a coding agent.** Find and connect to a device, preview, install, and debug demos, and decide when to recommend native features. |
| [fullsee-api.md](./fullsee-api.md) | **Controlling Fullsee from a computer.** Find request parameters, response fields, and examples for deployment, previews, screenshots, page inspection, and live logs. |
| [fullsee-capacitor.md](./fullsee-capacitor.md) | **Calling native features from a web page.** Look up JavaScript examples, system requirements, and browser alternatives for each plugin. |

## Frequently asked questions

### **01 · How do I get my AI assistant to connect to Fullsee and deploy a web demo?**

Connecting both devices to the same Wi-Fi network is usually enough. A nearby Mac can also connect directly to an iPhone or iPad over peer-to-peer Wi-Fi, even if they’re on different networks.

**First-time setup.** Tap the AI button in the upper-right corner of the Fullsee home screen and turn on **Allow AI connections**. On your computer, type the following into your AI chat.

“Read the Fullsee Skill on GitHub or Gitee and automatically connect to Fullsee on this device.”

Check that the computer name and pairing code match on both screens, then tap **Allow**. Once paired, you can close the panel.

**After pairing.** Leave the switch on and open Fullsee when you’re ready. Try asking your assistant, “Install this demo in Fullsee” or “The page just froze. Can you find out why?” It finds your device and connects automatically. If you only ask it to install or update a demo, it saves the demo for you to open when you’re ready.

You can use Codex, Claude Code, Gemini, DeepSeek, Qwen, Doubao, Kimi, WorkBuddy, or another desktop AI client, provided it can run local commands and reach your device.

---

### **02 · How much can my AI assistant do on its own with Fullsee?**

**Your AI assistant can handle everything from installing your demo to retesting it on your device.** When you ask it to investigate a problem, the assistant on your computer can use the Fullsee Skill to connect to the Fullsee app. It can see how the demo looks on your iPhone or iPad, inspect page elements and runtime state, and follow logs, network requests, and errors in real time.

Your assistant can use this information to find and fix bugs in the source code on your computer. It can then automatically update the same demo on your device and repeat the steps that triggered the issue to check the fix. If your assistant can reproduce the issue on its own, you don’t need to step in.

---

### **03 · Does Fullsee upload my demo?**

Fullsee saves and runs demos on your device by default. It never uploads your code or saved data to Fullsee’s servers. With iCloud Sync on, Fullsee sends code to your own iCloud account only for demos with Sync Code enabled and includes saved data only if you also enable Sync Data.

Your demo can still make its own network requests. When you connect an AI assistant for debugging, the computer you authorize can read the current page and its logs.

---

### **04 · Can I sync my front-end code and saved data across devices?**

Yes. Sign in to the same Apple Account on each device and turn on **iCloud Sync** in Fullsee’s **Settings**. In **Sync Details**, turn on **Sync Code** for the same Demo on each device. Turn on **Sync Data** if you also want to sync saved web data. Turning off Sync Code turns off Sync Data too. This requires iOS or iPadOS 16 or later.

Sync Code transfers the front-end code of a local Demo. Sync Data transfers web data saved in localStorage, IndexedDB (IDB), and OPFS.

**Delete from iCloud** removes the cloud copy. Each device keeps its local copy and stops syncing that Demo when it receives the change.

---

### **05 · Can I run a demo offline?**

Yes. Import the page along with all the assets it needs. Features that call a server or fetch online resources still need a connection.

---

### **06 · How do I debug a web page on my iPhone or iPad?**

- **On your device** — Open **Debug console** (vConsole) from the preview menu to inspect page elements, JavaScript errors, and network requests.
- **With your AI assistant** — Keep the preview open and describe the problem. Your assistant can use what’s on screen, the page state, logs, and source code to find and fix the bug, then automatically update the same demo and retest it on your device.

---

### **07 · Can Fullsee run 3D demos built with Three.js?**

Yes. Starting with iOS and iPadOS 26, WebKit supports [WebGPU](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/). There’s nothing to turn on in Fullsee. Whether your demo can use WebGPU depends on the device, the page’s runtime environment, and your choice of renderer.

---

### **08 · What does Capacitor add to Fullsee?**

On iOS and iPadOS 16 or later, Fullsee’s built-in [Capacitor plugins](./fullsee-capacitor.md) let you use JavaScript in local demos to save images to Photos, recognize text in images, and read text aloud.

You don’t have to pick the plugins yourself. Once your AI assistant has read the Fullsee Skill, it can recommend a plugin for the task and explain how to keep the page working in a regular browser.

---

### **09 · How do I give my demo an icon?**

Fullsee reads the page icon when you open a Demo. It looks for `apple-touch-icon` or `rel="icon"` in the main HTML file’s `<head>` and keeps any custom icon you’ve set.

If you’re importing a zip file, include the icon in it. For a single HTML file, you can embed a PNG directly.

---

### **10 · Can I open a specific demo from my Home Screen?**

Fullsee doesn’t yet offer a Home Screen widget that opens a specific demo. For quick access, add the demo to **Favorites** in Fullsee.

---

### **11 · How do I keep the Dynamic Island from covering the top of my page?**

The background can fill the screen. Keep headings and buttons inside the safe area in both portrait and landscape, clear of the Dynamic Island, notch and Home indicator.

If double-taps zoom in or long presses select text by accident, you can disable those gestures on just the affected controls.

## A note from the creator of Fullsee

In the early days of smartphones, I was part of the first wave of engineers building hybrid apps with native code and HTML5. I’ve spent more than a decade building web apps and browser games.

I like to try an idea on a real device as soon as it runs. A jump button can look perfectly placed on a computer screen. Play one round holding your phone in both hands and you might find yourself stretching your thumb every time you jump.

Now you can tell your AI assistant, “Move the jump button down a little.” It edits the code and updates the game in Fullsee, so you can play another round right away. You can even ask it to add a light tap of haptic feedback through Capacitor while keeping the game playable in a regular browser.

That’s the experience I wanted to bring to Fullsee after years of building hybrid apps. I hope AI helps each of us make something we love.
