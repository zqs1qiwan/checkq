# CheckQ MCP Server — AI-ready integration guide

> The MCP (Model Context Protocol) server is `mcp/checkq-mcp.cjs`: zero dependencies, Node 18+, stdio JSON-RPC 2.0.
> Any MCP-capable Agent (Claude Desktop / Cursor / OpenCode / custom Agents) can connect directly.
> Port note: the server listens on `8888` by default; `18888` in the examples below is the host mapping set up by `docker-compose.yml` for local testing — use `8888` for direct production connections.

## 1. Quick start

```bash
export CHECKQ_URL="http://checkq.local:18888"
export CHECKQ_PASSWORD="your-password"          # or CHECKQ_API_KEY
node mcp/checkq-mcp.cjs
```

## 2. Environment variables

| Variable | Required | Description |
|---|---|---|
| CHECKQ_URL | ✅ | CheckQ base URL (no trailing slash) |
| CHECKQ_USERNAME | optional | Username (for password login with multiple accounts) |
| CHECKQ_PASSWORD | either/or | Login password (the server swaps it for a cookie, with automatic re-login on 401) |
| CHECKQ_API_KEY | either/or | X-API-Key (recommended — no login, no session expiry; can also connect directly via `POST /api/mcp`) |

## 2.5 Authentication (for external Agents)

- Recommended: `CHECKQ_API_KEY`, generated in "Settings → API Key", **issuable per scope** (read-only / runnable / writable);
- `CHECKQ_PASSWORD` is also supported (uses the login flow) — **do not give account credentials to external Agents**;
- A read-only Key calling a run tool returns 403 "API Key 权限不足：需要 run";
- See [AGENT-ACCESS.md](../AGENT-ACCESS.md) for details.

## 3. Tool definitions (20)

| Tool | Parameters | Description |
|---|---|---|
| health | {} | Health check |
| flows_list | {} | List all flows (includes cron/enabled/nextRunAt) |
| flow_get | { id } | Read the full flow definition (nodes/edges/vars/log) |
| flow_run | { id, wait?, debug? } | Run a flow (`wait=false` queues asynchronously) and return logs + summary |
| flow_validate | { name?, nodes, edges? } | Statically validate a flow definition (nodes/edges/allowed request origins, no DB write) |
| flow_update_vars | { id, vars } | Safely merge flow variables (via `PATCH /api/flows/:id/vars`, no plaintext echoed) |
| runs_list | { flowId, limit? } | Historical runs |
| run_get | { id } | Full logs and variable snapshot for a single run |
| run_cancel | { id } | Cancel a queued or running run (requires `run` scope) |
| templates_list | {} | Template list |
| stats | {} | Operational health statistics |
| notifications_list | { limit? } | In-app notification list (including unread count) |
| whoami | {} | Current identity and permission self-check |
| flow_logs | { id, limit?, before? } | Continuous log stream (human-readable logs across multiple runs) |
| flow_update | { id, name?, cron?, timezone?, jitterMinutes?, enabled?, note?, group? } | Change basic flow configuration |
| flow_toggle | { id, enabled } | Enable/disable scheduled execution |
| flow_create | { name, cron?, vars?, templateId?, enabled? } | Create a flow (optionally cloned from a template) |
| flow_delete | { id } | Delete a flow (irreversible; requires `write` scope) |
| flow_notify_test | { id } | Send a test notification to configured channels |
| template_get | { id } | Template detail (variable names and defaults) |
| template_instantiate | { id, name?, vars?, note? } | Create a flow from a template |
| import_curl | { command } | Parse a cURL command into an http node config (does not create a flow) |

## 4. JSON-RPC examples

```jsonc
// initialize
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{}}}
// → {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":"checkq-mcp","version":"0.3.17"}}}

// tools/list
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}

// tools/call
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"flow_run","arguments":{"id":"<flow-id>"}}}
```

`result.content[0].text` in the response is a JSON string and must be parsed again.

## 5. Agent integration pattern (dogfood)

1. **Call `flows_list` first** to get flow IDs and nextRunAt;
2. **`flow_run`** to run once, then read `logs` and `summary` (e.g. `今日积分: 100`);
3. **`runs_list` + `run_get`** to compare against history;
4. **`flow_update_vars`** to update credentials (e.g. wbToken);
5. On failure: use **`run_get`** to read asserts / missing / errorType for root-cause analysis.

## 6. Security

- Prefer API Keys over passwords; Keys are stored only in the server's meta.json and never echoed in plaintext;
- Run the MCP process only locally / on the intranet; never write secrets to logs;
- All write operations go through REST; MCP itself is stateless.

## 7. Client configuration examples

### Claude Desktop (claude_desktop_config.json)
```json
{
  "mcpServers": {
    "checkq": {
      "command": "node",
      "args": ["/path/to/CheckQ/mcp/checkq-mcp.cjs"],
      "env": { "CHECKQ_URL": "http://checkq.local:18888", "CHECKQ_API_KEY": "your-key" }
    }
  }
}
```

### Cursor / OpenCode
Same as above; fill in command/args/env according to the respective client's MCP configuration format.

## 8. Additional tools

All 20 tools listed in this document are implemented. Possible future additions: `flow_clone`, `flow_export`, `template_export`, `batch_run`, etc. Any new tool must also update this section and the cross-check in `tools/project-audit.cjs`.
