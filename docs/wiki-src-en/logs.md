# Logs and Notifications

Logs answer "why did this run fail", notifications answer "who tells me after a failure". Both can be configured per task.

## 1. Clean Logs and Debug Logs

| Mode | Behavior |
|---|---|
| Default (clean) | Show only `Log` nodes + failed steps; falls back to all steps when there are no log nodes |
| `log-final` | All log nodes merged into one "summary" + failed steps |
| `record: all` | One line per node |
| `level: all` | Record all steps in full |
| `level: failure` | Record only failed steps in full |
| `level: summary` | Record only title / keywords / duration |
| Task-level debug | Record request / response details on every run; keep off for daily use |
| Single-run debug | "More → Debug Run", applies only to that run |
| Breakpoint debug | Execute from the start up to and including the chosen node, then stop |

## 2. Log Configuration Fields

| Field | Values / default | Description |
|---|---|---|
| `level` | `all` (default) / `failure` / `summary` | Level of detail |
| `record` | `all` / `log` (default) / `log-final` | Which steps to show |
| `debug` | On / Off | Record each step's request / response |
| `include.reqHeaders` | On (default) | Request headers |
| `include.reqBody` | On (default) | Request body |
| `include.resBody` | On (default) | Response body |
| `include.varsSnapshot` | On (default) | Variable snapshot after the run |
| `resBodyLimit` | 2000 characters (default, 0–100000) | Response body truncation length; 0 = do not record |
| `keywords[]` | `{name, regex, from}` | Matched values go into the run summary |

> `include` only takes effect at `level: all`; `failure` / `summary` force content switches to be ignored.

## 3. Live and Continuous Logs

| Capability | Entry / behavior |
|---|---|
| Live stream | Run a task with `stream:true`, SSE pushes `start` / `log` / `done` |
| Editor log drawer | Opens automatically when you click "Run", appending as it runs |
| Continuous log stream | `GET /api/flows/:id/logs?limit=&before=`, default 200 entries (20–2000) |
| Pagination | At most 60 run summaries per page; when `hasMore`, pass `nextBefore` back as `before` |
| Filters | "All" / "Errors only" / "Load earlier" / "Refresh latest" |
| Export | Export a single run's log as `.log`; a single HTTP run can be exported as `.har` |

## 4. Retention and Redaction

| Item | Facts |
|---|---|
| Run records | Last 500 per task |
| In-site notifications | At most 200 |
| Audit | At most 500 |
| Response body preview | 2000 characters by default, redacted before truncation |
| Time rotation | No daily / size-based log rotation; archive yourself for long-term retention |
| Redaction scope | Cookie, Set-Cookie, Authorization, API Key, URL userinfo, sensitive query, JSON / form bodies, extracted values, assertion evidence, keyword summaries |

## 5. Failure Diagnosis

A failed run carries `run.diagnosis = {rule, cause, confidence, evidence[], actions[]}`.

| Rule | Trigger | Confidence |
|---|---|---|
| `missing-var` | A step logged an undefined variable | high |
| `credential` | 401 / 403 + redirect to login / credential signature | high |
| `risk-control` | 403 + risk-control signature | medium |
| `assert` | Assertion failed | high |
| `network` | Network error / timeout / DNS | high |
| `server-error` | 5xx | high |
| `client-error` | Other 4xx | high |
| `engine` | Configuration / engine error | medium |
| `unknown` | Fallback | low / medium |

Available actions: `show-response`, `edit-vars`, `edit-assert`, `copy-issue`.

## 6. The Three Layers of Notification

| Layer | Where configured | Channels |
|---|---|---|
| In-flow notify node | Node parameters panel | Webhook / Telegram / Bark |
| Task notifications | Editor "More → Notification Channels" | 12 types |
| System notifications / daily digest | Settings → Notifications and Pushes | In-site + 11 external (max 10 entries) |

## 7. The 12 Notification Channels

| Channel | Required fields | Delivery |
|---|---|---|
| In-site notification | None | Written to the in-site bell |
| Webhook | `url` | POST; valid JSON uses `application/json`, otherwise text |
| Bark | `url` | GET `{url}/{title}/{body}` |
| Telegram | `token` + `chat` | Bot API `sendMessage` |
| Server酱 | `key` | `sctapi.ftqq.com` |
| PushPlus | `token` | `pushplus.plus` |
| DingTalk | `url`; optional `secret` | Markdown; HMAC-SHA256 signature when secret is set |
| WeCom | `url` | Markdown |
| Feishu | `url`; optional `secret` | Text; signature when secret is set |
| Gotify | `url` + `token`; `priority` 1–10 | `{url}/message?token=` |
| ntfy | `topic`; `url` defaults to `https://ntfy.sh` | POST `{url}/{topic}` |
| Email | `host` + `to`; port 465 / 587 | Zero-dependency SMTP; 465 implicit TLS, 587 STARTTLS |

> Task channels have no server-side required-field validation on save; missing fields return `{type, ok:false, error}` at send time. Click "Test Send" right after configuring.

## 8. Task Notification Configuration

| Field | Behavior |
|---|---|
| `notify.onSuccess` | Notify on success |
| `notify.onFailure` | Notify on failure |
| `notify.template` | Default `[CheckQ] {{flow.name}} {{status}}\n{{message}}`; supports `{{duration}}`, `{{time}}` |
| `notify.channels[]` | Multiple channels can be added |
| Trigger condition | Success with success notification on, or failure with failure notification on, and at least one channel |
| No notification | Cancelled runs, recovery probes |
| Result | `run.notify = {total, ok, failed[]}`; if all external channels fail, add an in-site alert |

## 9. System Notifications and Daily Digest

| Item | Default / rule |
|---|---|
| In-site notifications | Always on, at most 200 |
| External channels | At most 10 |
| Daily digest | Off by default; `time` defaults to 08:00, `timezone` defaults to Asia/Shanghai |
| Statistics window | Yesterday 00:00–23:59 in server local time |
| Empty day | `skipEmpty` on by default, skip when there were no runs |
| Idempotency | Send once per day; manual "Send Now" does not write the sent date |
| Catch-up | Check 30 seconds after startup; send once if a stop caused a missed digest |

## 10. Noise Reduction

- Check success / failure separately; by default only failures matter.
- Skip empty days in the daily digest, do not repeat on the same day.
- In-site notification cap of 200, dropping the oldest when exceeded.
- All external channels failing → add one in-site notification to avoid "silent notification failure".
- Single-channel timeout is 15 seconds; each channel is sent once, with no automatic retry on failure.
- No per-channel rate limit or cooldown; to reduce frequency, add jitter at the task scheduling layer or tighten notification conditions.

## 11. Troubleshooting Order

1. Check the run state: `success` / `failed` / `cancelled`, and whether `timedOut` / `interrupted` is set.
2. Check the failed step's `errorType` and `run.diagnosis`.
3. Check assertion evidence: expected value, actual value, response snippet.
4. Check `run.attempts[]`: which attempt failed and whether backoff is still pending.
5. Notification not received: check `run.notify.failed[]` first, then "Test Send" to verify the channel configuration.
