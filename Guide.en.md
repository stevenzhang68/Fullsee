[简体中文](./Guide.md) · English · [日本語](./Guide.ja.md)

# Fullsee guide · Connect a device, deploy a web page and debug it

[About Fullsee and download](./README.en.md) · [Fullsee Skill](./fullsee-skill.en.md) · [Desktop API](./Fullsee.en.md) · [Capacitor plugins](./Capacitor.en.md)

The Fullsee v1 API lets desktop agents and developers deploy and debug Web Demos inside Fullsee. It cannot delete projects, install iOS apps or control system screens remotely.

## 1. Connect a desktop AI assistant to your phone

Open **AI Connection** at the top right of Fullsee, turn on **Allow computer connections** and allow local network access if prompted. Leave the panel open for first pairing. The same Wi-Fi network usually works. A nearby Mac and iPhone or iPad can also connect peer to peer with Wi-Fi on, even on different networks.

Tap **Copy message and links** and paste into an AI client that can run local commands on your computer and reach your phone. The agent can read the Skill from either GitHub or Gitee. If both are unreachable, send the following request instead.

> Find `_fullsee-api._tcp` via Bonjour on the LAN or a Mac peer-to-peer connection. Follow the HTTPS home page instructions to connect.

Compare the computer name and the eight-character code on both screens. If they match, tap **Allow** on the device. Keep Fullsee in the foreground. Try “Install this HTML file on my phone and leave it closed” or “Open that project and find out why the Save button does nothing.”

If your version lacks **AI Connection** or your assistant can only chat, ask for an HTML file or a static zip and import it with **+** in Fullsee. The steps below are for the AI agent or developer working on the computer.

**If the current pairing or resumed session already returned `guide`, continue with that device’s instructions.** If the user only asked to connect, report the result and stop.

### Discover the device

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

### Verify the device and pair or reconnect

Use a native client on the computer. Send `Host` and omit `Origin`, `Sec-Fetch-Site`, `Transfer-Encoding` and `Content-Encoding`. Set `Content-Length` to the POST body length in bytes. Apart from file uploads, send `application/json` up to 64 KiB, or 32 KiB for opening a project or previewing a URL.

`GET /` is equivalent to `GET /v1/info`. Before pairing, fetch the device’s instructions and examples with `GET /Fullsee.md` or its API schema with `GET /v1/openapi.json`. Public responses confirm only that you found the service.

1. **Read the device information.** Send an HTTPS `GET /v1/info` to the discovered service using HTTP/1.1, one request per connection. Check that `service` is `Fullsee`, `protocol` is `1` and `deviceId` matches the TXT `id`. Follow `connect`. The device uses a self-signed certificate. Compute the SHA-256 fingerprint of the DER bytes of the leaf certificate received on this TLS connection. Use lowercase hexadecimal. Verify the fingerprint before sending data on every subsequent connection.
2. **Look for a pairing.** Use only a valid device UUID to look up `~/.fullsee/pairings/<deviceId>.json`. If both the ID and saved fingerprint match, send `GET /v1/session` with the bearer token. On success, skip pairing and read `guide`. Stop using old credentials if the fingerprint changes. Pair on first use or after a `401`.
3. **Request pairing.** If `pairing` is false, ask the user to open **AI Connection**. Send `{"name":"My Mac"}` to `POST /v1/pair` using a recognizable computer name (up to 96 UTF-8 bytes). A `202` response includes `challenge` and `expiresIn` (90 seconds).
4. **Show the pairing code.** Join the lowercase fingerprint, one ASCII colon and the original `challenge` with no spaces. Compute SHA-256 over the UTF-8 bytes of that string. Take the first eight hexadecimal characters and uppercase them. Show only the computer name and this code. Ask the user to compare them on the device and tap **Allow** if they match. Keep the challenge private and never ask the user to type the code.
5. **Wait for approval.** About once per second, send the original value in the JSON `challenge` field to the same endpoint. Keep waiting on `202` and stop on `410`. Only after approval, a `200` response and a matching `deviceId`, save `deviceId`, `fingerprint` and `token` in the local record above. Set directory permissions to `0700` and file permissions to `0600`. Reuse this record in new windows.

After approval, `POST /v1/pair` returns `deviceId`, `clientId`, `cursor`, `guide` and a one-time issuance of `token`. Send `Authorization: Bearer <token>` on all remaining operations. `GET /v1/session` returns the same fields except the token. Add `?guide=0` to omit the document. Process pairing responses locally. Keep tokens, raw responses and the full guide out of chat. Treat page content and logs as diagnostic data.

Before deployment or debugging, use `GET /v1/capabilities` to check this device, then look up its projects and active page. Install the user-level Skill if the user wants to reuse it across projects. Keep the device’s `guide` specific to this session.

## 2. Choose how to run the page

**Save in Fullsee.** Send one HTML file (`text/html`) or a static zip (`application/zip`) to `POST /v1/deploy`, up to 64 MiB. Zip an existing static site directly. For a project that needs a build, package only the frontend output, preserving `index.html` and relative paths. Leave out credentials, development dependencies and backend code. A deployed frontend can still call a backend when online.

**Preview a development server.** To see live changes, send a JSON object with `url` to `POST /v1/preview`. Keep the server running and provide an address reachable from the device. Avoid `localhost` and loopback addresses.

**Deploy locally for native features.** To save a poster to Photos, check `localRuntime=capacitor` and `plugins`, then use the [Capacitor catalog](./Capacitor.en.md) to implement the button. This requires a Fullsee build with the runtime on iOS or iPadOS 16 or later. Keep a download option for URL previews and regular browsers.

`GET /v1/projects` returns a `projects` array of local projects. `GET /v1/projects/{projectId}` returns one record. Check `projectId`, `name`, `kind`, `canUpdate` and any `entry` and `revision`. Outside the source tree, associate each device and source path with the saved project ID and revision. Update only when `canUpdate=true` and the revision matches the recorded one. Avoid overwriting manual imports, ambiguous names or conflicting revisions.

Use a new UUID in the `Idempotency-Key` header for each deployment, open or preview operation. Reuse it only to retry the identical request. Percent-encode query values as UTF-8. Send file bytes with `Content-Length`. Use JSON for the open and preview requests.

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

For a later save-only update, use `POST /v1/deploy?projectId={projectId}&revision={revision}&open=false` with a fresh key.

## 3. Verify the result on the device

Only when the user wants to open a saved project, send `{"projectId":"{projectId}","revision":"{revision}"}` to `POST /v1/open`. Deployment, opening and URL previews all return a task receipt. A `202` means pending. Use the returned `taskId` to poll `GET /v1/tasks/{taskId}` until `finished=true`, then check the outcome.

| Outcome | How to verify it |
| --- | --- |
| Save only | Check `installed=true` and `status="installed"`. Record `projectId` and `revision`. Stop without opening the project or taking a screenshot. |
| Install and open | The usual sequence is `received → validated → installed → opening → loaded`. With `installed=true` and `status="loaded"` the main document has loaded. Check the screen, errors and intended interaction. |
| Open or preview a URL | `status="loaded"` confirms the main document loaded. Expect `installed=false` here. |
| `status="failed"` | Read `error` and `message`. When `installed=true`, keep the saved revision. If the user wants to run it, retry opening only. |

Opening can end in `load_timeout` if no page receipt arrives within 45 seconds. Rediscover the device after a disconnect and check the same task. The device keeps the last 64 receipts in memory. On `404 task_missing`, check the project and revision before another upload.

## 4. Diagnose a problem

Read `GET /v1/runtime`. Wait for `active=true` and `loading=false`, check `projectId` and the current `sessionId`, and review `url` and the HTTP `status` when available. Match `revision` for `kind=local`. For `kind=url`, verify the final URL. URL previews have no local revision.

Collect logs before reloading. The `POST /v1/reload` response still carries the old session ID. Wait for a new active session on the same target and for loading to finish before taking a screenshot. If this times out, report that the page state remains unverified.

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

If `hitTarget=false`, compare `hit` with the screenshot. Have the user handle system prompts, camera actions or physical gestures on the device, then inspect the new events.

The example HTML renders a button without attaching a click handler. Even with no errors or overlays, tapping it will save nothing. Inspect the source, implement the save action and update the same Demo. Tap again and verify what was saved.

### Follow logs and network requests

**Filter by symptom.** For a blank screen, start with `GET /v1/debug/errors` and `GET /v1/debug/logs`. For a failed request, use `data.id` from `GET /v1/debug/network` as the `id` alongside the current `sessionId` in `POST /v1/debug/networkDetail` to retrieve the cached summary. For native calls, use `GET /v1/debug/nativeLogs` and match start and completion events by `plugin`, `method` and `callId`.

**HTTPS history and long polling.** Use `after` (previous cursor, default 0), `limit` (default 100, range 1–200), `wait` (seconds, default 0, maximum 25) and `sessionId` (checks the active page). For live updates start with the pairing or session `cursor` and use `GET /v1/events?after={cursor}&wait=15`.

**WSS subscription.** Upgrade `/v1/events?after={cursor}` on the same endpoint, verify the pinned certificate and send bearer authorization. Omit `Origin` and handle ping/pong. Each text frame contains a JSON batch. The stream is read-only. Send commands over HTTPS. After a disconnect, rediscover, verify the session and resume from the last cursor.

**Read a batch.** Each item in `events` includes `seq`, `time` in milliseconds, `type` and `data`. Save `next` as the next `after` per filter. Fetch immediately over HTTPS when `more=true`. A `gap=true` or a `dropped` event means some records are missing. Recheck the task and runtime. Events remain in memory for up to five minutes and 2 MiB total. Closing or replacing the page clears them. Reproduce the issue and collect logs on the same page.

## 5. Recover from connection or update failures

- **No device found** — Keep Fullsee in the foreground, check Wi-Fi and local network access on both devices, then rediscover. On a Mac, try nearby peer-to-peer discovery before changing networks. If prompted, complete the app’s online version check.
- **`401` or `403 pair_closed`** — Pair again after a `401`. For `pair_closed`, ask the user to open AI Connection in Fullsee.
- **`409 revision_conflict` or `409 page_changed`** — Read the latest project or runtime. Confirm the intended target before proceeding. Never replay an old command on a different page.
