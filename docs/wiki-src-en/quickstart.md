# Quick start

Follow the steps below in order to go from an empty container to a task that runs automatically every day and notifies you on failure.

## 1. Start the service

### Docker Hub image

```bash
docker pull zqs1qiwan/checkq:0.6.6
docker run -d --name checkq --restart unless-stopped \
  -p 18888:8888 \
  -v "$PWD/data:/data" \
  -e TZ=Asia/Shanghai \
  -e ADMIN_PASSWORD='replace with your own strong password' \
  zqs1qiwan/checkq:0.6.6
```

Open `http://<server IP>:18888`. `latest` tracks the newest stable release; for production, pin a specific version and back up `data/` before upgrading.

### Docker Compose (build from source)

```bash
git clone https://github.com/zqs1qiwan/checkq.git
cd checkq
export ADMIN_PASSWORD='replace with your own strong password'
docker compose up -d --build
```

The development compose maps `18888:8888`, and the production compose maps `8888:8888`. Both mount `./data:/data`.

> `ADMIN_PASSWORD` must be set on first start. If it is not set, the server generates a random password and prints it only once in the startup log. Change it right after logging in under "Account Security".

## 2. Create your first task

1. Top bar "+ New" → "Blank flow" (or "Quick assemble" to generate a draft from a one-line description).
2. Drag `HTTP request` in from the "Blocks" panel on the left, then drag in `Log`, and connect `HTTP request → success` to `Log`.
3. Click the HTTP node and fill in the URL, method, headers, and body; if login state is needed, fill in the Cookie first.
4. Click "Run" and check the status code and response in the log drawer.

```text
HTTP request (GET https://example.com/api/checkin)
  ├─ success → Log (check-in succeeded)
  └─ failure → Log (check-in failed)
```

## 3. Make success and failure determinable

Sending a request alone is not enough; you also need to tell CheckQ what counts as success.

| Method | Configuration | Example |
|---|---|---|
| Status-code assertion | HTTP node → Assertion → Status code equals | `200` |
| Regex assertion | Response body matches | `"code":\s*0` |
| Expression assertion | `expr` + `expect` | `last.json.code` equals `0` |
| Extract variable | Take a field from JSON / regex / response headers | `{{last.json.data.token}}` |

Only when all assertions pass does the flow take the `success` outlet; any failure takes `failed`. If nothing is connected to the `failed` outlet, the whole run is marked as failed.

## 4. Set scheduling and retries

1. Click "Schedule" in the editor top bar.
2. Enter a cron expression, for example `30 8 * * *`, which means 08:30 every day.
3. Choose a time zone (default `Asia/Shanghai`), and set random jitter of 0–30 minutes if needed.
4. Check "Enable scheduled execution".
5. Retry on failure is enabled by default: up to 3 attempts, exponential backoff, first wait 5 seconds, maximum 5 minutes, with random jitter.

Scheduling takes effect only when `enabled && cron` are both satisfied. If the previous run has not finished, is in backoff, or is queued, this tick is skipped rather than stacking concurrent runs.

## 5. Configure notifications

1. Editor "More → Notification channels".
2. Add channels: in-app, Webhook, Bark, Telegram, ServerChan, PushPlus, DingTalk, WeCom, Feishu, Gotify, ntfy, email.
3. Select "Notify on success" / "Notify on failure".
4. The default template is `[CheckQ] {{flow.name}} {{status}}\n{{message}}`; `{{duration}}` and `{{time}}` are available.
5. Click "Test send" to verify.

Delivery is parallel; a failure in one channel does not block the others, results are written to `run.notify`, and if all external channels fail, an in-app alert is added.

## 6. Save as a template (optional)

- "More → Save as template" saves nodes, connections, variables, logs, and notifications together.
- When creating a task from a template, notification channels are copied, and each task maintains them independently afterwards.
- If a derived task changes its script content, it automatically becomes an independent task; changing only variable values still follows the template.

## 7. Connect an external agent (optional)

1. Settings → Account Security → API Key → New.
2. Choose scopes: `read` / `run` / `write` / `secrets`.
3. You can restrict the task scope (`flowIds` / `groups`), the IP allowlist, and an expiry date.
4. MCP setup:

```json
{
  "mcpServers": {
    "checkq": {
      "command": "node",
      "args": ["/path/to/checkq/mcp/checkq-mcp.cjs"],
      "env": { "CHECKQ_URL": "http://127.0.0.1:18888", "CHECKQ_API_KEY": "cq_..." }
    }
  }
}
```

External agents can create tasks, edit flows, run them, read logs, and fix assertions; humans only confirm the results and enable scheduling.

## 8. Next steps

- Task nodes and variables: [Tasks and flows](tasks.md)
- Logs, diagnostics, and notifications: [Logs and notifications](logs.md)
- Accounts, 2FA, API keys: [Accounts and security](security.md)
- Deployment, backup, upgrades: [Deployment and backup](deploy.md)
