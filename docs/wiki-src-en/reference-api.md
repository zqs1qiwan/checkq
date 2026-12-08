# CheckQ REST API — AI-ready reference

> This page is for Agents / MCP / external scripts. All endpoints are relative to the base URL `http://<host>:<port>` (the server listens on `8888` by default; the repo's docker-compose maps it to host port `18888`).
> Authentication: either **Cookie Session** (`POST /api/login`) or **X-API-Key** (generated in Settings, or `POST /api/system/apikeys`).
> Content-Type: `application/json`. All responses are JSON; errors are uniformly `{ error: string }` plus an HTTP status code.

## 0. Open API (for external Agents / integrations)

| Item | Value |
|---|---|
| Base URL | `http://<host>:8888` (server default); with `docker-compose.yml` for local testing the host mapping is `18888:8888`, so `checkq.local:18888` in examples refers to that mapping |
| Endpoint index | `GET /api` (no login required; returns auth methods and endpoint list) |
| Machine-readable description | `GET /api/openapi.json` (OpenAPI 3.1; Agents can generate clients automatically) |
| HTTP MCP | `POST /api/mcp` (Streamable HTTP JSON-RPC 2.0, 22 tools, reuses API Key scopes) |
| Authentication | ① `x-api-key: ***>` (recommended) ② session cookie `qsid` |
| Key generation | Settings → API Key (name, scopes and reclamation date configurable; plaintext shown only once) |
| Scopes | `read` view / `run` run tasks / `write` change config / `secrets` read plaintext credentials; insufficient permission returns 403. Legacy keys without declared scopes default to `read/run/write`, **excluding `secrets`** |
| Task scope | `flowIds` restricts flows, `groups` restricts groups (both set = union; both empty = all flows). A restricted Key cannot create/clone flows or templates, nor change groups to escape its scope |
| Reclamation date | Expires and is removed from the list automatically (expired requests return 401 "已过期并被回收") |
| Rate limits | Login: 5 attempts/10 min (per IP) + 8 attempts/15 min (per account); AI generation / connection test: 30/min (per account or Key); other API calls have no fixed limit |
| IP lists | Each Key can have an **IP allowlist** (CIDR); there is also a **global IP blocklist** (applies to both login and API Keys); requests from outside the lists return 403 |

Minimal example:

```bash
# 1) Read-only + runnable key (generated in the panel)
curl -H "x-api-key: ***" http://checkq.local:8888/api/flows
# 2) Run the task once
curl -X POST -H "x-api-key: ***" http://checkq.local:8888/api/flows/<id>/run
# 3) Read human-readable logs (multiple runs)
curl -H "x-api-key: ***" "http://checkq.local:8888/api/flows/<id>/logs?limit=200"
```

For the full guide, see [AGENT-ACCESS.md](../AGENT-ACCESS.md).

## 1. Authentication

### POST /api/login
```json
{ "password": "..." }
```
Response: `{ ok: true }` + `Set-Cookie: ***` (valid for 7 days). Five failed logins in 10 minutes → 429.

### POST /api/logout
Clears the session.

### X-API-Key (recommended for Agents/MCP)
```
X-API-Key: ***>
```
Generate via `POST /api/system/apikeys` (admin required); plaintext is returned only once at creation. Full list: `GET /api/system/apikeys`. `GET /api/system/settings` returns `{ hasApiKey, apiKeys?, userCount }`: `hasApiKey` is true for both the legacy single Key and the newer multi-Key system; `apiKey` (first 8 characters only) exists only for a legacy single Key and is `null` in the newer system; admins also receive an `apiKeys` array.

### GET /api/health
```json
{ "ok": true, "version": "<current version, from server/package.json>" }
```
No authentication required. The version is not hardcoded in the docs.

## 2. Common fields

- **Flow**: `{ id, name, note, group, cron, timezone, enabled, pausedAt, pausedReason, jitterMinutes, retry, recovery, vars, nodes, edges, notify, log, tplId, isDemo, createdAt, updatedAt, lastRun, nextRunAt }` (list summaries additionally include `today: { runs, success, failed, rate }`; `isDemo:true` = demo flow, excluded from marketplace export. `pausedAt/pausedReason` are written by "auto-disable after consecutive failures"; sending `enabled:true` in `PUT` clears both fields)
- **Node**: `{ id, type, name, x, y, config }`
- **Retry (flow-level failure retry)**: `{ enabled, maxAttempts, backoff: "exponential"|"linear"|"fixed", baseDelayMs, maxDelayMs, jitter }`. A run is attempted at most `maxAttempts` times, and **the flow is considered failed only if the final attempt also fails**; default `{ enabled:true, maxAttempts:3, backoff:"exponential", baseDelayMs:5000, maxDelayMs:300000, jitter:true }`. Debug runs (`debugStopId`) are not retried.
- **Recovery (auto-recovery probe)**: `{ enabled, intervalMinutes, maxAttempts, attempts, nextProbeAt, lastProbeAt, lastResult, exhausted }`. Default `enabled:false`; `intervalMinutes` is clamped to 30–1440, `maxAttempts` to 1–5. `PUT /api/flows/:id` only needs config fields; runtime state is maintained by the server. Applies only to flows with `enabled:false + pausedAt`; probes run silently, a success re-enables the flow automatically, repeated failures up to the limit stop probing and write an in-app notification; one probe performs a single run (it does not reuse flow-level retries).
- **Log config**: `{ level: "all"|"failure"|"summary", record: "all"|"log"|"log-final", include: {reqHeaders,reqBody,resBody,varsSnapshot}, resBodyLimit, keywords: [{name,regex,from,into,stepId,negate}] }`
- **Run**: `{ id, flowId, trigger, queuedAt, startedAt, finishedAt, status, durationMs, summary, vars, logs, finalMessage, attempts, attempt, maxAttempts, paused, notify, recovered, recovery, cancelled, timedOut, interrupted }`. `status` is `queued|running|success|failed|cancelled`. A timeout is `failed` + `timedOut:true`, a restart interruption is `failed` + `interrupted:true`, a manual cancellation is `cancelled` + `cancelled:true`. Restart reconciliation only updates history and does not re-execute the original flow; `trigger` is `manual|cron|debug|probe`; each item of `attempts[]` is `{ attempt, startedAt, durationMs, ok, message, nextDelayMs? }`; `paused:true` means this failure also triggered auto-disable; `notify` = `{ total, ok, failed: [{ type, error }] }` (notification channel results, absent when no notification is configured); cancelled runs trigger neither auto-disable nor flow notifications; when `trigger='probe'`, `recovered:true` means the probe succeeded and re-enabled the flow, `recovery` = `{ attempt, maxAttempts, outcome, exhausted }`, and no `notify` is produced.
- **StepLog**: `{ stepId, index, name, type, ok, message, ms, missing, asserts, keywords, detail }`; for an http step `detail` is `{ method, url, headers, body, attempt, proxy, jar, response: { status, headers, setCookie, body, ms } }`; failed steps additionally carry `errorType: "network"|"assert"|"engine"`.
- **Diagnosis (explainable failures)**: a failed run has `run.diagnosis`, shaped as `{ rule, cause, confidence: "high"|"medium"|"low", evidence: [{ label, value }], actions: [{ type, label, stepId?, vars? }] }`. `actions[].type` is restricted to the whitelist `show-response / edit-vars / edit-assert / copy-issue`; wording must not contain hedging words such as "possibly/maybe/probably" (enforced by `server/test/diagnose.test.js`).
- **Structure (visibility into flow structure)**: `GET /api/flows/:id` additionally returns `structure`, shaped as `{ ok, entries, entryId, issues: [{ id, kind, level, message, nodeId?, handle? }], exits: [{ nodeId, type, handle, label, connected, target }], loops: [{ foreachId, nodeIds, closed }], orphans, counts }`. `kind` values: `no-entry / multi-entry / orphan / dangling / unknown-type / loop-cycle / loop-large`; `level` is `error|warn|info`. **Descriptive only; does not change engine semantics**.

## 3. Runtime switches

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8888` | Server port |
| `DATA_DIR` | `/data` | Data directory (JSON files and `.secret`) |
| `ADMIN_PASSWORD` | random on first run | Used only when the database is first created; change it later in Settings |
| `CHECKQ_SECRET` | auto-generated | Credential encryption key; do not change it once data exists |
| `CHECKQ_MAX_CONCURRENCY` | `4` | Maximum number of flows executed simultaneously (1–16) |
| `CHECKQ_RUN_TIMEOUT_MS` | `1800000` | Overall timeout for a single run (60 s–24 h); the request body can override it per run with `timeoutMs` |
| `CHECKQ_DEMO` | on | `0` disables the demo playground |

## 4. Endpoint list

### System
| Method | Path | Description |
|---|---|---|
| GET | /api/health | Health check |
| GET | /api/system/settings | `{ hasApiKey, apiKey }` |
| POST | /api/system/password | `{ oldPassword, newPassword }` |
| POST | /api/system/apikey | Generate/re-generate API Key, returns `{ apiKey }` |
| GET | /api/system/stats | `{ flows, enabledScheduled, templates, todayRuns, todaySuccess, todayFailed, successRate, nextRunAt, nextFlowName, runningFlowIds, queuedFlowIds, queuedFlows, queueCount, runningCount, maxConcurrency, globalWaiting, dailySummary, unreadNotifications }`. Today's stats use the server's local date and run start time; cancelled runs count toward the total, queued and running runs are counted separately. |
| GET | /api/system/ai | AI assistant config (any logged-in user): `{ configured, baseUrl, model, apiKey(masked prefix…), hasKey, timeoutSec, maxTokens }`; the API Key is never echoed in plaintext |
| PUT | /api/system/ai | Save AI config (**admin only**): `{ baseUrl, apiKey, model, timeoutSec?, maxTokens? }`. `baseUrl` must be http(s), a trailing `/` is removed automatically, and both `.../v1` and `.../v1/chat/completions` are accepted; `timeoutSec` 5–120 (default 60), `maxTokens` 1–4096 (default 1024); `model` is required; an empty or masked placeholder `apiKey` keeps the old Key, all three fields empty = clear the config; audit `ai.config.save` (Key not recorded) |
| POST | /api/ai/test | Test connection (**admin only**): sends a minimal request using the saved config; the body may include `{ timeoutSec }` (1–120, one-time override) → `{ ok, latencyMs, model, sample, usage }`. Upstream 401/404/timeout/non-JSON returns a sanitized `error` containing no Key; audit `ai.test` |
| POST | /api/ai/generate | `{ sentence }` → `{ draft }`. Available to logged-in users; API Keys need `write` scope; ≤6 nodes, `edges` keeps only deduplicated links whose source and target both exist, `cron` must be 5 fields or empty, filters `__proto__/constructor/prototype`, draft is fixed to `enabled:false`, `vars:{}`; timeout read from config; audit `ai.generate` (records only input length/result, not the prompt) |
| GET/PUT | /api/system/daily-summary-config | Daily summary schedule config (v1 compatible; `targetFlowIds` is read-only and no longer written; new code uses `/api/system/notify`) |
| GET/PUT | /api/system/notify | System notification settings: `{ daily, channels, migratedFrom, lastResult }`; GET for any logged-in user, PUT requires admin; `channels` includes built-in `inbox`, at most 10 external channels |
| POST | /api/system/notify/preview | `{ date? }` → `{ text, window, counts, skipped? }` (any logged-in user) |
| POST | /api/system/notify/test | `{ channelId? }` test send (admin; body prefixed with "（测试）") |
| POST | /api/system/notify/send | `{ date?, dryRun? }` send immediately (admin; skips empty days and duplicate sends, does not write `lastSentDate`) |
| GET | /api/notifications?limit= | In-app notification list `{ items, unread, total }` |
| POST | /api/notifications/read | Mark as read, returns `{ ok, updated }`. Omitting `ids` or sending `{}` marks all as read; `ids: []` changes nothing. `ids` must be an array of non-empty strings. Duplicate or non-existent IDs do not count toward `updated`. Invalid parameters return 400; save failures return 500 and preserve the original state. |
| DELETE | /api/notifications | Clear in-app notifications |
| POST | /api/system/daily-summary | v1 compatibility: with `{ flowId }`/`{ flowIds }` sends via per-flow channels; with no body sends via system notifications immediately |
| GET | /api/system/backup | Export sanitized backup (flows/runs/templates/channels, sensitive credentials set to `***`) |
| POST | /api/system/backup | Export full backup (requires `{ password }` matching the current password; includes plaintext credentials and system channels) |
| POST | /api/system/restore | Import from backup (flows/templates are created with new IDs and disabled by default; runs and system channels are not restored, returns `channelsIgnored: true`) |
| GET/PUT | /api/system/ui | UI preferences (toast level `toastLevel`) |
| GET/POST | /api/system/bootstrap | First-run initialization: query whether an admin needs to be created / create the first admin account |
| GET | /api/system/push-targets | v1 compatibility: system channel summary `[{ id, type, title, enabled }]` (no longer returns flows) |
| GET | /api/flows/:id/logs | Continuous log stream. Use `limit` (20–2000) and `before` for paging. `entries` and `runs` summaries contain `diagnosis`. Normal runs are returned whole; overlong runs are returned in segments. |

### Flows
| Method | Path | Description |
|---|---|---|
| GET | /api/flows | List (summary: id/name/note/group/cron/timezone/enabled/pausedAt/pausedReason/jitterMinutes/retry/varsCount/nodesCount/tplId/template/lastRun/today/nextRunAt). `template` = `{ id, name }` — the source template; a derived flow's graph always tracks the template's current version; `today` = `{ runs, success, failed, rate }` |
| POST | /api/flows | Create (body = Flow object; empty nodes allowed, draft only; with explicit `enabled:true` and a cron supplied it is enabled as requested) |
| GET | /api/flows/:id | Detail (includes nodes/edges/vars/log/notify/template/structure; derived flows return the template's current graph) |
| PUT | /api/flows/:id | Update (partial field merge). If a derived flow's script content changes → it becomes standalone automatically, response field `detached` = template name |
| PATCH | /api/flows/:id/vars | Merge-update only the flow variables (`{ vars }`, pass `null` to delete a key); does not touch nodes, does not echo plaintext secrets, no `secrets` scope required |
| POST | /api/flows/validate | `{ name?, nodes, edges, allowEmptyDraft? }` statically validates flow structure and allowed request origins (no DB write), returns `{ ok, errors }` |
| DELETE | /api/flows/:id | Delete |
| POST | /api/flows/:id/run | `{ wait?: bool, stream?: bool, debugStopId?, debug?, dedupe?, timeoutMs? }` run; `wait:false` returns immediately with HTTP 202 `{ ok:true, id, runId, flowId, status:'queued' }`; stream=true → SSE. With `dedupe:true`, if the flow already has a running run, returns `{ ok:true, deduped:true, queued:true, message:"已在运行，本次未重复提交" }` (HTTP 200). A scheduled trigger that exhausts retries → the flow schedule is auto-disabled; if the diagnosis is invalid credentials or risk control, auto-recovery probing is skipped. Overall timeout defaults to 30 minutes, adjustable via `timeoutMs` or `CHECKQ_RUN_TIMEOUT_MS`. |
| POST | /api/flows/:id/clone | Clone as "·副本 N", `enabled:false` |
| POST | /api/flows/:id/curl | Generate an equivalent curl command (variables substituted) |
| POST | /api/flows/batch | `{ action: run\|enable\|disable\|delete\|set-group, ids: [], group?, wait? }`. An empty group for `set-group` removes flows from their group. `run` waits for the final result by default. With `wait: false`, returns submission results; HTTP 202 if at least one submission succeeded. `ok` and `failed` count successful and failed submissions; accepted items include `runId` and submission-time `status: 'queued'`; use `GET /api/runs/:id` for the current status and result. |
| POST | /api/flows/:id/notify-test | Test notification channels |

### Run records
| Method | Path | Description |
|---|---|---|
| GET | /api/runs?flowId=&limit= | Run list; filtered first by authorized scope, then truncated by `limit`, default 30, range 1–200 |
| GET | /api/runs/:id | Single detail (full logs) |
| POST | /api/runs/:id/cancel | Cancel a queued or running run; non-`queued/running` returns 409. Cancelling a queued run removes it from the queue immediately and the original run request returns the cancellation result. Cancelling a running run interrupts HTTP/curl, delay, node retries and flow-level backoff. Status is set to `cancelled`; no auto-disable or flow notification is triggered |
| GET | /api/runs/:id/har | Export HAR for a single run (sanitized by default; response bodies follow the log truncation rules) |

### Templates
| Method | Path | Description |
|---|---|---|
| GET | /api/templates | List (includes `updatedAt` as version and derived flow count `taskCount`) |
| POST | /api/templates | Create a template (body = full template JSON: `name, desc, vars, varNames, nodes, edges, log, notify`) |
| POST | /api/templates/from-flow/:flowId | Save an existing graph as a template `{ name?, desc? }` |
| GET | /api/templates/:id | Detail |
| PUT | /api/templates/:id | Update — derived flows' graph / log config follow immediately; notification channels are copied when a flow is created and then maintained independently per flow (no sync action needed) |
| DELETE | /api/templates/:id | Delete (derived flows keep their last graph and can still run) |
| POST | /api/templates/:id/instantiate | `{ vars? }` instantiate as a flow (flow = template + its own parameters) |
| POST | /api/templates/:id/instantiate-csv | Bulk instantiate from CSV |
| GET | /api/templates/:id/export | Export JSON |
| POST | /api/templates/from-url | Import a template index from a URL (legacy single-template channel; for bulk subscriptions see Template marketplace v1) |

### Demo playground (P0-1, built in, no external dependencies)
| Method | Path | Description |
|---|---|---|
| GET | /api/system/features | `{ demo: bool, version }` — whether the demo playground is available (disable with `CHECKQ_DEMO=0`) |
| POST | /api/demo/flow | `{ origin? }` → create or reuse a "demo flow" (contains only local demo URLs, `isDemo:true`; `origin` accepts only the same host as the request) |
| GET | /api/demo/profile | Demo site: profile (requires a demo session) |
| POST | /api/demo/checkin | Demo site: check in `{ user }` → `{ code, message }`; mode supports `ok\|login\|risk\|slow` |
| GET | /api/demo/items | Demo site: item list (for `foreach`) |
| POST | /api/demo/reset | Demo site: clear in-memory state (1-hour TTL, 60 requests/min/IP) |

### Metrics and local events (P0-6, local only, never transmitted)
| Method | Path | Description |
|---|---|---|
| GET | /api/system/metrics?days=7 | `{ window:{runs,success,failed,rate}, daily[], firstRun:{samples,medianMinutes,p90Minutes}, repair:{samples,medianMinutes}, template:{templates,derivedTasks,avgDerived}, topFlows[], totals, localOnly:true }` |
| GET | /api/system/events | Local event counts `{ events: { wizard_open: n, … } }` (stored only in meta.json, not exported in backups) |
| POST | /api/system/events | `{ name }`, whitelist: `wizard_open / pick_apply / diag_action / guide_step / run_quick`; any other name returns 400 |

### Template marketplace v1 (P0-5, index protocol: [TEMPLATE-MARKET.md](../TEMPLATE-MARKET.md))
| Method | Path | Description |
|---|---|---|
| GET | /api/market/subscriptions | Subscribed indexes `{ items: [{ url, name, addedAt, lastCheckedAt, seenCount, count }] }` |
| GET | /api/market/index?url= | Parse an index → `{ url, name, updatedAt, entries: [preview], newCount, subscribed, localTemplates }`; version≠1 / >500 entries / missing sha256 → 400 |
| POST | /api/market/preview | `{ url, id }` → `{ entry, template, varsCleared, hashOk, sha256, hasScript }`; the server recomputes sha256 and returns 400 on mismatch |
| POST | /api/market/import | `{ url, id, mode?: overwrite\|copy }` → `{ id, name, replaced, missingVars, varsCleared, hasScript }`; if the same sourceId exists and no `mode` is given → 409 `{ error, conflict }` |
| POST | /api/market/subscribe | `{ url }` subscribe to an index (must be http/https; the index is validated first) |
| DELETE | /api/market/subscribe?url= | Unsubscribe |
| POST | /api/market/ack | `{ url, count }` record "N entries seen" so new-entry prompts stop repeating |

### Import
| Method | Path | Description |
|---|---|---|
| POST | /api/import/curl | `{ command: "curl ..." }` → `{ config }` (single http node config) |
| POST | /api/import/har | HAR import |

### Other
| Method | Path | Description |
|---|---|---|
| POST | /api/cookie-capture | Browser login cookie capture and backfill |
| POST | /api/browser-login/start | Start browser login |
| POST | /api/browser-login/capture | Capture cookies |

## 5. SSE run protocol

`POST /api/flows/:id/run` with `{ "stream": true }`:
```
event: start
data: {"flowId":"...","flowName":"...","runId":"...","queued":false,"startedAt":1730000000000}

event: log
data: { "index":1, "name":"...", "type":"http", "ok":true, "message":"...", "ms":120, ... }

event: done
data: { "id":"run-xxx", "status":"success", "durationMs":..., "summary":"...", "logs":[...], "vars":{...} }
```
`status` can be `success | failed | cancelled`; a timeout is `failed` + `timedOut:true`, a manual cancellation is `cancelled` + `cancelled:true`.

### Account / Agent access
| Method | Path | Description |
|---|---|---|
| GET | /api/me | Current login identity (username/role/whether 2FA is enabled) |
| PUT | /api/system/account | Change your own username / display name (changing username requires the current password and forces a re-login) |
| POST | /api/system/password | Change your own password (requires the old password; invalidates other sessions) |
| GET | /api/system/sessions | My sessions |
| DELETE | /api/system/sessions/:id | Revoke a session |
| POST | /api/system/logout-all | Log out of all devices |
| GET | /api/system/users | User list (admin) |
| POST | /api/system/users | Create user (admin) |
| PUT | /api/system/users/:id | Change role / disable (admin) |
| POST | /api/system/users/:id/password | Reset another user's password (admin) |
| DELETE | /api/system/users/:id | Delete user (admin) |
| POST | /api/system/users/:id/2fa/reset | Reset another user's 2FA (admin) |
| POST | /api/system/2fa/enroll | Start 2FA enrollment (requires password) |
| POST | /api/system/2fa/confirm | Confirm enrollment (verify code, returns recovery codes) |
| POST | /api/system/2fa/disable | Disable 2FA (requires password + code) |
| POST | /api/system/2fa/recovery-codes | Regenerate recovery codes |
| GET | /api/system/audit | Audit log (admin) |
| GET | /api/system/apikeys | API Key list (including scopes) |
| POST | /api/system/apikeys | Generate API Key (may specify scopes: read/run/write) |
| DELETE | /api/system/apikeys/:id | Revoke API Key |
| PUT | /api/system/apikeys/:id | Modify Key (scopes / allowedIps / expiresAt / name) |
| GET | /api/system/ip-blocklist | Global IP blocklist (admin) |
| PUT | /api/system/ip-blocklist | Add to blocklist (body: { ip }, CIDR supported) |
| DELETE | /api/system/ip-blocklist/:ip | Remove from blocklist |
| POST | /api/mcp | Streamable HTTP MCP JSON-RPC 2.0 endpoint (initialize / tools/list / tools/call, reuses API Key / session permissions) |

### Push and backup
| Method | Path | Description |
|---|---|---|
| GET | /api/system/push-targets | v1 compatibility: system channel summary `[{ id, type, title, enabled }]` |
| GET | /api/flows/:id/logs | Continuous log stream. Each page returns at most 60 run summaries; a zero-step run still occupies one summary. If `hasMore` is true, pass `nextBefore` back verbatim as `before`. Legacy run-ID cursors still work. |
| GET | /api/system/backup | Sanitized backup (credentials cleared) |
| POST | /api/system/backup | Full backup (requires the current password, includes plaintext credentials) |

Overlong runs are returned starting from the last segment; within each segment logs remain in execution order. When merging pages across a client, group by `runId` and sort by `position`. If the cursor points to a run that has been pruned, the endpoint returns an empty page with `hasMore` false.

## 6. Node types (10)

| type | Key config fields |
|---|---|
| http | method, url, headers[{name,value,enabled}], body, timeout(seconds), backend(fetch\|curl), charset, proxy{url}, retry{times,backoffMs,retryOn}, asserts[], maxRespBytes (default 2MB, min 64KB, max 8MB; exceeding it aborts immediately). `allowedOrigin` is optional and accepts only HTTP(S), a host and an optional port. When enabled, the rendered URL is validated before sending the request, and automatic redirects must stay on the same origin. With request headers, a body, URL query parameters, a runtime-substituted URL or recognized credentials, automatic redirects are allowed only to the same origin (same protocol, host, port). `redirect` defaults to `follow`. `manual` returns the raw 3xx for the flow to handle. |
| condition | expr (jexl) |
| set | name, value |
| extract | mode(json\|header\|setCookie), path, name, optional |
| delay | seconds |
| random-delay | min, max |
| log | text (supports `{{var}}` / `{{last.status}}`) |
| notify | text, webhookUrl?, tgToken? + tgChat?, barkUrl? |
| script | code (JS isolated sandbox, vars/last/steps readable; separate subprocess: 64MB memory, 1s execution, 64KB script, 256KB result) |
| foreach | source, itemVar, indexVar |

Assertions: `{ res: [regex], from: "content"|"status", negate }` or `{ expr, expect }`.

### Notification channels (`flow.notify.channels[]`, 12 types)
| type | Key fields |
|---|---|
| inbox | title (in-app notification, no external service needed) |
| webhook | url |
| bark | url, title, group |
| telegram | token, chat |
| serverchan | key, title |
| pushplus | token, title |
| dingtalk | url, secret?, title |
| wecom | url |
| feishu | url, secret? |
| gotify | url, token, priority |
| ntfy | url, topic, priority |
| email | host, port, user, pass, from, to, subject |

## 7. Template variable syntax

`{{var}}`, filter `{{x|urlencode}}`, functions `timestamp` / `now:%Y-%m-%d`, jexl expression `{{last.json.code == 0}}`.

## 8. Error codes

| HTTP | Meaning |
|---|---|
| 400 | Parameter/validation failure (validateFlow, empty flow, etc.) |
| 401 | Not logged in / invalid API Key |
| 404 | Resource not found |
| 429 | Login brute-force protection (5 attempts/10 min) |
| 500 | Engine exception (cycle, unknown node type, etc.) |

## 9. Minimal Agent example

```bash
# 1. Generate an API key (log in with the password first)
curl -s -c cq.txt -X POST http://host:8888/api/login -H 'Content-Type: application/json' -d '{"password":"..."}'
curl -s -b cq.txt -X POST http://host:8888/api/system/apikeys -H 'Content-Type: application/json' -d '{"name":"agent","scopes":["read","run"]}'

# 2. Run a task with the key
curl -s -H 'X-API-Key: ***' http://host:8888/api/flows
curl -s -H 'X-API-Key: ***' -X POST http://host:8888/api/flows/<id>/run
```
