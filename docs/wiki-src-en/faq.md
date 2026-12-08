# FAQ

## Installation and startup

### The container is up, but the page won't open

Check the health endpoint first:

```bash
curl -s http://127.0.0.1:8888/api/health
```

- Returns `{ok:true,version:...}`: the service is fine; check the port mapping and firewall.
- Connection refused: the container did not start or the port is wrong. Use `docker ps` for status and `docker logs checkq` for startup errors.
- Returns 502: the reverse-proxy path to the container is broken; check the proxy upstream and `CHECKQ_TRUST_PROXY`.

### Forgot the admin password

1. Reset it with another admin account.
2. If there is no other admin, stop the container, edit that user's password hash and `totp` / `recoveryCodes` in `data/meta.json`, then start it again.
3. If you are unsure how to edit it, back up `data/` first, then build a clean instance and import the tasks.

### Logged out immediately after login

Sessions are kept in memory and all become invalid when the container restarts. Also check:

- Whether the reverse proxy rewrites the Cookie / Host.
- Whether multiple instances are running at once and requests are being round-robined to different containers.
- Whether the system time is accurate (it affects TOTP).

## Tasks and flows

### Can't find the entry node

A flow chart must have a starting node with no incoming edges. Click "Structure" in the editor top bar to check for broken outlets, isolated steps, and multiple start nodes; delete extra connections or add a starting node.

### HTTP returns 400 / times out

| Symptom | Check |
|---|---|
| 400 | URL, method, headers, body format; whether template variables render as empty |
| Timeout | Node `timeout` (30 seconds by default); whether the target site is reachable; whether a proxy is needed |
| 403 | UA / Referer / Cookie; anti-bot signatures; try switching to the `curl` backend for the TLS fingerprint |
| 5xx | Target server error; check the response body and failure diagnostics |

### Variable undefined

- Check that assignment / extraction nodes run before they are referenced.
- A missing `{{var}}` renders as empty and does not raise an error; use an assertion when strict validation is needed.
- Check the `missing` list in the run log.

### Assertions keep failing

- Print the actual response: set the log config to `debug`, or click the response to inspect it.
- Check regex escaping and case sensitivity.
- An expression assertion's `expect` is a string comparison; convert numbers with `int` / `float`.
- A status-code assertion matches only the status code, not the response body.

### A task runs once successfully but the schedule doesn't run

- Confirm `enabled` is true and `cron` is non-empty.
- Check the time zone; cron has 5 fields.
- Check whether it was paused by "auto-disable after consecutive failures"; see `pausedReason`.
- If the previous run / backoff / queue has not finished, this tick is skipped.

### A task runs repeatedly / concurrency is too high

- A single task is serial and never runs concurrently with itself.
- Global concurrency is 4 by default, adjustable from 1 to 16.
- Use random jitter to stagger multiple tasks triggered at the same time.
- Manual runs can enable `dedupe`; if a run is already in progress it returns "already running, this submission was not duplicated".

## Logs and notifications

### Logs are too noisy / key information is missing

- The default "clean logs" show only log nodes and failed steps.
- For detail, set `level` to `all`, or do a one-off "debug run".
- `resBodyLimit` is 2000 characters by default; 0 means the response body is not recorded.
- Keyword rules collect the values you care about into the run summary.

### Notifications not received

1. Check `run.notify.failed[]` in the run details.
2. Click "Test send" to verify the channel configuration.
3. Check the required fields for each channel: Webhook / Bark need a URL; Telegram needs token + chat; email needs host + to.
4. If all external channels fail, an in-app "task notification failed" alert is added.
5. The daily digest is off by default; when enabled, also check the time zone and "skip empty days".

### Too many notifications

- Enable failure notifications only.
- Turn on "skip empty days" for the daily digest.
- Add scheduling jitter to reduce simultaneous triggers.
- There is no per-channel rate limit; reduce frequency at the task level.

## Security and permissions

### API key has insufficient permissions

| Symptom | Cause |
|---|---|
| 403 read-only | Key has only `read` |
| Cannot create tasks | Restricted keys cannot create / clone tasks or templates |
| Cannot export a full backup | Not allowed for restricted keys |
| 401 expired | `expiresAt` passed; the key has been revoked |
| 403 IP not allowed | Key has an IP / CIDR allowlist |

### 2FA code is wrong

- Check whether the phone's time is auto-synced; TOTP allows ±1 time step.
- Check whether a recovery code was already used (single-use).
- An admin can reset another user's 2FA; this revokes sessions and writes an audit entry.

### What to watch for when deploying on the public internet

- Put an HTTPS reverse proxy with HSTS in front.
- Do not expose 8888 directly.
- Set `CHECKQ_TRUST_PROXY` to match the reverse proxy.
- Admins should enable 2FA; use API keys with the smallest scope, an expiry date, and an IP allowlist.
- Back up `data/` regularly, including `.secret`.

## Data and backup

### How to migrate to a new machine

1. Stop the old container.
2. Copy the entire `data/` directory (including `.secret`).
3. Start the new machine with the same image and mount.
4. Log in and verify tasks, notification channels, and API keys.

### After backup and restore, encrypted fields won't decrypt

`.secret` was not restored along with the data. Encrypted fields depend on this key; recover `.secret` from the old machine, or accept that these fields need to be entered again.

### How long are run records kept

The most recent 500 per task; 200 in-app notifications; 500 audit entries. There is no rotation by days or by size; archive long-term records yourself.

## Still not resolved

When reporting an issue, include:

- CheckQ version (from `/api/health`).
- The run ID and a sanitized log excerpt of the failed step.
- Reproduction steps: which node, what request, and the expected result.
- Deployment method: Docker run / compose / reverse proxy.
