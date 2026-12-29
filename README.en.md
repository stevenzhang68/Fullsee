# Fullsee · Run web demos on iPhone and iPad with AI

[简体中文](./README.md) · English · [日本語](./README.ja.md)

Fullsee lets an AI assistant on your computer install an HTML file or a static ZIP on your iPhone or iPad over a local connection. Your assistant can preview, debug and update the same demo. No plugin, IP address or long document to paste.

> Find `_fullsee-api._tcp` via Bonjour (LAN or Mac peer-to-peer). Follow its HTTPS home page to connect.

## Connect for the first time

1. In Fullsee, tap the AI connection status at the top right of the home screen. Turn on **Allow computer connections**. Keep this screen open for pairing and allow local network access if prompted.
2. Send the sentence above to your AI and tell it which project to install or debug. Usually, both devices can use the same Wi-Fi network. A nearby Mac can also connect directly to an iPhone or iPad over peer-to-peer Wi-Fi. Keep Wi-Fi on for both devices, even if they’re on different networks.
3. Check the computer name and compare the eight-character codes. If they match, tap **Allow** in Fullsee. You don’t need to send the code back to the AI. After pairing, keep Fullsee in the foreground.

You can use these instructions with Codex, Claude, Gemini, DeepSeek, Qwen, Doubao, Kimi, WorkBuddy and other assistants. The selected mode must be able to run commands on your computer and reach your device. In chat-only mode, ask for an HTML file or a static ZIP, then import it with **+** in Fullsee.

## Instructions for AI assistants

**Run on the user’s computer.** Browse for `_fullsee-api._tcp.local.` using Bonjour. On macOS, enable `includePeerToPeer` in Network.framework for both browsing and connecting so the system can use the LAN or a peer-to-peer route. Group results by the Bonjour TXT `id`. If the target is ambiguous, ask the user to choose a device. Rediscover on each connection instead of relying on an old address.

1. **Read the home page.** Send an HTTPS `GET /` to the discovered service using HTTP/1.1, one request per connection. Check that `service` is `Fullsee`, `protocol` is `1` and `deviceId` matches the TXT `id`. Follow `connect`. The device uses a self-signed certificate. Compute the SHA-256 fingerprint of the DER bytes of the leaf certificate received on this TLS connection. Use lowercase hexadecimal. Verify the fingerprint before sending data on every subsequent connection.
2. **Look for a pairing.** Use only a valid device UUID to look up `~/.fullsee/pairings/<deviceId>.json`. If both the ID and saved fingerprint match, send `GET /v1/session` with the bearer token. On success, skip pairing and read `guide`. Stop using old credentials if the fingerprint changes. Pair on first use or after a `401`.
3. **Request pairing.** If `pairing` is false, ask the user to open **AI Connection** in Fullsee. Send `POST /v1/pair` with a JSON `name` field containing a recognizable computer name. Read `challenge` from the `202` response.
4. **Show the pairing code.** Join the lowercase fingerprint, one ASCII colon and the original `challenge` with no spaces. Compute SHA-256 over the UTF-8 bytes of that string. Take the first eight hexadecimal characters and uppercase them. Show only the computer name and this code. Ask the user to compare them on the device and tap **Allow** if they match. Keep the challenge private and never ask the user to type the code.
5. **Wait for approval.** About once per second, send the original value in the JSON `challenge` field to the same endpoint. Keep waiting on `202` and stop on `410`. Only after approval, a `200` response and a matching `deviceId`, save `deviceId`, `fingerprint` and `token` in the local record above. Set directory permissions to `0700` and file permissions to `0600`. Reuse this record in new windows.

Both successful pairing and session recovery return the device’s complete Fullsee.md in `guide`. Give that version priority. **Never print the token or raw response, or paste the full guide into chat.**

## Install, update and debug

Deploy only when requested. Authenticate protected requests with the bearer token. Include an `Idempotency-Key` header with a new UUID for each deployment, open or URL preview. Reuse a key only when retrying the identical request.

- **Install** — Check `GET /v1/capabilities` and `GET /v1/projects`. Send `POST /v1/deploy` with the `name` query parameter. Send raw HTML as `text/html` or a static ZIP containing `index.html` as `application/zip`.
- **Update** — Check `canUpdate`, then use the same endpoint with `projectId` and the current `revision` as query parameters. A matching name alone is insufficient.
- **Preview** — Send `POST /v1/open` with `projectId` and `revision` in the JSON body. Follow `GET /v1/tasks/{taskId}` until the task finishes. The device reports `installed` after saving and `loaded` after the main page loads.
- **Debug** — Check the active project and revision with `GET /v1/runtime`. Pass the current `sessionId` in the JSON body of `POST /v1/debug/screenshot` to see the screen or in the query string of `GET /v1/debug/errors` to inspect exceptions. Check the session again if the page changes. Verify the fix on the device.

[Fullsee local API guide](./Fullsee.en.md)
