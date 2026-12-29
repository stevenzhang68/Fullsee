[简体中文](./Fullsee.md) · English · [日本語](./Fullsee.ja.md)

# Fullsee API v1 · Desktop API reference

[Setup and examples](./Guide.en.md) · [Fullsee Skill](./fullsee-skill.en.md) · [Capacitor plugins](./Capacitor.en.md) · [Home](./README.en.md)

## 01 · Discovery and documentation

| Request | Purpose | Inputs | Response |
| --- | --- | --- | --- |
| `GET /v1/info` | Identify the device | — | `service`, `protocol`, `deviceId`, `pairing`, `connect` |
| `GET /` | Read the service entry point | — | Same as `/v1/info` |
| `GET /Fullsee.md` | Read the device guide | — | `text/markdown` |
| `GET /v1/openapi.json` | Read the API schema | — | OpenAPI 3.0.3 · `application/json` |

## 02 · Pairing, sessions and capabilities

| Request | Purpose | Inputs | Response |
| --- | --- | --- | --- |
| `POST /v1/pair` | Request pairing or redeem approval | JSON · `name` or `challenge` | `202` pending, initially with `challenge` and `expiresIn`. `200` session plus `token` issued once |
| `GET /v1/session` | Resume a session | Query · `guide=0` omits the guide | `deviceId`, `clientId`, `cursor`, `guide` |
| `GET /v1/capabilities` | List device capabilities | — | `appVersion`, `osVersion`, `protocol`<br>`deploy`, `maxUploadBytes`<br>`localRuntime`, `urlRuntime`, `capacitor`, `plugins`<br>`debug`, `events`, `cloudEnabled`, `guide` |

## 03 · Projects, deployment and tasks

| Request | Purpose | Inputs | Response |
| --- | --- | --- | --- |
| `GET /v1/projects` | List local projects | — | `projects[]` |
| `GET /v1/projects/{projectId}` | Check project and revision | Path · `projectId` | `projectId`, `name`, `kind`, `canUpdate`, `revision`, `entry` |
| `POST /v1/deploy` | Install or update a local Demo | Query · `name` for new projects, `projectId` + `revision` for updates, optional `open` (default `true`)<br>Body · raw HTML or zip bytes | `202` / `200` · Task receipt |
| `POST /v1/open` | Open a saved project | JSON · `projectId`, optional `revision` | `202` / `200` · Task receipt |
| `POST /v1/preview` | Preview a URL | JSON · `url`, optional `name` | `202` / `200` · Task receipt |
| `GET /v1/tasks/{taskId}` | Check a task | Path · `taskId` | `taskId`, `status`, `finished`, `installed`<br>`projectId`, `revision`, `error`, `message` |

## 04 · Active page and debugging

| Request | Purpose | Inputs | Response |
| --- | --- | --- | --- |
| `GET /v1/runtime` | Identify the active page | — | `active`, `projectId`, `kind`, `revision`<br>`sessionId`, `loading`, `url`, `status` |
| `POST /v1/debug/screenshot` | Capture the web page | JSON · `sessionId` | `image/png` |
| `POST /v1/debug/elements` | Read the DOM tree | JSON · `sessionId`, optional `selector`, `depth` (default 5, max 12), `limit` (default 150, max 500) | `root`, `count`, `truncated` |
| `POST /v1/debug/inspect` | Inspect styles and hit testing | JSON · `sessionId`, `selector` or both `x` and `y`, optional `styles[]` (max 40) | `rect`, `styles`, `disabled`, `hit`, `hitTarget`, `inViewport` |
| `POST /v1/debug/evaluate` | Run JavaScript | JSON · `sessionId`, `expression` or async function body `script` with `return` | `value`, `truncated` |
| `POST /v1/debug/storage` | Read page storage | JSON · `sessionId`, optional `area`, `key` | `localStorage`, `sessionStorage`, `cookies` |
| `POST /v1/debug/performance` | Read page metrics | JSON · `sessionId` | `viewport`, `scale`, `language`, `userAgent`, `navigation` |
| `POST /v1/reload` | Reload the page | JSON · `sessionId` | `reloading=true` with the previous `sessionId` |

## 05 · Logs, errors and network traffic

| Request | Purpose | Inputs | Response |
| --- | --- | --- | --- |
| `GET /v1/debug/logs` | Read non-network logs | Query · `after`, `limit`, `wait`, `sessionId` | Event batch · console, errors, native calls and other logs |
| `GET /v1/debug/errors` | Read page errors | Query · `after`, `limit`, `wait`, `sessionId` | Event batch · `events[].data.message` |
| `GET /v1/debug/nativeLogs` | Trace Capacitor calls | Query · `after`, `limit`, `wait`, `sessionId` | Event batch · `plugin`, `method`, `callId`, `phase` |
| `GET /v1/debug/network` | Read network requests | Query · `after`, `limit`, `wait`, `sessionId` | Event batch · `events[].data.id` |
| `POST /v1/debug/networkDetail` | Inspect one request | JSON · `sessionId`, `id` | `id`, `url`, `method`, `status`<br>`requestHeaders`, `responseHeaders`, `body`, `response`, `truncated`, `durationMs` |

## 06 · Events and live subscriptions

| Request | Purpose | Inputs | Response |
| --- | --- | --- | --- |
| `GET /v1/events` | Read all events or long-poll | Query · `after`, `limit`, `wait`, `sessionId` | `events[]`, `next`, `more`, `gap` |
| `WSS /v1/events` | Subscribe to a read-only stream | Query · `after`, `limit`, `sessionId` | `101` upgrade, then one JSON event batch per text frame |

## Shared conventions

- **Connection**　Fullsee builds with AI Connection use HTTPS and HTTP/1.1 with a new connection per request. Group 01 and pairing allow anonymous access. Send `Authorization: Bearer <token>` otherwise. See the [connection guide](./Guide.en.md) for certificate checks and pairing.
- **Parameters**　`—` means no operation-specific parameters. Percent-encode query values in UTF-8. Send the byte count in `Content-Length` for POST. JSON is limited to 64 KiB, or 32 KiB for opening a project or previewing a URL. Deployment accepts `text/html` or `application/zip` up to 64 MiB.
- **Deployment**　Use a fresh `Idempotency-Key` for each new submission in group 03. Reuse it only for an identical retry. Check `canUpdate=true` and the current revision before updating. New names are limited to 255 characters and 4,096 UTF-8 bytes. To save only, set `open=false` and close the target preview first if active.
- **Task receipts**　A submission returns `202` while pending or `200` for a completed task. Poll by `taskId` until `finished=true`. Check `installed` for a saved project and `status="loaded"` for a loaded main document. A failed task can still be retrieved with HTTP `200`. Check `status` and `error`.
- **Page results**　JSON POST responses in groups 04 and 05 wrap fields in `{sessionId, result}`. The tables list key fields inside `result`. Screenshots return PNG directly. Fetch the new `sessionId` after a reload. URL previews have no local `revision`. Read storage by area and key, e.g. `result.localStorage[key]`.
- **Event batches**　All event query parameters are optional. The defaults are `after=0`, `limit=100` (1–200) and, on HTTPS, `wait=0` seconds (maximum 25). Each batch includes `events[]`, `next`, `more` and `gap`. Track `next` for each filter and use it as `after` to resume.
- **Errors**　Check `error` and `message` on request failure. Available fields depend on the device version and current state.
