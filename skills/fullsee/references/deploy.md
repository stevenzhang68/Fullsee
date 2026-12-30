# Fullsee · Install once, update the same project

Use the verified device and pin each request before sending the token. Keep pairing, local source mapping and page sessions separate. A fresh chat can reconnect even when the previous agent forgot to save the project ID.

## Select a target before sending bytes

```text
deploy(source, intent):
    open = true only for requested preview, run or verification requiring the page
    map = loadOrCreate("~/.fullsee/projects/<deviceId>.json") for this device
    key = absolute path of the stable source directory or standalone HTML
    binding = map[key]                                # never use a temporary zip path
    if intent is update and binding missing:
        binding = recover projectId + last known revision from a verified prior receipt if available
        # A matching name alone cannot identify a target. Leave binding empty if uncertain.
    query = {name: projectName, open: open}          # separate install by default
    if binding exists and intent is not explicitly a new copy:
        p = GET /v1/projects/{projectId} using binding.projectId
        if HTTP 404: stop and check the deleted or missing target
        require HTTP 200 and p.projectId == binding.projectId
        if binding.revision exists and p.revision != binding.revision: stop and check the revision
        if p.canUpdate == true and binding.revision exists:
            query = {projectId: p.projectId, revision: p.revision, open: open}
        # An unlinked local project stays intact. Use the separate install query above.

    bytes = standalone HTML or static zip containing index.html and its relative assets
    type = text/html or application/zip
    require type in (GET /v1/capabilities).deploy
    job = freeze(POST /v1/deploy, percentEncodeUTF8(query), type, bytes,
                 Content-Length = byteCount(bytes), Idempotency-Key = newUUID())
    return follow(job, map, key)
```

A separate install preserves existing projects and their data. Fullsee assigns the first available name, for example `Counter（2）` or `Counter（3）`. Once saved, use the receipt’s project ID for future updates. To report the assigned name, read `GET /v1/projects/{projectId}` with that ID.

For `409 active_project`, wait until the target preview closes. Only close it at the user’s request or when switching a preview you opened for this task. Never work around a conflict by changing the name or omitting the revision.

## A failed preview can still mean a successful install

```text
follow(job, map?, key?):
    reply = send(job)
    if disconnected:
        reconnect to the same device
        if taskId known: reply = GET /v1/tasks/{taskId}
        else:
            reconcile GET /v1/projects and GET /v1/runtime
            if result remains ambiguous after a restart: stop and verify the target
            if retry needed: reply = resend identical job with its original Idempotency-Key
            else: return reconciled result and save any confirmed deployment binding
    if 404 task_missing: reconcile projects and revision; stop
    if 404 project_missing or 409 revision_conflict or 409 key_reused: stop; never retry as new
    require HTTP 200 or 202; otherwise inspect error and message
    receipt = reply.body
    remember receipt.taskId for recovery
    loop with a deadline:
        if receipt.error in [project_missing, revision_conflict]:
            preserve the current binding and stop for reconciliation
        if receipt.error == deployment_interrupted:
            recheck project and revision with the same pairing
            if safe and no retry attempted: resend the identical job once and follow its new taskId
            else: stop
            return
        if job is deploy and receipt.installed == true:
            require receipt.projectId and receipt.revision
            atomically merge {projectId: receipt.projectId, revision: receipt.revision}
                into map[key] without replacing other entries
        if receipt.finished: break
        wait briefly; receipt = GET /v1/tasks/{taskId}
        on disconnect: reconnect to same device and resume this GET, not the upload
        if 404 task_missing: reconcile GET /v1/projects and current revision; stop
    on deadline: report pending with taskId; resume polling instead of uploading again
    if receipt.status == "failed":
        report installed and error separately; preserve any saved binding
        if receipt.error == preview_unconfirmed: check runtime before opening
        if receipt.installed and preview requested and safe to reopen after resolving cause:
            use POST /v1/open with {projectId, revision} from receipt and new Idempotency-Key
            follow that task without another upload
        return
    if receipt.status == "installed": report saved; stop
    if receipt.status == "loaded":
        check GET /v1/runtime against projectId + revision, or final URL for web preview
        verify the requested behavior separately
```

**Example.** `installed=true` with `error="preview_busy"` keeps the new binding. Once the screen is available, use `POST /v1/open` with `{projectId, revision}` and a **new** key. Follow that task. For an open request, `installed=false` is normal. A URL preview uses `POST /v1/preview` with a phone-reachable URL, not the computer’s localhost.
