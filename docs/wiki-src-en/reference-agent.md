# External Agents Connecting to CheckQ (Check-in Tasks)

> Bottom line first: **Both methods are supported; MCP is recommended (tool-based, clear semantics); REST alone is perfectly sufficient.**
> You only need to hand over **two things**: ① the CheckQ base URL (example `http://checkq.local:18888`) and ② one **API Key** (never give out an account password!).
> Port note: the server listens on `8888` by default; `18888` in the examples is a host port mapping set in `docker-compose.yml` for local testing convenience. For a direct production connection, use `8888`.

---

## 1. Comparing the two access methods

| | **MCP (stdio / HTTP `/api/mcp`)** | **REST API** |
|---|---|---|
| Best for | Claude Desktop / Cursor / OpenCode and other MCP-capable Agents | Any script or Agent framework that can send HTTP |
| Handover | Base URL + API Key (local `checkq-mcp.cjs`, or connect directly to `/api/mcp`) | Base URL + API Key (one request header) |
| Semantics | Ready-made tools (run check-in / rotate cookie / read logs…) | You assemble REST paths yourself |
| Dependencies | Node 18+ (this repo's `mcp/checkq-mcp.cjs`, zero dependencies) | None |
| Recommendation | **Preferred** | Use when you need fine-grained control |

---

## 2. What to give the Agent (recommended setup)

### 2.1 First create a "restricted" Key in the dashboard

Settings → **API Key** → enter a name (e.g. "Sign-in Agent") → check permissions:

| Permission | Meaning | Recommendation |
|---|---|---|
| Read-only | Can only view tasks, logs, statistics | Check if you only need observation |
| **Runnable** | Can trigger task runs (= run the check-in) | **Required if the Agent must run check-ins** |
| Writable | Can change variables / schedules / create tasks | Check only if "automatic cookie rotation" is needed |

> The plaintext is shown only once; the server stores only a sha256 digest; it can be revoked at any time.
> **Do not give the Agent an account password** (that would grant user management, 2FA, full backups, and more).

### 2.2 MCP access (recommended)

Put the following two lines into the Agent's MCP configuration (Claude Desktop's `claude_desktop_config.json`, Cursor's `mcp.json`, OpenCode's `opencode.json`):

```json
{
  "mcpServers": {
    "checkq": {
      "command": "node",
      "args": ["/absolute/path/CheckQ/mcp/checkq-mcp.cjs"],
      "env": {
        "CHECKQ_URL": "http://checkq.local:18888",
        "CHECKQ_API_KEY": "cq_xxxxxxxxxxxxxxxxxxxx"
      }
    }
  }
}
```
> You can use `CHECKQ_PASSWORD` instead of `CHECKQ_API_KEY` (it goes through the login flow), but this is **not recommended for external Agents**.

### 2.3 IP allowlist / blocklist (access control)

| Capability | Location | Effect |
|---|---|---|
| **Key-level allowlist** | Settings → API Key → "Allowed IPs" | Only source IPs on the list may use this Key (CIDR supported, e.g. `192.168.1.0/24`); requests from elsewhere get 403 |
| **Global IP blocklist** | Settings → Account Security → "Access Control (IP Blocklist)" | Blocked IPs are denied **both login and API Key access** (same capability level as qinglong / qiandao blocklists) |

> ⚠️ With Docker port mapping, the container sees the gateway address (usually `172.17.0.1`) as the source IP, not the real client IP.
> IP lists therefore rely on `X-Forwarded-For`: CheckQ takes the first address in that header. Ask the caller (Agent / reverse proxy) to include it, or deploy with `--network host`.

### 2.4 Basic API (if you don't want MCP)
- `GET /api` → API index (no login required): authentication methods, endpoint list, documentation location;
- `GET /api/openapi.json` → **OpenAPI 3.1** machine-readable description (no login required), so Agents can generate clients/SDKs automatically;
- Full endpoint list: `docs/API.md` §0 and section 5 below.

### 2.5 Key expiry date
When generating a Key you can set an "expiry date":
- After expiry the Key **automatically becomes invalid and is removed from the list** (it is not left as a placeholder);
- Calls after expiry return `401 {"error":"API Key 已过期并被回收（<名称>）","expired":true}`;
- You can also click "Revoke now" to revoke it manually at any time.

### 2.6 REST access
Every request only needs one header:

```bash
curl -H "x-api-key: ***" http://checkq.local:18888/api/flows
```

---

## 3. What Agents can do (MCP tool list, 22 tools)

| Tool | Purpose | Required permission |
|---|---|---|
| `health` | Connectivity/version self-check | Read-only |
| `whoami` | Current identity and permission self-check | Read-only |
| `stats` | Task count / runs today / success rate / next schedule | Read-only |
| `notifications_list` | In-site notifications (including unread) | Read-only |
| `flows_list` | List all tasks (cron / enabled / nextRunAt / last result) | Read-only |
| `flow_get` | Full task definition (nodes/vars/log/notify) | Read-only |
| `flow_validate` | Statically validate a flow definition (not persisted) | Read-only |
| `flow_logs` | **Continuous log stream** (human-readable logs across multiple runs, closest to the qinglong dashboard) | Read-only |
| `runs_list` / `run_get` | Run history / details of one run | Read-only |
| `templates_list` / `template_get` | Template list / template details (variable names and defaults) | Read-only |
| **`flow_run`** | **Run a check-in once now** (supports async `wait=false` and `debug`); returns status + summary + human-readable log | Runnable |
| `run_cancel` | Cancel a queued or running run | Runnable |
| `flow_update_vars` | **Safely merge variables** (rotate cookie / token / ua; pass `null` to delete; secrets are not echoed back) | Writable |
| `flow_update` | Change name/cron/timezone/jitter/enabled/note/group | Writable |
| `flow_toggle` | Enable/disable scheduled runs | Writable |
| `flow_create` | Create a task (can clone from a template) | Writable |
| `flow_delete` | Delete a task (irreversible; only issue to trusted Agents) | Writable (high risk) |
| `flow_notify_test` | Send a test notification to a configured channel | Writable |
| `template_instantiate` | Create a task from a template | Writable |
| `import_curl` | Parse a cURL command into http node config (not persisted) | Read-only |

> **Deliberately not provided**: deleting templates, changing account passwords, exporting a full backup with credentials — to prevent Agents from accidentally deleting or exceeding their authority. `flow_delete` is provided but the `Writable` scope should only be issued in controlled scenarios.

---

## 4. Typical external Agent workflow

```
① whoami / health          confirm connectivity and sufficient permissions
② flows_list               find the target check-in task (name/cron/last result)
③ flow_get                 inspect current config: is cron enabled, is there a cookie in vars
④ flow_update_vars         cookie expired → replace with new { "cookie": "..." }
⑤ flow_run                 run once immediately
⑥ flow_logs / run_get       read the human-readable log to confirm the result (success/failure reason)
⑦ flow_toggle              enable/disable scheduling as needed after a successful run
```

Example request to the Agent (plain natural language is enough):
> "Use checkq MCP to find a check-in task, replace its cookie with `xxx`, run it once, and paste the last log entry for me."

---

## 5. REST endpoint quick reference (for script authors)

| Need | Method | Path | Body |
|---|---|---|---|
| List tasks | GET | `/api/flows` | — |
| Task details | GET | `/api/flows/:id` | — |
| **Run once** | POST | `/api/flows/:id/run` | `{}` |
| **Continuous log stream** | GET | `/api/flows/:id/logs?limit=200` | — |
| **Replace variables** | PUT | `/api/flows/:id` | `{"vars":{"cookie":"..."}}` |
| Change schedule | PUT | `/api/flows/:id` | `{"cron":"13 0 * * *","enabled":true}` |
| Run history | GET | `/api/runs?flowId=<id>&limit=30` | — |
| Details of one run | GET | `/api/runs/:id` | — |
| Template list | GET | `/api/templates` | — |
| Create task from template | POST | `/api/templates/:id/instantiate` | `{"name":"...","vars":{}}` |
| Test notification | POST | `/api/flows/:id/notify-test` | `{}` |
| System statistics | GET | `/api/system/stats` | — |
| In-site notifications | GET | `/api/notifications` | — |

Full reference: `docs/API.md`; MCP documentation: `docs/MCP.md`.

---

## 6. Security boundaries (can be included in the Agent prompt)

- Access is only through the API Key; **without an account password there is no access to user management, 2FA, or full backups**;
- Task credentials are stored encrypted. When a Key without `secrets` reads/saves tasks and templates, clones a task or creates one from a template, the returned definition is redacted. Task and template lists also mask names, descriptions, notes, and known credentials in recent run conclusions. The same rules apply when generating cURL; legacy single Keys are treated as having no `secrets`.
- When a Key without `secrets` starts a run, both normal responses and SSE events mask known credentials. When reading run history, details, or continuous logs, CheckQ redacts again using the current task configuration plus historical requests and responses. HAR exports are checked as well. Run records whose owning task no longer exists are only available to callers with full task scope. Natural-language descriptions submitted to models should avoid containing credentials.
- Keys can be revoked at any time in "Settings → API Key".
- Assign external Agents a "Read-only + Runnable" Key bound to specific tasks. After reviewing flows with real credentials, set allowed request origins in the HTTP node's "Advanced Options". The executor checks the rendered target protocol, host, and port. A write Key without `secrets` cannot remove existing bindings.
- A Key without `secrets` may edit credential-free drafts and may change fields such as the name or notes of protected tasks. Changes to nodes, edges, variables, notifications, logs, or template bindings involving tasks, templates, or derived tasks that already contain credentials require a CheckQ login session or a write Key explicitly granted `secrets`. Marketplace overlay updates are checked against derived tasks as well. Credential detection follows the definition-redaction rules.
- Production is LAN HTTP, so credentials are plaintext on the wire — if the Agent and CheckQ are separated by an untrusted network, put an HTTPS reverse proxy in front first.

---

## 7. FAQ

| Symptom | Cause / Fix |
|---|---|
| Agent reports `未登录` (401) | Wrong or revoked Key; or the base URL includes the wrong path |
| Agent reports `API Key 权限不足：需要 run` | Key has only "Read-only" checked → also check "Runnable" |
| Agent can run but cannot see logs | Use `flow_logs` (not `flow_get`, which returns the configuration) |
| Agent replaced the cookie but it had no effect | The variable name must match (`cookie` / `wbToken` / `ua`); confirm with `flow_get` |
| Want to know a task's last result | `flows_list` includes `lastRun`; or use `runs_list` |
| Want the Agent to receive notifications too | Add `inbox` to the task's "Notification channels" (in-site notifications, zero dependencies) |
