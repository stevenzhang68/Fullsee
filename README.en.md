[简体中文](./README.md) · English · [日本語](./README.ja.md)

# Fullsee: Web Demo Debugger

**Full-screen & offline previews**

Fullsee is a free iPhone app for full-screen previews and debugging of Web Demos. Open a local HTML file, import a static website as a zip, or scan a QR code to preview a public URL or a development server on your local network. Try an AI-generated browser game, a flashcard app or a prototype on a real phone. Test touch controls in portrait and landscape, check JavaScript errors and inspect network requests. Save the page and its assets for offline demos, or connect to your own backend. No Fullsee account required.

[Download Fullsee on the App Store](https://apps.apple.com/us/app/id6828574393) · iOS 15.0 or later

**If you’re an AI coding agent or a developer, start with the [Fullsee Skill](./fullsee-skill.en.md).** In versions with AI Connection, an agent on your computer can discover your phone, install and update a Web Demo, and investigate a blank screen or an unresponsive button. Confirm the matching code on your phone the first time. Your agent needs to run local commands and reach the device.

**Fullsee includes the Capacitor 9.2.1 runtime with 25 capabilities from the official and community plugin ecosystem.** In builds with this runtime, import an HTML file or a static website zip to use the camera, save images to Photos or recognize text from JavaScript. Requires iOS or iPadOS 16 or later. URL previews and iOS 15 use web APIs. Suggest plugins that fit the user’s task and keep a working browser fallback.

| What do you want to do? | Reference |
| --- | --- |
| Pair a device, save without opening, or diagnose an unresponsive button | [Walkthrough and examples](./Guide.en.md) |
| Connect an agent, deploy or update a project, inspect screenshots, elements, errors, network requests and live logs | [Fullsee operations and API for AI agents](./Fullsee.en.md) |
| Save images to Photos, generate PDFs, recognize text, read aloud, record audio, schedule reminders or use SQLite | [Built-in Capacitor plugins, JavaScript examples and browser support](./Capacitor.en.md) |

To reuse Fullsee across projects and new sessions, send your AI this request.

> Install `fullsee-skill.en.md` from `stevenzhang68/Fullsee` on GitHub as a user-level skill and check that it’s discoverable. If GitHub is unavailable, use `stevenzhang6868/fullsee` on Gitee.

In a new session, try “Install this Demo on my phone.” The agent checks for updates on the first use after 7 days and keeps using the local copy when offline.

## A note from the creator of Fullsee

In the early days of smartphones, I was part of the first wave of engineers building hybrid apps with native code and HTML5. I’ve spent more than a decade building Web Apps and browser games.

One thing I’ve learned is to try an idea on a real phone as soon as it runs. A jump button might look perfectly placed on a computer screen. One round with the phone in your hands will tell you whether your thumb can comfortably reach it.

That experience shaped Fullsee. The same game can still run in a browser. In Fullsee, developers can also use Capacitor’s Haptics API to add a gentle tap each time the player jumps.

Once the AI coding agent on your computer connects to Fullsee on your phone, you can say, “Move the jump button down a little.” The agent can edit the code, update the game on your phone and check the logs for errors. You can play another round and see how it feels without having to package and send the files again.

I hope AI helps each of us make something we love.

## Frequently asked questions

### How do I get an HTML project from Codex or Claude Code onto my iPhone?

With **AI Connection**, your desktop agent can install a single HTML file or a whole frontend zip in Fullsee. After the first pairing, you can keep vibe coding without packaging and sending files by hand. Try asking “Update that same Demo on my phone, open it and check whether the error is gone.”

1. Tap the AI connection status at the top right of the Fullsee home screen. Turn on **Allow computer connections**. Keep this screen open during pairing and allow local network access if prompted.
2. Use the same Wi-Fi network on both devices. A nearby Mac can also connect directly to an iPhone or iPad over peer-to-peer Wi-Fi. Keep Wi-Fi on for both devices, even if they’re on different networks.
3. Tap **Copy message and links**, paste into your desktop AI chat and specify the project to install or debug. If neither GitHub nor Gitee is reachable, use the [connection guide](./Guide.en.md) for direct discovery.

Check the computer name and compare the eight-character codes. If they match, tap **Allow** in Fullsee and keep it in the foreground. There’s no need to install a plugin, enter an IP address or send the code back to your AI.

Codex, Claude, Gemini, DeepSeek, Qwen, Doubao, Kimi, WorkBuddy and other AI clients can use these instructions. Direct connections require a mode that can run commands on your computer and reach your device.

If you don’t see the AI connection status at the top right, or your AI can only chat, ask it for a single HTML file or a ready-to-run static site in a zip. You can import either file yourself.

### How do I open a local HTML file or a zip on my iPhone?

- **One HTML file** — Tap **+** in Fullsee and select the `.html` file from Files. Even if the import button only mentions zip, you can pick a single HTML file without compressing it.
- **A website with several files** — Put `index.html`, CSS, JavaScript and images in a zip, keeping their relative paths intact. If your frontend requires a build step, export the static site first.
- **A file in another App** — Choose **Share** or **Open in**, then select Fullsee. You can also paste a direct download link to a zip in Fullsee.

Fullsee saves imported Demos on your iPhone so you can open them again later. Optional iCloud sync keeps Demos and recent previews available on devices using the same Apple Account. Fullsee does not upload your code to its servers.

### Can I play my HTML game with my computer off? Will it remember my progress?

Import the game with its scripts, images and sounds. If it needs no server calls, you can play offline by reopening the same project in Fullsee. A preview URL pointing to your computer stops working when the development server shuts down.

The game needs to save progress itself. Try asking your AI assistant to “Remember my level and pick up where I left off when I reopen the game.” For a simple level number, the browser’s built-in `localStorage` is enough.

### Can a Web Demo use my own backend and still work offline?

Yes. Once the frontend and its assets are on the phone, local features such as reviewing saved flashcards can work offline. Signing in, syncing and fetching new data still require a connection to your server.

### Can an HTML page save an image directly to Photos on iPhone?

Yes. In Fullsee builds with Capacitor, a local Demo on iOS 16 or later can use `MediaSaver.savePhoto` to save a poster, flashcard or game scorecard to Photos. Ask your agent to make the same button work in a browser too.

> Save the image to Photos in Fullsee. In a regular browser, let me download it or press and hold the original image to save it.

[Try the single-file HTML example and browse all 25 Capacitor capabilities](./Capacitor.en.md)

### How do I preview a website in full screen before publishing it?

**How does your Web Demo feel on a real phone?** Try a game you built with AI, a flashcard tool you wrote yourself, or a prototype for a client. Test touch controls, rotate the phone and see how your responsive layout handles a smaller screen.

Connect your computer and iPhone to the same Wi-Fi network. Start your development server with LAN access enabled. Scan its QR code or paste the local network URL into Fullsee. Keep the server running while you preview the site.

For a public website, scan its QR code or paste its URL to open it in full screen. You can skip adding each site to your Home Screen.

### My page works on desktop. Why is it blank or unresponsive on iPhone?

**Debug on your phone.** Open **Debug console** (vConsole) from the preview menu. For a blank page, check the Console logs for JavaScript errors and look for failed network requests. If a button won’t respond, inspect the HTML element, its styles and its position.

**Ask your AI assistant.** If Fullsee is connected to the AI client on your computer, keep the preview open and describe what happened. Your assistant can capture the page and check logs, errors and network requests without you having to send screenshots or copy logs.

> I just tapped Save on my phone and nothing happened. Can you check what went wrong?
