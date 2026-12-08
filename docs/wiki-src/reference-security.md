# CheckQ 安全说明（v0.6.6）

> 覆盖：账号体系、密码存储、TOTP 两步验证、会话、权限，以及运维手册。


## 0. 报告安全问题

请使用 GitHub Security Advisories 私密报告：<https://github.com/zqs1qiwan/checkq/security/advisories/new>。不要在公开 Issue 中粘贴真实凭据或可直接利用的复现细节；报告请附版本、部署方式、复现步骤与影响范围。

## 1. 账号体系

| 项 | 说明 |
|---|---|
| 账号 | 多用户，存 `meta.json` 的 `users[]`；每账号含用户名 / 显示名 / 角色 / 密码哈希 / 2FA / 恢复码 / 失败计数 / 最后登录 |
| 角色 | `admin`（全部，含用户管理）/ `operator`（不能管账号与用户）/ `viewer`（**只读**，任何写操作 403） |
| 登录 | 用户名 + 密码；启用了 2FA 的账号再要 6 位动态码或一次性恢复码 |
| 兼容 | 只传密码也能登录（唯一账号时自动匹配）；旧版 `meta.passwordHash` 在启动时**自动迁移**为 `admin` 用户 |
| 首次启动 | 无任何账号时进入「创建管理员」：用户名 + 强密码（≥10 位、两类字符、不在弱口令表、不含用户名） |

## 2. 密码存储

- 算法：**scrypt**（N=16384, r=8, p=1, 32 字节输出），每账号 **16 字节随机盐**，存储格式 `salt:hash`（hex）；
- 比较：`crypto.timingSafeEqual` 常量时间；**用户不存在时也会执行一次等价 scrypt**，避免用响应时间枚举用户名；
- **明文密码永不落盘**：旧版的 `meta.plainHint` 已删除；初始密码只在启动日志里打印一次，也不写入 `meta.firstRunPassword`；
- 改密后：其它设备的会话立即失效；新密码不能与当前密码相同；
- 生产实测：`meta.json` 内 `root has passwordHash: false | plainHint: false`，`passwordHash 格式: scrypt salt:hash ✓`，`明文密码出现在 meta: false`。

## 3. 两步验证（TOTP，RFC 6238）

- 参数：HMAC-SHA1 / 30 秒 / 6 位，兼容 Google Authenticator、Authy、Aegis、1Password 等；
- 实现：`server/src/totp.js`（零依赖，含 base32 编解码与 `otpauth://` URI 生成）；
- 绑定流程：**账号密码 → 生成密钥（此时未启用）→ 验证器录入 → 输入 6 位码确认 → 启用**；
- 恢复码：启用时生成 10 个一次性码，**明文只显示一次**，服务端只存 sha256 摘要，用后即废；
- 关闭 / 重置恢复码：都需要「账号密码 + 当前动态码」；
- 管理员可在「用户管理」重置他人 2FA（用户丢失验证器时用），该动作进审计。

## 4. 会话与鉴权

| 项 | 说明 |
|---|---|
| 会话 Cookie | `qsid`，**httpOnly + SameSite=Strict**，7 天绝对有效期 + 24 小时空闲失效 |
| 服务端存储 | 按用户记录（创建时间 / 最近活跃 / IP / UA），可列出、可吊销、可「退出所有设备」 |
| 停用 / 删号 / 改密 / 重置 2FA | 立即吊销该用户所有会话 |
| API Key | 多把、可命名；**服务端只存 sha256 摘要**，明文只在创建时返回一次；可单独吊销；带 `x-api-key` 头访问。作用域为 `read/run/write/secrets`，可绑定任务（`flowIds`）或分组（`groups`）；旧 Key 未声明作用域时默认 `read/run/write`，不包含读取明文凭据的 `secrets`。旧版单条 `meta.apiKey` 已改为密文落盘 |
| 登录限流 | 按 IP：10 分钟内 5 次失败即 429；按账号：连续 8 次失败锁定 15 分钟 |

## 5. 权限矩阵

| 能力 | admin | operator | viewer | API Key |
|---|---|---|---|---|
| 查看任务 / 运行记录 / 统计 | ✅ | ✅ | ✅ | ✅ |
| 增删改任务、运行、导入导出 | ✅ | ✅ | ❌ | ✅ |
| 通知渠道 / 模板 / 批量操作 | ✅ | ✅ | ❌ | ✅ |
| 系统设置（AI、提示级别、每日汇总推送） | ✅ | ✅ | ❌ | ✅ |
| 账号安全（自己的密码 / 2FA / 会话） | ✅ | ✅ | ❌ | ❌ |
| 用户管理（建号 / 角色 / 停用 / 重置密码与 2FA / 删除） | ✅ | ❌ | ❌ | ❌ |
| 审计日志 | ✅ | ❌ | ❌ | ❌ |

## 6. Web 安全加固

- **响应头**（每个响应）：`X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、`Referrer-Policy: same-origin`、`Permissions-Policy`、`Cross-Origin-Opener-Policy: same-origin`、CSP（`default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'`）；
- **CSRF**：写操作（POST/PUT/DELETE）校验 `Origin` 必须同源，跨站一律 403（浏览器表单/图片攻击不带同源 Origin）；会话 Cookie 同时 `SameSite=Strict`；
- **CSP 与内联样式**：组件里存在少量内联 `style`，因此 `style-src` 保留 `'unsafe-inline'`；`script-src` 严格 `'self'`（无内联脚本、无第三方 CDN）；
- **注入面**：HTTP 节点的 URL/头/体为用户自有配置，属于「用户对自己目标的主动请求」，不属于服务端注入；引擎内不使用 `eval` 渲染模板（表达式走白名单函数 + jexl 沙箱，1s 超时）；
- **敏感信息脱敏**：运行日志在写盘和 SSE 推送前统一脱敏（`server/src/redact.js`）：Cookie / Set-Cookie / Authorization / API Key 等请求与响应头、URL userinfo 与敏感 query、JSON/表单请求体和响应体、动态提取值、断言证据与关键字摘要；执行内部变量保持原值，避免破坏提取链。执行器跟踪请求和响应头、JSON 与表单中的敏感字段，以及 URL 认证信息、敏感查询参数和会话 Cookie。已识别的值及其常见 URL 百分号编码和表单编码形式，在响应普通字段、URL 路径与片段、后续日志和变量快照中也会脱敏。响应体和变量步骤的日志预览都先脱敏再截断。响应体预览长度由 `resBodyLimit` 控制。
- **登录用户名**：`username`、`login_user`、`accountUser` 等明确命名的业务登录字段按敏感值处理。任务变量加密落盘，受限回包和默认导出会遮蔽这些值，JSON 和表单的同名字段也会脱敏。旧变量在存储重写时加密。
- **通知正文脱敏**：通知节点发送前遮蔽运行中识别的凭据，任务通知模板也会遮蔽任务变量里的已识别凭据。渠道的认证参数继续用于投递。HTTP 通知供应商失败时保留 HTTP 状态和可识别的数字错误码。SMTP 失败时保留操作阶段和状态码。上游错误原文不进入运行日志、API 回包或服务端控制台。HTTP 通知渠道收到重定向时停止投递并提示配置最终地址，响应中的跳转目标和正文不会写入诊断信息。


### 6.1 执行隔离与资源上限（0.6.4）

| 项 | 约束 |
|---|---|
| `script` 节点 | 独立子进程执行，不接触服务端主进程：64MB 内存、1 秒执行、64KB 脚本、256KB 结果；上下文用 `Object.create(null)` 构造，禁用 `eval` / `Function` / `wasm`，只传入 JSON 快照 |
| HTTP 响应体 | 默认 2MB 上限（节点 `maxRespBytes` 可设 64KB–8MB）；fetch 流式读取、curl `--max-filesize`，超限立即中断并明确报错 |
| 整体运行 | 默认 30 分钟超时（`CHECKQ_RUN_TIMEOUT_MS`，60 秒–24 小时）；取消会中断 fetch/curl、delay、节点重试与任务级退避 |
| API Key 读凭据 | 只有带 `secrets` 作用域才返回明文；其余 Key 读任务/模板时返回脱敏副本（节点内联 Cookie/Authorization 也在内） |

### 6.2 IP 访问控制（v0.4.3）

| 能力 | 说明 |
|---|---|
| Key 级 **IP 允许名单** | 每把 API Key 可设来源 IP / CIDR 列表（空=不限）；名单外 → 403「IP 不在该 API Key 的允许名单内」 |
| 全局 **IP 黑名单** | 设置 → 账号安全 →「访问控制」；被拉黑的 IP **登录与 API Key 同时被拦**（403） |
| 实现 | `server/src/iprange.js`：IPv4/IPv6 + CIDR 解析匹配，IPv4-mapped IPv6 归一，非法条目忽略 |
| 来源 IP 判定 | 默认：连接来源是本机/私有网段（含 Docker 网关、局域网反代）时，读取 `X-Forwarded-For` 第一个地址；公网直连不信任该头。需要显式信任时可设 `CHECKQ_TRUST_PROXY=1`、`=0` 或 CIDR 列表；实现见 `iprange.js` / `api.js clientIp` |

## 8. 与 qinglong / qiandao 的做法对照（2026-11 调研）

> 调研对象：`whyour/qinglong`（develop 分支 `back/api/user.ts`、`back/services/user.ts`、`back/shared/password.ts`、`src/pages/setting/security.tsx`）与 `binux/qiandao`（`web/handlers/login.py`、`libs/mcrypto.py`）。

### 8.1 qinglong（青龙）

| 能力 | qinglong 做法 | CheckQ 做法 |
|---|---|---|
| 账号模型 | **单账号**：用户名密码存在系统配置里（`authConfig`） | **多用户 + 角色**（admin/operator/viewer），存在 `meta.users[]` |
| 改用户名密码 | 设置 → 安全设置 →「修改用户名密码」表单（用户名 + 新密码，**不校验旧密码**），保存后清空 token 强制重新登录 | 设置 → 账号安全 →「修改用户名 / 显示名」（改用户名**需当前密码**）+「修改密码」（需旧密码）；改用户名后吊销全部会话强制重新登录 |
| 密码哈希 | scrypt，格式 `scrypt$salt$hash`，64 字节输出（`shared/password.ts`） | scrypt N=16384 + 16 字节盐，`salt:hash`，32 字节输出（`server/src/auth.js`） |
| 两步验证 | `/user/two-factor/init` 返回 `{secret, url}`，前端显示 **QR Code** + 密钥，三步向导（装 App → 扫码 → 输 6 位码）；启用/禁用 | `/api/system/2fa/enroll` 返回 `{secret, uri}` + 一次性恢复码；**不显示二维码**（避免把密钥交给第三方二维码服务），提供 `otpauth://` 链接与 Base32 密钥，可被 Aegis/Authy 手动粘贴导入 |
| 2FA 登录 | 两步式：先登录返回 420，再调 `/user/two-factor/login` 带 code；用 `lastTwoFactorStep` 防同一 30 秒窗口重放 | 单次登录请求里带 `code`；恢复码一次性消费；窗口 ±30s 校验 |
| 登录限流 | `LoginThrottle`：失败次数 + 退避秒数，返回 410 + 等待时间 | IP 5 次/10 分钟 + 账号 8 次锁定 15 分钟，返回 429 |
| 登录日志 | 独立页面「登录日志」（时间/IP/归属地/平台/成败） | 审计日志（含 login.ok / login.fail），管理员可看 |
| IP 黑名单 | `GET/PUT/DELETE /user/ip-blacklist` | 未做（局域网单用户场景，暂不需要） |
| 通知 | 登录成功/失败也会推送到通知渠道 | 任务成功/失败推送；**登录事件尚未推送**（可作为下一步） |
| 头像 | 支持上传裁剪 | 未做（不影响安全） |

### 8.2 qiandao（签到）

| 能力 | qiandao 做法 | CheckQ 做法 |
|---|---|---|
| 账号标识 | **邮箱**（注册 + 邮箱验证链接，30 天有效） | 用户名（3-32 位）；无邮件服务，故不做邮箱验证 |
| 找回密码 | 邮件发重置链接（1 小时有效，带加密签名 + mtime 校验） | 无邮件服务 → **当前密码确认**；或管理员在「用户管理」重置；或容器内命令重置（见 §9） |
| 密码哈希 | PBKDF2 + 16 字节随机盐，输出 32 字节 | scrypt（更强、更抗 GPU），盐 16 字节，输出 32 字节 |
| Cookie | httponly，https 下加 secure | httponly + SameSite=Strict，https 需在反代层加 secure |
| 失败处理 | 登录失败计数 `evil(+5)`，有次数限制 | IP + 账号双层限流/锁定 |
| 角色 | user 表有 role 字段 | admin / operator / viewer，viewer 写操作直接 403 |

### 8.3 结论与取舍

- **我们比两者多**：多用户 + 角色、只读账号、审计日志、会话可吊销、CSRF/安全头、API Key 只存摘要、一次性恢复码；
- **我们少（有意为之）**：邮箱验证/找回（无邮件服务）、二维码（避免密钥外泄）、IP 黑名单、头像；
- **已按 qinglong 的交互补齐**：可自助修改用户名（原本只有改密码），改用户名后强制重新登录；
- **可借鉴的后续项**：登录成功/失败也走通知渠道（qinglong 有）、API Key 分平台（qinglong 按平台分组 token）。

## 9. 修改用户名 / 密码怎么做（面板操作）

| 想做什么 | 面板路径 | 说明 |
|---|---|---|
| 改用户名 | 设置 → 账号安全 → 「修改用户名 / 显示名」 | 填新用户名 + 当前密码 → 保存；**所有设备立即登出**，需用新用户名重新登录 |
| 改显示名 | 同上 | 只影响面板展示，可随时改，不需密码 |
| 改密码 | 设置 → 账号安全 → 「修改密码」 | 需当前密码 + 新密码（≥10 位、两类字符）；其它设备会话立即失效 |
| 开启两步验证 | 设置 → 账号安全 → 「两步验证」→ 开始绑定 | 复制密钥或 `otpauth://` 链接到验证器 App → 输入 6 位码 → 保存恢复码 |
| 忘了两步验证码 | 恢复码登录；或管理员在 设置 → 用户管理 → 重置2FA | 管理员重置后该用户需重新绑定 |
| 忘了密码（仍已登录） | 设置 → 账号安全 → 修改密码 | — |
| 忘了密码（已登出） | 管理员重置；或用容器命令重置（见 §9） | 局域网部署无公网找回通道 |

API 对照：

| 需求 | 方法 | 路径 | 请求体 |
|---|---|---|---|
| 改用户名/显示名 | PUT | `/api/system/account` | `{ username?, displayName?, currentPassword? }` |
| 改密码 | POST | `/api/system/password` | `{ oldPassword, newPassword }` |
| 当前身份 | GET | `/api/me` | — |
| 开启 2FA | POST | `/api/system/2fa/enroll` → `/api/system/2fa/confirm` | `{ password }` → `{ code }` |
| 关闭 2FA | POST | `/api/system/2fa/disable` | `{ password, code }` |


## 11. 运维手册

```powershell
# 忘记密码 / 忘记 2FA（容器内直接重置管理员密码）
ssh root@checkq.local 'docker exec checkq node -e "
  const fs=require(\"fs\"); const p=\"/data/meta.json\";
  const m=JSON.parse(fs.readFileSync(p,\"utf8\"));
  const {hashPwd}=require(\"/app/src/auth.js\");
  const u=m.users.find(x=>x.username===\"admin\");
  u.passwordHash=hashPwd(\"NewStrongPassword#2026\");
  u.totp=null; u.recoveryCodes=[]; u.failedLogins=0; u.lockedUntil=null;
  fs.writeFileSync(p, JSON.stringify(m));
  console.log(\"admin password reset; 2fa cleared\");
" && docker restart checkq'
```

其它常见操作：

- **改自己的密码**：设置 → 账号安全 → 修改密码（需旧密码，改后其它设备失效）；
- **给同事建号**：设置 → 用户管理 → 新建账号（选角色 operator/viewer）；
- **同事离职**：用户管理 → 停用（会话立即失效）；
- **绑定 2FA**：设置 → 账号安全 → 两步验证 → 开始绑定（保存密钥与恢复码）；
- **加 API Key 给外部脚本**：设置 → API Key → 生成（明文只显示一次）。

### 12.4 建议的后续动作（可选）

| 建议 | 价值 | 成本 |
|---|---|---|
| 独立「凭据中心」：把 cookie/token 抽成全局凭据库，流程只引用凭据名 | 多任务共用一份 cookie、轮换一处生效 | 中（需改引擎变量解析 + 面板） |
| 凭据轮换提醒（按创建时间提示"该换 cookie 了"） | 减少签到突然失败 | 小 |
| 登录成功/失败也走通知渠道（qinglong 的做法） | 安全可观测 | 小 |
| 加密范围扩到 `runs.json` 里的响应体 | 全链路静态加密 | 中（大文件加密开销 + 检索变难） |
| 密钥托管到系统 keyring / KMS | 密钥与数据分离 | 高（部署形态相关） |


