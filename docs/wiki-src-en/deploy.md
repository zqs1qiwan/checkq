# Deployment and Backup

CheckQ is a single-container, zero-database application: the built frontend is baked into the image, and the server and panel run in the same container. All data consists of JSON files under `/data`.

## 1. Delivery Format

| Item | Fact |
|---|---|
| Image | `zqs1qiwan/checkq:0.6.6`, `latest` follows the latest stable release |
| Stack | Fastify 5 / React 18 / @xyflow/react / jexl / croner; Node 22 |
| Build | Multi-stage: build web on Node 22 Alpine → copy `web/dist` to `/app/public` |
| Runtime user | The image still runs as root |
| Health check | `GET /api/health` requires no auth, returns `{ok, version}`; Docker healthcheck every 30 seconds |

## 2. Ports

| Port | Purpose |
|---|---|
| Container `8888` | Default server port |
| Host `18888` → container `8888` | Local mapping in the development compose |
| Host `8888` → container `8888` | Direct mapping in the production compose |
| `5173` | Vite frontend dev server, `/api` proxied to 8888 |

## 3. Docker Startup

### Running the Image

```bash
docker pull zqs1qiwan/checkq:0.6.6
docker run -d --name checkq --restart unless-stopped \
  -p 18888:8888 \
  -v "$PWD/data:/data" \
  -e TZ=Asia/Shanghai \
  -e ADMIN_PASSWORD='change-me' \
  zqs1qiwan/checkq:0.6.6
```

Open `http://<server-ip>:18888`.

### Docker Compose (from source)

```bash
git clone https://github.com/zqs1qiwan/checkq.git
cd checkq
export ADMIN_PASSWORD='change-me'
docker compose up -d --build
```

The development compose exposes `18888:8888`; the production compose exposes `8888:8888`; both mount `./data:/data` and set `TZ=Asia/Shanghai`.

### Local Development

```bash
cd server && npm ci
DATA_DIR=../data ADMIN_PASSWORD='change-me' npm run dev
# open another terminal
cd web && npm ci && npm run dev
```

## 4. Environment Variables

| Name | Default | Required | Effect / boundary |
|---|---|---|---|
| `PORT` | `8888` | No | Server port |
| `DATA_DIR` | `/data` | No | Data directory |
| `ADMIN_PASSWORD` | Random 12 bytes on first run | No (strongly recommended) | Creates `admin` only when the database is first created; change the password later in Settings |
| `CHECKQ_SECRET` | Generates `data/.secret` on first run | No | Credential encryption key; do not change it once data exists |
| `CHECKQ_MAX_CONCURRENCY` | `4` | No | Concurrent task executions, 1–16 |
| `CHECKQ_RUN_TIMEOUT_MS` | `1800000` | No | Timeout per run, 60 seconds–24 hours |
| `CHECKQ_DEMO` | `1` | No | `0` disables the playground |
| `CHECKQ_TRUST_PROXY` | Not set | No | `1` trusts all XFF; `0` trusts none; or a CIDR list |
| `CAMOFOX_URL` | `http://checkq.local:9377` | No | Unified browser login address |
| `TZ` | `Asia/Shanghai` | No | Container timezone, affects cron and daily summaries |

There is no server-side environment variable that must be set or the app will not start. `CHECKQ_URL` is required by the MCP client process, not a server variable.

## 5. Data Directory

```text
/data
├── flows.json          Task definitions (nodes / edges / vars / log / notify)
├── runs.json           Run records (latest 500 per task)
├── templates.json      Templates
├── notifications.json  In-app notifications
├── channels.json       System notification channels (sensitive fields encrypted)
├── meta.json           Password hashes / API keys / AI keys / daily summaries
└── .secret             Credential encryption key (mode 600, must be backed up)
```

| Behavior | Fact |
|---|---|
| Write | Synchronous atomic replace: temp file + rename |
| Read | Fully loaded into memory at startup |
| Exit | Stop the scheduler first, then flush |
| Run retention | 500 per task |
| In-app notifications | 200 |
| Audit | 500 |

## 6. First Admin

| Scenario | Behavior |
|---|---|
| First start with `ADMIN_PASSWORD` set | Creates `admin` with that password |
| First start without it | Generates a random 12-byte password, printed once in the startup log |
| Password policy | ≥10 characters, at least two character classes, not in the weak-password list, no username |
| Forgotten password | Admin reset; or edit `meta.json` in the container and clear 2FA |

## 7. Reverse Proxy and HTTPS

The app listens only on HTTP. Public access or any untrusted network requires an HTTPS reverse proxy in front.

| Item | Notes |
|---|---|
| TLS termination | Nginx / Caddy / Traefik all work; add HSTS |
| Cookie `Secure` | The app does not set `Secure`; add it at the proxy layer |
| Real client IP | By default only localhost / private-range XFF is trusted; direct public connections are untrusted |
| Proxy trust | Explicitly set `CHECKQ_TRUST_PROXY=1` or a CIDR list |
| Docker NAT | The container's source IP is often the gateway address; for real IPs, have the proxy pass XFF or use host networking |

## 8. Backup and Restore

| Type | Contents | Notes |
|---|---|---|
| Sanitized backup | No plaintext credentials | Safe to share for troubleshooting |
| Full backup | Includes plaintext credentials | Store only in a trusted location |
| Cold backup | The entire `data/` directory | Must include `.secret`, otherwise encrypted fields cannot be decrypted |
| Restore | Import a backup file, or stop the container and replace `data/` | Schema changes across versions are handled by compatible reads |

**There is no automatic scheduled backup.** Use cron or host snapshots to copy `data/` regularly, and confirm the backup contains both the JSON files and `.secret`.

## 9. Upgrade and Rollback

```bash
# upgrade
docker pull zqs1qiwan/checkq:0.6.6
docker stop checkq && docker rm checkq
# re-run with the same -v / -e arguments, or docker compose up -d

# rollback
# 1. stop the container
# 2. start with the older image
# 3. if the old version cannot read the new data structure, restore the pre-upgrade data/ backup
```

Back up `data/` before upgrading. Sessions live in memory, so you must sign in again after a restart.

## 10. Operations Notes

| Item | Fact |
|---|---|
| Container user | Still root; switching to non-root requires migrating `/data` ownership |
| Sessions | All invalidated after restart |
| Automatic backup | None |
| Version migration | No version numbers / migration scripts; relies on compatible reads |
| Health check | `/api/health` requires no auth |
| Log rotation | No daily / size-based rotation |

## 11. Deployment Checklist

- [ ] Pin the image version; do not use `latest` in production
- [ ] Use a strong `ADMIN_PASSWORD` and enable 2FA after login
- [ ] Mount `data/` on persistent storage with mode 600
- [ ] Back up `.secret` together with the JSON files
- [ ] Put HTTPS + HSTS in front of public access
- [ ] Expose only necessary ports; do not open 8888 directly to the public
- [ ] Set `CHECKQ_TRUST_PROXY` to match the reverse proxy
- [ ] Check `/api/health` and disk space regularly
