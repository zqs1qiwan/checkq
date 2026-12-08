# 快速开始

从空容器到一个每天自动跑、失败会通知的任务，按下面的顺序走一遍即可。

## 1. 启动服务

### Docker Hub 镜像

```bash
docker pull zqs1qiwan/checkq:0.6.6
docker run -d --name checkq --restart unless-stopped \
  -p 18888:8888 \
  -v "$PWD/data:/data" \
  -e TZ=Asia/Shanghai \
  -e ADMIN_PASSWORD='换成你自己的强密码' \
  zqs1qiwan/checkq:0.6.6
```

打开 `http://<服务器IP>:18888`。`latest` 跟随最新稳定版；生产环境建议固定版本号，升级前先备份 `data/`。

### Docker Compose（源码构建）

```bash
git clone https://github.com/zqs1qiwan/checkq.git
cd checkq
export ADMIN_PASSWORD='换成你自己的强密码'
docker compose up -d --build
```

开发 compose 映射 `18888:8888`，生产 compose 映射 `8888:8888`。两者都挂载 `./data:/data`。

> 首次启动必须设置 `ADMIN_PASSWORD`。没设置时服务端会生成一个随机密码，只在启动日志打印一次。登录后立刻在「账号安全」里改掉。

## 2. 建第一个任务

1. 顶栏「+ 新建」→「空白流程」（或「快速组装」用一句话生成草稿）。
2. 从左侧「积木」拖入 `HTTP 请求`，再拖入 `日志`，把 `HTTP 请求 → 成功` 连到 `日志`。
3. 点 HTTP 节点，填 URL、方法、请求头、请求体；需要登录态时先填 Cookie。
4. 点「运行」，在日志抽屉里看状态码与响应。

```text
HTTP 请求（GET https://example.com/api/checkin）
  ├─ 成功 → 日志（签到成功）
  └─ 失败 → 日志（签到失败）
```

## 3. 让成功/失败可判断

只发请求不算完成，还要告诉 CheckQ 什么算成功。

| 方式 | 配置 | 例子 |
|---|---|---|
| 状态码断言 | HTTP 节点 → 断言 → 状态码等于 | `200` |
| 正则断言 | 响应体匹配 | `"code":\s*0` |
| 表达式断言 | `expr` + `expect` | `last.json.code` 等于 `0` |
| 提取变量 | 从 JSON / 正则 / 响应头取字段 | `{{last.json.data.token}}` |

断言全部通过才走 `success` 出口；任一失败走 `failed`。`failed` 出口没接线时，整次运行判失败。

## 4. 定调度与重试

1. 编辑器顶栏「调度」。
2. 填 cron，例如 `30 8 * * *` 表示每天 08:30。
3. 选时区（默认 `Asia/Shanghai`），按需设置随机抖动 0–30 分钟。
4. 勾「启用定时调度」。
5. 失败重试默认开启：最多 3 次、指数退避、首次等待 5 秒、最长 5 分钟、带随机抖动。

调度只在 `enabled && cron` 同时满足时生效。上一次运行没结束、正在退避或排队时，这一拍会跳过，不会并发堆叠。

## 5. 配通知

1. 编辑器「更多 → 通知渠道」。
2. 添加渠道：站内、Webhook、Bark、Telegram、Server酱、PushPlus、钉钉、企业微信、飞书、Gotify、ntfy、邮件。
3. 选择「成功时通知」/「失败时通知」。
4. 模板默认 `[CheckQ] {{flow.name}} {{status}}\n{{message}}`，可用 `{{duration}}`、`{{time}}`。
5. 点「测试发送」验证。

投递是并行的；单个渠道失败不会阻塞其它渠道，结果写入 `run.notify`，外部渠道全部失败时会补一条站内告警。

## 6. 变成模板（可选）

- 「更多 → 存为模板」把节点、连线、变量、日志、通知一起保存。
- 从模板创建任务时，通知渠道复制一份，之后各任务独立维护。
- 派生任务改了脚本内容会自动转成独立任务；只改变量值仍跟随模板。

## 7. 接外部 Agent（可选）

1. 设置 → 账号安全 → API Key → 新建。
2. 选择作用域：`read` / `run` / `write` / `secrets`。
3. 可限定任务范围（`flowIds` / `groups`）、IP 允许名单、回收日期。
4. MCP 接入：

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

外部 Agent 能建任务、改流程、运行、读日志、修断言；人只负责确认结果和开启调度。

## 8. 下一步

- 任务节点与变量：[任务与流程](tasks.md)
- 日志、诊断与通知：[日志与通知](logs.md)
- 账号、2FA、API Key：[账号与安全](security.md)
- 部署、备份、升级：[部署与备份](deploy.md)
