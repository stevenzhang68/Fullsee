# Fullsee · Discover, reconnect and pair

Use a local client, not browser fetch. If a sandbox blocks temporary scripts, use an available interpreter inline or an approved workspace. Keep the same home and credentials. Never put secrets in command arguments or chat.

## Find the device again after a restart

```text
discover(targetId?):
    browse "_fullsee-api._tcp.local." for a bounded interval
    on Mac Network.framework: includePeerToPeer = true for both browse and connect
    candidates = group valid TXT records with v == "1" by TXT.id
    if targetId given: restrict to that ID
    if none: check Fullsee is in foreground, Allow AI Connections is on,
             and local network access works; do not pick a different phone
    if several IDs: ask which device; never choose by display name alone
    for endpoint in resolved addresses of the selected ID:
        tls = connect(endpoint, HTTP/1.1) or continue on address failure
        pin = hexLower(SHA256(tls.leafCertificateDER))
        info = GET /v1/info on tls without credentials
        require HTTP 200, service == "Fullsee", protocol == 1, deviceId == selected ID
        close tls
        return {endpoint, deviceId: info.deviceId, pin, pairing: info.pairing}
    if no endpoint connected: discard addresses and rediscover the selected ID once
    if still unreachable: report discovery or connection failure; keep pairing

request(device, method, path, body?, credential?):
    open a fresh TLS connection to device.endpoint
    require hexLower(SHA256(thisConnection.leafCertificateDER)) == device.pin
    if credential:
        require credential.deviceId == device.deviceId and credential.fingerprint == device.pin
        set Authorization = "Bearer " + credential.token on this connection only
    send HTTP/1.1 with Host; JSON POST uses application/json and UTF-8 byte Content-Length
    never forward credentials on redirects; do not log tokens, challenges or raw pairing replies
    read exactly Content-Length bytes, then close; early EOF = incomplete, never parse a prefix
```

A refused connection after reinstall recovered on rediscovery. A timeout before any HTTP reply is not a 401. Recheck identity after rediscovery. Do not replay writes whose result is unknown.

## A closed pairing window still allows reconnection

```text
connect(targetId?):
    d = discover(targetId)
    file = "~/.fullsee/pairings/<deviceId>.json" using d.deviceId
    saved = readOwnerOnly(file)
    if record unreadable or malformed: stop and check the active user profile
    if saved exists:
        if deviceId or fingerprint differs: stop before sending a token; recheck identity
        r = request(d, GET, "/v1/session", credential=saved)   # even if pairing == false
        if r.http == 200: require r.deviceId == d.deviceId; return connected
        if r.http != 401: handle the failure; do not start pairing
    # No saved credential or a verified 401. A new HOME can hide an existing pairing.
    if file missing and reconnection expected: check the active profile before pairing
    if not d.pairing:
        ask user to open AI Connection in Fullsee and keep it open
        refresh public info for the same device; require same pin and pairing == true

    ensure private storage is writable before requesting a one-time token
    offer = request(d, POST, "/v1/pair", {name: computerName})  # 1..96 UTF-8 bytes
    if 403 pair_closed: reopen pairing window; do not poll
    if 409 pair_busy: finish the existing request; do not create another
    require offer.http == 202 and offer.challenge
    code = hexUpper(SHA256(UTF8(d.pin + ":" + offer.challenge)))[0:8]
    immediately show computerName and code to user for comparison and approval
    until offer expires (offer.expiresIn seconds from issue):
        wait about 1 second
        r = request(d, POST, "/v1/pair", {challenge: offer.challenge})
        if r.http == 202: continue
        if r.http == 410: stop; declined, expired or already redeemed
        require r.http == 200 and r.deviceId == d.deviceId and r.token
        atomically save {deviceId: d.deviceId, fingerprint: d.pin, token: r.token}
            to file, owner only (POSIX directory 0700, file 0600)
        verify GET /v1/session with the saved record returns 200 and the same deviceId
        return connected
    stop on expiry; never silently issue a new challenge
```

**Same Mac, two entries.** An isolated profile lacked the first profile’s token and created a second pairing. Each entry has its own credential. Check the active profile before pairing again. Do not delete a namesake or import credentials across profiles. For a connection-only request, stop after verifying the session.
