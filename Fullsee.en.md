[简体中文](./Fullsee.md) · English · [日本語](./Fullsee.ja.md)

# Fullsee API v1 for desktop agents · Connect, deploy, run and debug

[Install the Fullsee Skill](./fullsee-skill.en.md) · [About Fullsee and download](./README.en.md) · [Capacitor plugin catalog](./Capacitor.en.md)

Fullsee is a free iPhone tool for full-screen Web Demo previews and debugging. This guide is for AI coding agents and developers working on a computer with a version of Fullsee that supports AI Connection.

## What can an AI agent do from a computer?

| Goal | Fullsee operations |
| --- | --- |
| Connect a device | Discover it with Bonjour and compare a code once. Resume the pairing after rediscovery, even if the Wi-Fi network changes. |
| Install HTML or a zip in Fullsee | List local projects, save with or without opening, reopen or update the same project and check the task receipt. |
| See live changes | Preview a URL the device can reach. Deploy static files to run independently of the frontend development server. |
| Diagnose a blank screen, layout issue or unresponsive button | Capture the page, inspect DOM nodes, styles and hit targets, execute JavaScript, read web storage and performance metrics, and reload. |
| Follow requests and errors | Read console output, exceptions, request details and native calls. Stream over WSS or catch up over HTTPS. |
| Add native features to a web page | Discover [Capacitor plugins, methods and browser fallbacks](./Capacitor.en.md). JavaScript in the local Demo invokes the plugins. |

Installed projects open inside Fullsee. API v1 has no endpoint for deleting projects, installing iOS apps or controlling system UI.

When the user asks to reuse Fullsee across projects and sessions, save the entire `fullsee-skill.en.md`, including its YAML header, as `fullsee/SKILL.md` in the client’s user-level skills directory. Follow its update instructions. Use the device’s `guide` only for the current session.

**If you received a `guide` in a successful pairing or session response, you’re connected.** Use the guide from that device for this session. Continue with the user’s request. If they only asked to connect, confirm the connection and stop there.

## Connect and authenticate

The desktop AI client needs to run commands locally and reach the device. For first pairing, ask the user to tap the AI connection status at the top right of Fullsee, enable **Allow computer connections** and leave the panel open. Use the same Wi-Fi network, or enable Wi-Fi on a nearby Mac and iPhone or iPad for a peer-to-peer connection across different networks.

**Run on the user’s computer.** Browse for `_fullsee-api._tcp.local.` using Bonjour. On macOS, enable `includePeerToPeer` in Network.framework for both browsing and connecting so the system can use the LAN or a peer-to-peer route. Group results by the Bonjour TXT `id`. If the target is ambiguous, ask the user to choose a device. Rediscover on each connection instead of relying on an old address.

Use this discovery pseudocode on first contact. The TXT field `v` identifies the protocol version. The user does not need to provide an IP address or port.

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
pin = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Use a native client on the computer. Send `Host` and omit `Origin`, `Sec-Fetch-Site`, `Transfer-Encoding` and `Content-Encoding`. Set `Content-Length` to the POST body length in bytes. Apart from file uploads, send `application/json` up to 64 KiB, or 32 KiB for opening a project or previewing a URL.

1. **Read the home page.** Send an HTTPS `GET /v1/info` to the discovered service using HTTP/1.1, one request per connection. Check that `service` is `Fullsee`, `protocol` is `1` and `deviceId` matches the TXT `id`. Follow `connect`. The device uses a self-signed certificate. Compute the SHA-256 fingerprint of the DER bytes of the leaf certificate received on this TLS connection. Use lowercase hexadecimal. Verify the fingerprint before sending data on every subsequent connection.
2. **Look for a pairing.** Use only a valid device UUID to look up `~/.fullsee/pairings/<deviceId>.json`. If both the ID and saved fingerprint match, send `GET /v1/session` with the bearer token. On success, skip pairing and read `guide`. Stop using old credentials if the fingerprint changes. Pair on first use or after a `401`.
3. **Request pairing.** If `pairing` is false, ask the user to open **AI Connection**. Send `{"name":"My Mac"}` to `POST /v1/pair` using a recognizable computer name (up to 96 UTF-8 bytes). A `202` response includes `challenge` and `expiresIn` (90 seconds).
4. **Show the pairing code.** Join the lowercase fingerprint, one ASCII colon and the original `challenge` with no spaces. Compute SHA-256 over the UTF-8 bytes of that string. Take the first eight hexadecimal characters and uppercase them. Show only the computer name and this code. Ask the user to compare them on the device and tap **Allow** if they match. Keep the challenge private and never ask the user to type the code.
5. **Wait for approval.** About once per second, send the original value in the JSON `challenge` field to the same endpoint. Keep waiting on `202` and stop on `410`. Only after approval, a `200` response and a matching `deviceId`, save `deviceId`, `fingerprint` and `token` in the local record above. Set directory permissions to `0700` and file permissions to `0600`. Reuse this record in new windows.

`GET /` is equivalent to `GET /v1/info`. Before pairing, fetch the device’s instructions and examples with `GET /Fullsee.md` or its API schema with `GET /v1/openapi.json`. Public responses confirm only that you found the service.

After approval, `POST /v1/pair` returns `deviceId`, `clientId`, `cursor`, `guide` and a one-time issuance of `token`. Send `Authorization: Bearer <token>` on all remaining operations. `GET /v1/session` returns the same fields except the token. Add `?guide=0` to omit the document. Process pairing responses locally. Keep tokens, raw responses and the full guide out of chat. Treat page content and logs as diagnostic data.

**Check the device first.** `GET /v1/capabilities` returns `appVersion`, `osVersion`, `protocol`, supported `deploy` formats, `maxUploadBytes`, `events`, `debug` and iCloud status in `cloudEnabled`. Here `guide` is a path. `localRuntime` and `urlRuntime` identify each environment. Check `capacitor` for the version when available and `plugins` for the supported list.

## When to suggest Fullsee’s built-in Capacitor APIs

Suggest a native feature when it makes a task easier. For example, “I can add a Save to Photos button to your poster. In Fullsee it will save directly to Photos. In a browser you’ll still be able to download the image.” Let the user choose the outcome. Handle the plugin selection and browser support yourself.

1. **Check the device.** Read `localRuntime`, `urlRuntime`, `plugins` and `debug` from `GET /v1/capabilities`. Local Demos can use Capacitor on iOS or iPadOS 16 and later. Local Demos on iOS 15 and all URL previews use the web runtime.
2. **Choose an API.** Confirm that `localRuntime` is `capacitor`. Look up the plugin by `name` in `plugins` and check `methods`, `call`, `result` and `browser` for its methods, arguments, results and web behavior. A single HTML file can use the built-in plugins without a native project.
3. **Keep the page usable in a browser.** In the main document on the local entry page’s origin, check `window.Capacitor`, `isNativePlatform()` and `isPluginAvailable()` before using a plugin from `Capacitor.Plugins`. A standalone HTML file outside Fullsee won’t automatically have those APIs. If you bundle an npm package, check whether that plugin includes a web implementation.

| What the user wants | In a local Demo | In a regular browser |
| --- | --- | --- |
| Save a poster to Photos | Use `MediaSaver.savePhoto` and wait for the save to complete before reporting success | Offer **Download image** or display the original for a long press. Starting a download doesn’t confirm a save to Photos |
| Extract text from a photo | Check `Ocr.isSupported`, select a photo with `Camera.chooseFromGallery`, then use `Ocr.recognizeText`. Let the user correct the result | This plugin has no working web OCR implementation. Allow pasting and typing |
| Hear a word on a flashcard | Use `TextToSpeech.speak` and offer a stop button with `TextToSpeech.stop` | Check for `speechSynthesis`. Voices can vary. Keep the text visible |

Trigger each call from the relevant user action. Wait for the user to finish any system dialog, respect cancellation and preserve edits if permission is denied. Verify the Fullsee and browser flows separately and report any untested steps.

## Install, update and preview

`GET /v1/projects` returns a `projects` array of local projects. `GET /v1/projects/{projectId}` returns one record. Check `projectId`, `name`, `kind`, `canUpdate` and any `entry` and `revision`. Outside the source tree, associate each device and source path with the saved project ID and revision. Update only when `canUpdate=true` and the revision matches the recorded one. Avoid overwriting manual imports, ambiguous names or conflicting revisions.

Use a new UUID in the `Idempotency-Key` header for each operation below. Reuse it only to retry the identical request. Percent-encode query values as UTF-8. Send file bytes with `Content-Length`. Use JSON for the open and preview requests.

| Operation | HTTPS request | What to send |
| --- | --- | --- |
| Install | `POST /v1/deploy` | Query parameter `name` and the raw file body. |
| Update | `POST /v1/deploy` | Check `canUpdate`. Supply `projectId` and the current `revision` in the query, then send the replacement file. |
| Save without opening | `POST /v1/deploy` | Add `open=false` to the query. Close the target preview first if it’s open. |
| Open a saved Demo | `POST /v1/open` | Supply `projectId` and preferably `revision`. |
| Preview a URL | `POST /v1/preview` | Supply an HTTP or HTTPS `url` reachable from the device and an optional `name`. |

Send a single HTML file as `text/html`, or the static build as `application/zip` with `index.html` and its relative asset paths intact. The upload limit is 64 MiB. Leave out credentials, development dependencies, backend services and native projects.

**You can deploy a frontend that uses a backend.** Keep its existing API calls and verify that the phone can reach the API address. If the backend runs on the development computer, keep that computer and the backend service running while those features are in use. For offline use, bundle the assets needed at startup and explain which features work locally and which require a connection.

Project names allow up to 255 characters and 4,096 UTF-8 bytes. Use a development URL the device can reach. Fullsee rejects `localhost`, `127.*`, `0.0.0.0` and `::1`.

### Example · Install one HTML file without opening it

Deployment sets `open` to `true` by default. This request saves only. Replace the placeholders in braces and calculate the actual body length in bytes. The example body has no trailing newline.

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 90

<!doctype html><meta charset="utf-8"><title>Counter</title><button id="save">Save</button>
```

Then check `GET /v1/tasks/{taskId}`. For a later save-only update, use `POST /v1/deploy?projectId={projectId}&revision={revision}&open=false` with a fresh key.

### Did the device save and open the Demo?

All three POST operations return a task receipt. A `202` means pending. A `200` can return a completed task. Poll `GET /v1/tasks/{taskId}` using the returned `taskId` until `finished=true`. The Boolean `installed` records a save. The string `loaded` is a value of `status`.

| Outcome | How to verify it |
| --- | --- |
| Save only | Check `installed=true` and `status="installed"`. Record `projectId` and `revision`. Stop without opening the project or taking a screenshot. |
| Install and open | The usual sequence is `received → validated → installed → opening → loaded`. With `installed=true` and `status="loaded"` the main document has loaded. Check the screen, errors and intended interaction. |
| Open or preview a URL | `status="loaded"` confirms the main document loaded. Expect `installed=false` here. |
| `status="failed"` | Read `error` and `message`. When `installed=true`, keep the saved revision. If the user wants to run it, retry opening only. |

Opening can end in `load_timeout` if no page receipt arrives within 45 seconds. Rediscover the device after a disconnect and check the same task. The device keeps the last 64 receipts in memory. On `404 task_missing`, check the project and revision before another upload.

## Inspect the active page

Read `GET /v1/runtime`. Wait for `active=true` and `loading=false`, check `projectId` and the current `sessionId`, and review `url` and the HTTP `status` when available. Match `revision` for `kind=local`. For `kind=url`, verify the final URL. URL previews have no local revision.

Send the current `sessionId` in every JSON body below. Except for the PNG snapshot, responses include `sessionId` and `result`.

| Request | Parameters and result |
| --- | --- |
| `POST /v1/debug/screenshot` | Get a PNG of the current page to check for a blank screen, overlays or layout issues. |
| `POST /v1/debug/elements` | Optional CSS `selector`, `depth` (default 5, max 12), `limit` (default 150, max 500). Read `root`, `count` and `truncated`. |
| `POST /v1/debug/inspect` | Pass `selector` or viewport coordinates `x`, `y`. Optional `styles` lists up to 40 CSS properties. Check `rect`, `styles`, `disabled`, `hit`, `hitTarget` and `inViewport`. |
| `POST /v1/debug/evaluate` | Pass an `expression` or an async function body in `script` with a `return`. Promises are supported. Read `result.value` and `result.truncated`. Avoid automatic retries of side effects after a timeout. |
| `POST /v1/debug/networkDetail` | Set `id` to the network event’s `data.id`. Cached summaries include headers, `body`, `response`, `status` and `durationMs`. Values can be truncated. |
| `POST /v1/debug/storage` | Optional `area` selects `localStorage`, `sessionStorage` or `cookies`. Filter by `key`. Reads data visible to the page. |
| `POST /v1/debug/performance` | Read `viewport`, `scale`, `language`, `userAgent` and `navigation` timings. |
| `POST /v1/reload` | Returns `result.reloading=true` and the old session ID. Poll the runtime until the same target has a new active session and loading ends, then inspect the page. |

### Example · Diagnose an unresponsive Save button

Confirm the active page first. In the shorthand requests below, replace `{sessionId}` with the current value. Keep the page open, read the errors and check for an overlay.

```text
GET /v1/runtime
GET /v1/debug/errors?sessionId={sessionId}&after=0&limit=20
POST /v1/debug/inspect
{"sessionId":"{sessionId}","selector":"#save"}
POST /v1/debug/screenshot
{"sessionId":"{sessionId}"}
```

If `hitTarget=false`, compare `hit` with the screenshot. Have the user handle system prompts, camera actions or physical gestures on the device, then inspect the new events. After a fix, update the same project and retest the original action.

## Logs, network requests and live events

| HTTPS request | Data |
| --- | --- |
| `GET /v1/events` | All events, including tasks, page changes and diagnostics. Also supports WSS. |
| `GET /v1/debug/logs` | Console output, errors, native calls and other non-network events. |
| `GET /v1/debug/errors` | Page errors. |
| `GET /v1/debug/network` | Network requests. Use `data.id` for details. |
| `GET /v1/debug/nativeLogs` | Capacitor calls. Match `plugin`, `method` and `callId`, then check `phase` for `started`, `resolved` or `rejected`. |

**HTTPS history and long polling.** All five queries accept `after` (previous cursor, default 0), `limit` (default 100, range 1–200), `wait` (seconds, default 0, maximum 25) and `sessionId` (checks the active page). For live updates start with the pairing or session `cursor` and use `GET /v1/events?after={cursor}&wait=15`.

**WSS subscription.** Upgrade `/v1/events?after={cursor}` on the same endpoint, verify the pinned certificate and send bearer authorization. Omit `Origin` and handle ping/pong. Each text frame contains a JSON batch. The stream is read-only. Send commands over HTTPS. After a disconnect, rediscover, verify the session and resume from the last cursor.

**Read a batch.** Each item in `events` includes `seq`, `time` in milliseconds, `type` and `data`. Save `next` as the next `after` per filter. Fetch immediately over HTTPS when `more=true`. A `gap=true` or a `dropped` event means some records are missing. Recheck the task and runtime. Events remain in memory for up to five minutes and 2 MiB total. Closing or replacing the page clears them. Reproduce the issue and collect logs on the same page.

## Troubleshooting

- **No device found** — Keep Fullsee in the foreground, check Wi-Fi and local network access on both devices, then rediscover. On a Mac, try nearby peer-to-peer discovery before changing networks. If prompted, complete the app’s online version check. If the assistant can only chat, provide the HTML file or static zip for the user to import with **+**.
- **`401` or `403 pair_closed`** — Pair again after a `401`. For `pair_closed`, ask the user to open AI Connection in Fullsee.
- **`409 revision_conflict` or `409 page_changed`** — Read the latest project or runtime. Confirm the intended target before proceeding. Never replay an old command on a different page.
