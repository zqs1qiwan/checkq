# 日志与通知

日志回答「这次为什么失败」，通知回答「失败后谁来告诉我」。两者都能按任务单独配置。

## 1. 干净日志与调试日志

| 模式 | 行为 |
|---|---|
| 默认（干净） | 只显示 `日志` 节点 + 失败步骤；没有日志节点时自动退回全步骤 |
| `log-final` | 所有日志节点合并成一条「汇总」+ 失败步骤 |
| `record: all` | 每个节点一行 |
| `level: all` | 全部步骤完整记录 |
| `level: failure` | 只完整记录失败步骤 |
| `level: summary` | 只记标题 / 关键字 / 耗时 |
| 任务级调试 | 每次运行都记录请求 / 响应细节；日常保持关闭 |
| 单次级调试 | 「更多 → 调试运行」，只对当次生效 |
| 断点调试 | 从头执行到指定节点（含）即停 |

## 2. 日志配置字段

| 字段 | 取值 / 默认 | 说明 |
|---|---|---|
| `level` | `all`（默认）/ `failure` / `summary` | 细节多少 |
| `record` | `all` / `log`（默认）/ `log-final` | 显示哪些步骤 |
| `debug` | 开 / 关 | 记录每步请求 / 响应 |
| `include.reqHeaders` | 开（默认） | 请求头 |
| `include.reqBody` | 开（默认） | 请求体 |
| `include.resBody` | 开（默认） | 响应体 |
| `include.varsSnapshot` | 开（默认） | 运行后变量快照 |
| `resBodyLimit` | 2000 字符（默认，0–100000） | 响应体截断长度；0 = 不记录 |
| `keywords[]` | `{name, regex, from}` | 命中值进运行摘要 |

> `include` 只在 `level: all` 生效；`failure` / `summary` 会强制忽略内容开关。

## 3. 实时与连续日志

| 能力 | 入口 / 行为 |
|---|---|
| 实时流 | 运行任务时带 `stream:true`，SSE 推送 `start` / `log` / `done` |
| 编辑器日志抽屉 | 点「运行」自动打开，边跑边追加 |
| 连续日志流 | `GET /api/flows/:id/logs?limit=&before=`，默认 200 条（20–2000） |
| 分页 | 每页最多 60 条运行摘要；`hasMore` 时把 `nextBefore` 传回 `before` |
| 筛选 | 「全部」/「仅错误」/「加载更早」/「刷新最新」 |
| 导出 | 单次运行日志导出为 `.log`；单次 HTTP 运行可导出 `.har` |

## 4. 保留与脱敏

| 项 | 事实 |
|---|---|
| 运行记录 | 每个任务最近 500 条 |
| 站内通知 | 最多 200 条 |
| 审计 | 最多 500 条 |
| 响应体预览 | 默认 2000 字符，先脱敏再截断 |
| 时间轮转 | 没有按天 / 按大小的日志轮转；需要长期留存请自行归档 |
| 脱敏范围 | Cookie、Set-Cookie、Authorization、API Key、URL userinfo、敏感 query、JSON / 表单体、提取值、断言证据、关键字摘要 |

## 5. 失败诊断

失败运行会带 `run.diagnosis = {rule, cause, confidence, evidence[], actions[]}`。

| 规则 | 触发 | 置信度 |
|---|---|---|
| `missing-var` | 步骤记录了未定义变量 | high |
| `credential` | 401 / 403 + 跳转登录 / 凭据特征 | high |
| `risk-control` | 403 + 风控特征 | medium |
| `assert` | 断言失败 | high |
| `network` | 网络错误 / 超时 / DNS | high |
| `server-error` | 5xx | high |
| `client-error` | 其它 4xx | high |
| `engine` | 配置 / 引擎错误 | medium |
| `unknown` | 兜底 | low / medium |

可用动作：`show-response`、`edit-vars`、`edit-assert`、`copy-issue`。

## 6. 通知的三层

| 层 | 配置位置 | 渠道 |
|---|---|---|
| 流程内通知节点 | 节点参数面板 | Webhook / Telegram / Bark |
| 任务通知 | 编辑器「更多 → 通知渠道」 | 12 种 |
| 系统通知 / 每日汇总 | 设置 → 通知与推送 | 站内 + 11 种外部（最多 10 条） |

## 7. 12 种通知渠道

| 渠道 | 必需字段 | 投递方式 |
|---|---|---|
| 站内通知 | 无 | 写入站内铃铛 |
| Webhook | `url` | POST；合法 JSON 用 `application/json`，否则文本 |
| Bark | `url` | GET `{url}/{title}/{body}` |
| Telegram | `token` + `chat` | Bot API `sendMessage` |
| Server酱 | `key` | `sctapi.ftqq.com` |
| PushPlus | `token` | `pushplus.plus` |
| 钉钉 | `url`；可选 `secret` | Markdown；有 secret 时 HMAC-SHA256 加签 |
| 企业微信 | `url` | Markdown |
| 飞书 | `url`；可选 `secret` | 文本；有 secret 时加签 |
| Gotify | `url` + `token`；`priority` 1–10 | `{url}/message?token=` |
| ntfy | `topic`；`url` 默认 `https://ntfy.sh` | POST `{url}/{topic}` |
| 邮件 | `host` + `to`；端口 465 / 587 | 零依赖 SMTP；465 隐式 TLS，587 STARTTLS |

> 任务渠道没有保存时的服务端必填校验，缺字段会在发送时返回 `{type, ok:false, error}`。建议配置后立刻「测试发送」。

## 8. 任务通知配置

| 字段 | 行为 |
|---|---|
| `notify.onSuccess` | 成功时通知 |
| `notify.onFailure` | 失败时通知 |
| `notify.template` | 默认 `[CheckQ] {{flow.name}} {{status}}\n{{message}}`；支持 `{{duration}}`、`{{time}}` |
| `notify.channels[]` | 可添加多个渠道 |
| 触发条件 | 成功且开成功通知，或失败且开失败通知，且有渠道 |
| 不通知 | 取消的运行、恢复探测 |
| 结果 | `run.notify = {total, ok, failed[]}`；外部渠道全部失败时补站内告警 |

## 9. 系统通知与每日汇总

| 项 | 默认 / 规则 |
|---|---|
| 站内通知 | 始终启用，最多 200 条 |
| 外部渠道 | 最多 10 条 |
| 每日汇总 | 默认关；`time` 默认 08:00，`timezone` 默认 Asia/Shanghai |
| 统计窗口 | 服务器本地时间的昨日 00:00–23:59 |
| 空日 | `skipEmpty` 默认开，无运行则跳过 |
| 幂等 | 同一天只发一次；手动「立即发送」不写已发送日期 |
| 补发 | 启动 30 秒后检查，停机错过时补发一次 |

## 10. 降噪

- 成功 / 失败分开勾选，默认只关心失败。
- 每日汇总空日跳过，同一天不重复。
- 站内通知上限 200 条，超出丢最旧。
- 外部渠道全部失败 → 补一条站内通知，避免「通知静默失败」。
- 单渠道超时 15 秒；每渠道只发送一次，失败不自动重发。
- 没有按渠道的速率限制或冷却窗口；需要降频请在任务调度层加抖动或减少通知条件。

## 11. 排障顺序

1. 看运行状态：`success` / `failed` / `cancelled`，是否 `timedOut` / `interrupted`。
2. 看失败步骤的 `errorType` 与 `run.diagnosis`。
3. 看断言证据：期望值、实际值、响应片段。
4. 看 `run.attempts[]`：第几次失败、是否还在退避。
5. 通知没收到：先看 `run.notify.failed[]`，再「测试发送」验证渠道配置。
