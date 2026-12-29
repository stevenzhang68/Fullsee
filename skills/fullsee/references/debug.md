# Fullsee · Diagnose one action and verify the screenshot

Pin each connection before sending the token. Read existing evidence **before** a reload or page switch. For a past action with no starting cursor, label the available history as context. Do not silently repeat an action that can change data.

## Capture one reproduction

```text
observe(target, action):
    page = GET /v1/runtime
    require page.active and not page.loading and not page.closing
    match local projectId + revision or final web URL against target
    S = page.sessionId
    after = (GET /v1/session).cursor                  # before triggering action
    if live: connect WSS /v1/events?after={after}&sessionId={S}; wait for 101
    if action needs system UI or a real gesture: ask user to perform it once
    else: trigger the requested action ONCE in S (example below)
    if evaluate times out (12s): inspect state; never assume the action was cancelled
    until deadline:
        batch = next WSS frame or GET /v1/events?after={after}&sessionId={S}&wait=1
        on disconnect: reconnect, require same page S, resume from last committed after
        on 409 page_changed: stop; never merge two page sessions
        if batch.gap or any event.type == "dropped": mark evidence incomplete
        keep events for this session; deduplicate by seq
        after = batch.next                           # commit even on an empty batch
        if batch.more: drain next page immediately with wait=0 on HTTP
        else if expected result observed: break
    if no terminal result by deadline: report unknown, not success
    group native phases by data.callId and network updates by data.id
    check final status, permissions, outcome, page state and actual effect
    if outcome == "cancelled": report cancelled even if phase == "resolved"

# Example for an authorized test button. Substitute the actual selector.
clickOnce(S):
    button = POST /v1/debug/inspect {sessionId: S, selector: "#run"}
    require button.result.hitTarget and not button.result.disabled
    reply = POST /v1/debug/evaluate {sessionId: S, expression: "document.querySelector('#run').click()"}
    if HTTP 409 page_changed: stop and recheck the target
    # A successful click request does not prove the underlying operation completed.
```

**Count the right things.** In one run the UI listed 25 plugins, but the automated checks reached only 18. The 40 native events represented 20 calls. Seven injected faults produced ten error records. The page itself logged JSON and image failures. Separate console reports from stacks, network status and native rejections. An interim `status=0` is inconclusive. The cursor scopes time, not causality.

Check `GET /v1/capabilities`, the exact plugin method and a local Capacitor runtime. A declaration, permission query or `resolved` callback alone does not prove an effect. Report cancellation, denial, pending and untested separately. Ask for confirmation of sound or vibration when needed.

## A PNG signature alone can pass on a truncated file

```text
screenshot(target, S, destination):
    for attempt in 1..2:                            # bounded example, read-only capture
        require GET /v1/runtime still matches target and sessionId S
        response = POST /v1/debug/screenshot {sessionId: S}
        if HTTP != 200: stop and report error; recheck target on page_changed
        require Content-Type image/png
        read exactly Content-Length bytes to a temporary file; close without waiting for EOF
        if complete and valid PNG (signature, chunk CRCs, final IEND):
            atomically replace destination; return verified
        on early EOF, IncompleteRead or invalid PNG:
            discard partial file; record expected and received byte counts
            keep any previous good file separate; never repeat the triggering action
    report capture failure; do not present an older screenshot as current
```

In a real failure 917,359 of 986,633 bytes arrived. Read up to the declared length in a loop. Close promptly once complete. Waiting for the server to close can add about three seconds. Never apply screenshot retries to `evaluate`.
