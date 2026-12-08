# Tasks and Flows

A CheckQ task is a flowchart from entry to exit. Nodes perform actions, connections determine the direction, and variables carry data between nodes.

## 1. Node Types

| Type | UI label | Exits | Purpose |
|---|---|---|---|
| `http` | HTTP Request | Success / Failure | Send requests, assert, save responses |
| `condition` | Condition | True / False | Branch on a jexl expression |
| `set` | Set Variable | Next step | Write text templates or expressions into variables |
| `extract` | Extract | Next step | Regex / JSON path / response header / Set-Cookie |
| `delay` | Delay | Next step | Fixed wait of N seconds (≤300) |
| `random-delay` | Random Delay | Next step | Random wait within a range (≤300) |
| `log` | Log | Next step | Output human-readable logs |
| `notify` | Notify | Next step | Send pushes within the flow (Webhook / Telegram / Bark) |
| `script` | Script (JS sandbox) | Next step | Compute in a separate subprocess and return variables |
| `foreach` | Iterate | Each item / End | Loop over an array item by item (≤50 rounds) |

## 2. HTTP Request Node

| Field | Description | Default |
|---|---|---|
| `method` | GET / POST / PUT / DELETE / PATCH / HEAD | GET |
| `url` | Supports `{{variable}}` templates | — |
| `headers[]` | Name / value / enabled; values support templates | — |
| `body` | Sent only for non-GET / HEAD requests | — |
| `timeout` | Seconds, minimum 1 | 30 |
| `backend` | `fetch` / `curl`; curl has a different TLS fingerprint, used to bypass fingerprint-based risk control | fetch |
| `charset` | auto / utf-8 / gbk / gb2312 / big5 | auto |
| `proxy.url` | Proxy address, supports variables | — |
| `retry` | Node-level retry: count 0–5, backoff in ms, trigger condition | Off |
| `asserts[]` | Regex assertions or expression assertions | — |
| `allowedOrigin` | Only allow the specified protocol / host / port | Unrestricted |

Behavior highlights:

- URLs, headers, request bodies, and proxies all render templates at runtime; missing variables render as empty and are logged.
- Header names are normalized to lowercase; an explicit `cookie` header takes precedence over the cookie jar.
- With headers / body / query parameters present, automatic redirects are limited to same-origin only, up to 20 times.
- Response bodies have a default 2MB limit and abort immediately when exceeded; responses are decoded according to charset, falling back to UTF-8 for unknown encodings.
- Only when all assertions pass does the flow take the "Success" exit; any failure takes the "Failure" exit, with node-level retries applied as configured.

## 3. Conditions, Assignment, and Extraction

### Condition

| Field | Description |
|---|---|
| `expr` | jexl expression, context `{vars, last, steps}` |

True takes the `true` exit, false takes the `false` exit; an expression error fails the step.

### Assignment

| Field | Description |
|---|---|
| `name` | Variable name; `__proto__` / `constructor` / `prototype` are ignored |
| `value` | Text template; a leading `=` is evaluated as a jexl expression |

### Extraction

| Mode | Key fields | Behavior |
|---|---|---|
| `regex` | `from`, `re`, `flags`, `name`, `optional` | Take the 1st capture group |
| `json` | `path`, `name`, `optional` | Dot path, arrays use numeric indexes |
| `header` | `headerName`, `name`, `optional` | Response header, matched in lowercase |
| `setCookie` | `cookieFilter`, `name`, `optional` | Merge all Set-Cookie values from that response |

`optional:true` means "no match is not a failure"; this is the checked default in the UI. Turn it off when strict validation is needed.

## 4. Variables and Expressions

| Capability | Syntax / behavior |
|---|---|
| Variable interpolation | `{{var}}`, `{{user.email}}`; missing variables render as empty |
| Filters | `urlencode`, `urldecode`, `json`, `base64`, `base64decode`, `md5`, `sha1`, `sha256`, `hex`, `upper`, `lower`, `trim`, `int`, `float`, `num`, `default`, `striptags`, `timestamp`, `now` |
| Functions | `md5`, `sha1`, `sha256`, `multiply`, `divide`, `add`, `sub`, `int`, `float`, `str`, `urlencode`, `quote_chinese`, `b64encode`, `b64decode` |
| fallback | `{{ua or 'defaultUA'}}`, takes the first truthy value |
| Pseudo-functions | `{{timestamp}}`, `{{timestamp:ms}}`, `{{now:%Y-%m-%d %H:%M:%S}}` |
| Expressions | `=last.json.code == 0` (assignment nodes start with `=`) |
| Context | `vars` (flow variables), `last` (previous response), `steps` (response history by node ID) |

`last` contains `status`, `statusText`, `headers`, `text`, `json`, `ms`, `setCookies`. Variables with sensitive names (cookie / token / password, etc.) are shown entirely as `***` in logs.

## 5. Grouping

| Capability | Facts |
|---|---|
| Group name | Trim whitespace, collapse consecutive spaces, ≤40 characters; empty string = ungrouped |
| List collapse | Group header shows task count, enabled count, today's success / failure / success rate, next schedule |
| Collapsed by default | Groups with ≥8 tasks are collapsed on first view; state stored in localStorage |
| Search | Auto-expand when searching / filtering |
| Bulk grouping | "Group…" in bulk mode, up to 200 at a time |
| Nesting | Not supported; only one level of `group` string |

## 6. Scheduling

| Item | Facts |
|---|---|
| Trigger condition | `enabled` is true and `cron` is non-empty |
| cron | 5-field expression, e.g. `30 8 * * *`; left empty = manual runs only |
| Timezone | Per task, default `Asia/Shanghai` |
| Jitter | Random 0–N minute delay after a cron trigger, server-clamped to 0–30 |
| Overlap | Previous run / backoff / queued run still in progress → skip this tick |
| Same-task concurrency | Serial, FIFO |
| Global concurrency | Default 4, adjustable 1–16 |
| Queueing | Persist first, status `queued` |
| Run timeout | Default 30 minutes, overridable per task |

## 7. Failure Retries and Auto-Disable

### Task-level retries

| Item | Default |
|---|---|
| Enabled | On |
| Max attempts | 3 (range 1–10) |
| Backoff | Exponential (linear / fixed optional) |
| First wait | 5 seconds (range 1–60) |
| Max wait | 5 minutes (range 1–30) |
| Jitter | On (equal jitter) |

Only the final attempt failing marks the task as failed; success stops retries. Debug runs and recovery probes do not retry.

### Node-level retries

Applies only to HTTP nodes: network errors, or assertion failures whose trigger condition is not "errors only". The wait is linear `backoffMs × attempt`, with `backoffMs` at least 500ms.

### Auto-disable after consecutive failures

Only failures triggered by cron cause this: turn off `enabled`, write `pausedAt` / `pausedReason`, and rebuild scheduling. Re-checking "Enable scheduled runs" restores it. Manual runs and debug runs do not affect scheduling.

### Auto-recovery probe (off by default)

| Item | Default |
|---|---|
| Enabled | Off |
| Interval | 60 minutes (range 30–1440) |
| Max probes | 2 (range 1–5) |

Applies only to tasks that are "disabled and have pausedAt"; runs are real but silent, with no task notifications. On success it auto-enables; on reaching the limit it writes an in-site notification. Credential-invalid / risk-control failures skip probing.

## 8. Templates

| Behavior | Facts |
|---|---|
| Save as template | Carries nodes, connections, variables, logs, notifications |
| Derived task | Task = template + its own parameters |
| Notification channels | Copied on creation, independent per task afterwards |
| Default variables | Only fill missing values, never overwrite existing task values |
| Auto-detach | A derived task changing script content (coordinates ignored) → becomes an independent task |
| Delete template | Existing tasks keep the last flowchart and still run as usual |
| Template export | Sensitive variable defaults are emptied |
| CSV bulk task creation | Headers can be `name`, `note` + template variable names |
| Template marketplace | Index ≤500 entries, single template ≤1MB, sha256 verified |

## 9. Import and Click-to-Generate

| Entry | Behavior |
|---|---|
| Import HAR | Browser HAR / QD template → native nodes; skip static assets and analytics requests; generated tasks are disabled by default |
| Import cURL | Returns a single HTTP node configuration, does not create a task |
| Copy as curl | Generate equivalent curl from an HTTP node, with variables substituted by current values |
| Quick assemble | One sentence → URL / method / success keyword → HTTP + log nodes, default cron `0 8 * * *`, disabled |
| Click response after a run | Click a JSON value or select text → save as variable / assert success / log / add to notification |

## 10. Run States

| State | Meaning |
|---|---|
| `queued` | Queued |
| `running` | Running |
| `success` | Success |
| `failed` | Failed (may carry `timedOut` / `interrupted`) |
| `cancelled` | Manually cancelled; does not trigger auto-disable or notifications |

Trigger types: `manual` / `cron` / `debug` / `probe`. Each run records `attempts[]`, including each attempt's duration, result, and next wait.
