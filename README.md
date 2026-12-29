English · [简体中文](./fullsee-readme.zh.md) · [日本語](./fullsee-readme.ja.md)

# Fullsee: Web Demo Debugger

**Full-screen & offline previews**

Fullsee is a free app for previewing and debugging Web Demos in full screen on iPhone and iPad. Open a local HTML file, import a static website as a zip, or scan a QR code to preview a public URL or a development server on your local network. Try an AI-generated browser game, a flashcard app or a prototype on a real device. Test touch controls in portrait and landscape, check JavaScript errors and inspect network requests. Save the page and its assets for offline demos. No Fullsee account required.

You can use Fullsee by hand on iOS and iPadOS or connect it to an AI client on your computer. **Fullsee gives coding agents a full-screen preview and debugging environment on a real device.** Once paired, all you need to do on your iPhone or iPad is open Fullsee. Your agent can then connect automatically to install, update, preview and debug your Web Demo.

Fullsee’s built-in Capacitor 9.2.1 runtime supports 25 capabilities from official and community plugins. These features are available to local Demos on iOS or iPadOS 16 and later in builds that include the runtime.

[Download Fullsee on the App Store](https://apps.apple.com/us/app/id6828574393) · iOS or iPadOS 15.0 or later

## For AI coding agents and developers

**Coding agents should start with Fullsee Skill.** For specific calls, choose the reference that matches your task.

| Document | When to use it |
| --- | --- |
| [SKILL.md](./skills/fullsee/SKILL.md) | **Teach an agent to use Fullsee.** Discover and connect to a device, install, update and debug Web Demos, and decide when to suggest native features. Install as a user-level skill to reuse it across projects and chats. |
| [fullsee-api.md](./fullsee-api.md) | **Control Fullsee from a computer.** Find parameters, response fields and examples for deploying a Demo, opening a preview, taking a screenshot, inspecting elements or streaming logs. |
| [fullsee-capacitor.md](./fullsee-capacitor.md) | **Use native features from a web page.** Find JavaScript examples for saving images to Photos, recognizing text and reading aloud, along with OS requirements and browser alternatives. |

## Frequently asked questions

### How do I get an HTML project from Codex or Claude Code onto my iPhone or iPad?

1. Tap **AI Connection** at the top right of Fullsee. Turn on **Allow computer connections** and keep this screen open for first pairing. Allow local network access if prompted.
2. Tap **Copy message and links** and paste into your desktop AI chat. Ask your agent to “Install this Demo in Fullsee and open it for me.”
3. Check the computer name and the eight-character code on both screens. If they match, tap **Allow**. You don’t need to enter an IP address or send the code back to the agent.

Both devices can use the same Wi-Fi network. A nearby Mac can also connect directly to an iPhone or iPad over peer-to-peer Wi-Fi. Keep Wi-Fi on for both devices, even if they’re on different networks.

Codex, Claude Code, Gemini, DeepSeek, Qwen, Doubao, Kimi, WorkBuddy and other AI clients can use these instructions. A direct connection requires a mode that can run local commands on your computer and reach the device. If your assistant can only chat or your version of Fullsee lacks AI Connection, ask for an HTML file or a static zip and import it yourself.

### Can my agent use Fullsee across projects and new chats?

If your client supports user-level skills, send it this request.

> Install `skills/fullsee/SKILL.md` from `stevenzhang68/Fullsee` on GitHub as a user-level skill and check that it’s discoverable. If GitHub is unavailable, use `stevenzhang6868/fullsee` on Gitee.

The next time you’re vibe coding, try “Update the same Demo in Fullsee and check whether the error is gone.”

### How do I open a local HTML file or zip on iPhone or iPad?

- **One HTML file** — Tap **+** in Fullsee and select the `.html` file from Files. No zip required.
- **A website with several files** — Put `index.html`, CSS, JavaScript and images in a zip, keeping their relative paths intact. If your frontend requires a build step, export the static site first.
- **A file in another app** — Choose **Share** or **Open in**, then select Fullsee. You can also paste a direct zip download link into Fullsee.

Imported Demos stay on your device. Fullsee does not upload your code to its servers. You can enable iCloud sync to access your Demos on devices using the same Apple Account.

### Can I play my HTML game with my computer off? Will it remember my progress?

If you opened a development URL hosted on your computer, switching it off stops the server. Import the game with its scripts, images and sounds to play offline, provided the game needs no server calls.

The game needs to save progress itself. Try asking your AI assistant to “Remember my level and pick up where I left off when I reopen the game.”

### Can a Web Demo use my own backend and still work offline?

Yes. Once the frontend and its assets are on your device, local features such as reviewing saved flashcards can work offline. Signing in, syncing and fetching new data still require a connection to your server.

### Can an HTML page save images directly to Photos?

Yes. Ask your agent to add a **Save to Photos** button to a poster. A local Demo with Capacitor can save directly to Photos. In a regular browser, the same page can offer a download or let you press and hold the image.

### How do I preview a website in full screen before publishing it?

Connect your iPhone or iPad and computer to the same Wi-Fi network. Start your development server with LAN access enabled. Scan its QR code or paste the local URL into Fullsee. Keep the server running while you preview the site.

### My page works on desktop. Why is it blank or unresponsive on iPhone or iPad?

**On your device** — Open **Debug console** (vConsole) in the preview menu. Check JavaScript errors and failed requests, or inspect a button’s HTML, styles and position.

**With a connected agent** — Keep the preview open and say, “I just tapped Save and nothing happened. Can you check why?” The agent can inspect the screenshot, logs and network requests directly.

## A note from the creator of Fullsee

In the early days of smartphones, I was part of the first wave of engineers building hybrid apps with native code and HTML5. I’ve spent more than a decade building web apps and browser games.

I like to try an idea on a real device as soon as it runs. A jump button might look perfectly placed on a computer screen. One round with the phone in your hands will tell you whether your thumb can comfortably reach it.

Now you can tell your AI assistant, “Move the jump button down a little.” It edits the code and updates the game in Fullsee, so you can immediately try another round. You can even ask it to add a light tap of haptic feedback through Capacitor while keeping the game playable in a regular browser.

That’s what I wanted to bring to Fullsee from my years in hybrid development. I hope AI helps each of us make something we love.
