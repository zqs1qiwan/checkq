# CheckQ Overview

CheckQ is a visual HTTP automation workflow engine: it turns repetitive requests such as check-ins, clock-ins, queries, monitoring, and reporting into editable, reusable flows that can be driven by external programs. Single-container Docker deployment, with data stored locally in `/data`.

- Build flows without code: HTTP, conditions, assignments, extraction, delays, notifications, scripts, loops — just drag and connect nodes.
- See what happens at runtime: scheduled execution, retries on failure, per-attempt records, clean logs, and failure diagnostics.
- Drive it from outside: REST API (OpenAPI 3.1) + MCP (22 tools) + scoped API keys.

## Core capabilities

| Capability | Description |
|---|---|
| Building-block flows | 10 node types: HTTP request, condition, assignment, extraction, delay, random delay, log, notification, script (JS sandbox), loop |
| Click-to-generate logic | After a run, click any value in the response → generate an "extract / assert / log / notify" node in one click |
| Import and go | Supports browser HAR, cURL, and JSON; assertions and extractions from QD templates map to native nodes |
| Independent scheduling | Per-task cron, time zone, and random jitter; overlapping runs are skipped automatically, and tasks of the same kind run serially |
| Failure handling | Task-level exponential-backoff retry (3 attempts by default), node-level retry, automatic disable after consecutive failures, optional auto-recovery probe |
| Clean logs | By default only "log nodes + failed steps" are shown; switch between full records, failure details, and summary levels |
| Notifications | In-app, Webhook, Bark, Telegram, ServerChan, PushPlus, DingTalk, WeCom, Feishu, Gotify, ntfy, and email — 12 channels in total |
| Templates | Save as a template, derive tasks from templates, template marketplace, bulk task creation from CSV |
| Security | Multi-user and roles, TOTP two-factor authentication, session management, scoped API keys, IP allowlists, AES-256-GCM credential encryption, auditing |
| External integration | REST API, MCP (stdio and HTTP), AI assistants turn a one-line request into an editable draft |

## What this site covers

- The framework itself: how to create tasks, schedule them, read logs, connect notifications, and deploy and back up.
- External interfaces: REST API, MCP, agent integration methods, and permission boundaries.
- The security model: accounts, keys, credential protection, and network exposure.

## What this site does not cover

- Specific check-in scripts, site rules, account information, or CAPTCHA bypass.
- Any availability guarantee for third-party sites.
- Specific content in the template marketplace (that has its own entry point).

## Where to go next

- [Quick start](quickstart.md): get your first task running in 3 steps.
- [Tasks and flows](tasks.md): nodes, variables, scheduling, retries, templates.
- [Logs and notifications](logs.md): run records, continuous logs, 12 notification channels.
- [Accounts and security](security.md): multi-user, 2FA, API keys, credential encryption.
- [Deployment and backup](deploy.md): Docker, data directory, backup and restore.
- [API and MCP](../API.md): interfaces for external programs and agents.
