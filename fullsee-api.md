English · [简体中文](./fullsee-api.zh.md) · [日本語](./fullsee-api.ja.md)

# Fullsee API v1 · Desktop API reference

[Fullsee Skill](./skills/fullsee/SKILL.md) · [Capacitor plugins](./fullsee-capacitor.md) · [Home](./README.md)

Use the Fullsee API from a computer to connect to a device, deploy Web Demos and debug them. See section 03 for installation and updates, sections 04–05 for blank screens or unresponsive buttons, and section 06 for live logs. The API cannot delete projects, install iOS apps or control system UI.

**Requests**  All paths are relative to the device discovered through Bonjour. Use HTTPS with HTTP/1.1, open a separate connection for each request and include `Host`. The endpoints in section 01 and the pairing endpoint are public. Include `Authorization: Bearer <token>` on all other requests. Use a native client and omit `Origin`, `Sec-Fetch-Site`, `Transfer-Encoding` and `Content-Encoding`.

**Examples**  Replace `P`, `R`, `T` and `S` with the actual `projectId`, `revision`, `taskId` and `sessionId`, respectively. Percent-encode query values using UTF-8. For POST requests, set `Content-Length` to the number of bytes in the body. Except for file uploads, send `application/json`. The limit is 64 KiB, or 32 KiB when opening a project or previewing a URL. If a request fails, read `error` and `message` first.

## 01 · Device discovery and documentation

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/info` | After discovering one or more devices, confirm you found the intended Fullsee device and check whether it accepts new pairing requests. | None. Compare the response with `id` and `v` in the Bonjour TXT record. | Verify `service="Fullsee"`, `protocol=1` and `deviceId`. The `pairing` flag tells you whether the pairing window is open. Follow the steps in `connect`. |
| `GET /` | If you only have the service address, get connection instructions from the root path. This works even without the Skill installed. | None. Use either this endpoint or `/v1/info`. | Both return the same JSON. A successful response confirms the service is reachable. Confirm an authenticated session using section 02. |
| `GET /Fullsee.md` | Read the guide bundled with the device when you need first-time setup examples or the public docs describe a different version. | None. Request this path from the device you discovered. | The `text/markdown` body includes connection and API examples for this build. Skip this request if the session already returned `guide`. |
| `GET /v1/openapi.json` | When building a client or checking parameters, look up the paths, methods and request bodies supported by this version. | None. | The response is an OpenAPI 3.0.3 document in `application/json`. Find the method under the relevant entry in `paths` to check parameters and response definitions. |

**Example · Find the same device after it changes Wi-Fi networks**

Rediscover the device each time you connect. The following example is pseudocode. On Mac, enable `includePeerToPeer` for both discovery and connection in Network.framework.

```text
services = browse("_fullsee-api._tcp.local.", peerToPeer = onMac)
device = selectOne(groupBy(services.where(txt.v == "1"), txt.id))
tls = connectTLS(device.endpoint, peerToPeer = onMac)
fingerprint = hexLower(SHA256(tls.leafCertificateDER))
info = getPublic(tls, "/v1/info")
require(info.service == "Fullsee" and info.protocol == 1 and info.deviceId == device.txt.id)
```

Fullsee uses a self-signed certificate. Find the pairing record by `deviceId` and verify the certificate fingerprint before sending credentials on each connection. Stop using the old token if the fingerprint changes. See [Fullsee Skill](./skills/fullsee/SKILL.md) for pairing and reconnection.

## 02 · Pairing, sessions and capabilities

Use the pairing endpoint for the first connection. If the device ID and certificate fingerprint match a saved record, try restoring the session first, even when `pairing=false`. After pairing or restoring a session, read the `guide` returned by the device.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `POST /v1/pair` | Authorize this computer for the first time or pair again after a token becomes invalid. Ask the user to verify the computer name and pairing code on the device before collecting the token. | First send `{"name": "My Mac"}`. The name can be up to 96 UTF-8 bytes.<br>Then send `{"challenge": "<original value>"}` about once per second. | The first `202` returns `challenge` and `expiresIn=90` seconds. Keep waiting on subsequent `202` responses and stop on `410`. A `200` returns the session and a `token` issued only once. |
| `GET /v1/session` | Reuse authorization after changing projects, starting a new chat or switching networks. To watch only what happens next, fetch the current event cursor. | Use the stored token. The response includes the guide by default. Add `?guide=0` to omit the text. | On `200`, verify `deviceId` and read `clientId`, `cursor` and the optional `guide`. Pair again on `401`. |
| `GET /v1/capabilities` | Check accepted file types before uploading. Before adding a Save to Photos button to a local page, check whether this device offers the plugin. | None. | Check `appVersion`, `osVersion`, `protocol`, `deploy` and `maxUploadBytes`.<br>Then check `localRuntime`, `urlRuntime`, `capacitor`, `plugins`, `debug`, `events` and `cloudEnabled`. Here, `guide` is a path. |

To check whether the page can save an image to Photos, first confirm `localRuntime="capacitor"`. In `plugins`, find `MediaSaver` and check that its `methods` include `savePhoto`. Then use section 04 to verify that the preview is a local project. URL previews use the web runtime.

**Example · Connecting a computer for the first time**

1. On `403 pair_closed`, ask the user to open **AI Connection** in Fullsee. Once you have the `challenge`, calculate the pairing code as shown below. Show only the computer name and code. Ask the user to compare both on the device and tap **Allow** if they match.
2. Poll with the original `challenge`. On `200`, verify `deviceId` and store the device ID, fingerprint and token on the computer in `~/.fullsee/pairings/<deviceId>.json`. Set directory permissions to `0700` and file permissions to `0600`. Keep the token and raw response out of the chat.

```text
fingerprint = hexLower(SHA256(leafCertificateDER))
code = hexUpper(SHA256(UTF8(fingerprint + ":" + challenge)))[0:8]
```

## 03 · Projects, deployments and tasks

Use `deploy` to save HTML or a static zip to the device, `open` to revisit an installed project and `preview` to view a development server running on the computer. Generate a fresh UUID for the `Idempotency-Key` header on each of these three POST operations. Reuse it only when retrying the exact same path, query, content type and body.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/projects` | When the user says “Update the Demo from last time,” find the local projects already on the device. | None. | `projects[]` includes samples and manual imports. It excludes URLs. Find the saved `projectId` and confirm the target if names overlap. |
| `GET /v1/projects/{projectId}` | Check the version on the device before updating so you do not overwrite newer work. | Pass `projectId` in the path, for example `/v1/projects/P`. | Check `projectId`, `name`, `kind` and any available `entry`. Update only when `canUpdate=true` and `revision` matches your last saved record. |
| `POST /v1/deploy` | Install a page for the first time or update files in the same project. Fullsee opens the project after installation by default. You can also save it without opening it. | Use `?name=Counter` to create or `?projectId=P&revision=R` to update. `open` defaults to `true`.<br>Send the raw HTML or zip bytes as the body. | On `202`, track progress using `taskId`. On `200`, read the task result directly. Once `installed=true`, save `projectId` and the new `revision`. |
| `POST /v1/open` | Reopen a saved version after a save-only deployment, for another demonstration or after an unsuccessful attempt to open an installed project. | JSON `{"projectId": "P", "revision": "R"}`. The optional `revision` tells Fullsee to check the version before opening it. | Expect `202` or `200`. The main page has loaded when `status="loaded"`. Since this operation writes no files, `installed=false` is expected. |
| `POST /v1/preview` | See the latest changes from a running development server on a real device or open a live website. | JSON `{"url": "https://example.org/", "name": "Preview"}`. The `name` is optional. The device must be able to reach the `url`. Avoid `localhost`. | Expect `202` or `200`. After loading, verify the final URL via `/v1/runtime`. URL previews use the web runtime and have no local `revision`. |
| `GET /v1/tasks/{taskId}` | Check the final outcome of a submission. If the connection drops, look up the original task before uploading again. | Pass `taskId` in the path, for example `/v1/tasks/T`. | Wait for `finished=true`, then read `status`, `installed`, `projectId` and `revision`. HTTP `200` can also return a failed task. Check `error` and `message`. |

**Upload requirements**  Upload a nonempty file of up to 64 MiB as `text/html` or `application/zip`. New names can contain up to 255 characters and must fit within 4096 UTF-8 bytes. On `name_conflict`, `unlinked_project` or `revision_conflict`, verify the project association and version before attempting any overwrite.

**Example · Install one HTML file without opening it**

Replace the placeholders in braces. The HTML body is 90 UTF-8 bytes with no trailing newline. Recalculate `Content-Length` if you edit it.

```http
POST /v1/deploy?name=Counter&open=false HTTP/1.1
Host: {host}:{port}
Authorization: Bearer {token}
Idempotency-Key: {uuid}
Content-Type: text/html
Content-Length: 90

<!doctype html><meta charset="utf-8"><title>Counter</title><button id="save">Save</button>
```

Once `finished=true`, `installed=true` and `status="installed"`, record the project ID and revision and stop. For a later save-only update, use `?projectId=P&revision=R&open=false` with a fresh `Idempotency-Key`. Close the preview first if that project is open.

**Example · The page did not open after installation. Should I upload again?**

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

- The files were saved, but another screen prevented the preview from opening. Close that screen and use the `open` request above to open revision `R` of project `P`. A `load_timeout` means Fullsee received no confirmation within 45 seconds. Check the current page first.
- The device keeps the latest 64 task receipts. On `404 task_missing`, check the project list and revision before deciding whether to upload again.

## 04 · Current page and debugging

Verify the current page first, then include its `sessionId` in the JSON body of each debugging POST request. Successful POST requests with a JSON response in sections 04 and 05 return `{sessionId, result}`. The tables list fields inside `result`. A screenshot returns a PNG directly. If you receive `409 page_changed`, check the current page again.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/runtime` | Before debugging, after a reload or when the user switches projects, confirm the device is showing the page you intend to inspect. | None. | Wait for `active=true` and `loading=false`. For `kind="local"`, verify `projectId` and `revision`. For `kind="url"`, check the final `url`. Check `status` and get this page’s `sessionId`. |
| `POST /v1/debug/screenshot` | When the user sees a blank screen, a misaligned layout or a button cut off at the bottom, look at what the device actually displays. | JSON `{"sessionId": "S"}` | Save the binary response as `image/png`. It captures only the web page and excludes system dialogs. Use `elements` to find the corresponding DOM node. |
| `POST /v1/debug/elements` | If a button is missing from the screen, check whether the page created it. You can also inspect just the DOM inside a dialog or form. | Send `sessionId`. Optional fields include a CSS `selector`, `depth` (default 5, maximum 12) and `limit` (default 150, maximum 500). | Check the children of `root` and the `count`. If `truncated=true`, query a smaller subtree before concluding an element is missing. |
| `POST /v1/debug/inspect` | If a button is visible but does not respond to taps, check whether it is disabled, outside the viewport or covered by another element. | Send `sessionId` and select the element by `selector` or viewport coordinates `x` and `y` in CSS pixels. The optional `styles` array accepts up to 40 entries. | Read `disabled`, `inViewport`, `rect` and `styles`. The `hitTarget` flag tells you whether the center of the visible area hits the element or one of its descendants. Check `hit` for the actual element at that point. |
| `POST /v1/debug/evaluate` | When a page still shows stale data, run JavaScript in the current page to read its state or wait for an asynchronous result. | JSON `{"sessionId": "S", "expression": "document.title"}`. For multiple steps, pass an async function body with a `return` statement in `script`. | Read `value`. If `truncated=true`, return a smaller result. After a timeout, check the page before repeating any script that changes data. |
| `POST /v1/debug/storage` | If progress disappears after a reload, read the same key before saving, after saving and after reloading to compare the values the page stored. | Send `sessionId` and optionally `area` (`localStorage`, `sessionStorage` or `cookies`) and `key`. | Look up the value by area and key, for example `result.localStorage.level`. Only values visible to the current page are available. |
| `POST /v1/debug/performance` | If only one device shows a layout issue or a slow first load, compare its viewport, pixel ratio and navigation timing. | JSON `{"sessionId": "S"}` | `viewport` gives the width and height in CSS pixels. `scale` is the pixel ratio. Compare `language` and `userAgent` across devices and check loading stages in `navigation`. |
| `POST /v1/reload` | Reload a page after editing it on the development server or check whether saved progress survives a reload. | JSON `{"sessionId": "S"}` | `reloading=true` means the reload has started. The outer `sessionId` still belongs to the old page. Check the runtime again, wait for the target page to finish loading and use its new ID. |

**Example · Is something covering the Save button?**

Before reloading, verify the page with `runtime` and read `errors`. Use `inspect` to check the button and compare the result with a `screenshot`.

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

The button is in the viewport and is not disabled, but the hit test at its center found `#mask`. Use the same endpoint to check the position and `pointer-events` of `#mask`. If `hitTarget=true`, the test confirms only that this point hits the button or a descendant. Check the logs to see whether the click handler ran.

**What if the button receives taps but no errors appear?** The HTML in section 03 draws a button without a click handler. Opening that Demo and tapping the button will never save anything. Add the handler, update the same project, tap again on the device and check the saved value. Let the user handle system prompts and actions that require a physical gesture.

## 05 · Logs, errors and network requests

Before reproducing an issue, get the `cursor` from `/v1/session?guide=0`, then ask the user to perform the action once. All GET endpoints below accept the optional query parameters `after`, `limit`, `wait` and `sessionId`. See section 06 for defaults. These examples assume a starting cursor of `42`.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | When a tap produces no feedback, trace console messages, errors, native calls and other non-network events in time order to see where the action stopped. | `?after=42&sessionId=S`. Optionally add `limit` and `wait`. | Read `events[].type` and `data` in sequence. Console entries include `level`, `message` and `args`. Use `network` for requests. |
| `GET /v1/debug/errors` | For a blank screen or an interrupted action, isolate errors reported by the page so you can read them without ordinary log messages. | `?after=42&limit=20&sessionId=S`. Optionally add `wait`. | Read `events[].data.message`. Even if the list is empty, check HTTP status codes and plugin results separately. |
| `GET /v1/debug/nativeLogs` | If Save to Photos does nothing, check whether the call reached Capacitor, which plugin handled it and whether it was rejected. | `?after=42&wait=5&sessionId=S`. Optionally add `limit`. | Group by `data.callId` to follow each `plugin` and `method` through its `phase` changes from `started` to `resolved` or `rejected`. On failure, read `code` and `message`. |
| `GET /v1/debug/network` | When a form keeps spinning after submission, check whether the page sent a request, where it went and how long it took. | `?after=42&sessionId=S`. Optionally add `limit` and `wait`. | Group updates by `events[].data.id`. Check `method`, `url`, `readyState`, `status` and `durationMs`. An intermediate `status=0` alone does not establish failure. |
| `POST /v1/debug/networkDetail` | Once you find a failed request, inspect what the form actually sent and what the server returned. | JSON `{"sessionId": "S", "id": "N"}`. Use the exact `data.id` from the network event as `id`. | Verify `id`, `url`, `method`, `status` and `durationMs`. Compare `requestHeaders` and `body` with `responseHeaders` and `response`. The `truncated` flag indicates whether the response snapshot was cut short. |

**Example · Why did submitting the form fail to save the record?**

```http
GET /v1/debug/network?after=42&sessionId=S
```

If the `data` field of an event contains `{"id": "N", "method": "POST", "url": "/api/save", "status": 422}`, fetch details for `N` while still on the same page. If `result.response` says `title` is missing, check the field name and value in `result.body`. Fullsee keeps up to 200 request details for about 5 minutes. Reproduce the issue if you switch pages or the details expire.

## 06 · Events and live subscriptions

Events are ordered by `seq` and include `time` (milliseconds), `type` and `data`. All query parameters are optional. The default `after` is 0. Only events with a sequence number greater than this value are returned. The default `limit` is 100, with a range of 1–200. Use `sessionId` to verify the current page. It cannot retrieve the history of a closed page.

| Request | When to use it | Inputs | How to read the response |
| --- | --- | --- | --- |
| `GET /v1/events` | Read task, page, log and network events together over HTTPS for a one-time check or when the client cannot keep a WebSocket open. | `?after=42&limit=50&wait=15&sessionId=S`. The default `wait` is 0 seconds, with a maximum of 25 seconds. | Process `events[]` and save `next` even if the array is empty. Read again immediately if `more=true`. A `gap=true` response means some records are unavailable. |
| `WSS /v1/events` | Watch errors and network requests live on the computer while the user operates the device. This helps track intermittent problems over repeated attempts. | Upgrade the connection on the same device with the Bearer token and the query `?after=42&limit=50&sessionId=S`. | After `101`, each JSON text frame contains one batch of events. The stream is read-only. Do not send subscription or acknowledgment messages. Resume from the last `next` after a disconnect. Handle `ping/pong` frames and send commands over HTTPS. |

**Example · Show the agent only events from this action**

```json
{
  "events": [],
  "next": 47,
  "more": false,
  "gap": false
}
```

If an error query starting at `after=42` returns the batch above, use `after=47` for the next error query. To check network requests from the same action, start the first network query at `after=42`. Keep separate cursors for each filter so advancing one does not skip events in another.

Fullsee keeps events in memory for up to about 5 minutes, with a total limit of 2 MiB and a separate count limit for each category. Reloading, switching pages or closing the preview clears the previous page’s records. If you see `gap=true` or `type="dropped"`, report that the records are incomplete and reproduce the issue if needed.
