English · [简体中文](./fullsee-api.zh.md) · [日本語](./fullsee-api.ja.md)

# Fullsee API v1 · Connect to an iPhone or iPad to deploy and debug web demos

[Fullsee Skill](./skills/fullsee/SKILL.md) · [Capacitor plugins](./fullsee-capacitor.md) · [Home](./README.md)

The Fullsee API lets developers and coding agents deploy HTML files and zipped front-end builds from a computer to an iPhone or iPad over HTTPS, preview pages full screen, and stream logs from the device over WebSocket. Keep Fullsee in the foreground on the device so the computer can find it via Bonjour.

Start with sections 01 and 02 to discover and pair with a device. Section 03 covers installation, updates, and previews. Sections 04–06 explain how to inspect a page, diagnose problems, and subscribe to live events. To use native features such as saving images to Photos or speaking text, see the [Capacitor plugin reference](./fullsee-capacitor.md).

**Requests**  All paths are relative to the device you discover through Bonjour. Use HTTP/1.1 over HTTPS, open a new connection for each request, and include `Host`. The endpoints in section 01 and the pairing endpoint accept unauthenticated requests. Send `Authorization: Bearer <token>` with all other requests. Use a native client and omit `Origin`, `Sec-Fetch-Site`, `Transfer-Encoding`, and `Content-Encoding`.

**Examples**  Replace `P`, `R`, `T`, and `S` with the actual `projectId`, `revision`, `taskId`, and `sessionId`, respectively. Percent-encode query values using UTF-8. For POST requests, set `Content-Length` to the number of bytes in the body. Except for file uploads, use `application/json`. The JSON limit is 64 KiB, or 32 KiB when opening a project or previewing a URL. If a request fails, check `error` and `message` first.

**AI agent actions.** Using the app yourself is completely free. All computers paired with a device share its 100 free agent actions. VIP5 and above include unlimited AI agent actions for life. Pairing, reconnecting, checking status, reading logs and subscribing to events do not count. Each new deployment, project launch or URL preview counts once when accepted. Opening a project as part of a deployment counts as the same action. Debugging actions count only when they succeed.

If you receive `402 agent_quota_exhausted`, stop retrying. Let the user know they can still use the app themselves for free or check the VIP5 benefits in Settings.

## 01 · Discover and identify devices

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/info` | After discovering one or more devices, confirm which one the user wants to connect to and whether it accepts new pairing requests. | None. Compare the response with `id` and `v` in the Bonjour TXT record. | Verify `service="Fullsee"`, `protocol=1`, and `deviceId`. If `pairing=true`, the device is accepting new pairing requests. See the optional `skill` object below. |
| `GET /` | Check the device identity and pairing status at the service root. | None. Use either this endpoint or `/v1/info`. | Both return the same JSON. A successful response confirms that the service is reachable. Follow section 02 to confirm an authenticated session. |

**Example · Find a device with Bonjour and verify its identity**

Run Bonjour discovery each time you connect so you can find the device even if it changes networks. On a Mac, set `includePeerToPeer` on both `NWBrowser` and `NWConnection` in Network.framework. The system can then choose between the local network and a peer-to-peer connection. On other computers, you can use Python’s `zeroconf` library to browse and resolve services on the local network. If several devices appear, group addresses by the `id` in each TXT record before asking the user to choose a device. The following pseudocode illustrates the process.

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
fingerprint = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Fullsee uses a self-signed certificate. Look up the pairing record by `deviceId`. On each HTTPS or WSS connection, verify the fingerprint of the certificate presented on that connection before sending credentials. If the fingerprint changes, stop using the old token. See the [Fullsee Skill](./skills/fullsee/SKILL.md) for details on pairing and reconnecting.

**Optional Skill recommendation.** Both public endpoints may include this field. Older apps can omit it without affecting discovery or pairing.

```json
{
  "skill": {
    "recommendedVersion": "1.2.7",
    "url": "https://github.com/stevenzhang68/Fullsee",
    "mirrorUrl": "https://gitee.com/stevenzhang6868/fullsee"
  }
}
```

`recommendedVersion` ships with the app and may lag behind the [published Skill](./version.json). The URLs identify the two repositories. Use the official sources in the installed Skill for downloads. The computer checks once on the first use of each local day, even without a phone. Device hints share that check and the same per-version reminder. A user request can trigger an immediate check. No connection or deployment depends on this check.

## 02 · Pairing, sessions, and capabilities

Request pairing the first time you connect. If the computer already has a pairing record for the device, verify the certificate fingerprint and restore the session. A paired computer can reconnect even when `pairing=false`.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `POST /v1/pair` | Authorize this computer for the first time or pair again if the token is no longer valid. Ask the user to verify the computer name and pairing code on the device before you retrieve the token. | First send `{"name": "My Mac"}`. The name can be up to 96 UTF-8 bytes.<br>Then send `{"challenge": "<original value>"}` about once per second. | The first `202` returns `challenge` and `expiresIn=90` (seconds). Keep polling on subsequent `202` responses and stop on `410`. A `200` returns `deviceId`, `clientId`, `cursor`, and a `token` that Fullsee issues only once. |
| `GET /v1/session` | Reconnect after switching projects, changing networks, or starting a new chat. You can also get the latest event cursor before debugging. | Use the saved token. | A `200` returns `deviceId`, `clientId`, and `cursor`. Verify the device identity before continuing. Pair again on `401`. |
| `GET /v1/capabilities` | Check which files the device accepts before uploading. Before adding a Save to Photos button to a local page, check whether the device has the right plugin. | None. | Check `appVersion`, `appBuild`, `buildId`, `osVersion`, `protocol`, and `deploy`.<br>See `localRuntime` and `urlRuntime` for runtime details, and `capacitor` and `plugins` for plugin support. The response also includes `events` and `cloudEnabled`. With `deployOpenDefault=false`, deployment saves the demo without opening it. If `debug` includes `close`, you can close a preview. Older versions may omit both indicators. |

**Identify the build**  `appVersion` is the Fullsee version and `appBuild` is the build number as a string. Each package gets a `buildId` UUID that survives restarts. Rebuilding with the same version and build number produces a new ID. Compare IDs for equality only. For the demo revision and page session, read `revision` and `sessionId` from `GET /v1/runtime`. Older builds or missing metadata can leave out `appBuild` or `buildId`. Matching version numbers alone cannot identify a package.

To check whether a page can save images to Photos, first confirm `localRuntime="capacitor"`. In `plugins`, find `MediaSaver` and check that its `methods` include `savePhoto`. Then follow section 04 to verify that the preview is a local project. URL previews use the web runtime.

**Example · Pair a computer for the first time**

1. If you receive `403 pair_closed`, ask the user to open **AI Connection** in Fullsee. Once you have the `challenge`, calculate the pairing code as shown below. Show the user only the computer name and code. Ask them to compare both on the device and tap **Allow** if they match.
2. Poll with the original `challenge`. On `200`, verify `deviceId` and save the device ID, fingerprint, and token on the computer in `~/.fullsee/pairings/<deviceId>.json`. Set directory permissions to `0700` and file permissions to `0600`. Keep the token and raw response out of the chat.

```text
fingerprint = hexLower(SHA256(leafCertificateDER))
code = hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]
```

## 03 · Projects, deployments, and tasks

Use `deploy` to install or update an HTML file or a zip of static files, `open` to launch an installed project, and `preview` to open a development URL or a live site. Generate a new UUID for the `Idempotency-Key` header on each operation. Reuse it only when retrying a request with the exact same path, query, content type, and body.

The `projectId` identifies the project. Use `revision` to check whether the project has changed since you last installed or updated it. Fullsee keeps only the currently installed files and offers no version history or rollback.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/projects` | Find the right local project when the user asks to update a demo they installed earlier. | None. | `projects[]` includes samples and manual imports. It excludes URLs. Use the saved `projectId` to identify the project. Names alone can be ambiguous. |
| `GET /v1/projects/{projectId}` | Check the revision on the device before updating to avoid overwriting newer work. | Pass `projectId` in the path, for example `/v1/projects/P`. | Check `projectId`, `name`, `kind`, and `entry` if present. Update only when `canUpdate=true` and `revision` matches your last saved record. |
| `POST /v1/deploy` | Install or update a demo and leave it for the user to open. | Use `?name=Counter&open=false` to create a project or `?projectId=P&revision=R&open=false` to update one. `open` defaults to `false`. Set it explicitly because older versions may open the demo automatically.<br>Send the raw HTML or zip bytes as the body. | On `202`, track progress using `taskId`. On `200`, read the result directly. Once `installed=true`, save `projectId` and the new `revision`. |
| `POST /v1/open` | Open an installed project without uploading it again. | JSON `{"projectId": "P"}`. Include the optional `revision` to check the installed version. A mismatch returns `409 revision_conflict`. | Expect `202` or `200`. The main page has loaded when `status="loaded"`. Since this operation writes no files, `installed=false` is expected. |
| `POST /v1/preview` | See the latest changes from a running development server on a real device or open a live site. | JSON `{"url": "https://example.org/", "name": "Preview"}`. The `name` is optional. The device must be able to reach the `url`. Avoid `localhost`. | Expect `202` or `200`. After the page loads, verify the final URL via `/v1/runtime`. URL previews use the web runtime and have no local `revision`. |
| `GET /v1/tasks/{taskId}` | Check how a task finished. If the connection drops, look up the original task before uploading again. | Pass `taskId` in the path, for example `/v1/tasks/T`. | Wait for `finished=true`, then read `status`, `installed`, `projectId`, and `revision`. HTTP `200` can also return a failed task. Check `error` and `message`. |

**File uploads**

- Use `text/html` for a single HTML file and `application/zip` for a zip of static files. Set `Content-Length` to the file size in bytes. Read the file in blocks and stream the raw bytes. Do not use `Transfer-Encoding: chunked`.
- For large files, you can send the headers with `Expect: 100-continue` and wait for `100 Continue` before sending the file. This lets the device report an invalid token or insufficient storage before the upload begins.
- Fullsee writes incoming data to a temporary file, then installs it using the same rules as a manual import. There is no fixed upload size limit. The device needs enough space to receive the file and unpack the project. On `507`, check `message` to see whether the device is low on storage or memory.

**Project names and revisions**  A name can contain up to 255 characters and 4096 UTF-8 bytes. If you cannot identify a project from a previous receipt or saved mapping, send `name` without `projectId` or `revision`. Fullsee keeps the original project and its data. If the name is taken, it numbers the new project automatically, for example `Counter（2）`, then `Counter（3）`.

For an unlinked local file (`canUpdate=false`), sending its ID also creates a separate project. Fullsee uses that project’s name unless you supply one. It checks the revision if you include it. Save the `projectId` and `revision` from the successful receipt for future updates. To see the assigned name, read `GET /v1/projects/{projectId}` using that ID. On `404 project_missing` or `409 revision_conflict`, stop and check the project before proceeding.

**Example · Install an HTML file and confirm it was saved**

If the user asks only for an install or update, explicitly set `open=false`. On `200`, read the result directly. On `202`, use the returned `taskId` to poll `GET /v1/tasks/{taskId}` until `finished=true`. Confirm `installed=true` without opening the page.

Change the example below to `open=true` only if the user explicitly asks you to run or preview the demo, or to perform a task that requires opening the page. In that case, also check for `status="loaded"`. To debug the page, use `GET /v1/runtime` to confirm the current project and page.

This example installs a counter that increments each time you tap the button. Replace the placeholders in braces with actual values. The HTML body is 182 UTF-8 bytes with no trailing newline. Recalculate `Content-Length` if you edit it.

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 182

<!doctype html><meta charset="utf-8"><meta name="viewport" content="width=device-width"><title>Counter</title><button onclick="this.textContent=Number(this.textContent)+1">0</button>
```

Once `finished=true`, `installed=true`, and `status="installed"`, record the project ID and revision. To update the files later without opening the project, use `?projectId=P&revision=R&open=false` with a fresh `Idempotency-Key`. If the project is open, wait for the preview to end before updating it. See section 04 for how to switch previews.

**Example · Check installation and preview results separately**

```json
{
  "taskId": "T",
  "finished": true,
  "status": "failed",
  "installed": true,
  "projectId": "P",
  "revision": "R",
  "error": "preview_busy"
}
```

- The files were installed, but another screen prevented the preview from opening. If the user requested a preview, wait for that screen to close, then call `POST /v1/open` for project `P`. If you see `load_timeout`, Fullsee received no confirmation that the page loaded within 45 seconds. Check the current page first.
- Fullsee keeps the last 64 task results in memory. Builds with deployment recovery also retain the latest 64 accepted deployments in the local library. Use the original pairing for task lookups and retries. A different pairing, an older build, or an expired record may return `404 task_missing`. Reconcile the project and revision before sending anything again.
- After a restart, `deployment_interrupted` with `installed=false` means there is no committed installation. Check the target and retry only an identical upload with the original key. `preview_unconfirmed` with `installed=true` confirms a save only. Check `runtime` before using `open`. For `project_missing` or `revision_conflict`, keep any newer binding and stop. A historical receipt never restores a removed project.

## 04 · Inspect and debug a page

If a page is blank, the layout looks wrong, taps have no effect, or data fails to update, start by checking the screen, page elements, and runtime state on the device. Use the logs, errors, and network requests in section 05 to narrow down the cause. To follow the entire interaction as it happens, subscribe to live events as described in section 06.

Use `GET /v1/runtime` to verify the current page, then include its `sessionId` in the JSON body of each debugging POST request. Successful POST requests with JSON responses in sections 04 and 05 return `{sessionId, result}`. The tables list fields inside `result`. The screenshot endpoint returns a PNG directly. If you receive `409 page_changed`, check the current page again.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/runtime` | Before debugging, after a reload, or when the user switches projects, confirm that the device is showing the page you intend to inspect. | None. | Wait for `active=true` and `loading=false`. For `kind="local"`, verify `projectId` and `revision`. For `kind="url"`, check the final `url`. Check `status` and get this page’s `sessionId`. |
| `POST /v1/debug/screenshot` | Capture the page as it appears on the device. Compare the layout, clipping, and visible content with the design. | JSON `{"sessionId": "S"}` | Save the binary response as `image/png`. It captures only the web page and excludes system dialogs. Use `elements` to find the corresponding DOM node. |
| `POST /v1/debug/elements` | Inspect the DOM to see whether the target element exists. Use a selector to focus on a dialog or form. | Send `sessionId`. Optional fields include a CSS `selector`, `depth` (default 5, maximum 12), and `limit` (default 150, maximum 500). | Check the children of `root` and the `count`. If `truncated=true`, query a smaller subtree before concluding that an element is missing. |
| `POST /v1/debug/inspect` | Check an element’s position, styles, and tap target to see whether it’s disabled, outside the viewport, or covered by another element. | Send `sessionId` and select the element by `selector` or viewport coordinates `x` and `y` in CSS pixels. The optional `styles` array accepts up to 40 entries. | Read `disabled`, `inViewport`, `rect`, and `styles`. The `hitTarget` flag tells you whether the center of the element’s visible area hits the element or a descendant. Check `hit` for the actual element at that point. |
| `POST /v1/debug/evaluate` | Run JavaScript on the current page to inspect its state or await an asynchronous result. Compare the data with what appears on screen. | JSON `{"sessionId": "S", "expression": "document.title"}`. For multiple steps, pass an async function body with a `return` statement in `script`. | Read `value`. If `truncated=true`, return a smaller result. The request times out after 12 seconds. This does not undo the action. For longer tasks, have the page start the work and track its progress, then read the result later. |
| `POST /v1/debug/storage` | Compare the value of a key before and after an action and again after a reload to see whether the page saved and retained it. | Send `sessionId` and optionally `area` (`localStorage`, `sessionStorage`, or `cookies`) and `key`. | Look up the value by area and key, for example `result.localStorage.level`. Only values visible to the current page are available. |
| `POST /v1/debug/performance` | Compare viewport sizes, pixel ratios, and navigation timings across devices to investigate layout differences or slow page loads. | JSON `{"sessionId": "S"}` | `viewport` gives the width and height in CSS pixels. `scale` is the pixel ratio. Compare `language` and `userAgent` across devices and check loading stages in `navigation`. |
| `POST /v1/reload` | Reload a page after editing it on the development server or check whether saved progress survives a reload. | JSON `{"sessionId": "S"}` | `reloading=true` means the reload has started. The outer `sessionId` still belongs to the old page. Check the runtime again, wait for the target page to finish loading, and use its new ID. |
| `POST /v1/close` | Close the current preview. Check that `debug` includes `close` and verify the page and session ID first. | JSON `{"sessionId":"S"}`. Omit `Idempotency-Key`. | `200` with `{"sessionId":"S","result":{"closed":true}}` means Fullsee accepted the request. `409 page_changed` means the session is stale. `409 preview_busy` means the preview cannot close yet. |

**Switching previews**  Close a page only at the user’s request or when the task requires switching away from a preview you opened. Read any logs you need first. Before opening the next page, wait until `GET /v1/runtime` reports `active=false` and `closing` is no longer `true`. If the user has switched pages, leave the new page open.

**Example · Check for overlapping elements and test a tap target**

For a Save button, start with `screenshot` to locate it on screen. Then use `inspect` to find out which element a tap at that position would reach. Here are excerpts from the request and response.

```http
POST /v1/debug/inspect

{
  "sessionId": "S",
  "selector": "#save",
  "styles": [
    "pointer-events",
    "z-index"
  ]
}
```

```json
{
  "sessionId": "S",
  "result": {
    "disabled": false,
    "inViewport": true,
    "hitTarget": false,
    "hit": {
      "id": "mask"
    }
  }
}
```

The button is enabled and in the viewport, but the hit test at its center found `#mask`. Use the same endpoint to check the position and `pointer-events` of `#mask`. If `hitTarget=true`, the test confirms only that this point hits the button or a descendant. Check the logs to see whether the click handler ran.

Once you’ve ruled out an overlay, check the event binding in the source and use the logs to confirm that the handler runs. After fixing the issue, update the same project, repeat the action on the device, and verify the result. Ask the user to handle system prompts and perform any actions that require a physical gesture.

## 05 · Logs, errors, and network requests

Get the `cursor` from `GET /v1/session` before reproducing an issue. For a live view, subscribe to events as described in section 06 and wait for the connection before triggering the action. All GET endpoints below accept the optional query parameters `after`, `limit`, `wait`, and `sessionId`. See section 06 for defaults. These examples assume a starting cursor of `42`.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | Follow console output, exceptions, and native calls in chronological order to trace execution. | `?after=42&sessionId=S`. Optionally add `limit` and `wait`. | Read `events[].type` and `data` in sequence. Console entries include `level`, `message`, and `args`. Use `network` for requests. |
| `GET /v1/debug/errors` | Isolate errors reported by the page and use their timestamps and messages to find the relevant code. | `?after=42&limit=20&sessionId=S`. Optionally add `wait`. | Read `events[].data.source` and `data.message`. Even if the list is empty, check HTTP status codes and plugin results separately. |
| `GET /v1/debug/nativeLogs` | Trace the native Capacitor method the page called and its response without opening vConsole. | `?after=42&wait=5&sessionId=S`. Optionally add `limit`. | `data.source="native"` identifies the plugin bridge. Group events by `data.callId`. For each `plugin` and `method`, follow the `phase` from `started` to `resolved` or `rejected`. On failure, check `code` and `message`. |
| `GET /v1/debug/network` | Check the destination, response status, and timing of the page’s network requests to identify failures and delays. | `?after=42&sessionId=S`. Optionally add `limit` and `wait`. | Group updates by `events[].data.id`. Check `method`, `url`, `readyState`, `status`, and `durationMs`. An intermediate `status=0` alone does not establish failure. |
| `POST /v1/debug/networkDetail` | Look up a request by ID to compare the parameters the page sent with the server’s response. | JSON `{"sessionId": "S", "id": "N"}`. Use the exact `data.id` from the network event as `id`. | Verify `id`, `url`, `method`, `status`, and `durationMs`. Compare `requestHeaders` and `body` with `responseHeaders` and `response`. The `truncated` flag indicates whether the response snapshot was cut short. |

**Event sources**  Both `logs` and `/v1/events` (HTTPS and WSS) preserve `data.source`. Older versions may omit it. The source identifies how an event was reported. Check the outcome separately.

- `type="error"` appears in `errors`. A `console.error` call produces `console`, an uncaught JavaScript exception produces `exception`, an unhandled Promise rejection produces `unhandledRejection`, and a failed resource load such as an image or script produces `resource`. Treat `unknown` or a missing field on older versions as an unknown source.
- `type="native"` appears in `nativeLogs`. Both the start and callback carry `native`. Check `phase="rejected"` for a rejection. The bridge does not duplicate it in `errors`.

Only resource errors that reach the window are visible. A detached `new Image()` may fail without a `resource` record. A debugging framework may print the same exception to the console, producing both an `exception` and a `console` record. Counting records can overstate the number of faults.

**Checking plugin results**  `resolved` means the plugin returned normally, even if the user cancelled the action. Some calls include permission states in `data.permissions` (for example, `{"photos":"denied"}`) or an outcome in `data.outcome` (`cancelled`, `notCompleted`, `permissionDenied`, or `timeout`). For each method, compare the value the page received with the actual effect. For effects such as sound or vibration, report only the call result until the user confirms what they heard or felt.

**Example · Diagnose an API error from the request and response**

```http
GET /v1/debug/network?after=42&sessionId=S
```

If an event’s `data` contains `{"id": "N", "method": "POST", "url": "/api/save", "status": 422}`, fetch the details for `N` while still on the same page. If `result.response` says `title` is missing, check the field name and value in `result.body`. Fullsee keeps details for up to 200 requests for about 5 minutes. Reproduce the issue if you switch pages or the details expire.

## 06 · Events and live subscriptions

Events are ordered by `seq` and include `time` (milliseconds), `type`, and `data`. All query parameters are optional. The `after` parameter defaults to 0 and returns only events with a greater sequence number. The default `limit` is 100, with a range of 1–200. Use `sessionId` to verify the current page. It cannot retrieve events from a closed page.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/events` | Read task, page, log, and network events together over HTTPS for a one-time check or when the client cannot keep a WebSocket open. | `?after=42&limit=50&wait=15&sessionId=S`. The default `wait` is 0 seconds, with a maximum of 25 seconds. | Process `events[]` and save `next` even if the array is empty. Read again immediately if `more=true`. A `gap=true` response means some records are unavailable. |
| `WSS /v1/events` | Investigate intermittent problems by watching errors and network requests in real time while the user interacts with the device. | Send a WebSocket upgrade request to the same device with the Bearer token and the query `?after=42&limit=50&sessionId=S`. | After `101`, each JSON text frame contains one batch of events. The stream is read-only and needs no subscription or acknowledgment messages. Resume from the last `next` after a disconnect. Handle `ping/pong` frames and send commands over HTTPS. |

**Example · Use a cursor to read events from a single action**

```json
{
  "events": [],
  "next": 47,
  "more": false,
  "gap": false
}
```

If an error query starting at `after=42` returns the batch above, use `after=47` for the next error query. To check network requests from the same action, start the first network query at `after=42`. Keep separate cursors for each filter so advancing one does not skip events in another.

Fullsee keeps events in memory for up to about 5 minutes, with a total limit of 2 MiB and a separate count limit for each category. Reloading, switching pages, or closing the preview clears the previous page’s records. If you see `gap=true` or `type="dropped"`, report that the records are incomplete and reproduce the issue if needed.
