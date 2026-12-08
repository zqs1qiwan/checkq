# 部署与备份

CheckQ 是单容器、零数据库应用：前端构建产物打进镜像，服务端与面板同一个容器。数据全部是 `/data` 下的 JSON 文件。

## 1. 交付形态

| 项 | 事实 |
|---|---|
| 镜像 | `zqs1qiwan/checkq:0.6.6`，`latest` 跟随最新稳定版 |
| 技术栈 | Fastify 5 / React 18 / @xyflow/react / jexl / croner；Node 22 |
| 构建 | 多阶段：Node 22 Alpine 构建 web → 复制 `web/dist` 到 `/app/public` |
| 运行用户 | 镜像仍以 root 运行 |
| 健康检查 | `GET /api/health` 免鉴权，返回 `{ok, version}`；Docker healthcheck 每 30 秒 |

## 2. 端口

| 端口 | 用途 |
|---|---|
| 容器 `8888` | 服务端默认端口 |
| 宿主 `18888` → 容器 `8888` | 开发 compose 的本地映射 |
| 宿主 `8888` → 容器 `8888` | 生产 compose 的直连口径 |
| `5173` | Vite 前端开发服务器，`/api` 代理到 8888 |

## 3. Docker 启动

### 镜像运行

```bash
docker pull zqs1qiwan/checkq:0.6.6
docker run -d --name checkq --restart unless-stopped \
  -p 18888:8888 \
  -v "$PWD/data:/data" \
  -e TZ=Asia/Shanghai \
  -e ADMIN_PASSWORD='换成你自己的强密码' \
  zqs1qiwan/checkq:0.6.6
```

打开 `http://<服务器IP>:18888`。

### Docker Compose（源码）

```bash
git clone https://github.com/zqs1qiwan/checkq.git
cd checkq
export ADMIN_PASSWORD='换成你自己的强密码'
docker compose up -d --build
```

开发 compose 暴露 `18888:8888`；生产 compose 暴露 `8888:8888`；两者都挂载 `./data:/data`、设置 `TZ=Asia/Shanghai`。

### 本地开发

```bash
cd server && npm ci
DATA_DIR=../data ADMIN_PASSWORD='change-me' npm run dev
# 另开终端
cd web && npm ci && npm run dev
```

## 4. 环境变量

| 名称 | 默认 | 必填 | 作用 / 边界 |
|---|---|---|---|
| `PORT` | `8888` | 否 | 服务端口 |
| `DATA_DIR` | `/data` | 否 | 数据目录 |
| `ADMIN_PASSWORD` | 首次随机 12 字节 | 否（强烈建议） | 仅首次建库时创建 `admin`；之后在设置页改密 |
| `CHECKQ_SECRET` | 首次生成 `data/.secret` | 否 | 凭据加密密钥；已有数据不要更换 |
| `CHECKQ_MAX_CONCURRENCY` | `4` | 否 | 同时执行任务数，1–16 |
| `CHECKQ_RUN_TIMEOUT_MS` | `1800000` | 否 | 单次运行超时，60 秒–24 小时 |
| `CHECKQ_DEMO` | `1` | 否 | `0` 关闭演练场 |
| `CHECKQ_TRUST_PROXY` | 未设置 | 否 | `1` 信任全部 XFF；`0` 不信任；或 CIDR 列表 |
| `CAMOFOX_URL` | `http://checkq.local:9377` | 否 | 统一浏览器登录地址 |
| `TZ` | `Asia/Shanghai` | 否 | 容器时区，影响 cron 与每日汇总 |

服务端没有「必须设置否则不启动」的环境变量。`CHECKQ_URL` 是 MCP 客户端进程的必填项，不是服务端变量。

## 5. 数据目录

```text
/data
├── flows.json          任务定义（nodes / edges / vars / log / notify）
├── runs.json           运行记录（每任务最近 500 条）
├── templates.json      模板
├── notifications.json  站内通知
├── channels.json       系统通知渠道（敏感字段加密）
├── meta.json           密码 hash / API Key / AI Key / 每日汇总
└── .secret             凭据加密密钥（600，必须一起备份）
```

| 行为 | 事实 |
|---|---|
| 写入 | 同步原子替换：临时文件 + rename |
| 读取 | 启动时全量载入内存 |
| 退出 | 先停调度器，再 flush |
| 运行保留 | 每任务 500 条 |
| 站内通知 | 200 条 |
| 审计 | 500 条 |

## 6. 首次管理员

| 场景 | 行为 |
|---|---|
| 首次启动且设置 `ADMIN_PASSWORD` | 创建 `admin`，密码用该值 |
| 首次启动未设置 | 生成随机 12 字节密码，启动日志打印一次 |
| 密码策略 | ≥10 位、至少两类字符、不在弱口令表、不含用户名 |
| 忘记密码 | 管理员重置；或容器内改 `meta.json` 并清空 2FA |

## 7. 反向代理与 HTTPS

应用只监听 HTTP。公网 / 跨不可信网络必须前置 HTTPS 反代。

| 事项 | 说明 |
|---|---|
| TLS 终止 | Nginx / Caddy / Traefik 均可；补 HSTS |
| Cookie `Secure` | 应用没有设置 `Secure`，需在反代层补 |
| 真实客户端 IP | 默认只信任本机 / 私有网段的 XFF；公网直连不信任 |
| 反代信任 | 显式设 `CHECKQ_TRUST_PROXY=1` 或 CIDR 列表 |
| Docker NAT | 容器来源 IP 常是网关地址；需要真实 IP 时让反代带 XFF 或用 host 网络 |

## 8. 备份与恢复

| 类型 | 内容 | 注意 |
|---|---|---|
| 脱敏备份 | 不含明文凭据 | 可分享给他人排障 |
| 完整备份 | 含明文凭据 | 只放在可信位置 |
| 冷备 | 整个 `data/` 目录 | 必须包含 `.secret`，否则加密字段无法解密 |
| 恢复 | 导入备份文件，或停容器后替换 `data/` | 版本结构变更靠兼容读取 |

**没有自动定时备份。** 建议用 cron / 宿主机快照定期复制 `data/`，并确认备份里同时有 JSON 与 `.secret`。

## 9. 升级与回滚

```bash
# 升级
docker pull zqs1qiwan/checkq:0.6.6
docker stop checkq && docker rm checkq
# 用同样的 -v / -e 参数重新 run，或 docker compose up -d

# 回滚
# 1. 停容器
# 2. 用旧版本镜像启动
# 3. 如果旧版本不兼容新数据结构，恢复升级前的 data/ 备份
```

升级前先备份 `data/`。会话存内存，重启后需要重新登录。

## 10. 运维注意

| 事项 | 事实 |
|---|---|
| 容器用户 | 仍为 root；切非 root 需迁移 `/data` 属主 |
| 会话 | 重启后全部失效 |
| 自动备份 | 无 |
| 迁移版本 | 无版本号 / 迁移脚本，靠兼容读取 |
| 健康检查 | `/api/health` 免鉴权 |
| 日志轮转 | 无按天 / 按大小轮转 |

## 11. 部署检查清单

- [ ] 固定镜像版本，不用 `latest` 上生产
- [ ] `ADMIN_PASSWORD` 用强密码，登录后开 2FA
- [ ] `data/` 挂载到持久盘，权限 600
- [ ] `.secret` 与 JSON 一起备份
- [ ] 公网访问前置 HTTPS + HSTS
- [ ] 只暴露必要端口；不把 8888 直接开到公网
- [ ] 设置 `CHECKQ_TRUST_PROXY` 与反代一致
- [ ] 定期检查 `/api/health` 与磁盘空间
