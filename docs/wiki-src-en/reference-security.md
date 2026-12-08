# CheckQ Security Notes (v0.6.6)

> Covers: account system, password storage, TOTP two-factor authentication, sessions, permissions, known risks and self-audit results, and an operations manual.

> **2026-11-18 audit supplement**: `0.6.3` fixed log/default-backup redaction and the source-IP trust boundary (T02/T03/T04); `0.6.4` further added `script` subprocess isolation (T01), API Key task scope and `secrets` scope (T05), HTTP response body byte limit (T09), run cancellation/overall timeout/in-flight persistence (T12), and save failures blocking runs plus version conflicts (T15). See [§7 Self-audit: issues found and fixed](#7-self-audit-issues-found-and-fixed) below and the 0.6.4 entry in the [Changelog](../CHANGELOG.md).

## 0. Reporting a security issue

Please report privately via GitHub Security Advisories: <https://github.com/zqs1qiwan/checkq/security/advisories/new>. Do not paste real credentials or directly exploitable reproduction details in public Issues; include the version, deployment method, reproduction steps, and impact scope in your report.

## 1. Account system

| Item | Description |
|---|---|
| Accounts | Multi-user, stored in `meta.json` under `users[]`; each account contains username / display name / role / password hash / 2FA / recovery codes / failure count / last login |
| Roles | `admin` (everything, including user management) / `operator` (cannot manage accounts or users) / `viewer` (**read-only**, any write operation returns 403) |
| Login | Username + password; accounts with 2FA enabled also need a 6-digit dynamic code or a one-time recovery code |
| Compatibility | Password-only login still works (auto-matches when there is a single account); legacy `meta.passwordHash` is **automatically migrated** to an `admin` user at startup |
| First launch | With no accounts, it enters "Create administrator": username + strong password (≥10 characters, two character classes, not in the weak-password list, does not contain the username) |

## 2. Password storage

- Algorithm: **scrypt** (N=16384, r=8, p=1, 32-byte output), **16-byte random salt** per account, stored as `salt:hash` (hex);
- Comparison: constant-time via `crypto.timingSafeEqual`; **an equivalent scrypt is still run when the user does not exist**, to prevent username enumeration by response timing;
- **Plaintext passwords are never written to disk**: legacy `meta.plainHint` has been removed; the initial password is printed once in the startup log and is not written to `meta.firstRunPassword`;
- After a password change: sessions on other devices are immediately invalidated; the new password cannot be the same as the current one;
- Production verification: in `meta.json`, `root has passwordHash: false | plainHint: false`, `passwordHash format: scrypt salt:hash ✓`, `plaintext password present in meta: false`.

## 3. Two-factor authentication (TOTP, RFC 6238)

- Parameters: HMAC-SHA1 / 30 seconds / 6 digits; compatible with Google Authenticator, Authy, Aegis, 1Password, etc.;
- Implementation: `server/src/totp.js` (zero dependencies, includes base32 encode/decode and `otpauth://` URI generation);
- Enrollment flow: **account password → generate secret (not yet enabled) → enter in authenticator → confirm with a 6-digit code → enable**;
- Recovery codes: 10 one-time codes generated on enrollment, **plaintext shown only once**, server stores only sha256 digests, each invalidated after use;
- Disabling / resetting recovery codes: both require "account password + current dynamic code";
- Administrators can reset another user's 2FA in "User Management" (for a lost authenticator); the action is audited.

## 4. Sessions and authentication

| Item | Description |
|---|---|
| Session cookie | `qsid`, **httpOnly + SameSite=Strict**, 7-day absolute lifetime + 24-hour idle expiry |
| Server-side storage | Per-user records (creation time / last activity / IP / UA); can be listed, revoked, or "sign out all devices" |
| Disable / delete user / password change / 2FA reset | Immediately revokes all sessions of that user |
| API Key | Multiple named keys; **server stores only sha256 digests**, plaintext returned once at creation; individually revocable; accessed via the `x-api-key` header. Scopes are `read/run/write/secrets`, with optional task binding (`flowIds`) or groups (`groups`); legacy keys without declared scopes default to `read/run/write`, excluding `secrets` for reading plaintext credentials. Legacy single `meta.apiKey` is now stored encrypted |
| Login rate limiting | By IP: 5 failures in 10 minutes → 429; by account: 8 consecutive failures → 15-minute lockout |

## 5. Permission matrix

| Capability | admin | operator | viewer | API Key |
|---|---|---|---|---|
| View tasks / run history / statistics | ✅ | ✅ | ✅ | ✅ |
| Create, edit, delete tasks, run, import/export | ✅ | ✅ | ❌ | ✅ |
| Notification channels / templates / bulk actions | ✅ | ✅ | ❌ | ✅ |
| System settings (AI, hint level, daily summary push) | ✅ | ✅ | ❌ | ✅ |
| Account security (own password / 2FA / sessions) | ✅ | ✅ | ❌ | ❌ |
| User management (create accounts / roles / disable / reset password & 2FA / delete) | ✅ | ❌ | ❌ | ❌ |
| Audit log | ✅ | ❌ | ❌ | ❌ |

## 6. Web security hardening

- **Response headers** (every response): `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`, `Permissions-Policy`, `Cross-Origin-Opener-Policy: same-origin`, CSP (`default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; frame-ancestors 'none'; base-uri 'none'; form-action 'self'`);
- **CSRF**: write operations (POST/PUT/DELETE) require a same-origin `Origin` header; cross-site requests always return 403 (browser form/image attacks lack a same-origin Origin); the session cookie also uses `SameSite=Strict`;
- **CSP and inline styles**: a few components contain inline `style`, so `style-src` retains `'unsafe-inline'`; `script-src` is strictly `'self'` (no inline scripts, no third-party CDNs);
- **Injection surface**: HTTP node URLs/headers/bodies are user-owned configuration — "the user's own active request to their own target", not server-side injection; the engine does not use `eval` to render templates (expressions go through whitelisted functions + a jexl sandbox with a 1s timeout);
- **Sensitive information redaction**: run logs are redacted before being written to disk and before SSE push (`server/src/redact.js`): Cookie / Set-Cookie / Authorization / API Key and other request and response headers, URL userinfo and sensitive query, JSON/form request and response bodies, dynamically extracted values, assertion evidence and keyword summaries. Internal execution variables keep their original values to avoid breaking extraction chains. The executor tracks request and response headers, sensitive fields in JSON and forms, URL credentials, sensitive query parameters, and session cookies. Identified values and their common URL percent-encoded and form-encoded forms are also redacted in ordinary response fields, URL paths and fragments, later logs, and variable snapshots. Response bodies and variable-step log previews are redacted before truncation. The response body preview length is controlled by `resBodyLimit`.
- **Login usernames**: explicitly named business login fields such as `username`, `login_user`, `accountUser` are treated as sensitive values. Task variables are encrypted on disk; restricted responses and default exports mask these values, and same-named fields in JSON and forms are redacted as well. Legacy variables are encrypted on the next storage rewrite.
- **Notification body redaction**: notification nodes mask identified credentials from the run before sending, and task notification templates mask identified credentials in task variables. Channel authentication parameters continue to be used for delivery. HTTP notification provider failures retain the HTTP status and identifiable numeric error codes. SMTP failures retain the operation phase and status code. Raw upstream error text does not enter run logs, API responses, or the server console. When an HTTP notification channel receives a redirect it stops delivery and prompts you to configure the final address; the redirect target and body from the response are not written into diagnostics.

### 6.1 Execution isolation and resource limits (0.6.4)

| Item | Constraint |
|---|---|
| `script` node | Runs in a separate child process, never touching the server main process: 64MB memory, 1 second execution, 64KB script, 256KB result; context built with `Object.create(null)`, `eval` / `Function` / `wasm` disabled, only a JSON snapshot passed in |
| HTTP response body | 2MB default limit (node `maxRespBytes` can set 64KB–8MB); fetch streams the read, curl uses `--max-filesize`, and over-limit responses are aborted immediately with a clear error |
| Overall run | 30-minute default timeout (`CHECKQ_RUN_TIMEOUT_MS`, 60 seconds–24 hours); cancellation interrupts fetch/curl, delay, node retries, and task-level backoff |
| API Key reading credentials | Plaintext is returned only with the `secrets` scope; other Keys get a redacted copy when reading tasks/templates (including inline Cookie/Authorization in nodes) |

### 6.2 IP access control (v0.4.3)

| Capability | Description |
|---|---|
| Key-level **IP allowlist** | Each API Key can set a source IP / CIDR list (empty = unrestricted); off-list → 403 "IP is not in this API Key's allowlist" |
| Global **IP blocklist** | Settings → Account Security → "Access Control"; a blocked IP is denied **both login and API Key access** (403) |
| Implementation | `server/src/iprange.js`: IPv4/IPv6 + CIDR parsing and matching, IPv4-mapped IPv6 normalization, invalid entries ignored |
| Source IP determination | By default, when the connection origin is local/private (including the Docker gateway and LAN reverse proxies), the first `X-Forwarded-For` address is used; public direct connections do not trust that header. To explicitly trust a proxy, set `CHECKQ_TRUST_PROXY=1`, `=0`, or a CIDR list; see `iprange.js` / `api.js clientIp` |

## 7. Self-audit: issues found and fixed

| # | Issue | Severity | Fix |
|---|---|---|---|
| 1 | `meta.plainHint` stored the initial password in plaintext | High | Removed; initial password printed only once in the startup log |
| 2 | Single shared password (no identity, no individual revocation) | High | Upgraded to multi-user + roles + session revocation |
| 3 | Password change did not clear sessions | High | Changed to "other devices immediately invalidated after a password change" |
| 4 | `POST /api/logout` cleared **all** users' sessions | Medium | Now logs out only the current session; a separate "sign out all devices" action was added |
| 5 | API Key stored in plaintext | Medium | Now stores only a sha256 digest plus a prefix display |
| 6 | No 2FA | Medium | TOTP + recovery codes implemented |
| 7 | No security headers / no CSRF protection | Medium | Added CSP/XFO/nosniff + same-origin Origin validation |
| 8 | Username enumeration (different error text and response time) | Medium | Unified error text and scrypt still runs when the user does not exist |
| 9 | Login failures rate-limited only by IP, bypassable | Low | Added account-level failure count and lockout |
| 10 | Sessions had no expiry / idle timeout | Low | Absolute 7 days + idle 24 hours |
| 11 | `verifyPwd` could throw on malformed hashes | Low | Safe fallback (dummy comparison then return false) |
| 12 | No audit log | Low | Added auditing (login/password change/2FA/users/API Keys, etc., 500 entries retained) |
| 13 | Password policy only 8 characters | Low | Raised to ≥10 characters + two character classes + weak-password list + no username inclusion |
| 14 | Cookie `sameSite=lax` | Low | Changed to `strict` + `httpOnly` |

## 8. Comparison with qinglong / qiandao (2026-11 research)

> Researched: `whyour/qinglong` (develop branch `back/api/user.ts`, `back/services/user.ts`, `back/shared/password.ts`, `src/pages/setting/security.tsx`) and `binux/qiandao` (`web/handlers/login.py`, `libs/mcrypto.py`).

### 8.1 qinglong

| Capability | qinglong approach | CheckQ approach |
|---|---|---|
| Account model | **Single account**: username/password stored in system config (`authConfig`) | **Multi-user + roles** (admin/operator/viewer), stored in `meta.users[]` |
| Change username/password | Settings → Security Settings → "Change username/password" form (username + new password, **no old password check**); after saving, tokens are cleared to force re-login | Settings → Account Security → "Change username / display name" (changing username **requires current password**) + "Change password" (requires old password); changing the username revokes all sessions and forces re-login |
| Password hash | scrypt, format `scrypt$salt$hash`, 64-byte output (`shared/password.ts`) | scrypt N=16384 + 16-byte salt, `salt:hash`, 32-byte output (`server/src/auth.js`) |
| Two-factor auth | `/user/two-factor/init` returns `{secret, url}`, frontend shows **QR Code** + secret, three-step wizard (install app → scan → enter 6-digit code); enable/disable | `/api/system/2fa/enroll` returns `{secret, uri}` + one-time recovery codes; **no QR code** (avoids giving the secret to a third-party QR service); provides an `otpauth://` link and Base32 secret that can be pasted manually into Aegis/Authy |
| 2FA login | Two-step: login returns 420 first, then call `/user/two-factor/login` with the code; `lastTwoFactorStep` prevents replay within the same 30-second window | Single login request carries `code`; recovery codes are one-time; ±30s window validation |
| Login rate limiting | `LoginThrottle`: failure count + backoff seconds, returns 410 + wait time | 5 failures/10 min by IP + 8 failures locking the account for 15 min, returns 429 |
| Login log | Separate "Login Log" page (time/IP/location/platform/success) | Audit log (including login.ok / login.fail), admin only |
| IP blocklist | `GET/PUT/DELETE /user/ip-blacklist` | Not implemented (LAN single-user scenario, not needed for now) |
| Notifications | Login success/failure also pushed to notification channels | Task success/failure push; **login events not yet pushed** (possible next step) |
| Avatar | Upload and crop supported | Not implemented (does not affect security) |

### 8.2 qiandao

| Capability | qiandao approach | CheckQ approach |
|---|---|---|
| Account identifier | **Email** (registration + email verification link, valid 30 days) | Username (3–32 chars); no mail service, so no email verification |
| Password recovery | Email reset link (valid 1 hour, signed + mtime check) | No mail service → **current password confirmation**; or admin reset in "User Management"; or reset via a container command (see §9) |
| Password hash | PBKDF2 + 16-byte random salt, 32-byte output | scrypt (stronger, more GPU-resistant), 16-byte salt, 32-byte output |
| Cookie | httponly, secure added under https | httponly + SameSite=Strict; secure must be added at the reverse proxy for https |
| Failure handling | Login failure count `evil(+5)`, with a limit | Two-layer IP + account rate limiting/lockout |
| Roles | user table has a role field | admin / operator / viewer; viewer writes return 403 directly |

### 8.3 Conclusions and trade-offs

- **More than both**: multi-user + roles, read-only accounts, audit log, revocable sessions, CSRF/security headers, API Keys stored as digests only, one-time recovery codes;
- **Less (deliberately)**: email verification/recovery (no mail service), QR code (avoids secret leakage), IP blocklist, avatar;
- **Added following qinglong's interactions**: self-service username change (previously only password change), forcing re-login after a username change;
- **Possible follow-ups**: push login success/failure events to notification channels (qinglong has this), split API Keys by platform (qinglong groups tokens by platform).

## 9. How to change username / password (dashboard operations)

| Goal | Dashboard path | Notes |
|---|---|---|
| Change username | Settings → Account Security → "Change username / display name" | Enter new username + current password → save; **all devices are logged out immediately**, log in again with the new username |
| Change display name | Same as above | Affects only dashboard display, can be changed any time, no password needed |
| Change password | Settings → Account Security → "Change password" | Requires current password + new password (≥10 characters, two character classes); sessions on other devices are immediately invalidated |
| Enable two-factor auth | Settings → Account Security → "Two-factor authentication" → Start enrollment | Copy the secret or `otpauth://` link into an authenticator app → enter the 6-digit code → save recovery codes |
| Forgot the 2FA code | Log in with a recovery code; or admin: Settings → User Management → Reset 2FA | After an admin reset, the user must enroll again |
| Forgot password (still logged in) | Settings → Account Security → Change password | — |
| Forgot password (logged out) | Admin reset; or reset via a container command (see §9) | LAN deployment has no public recovery channel |

API equivalents:

| Need | Method | Path | Request body |
|---|---|---|---|
| Change username/display name | PUT | `/api/system/account` | `{ username?, displayName?, currentPassword? }` |
| Change password | POST | `/api/system/password` | `{ oldPassword, newPassword }` |
| Current identity | GET | `/api/me` | — |
| Enable 2FA | POST | `/api/system/2fa/enroll` → `/api/system/2fa/confirm` | `{ password }` → `{ code }` |
| Disable 2FA | POST | `/api/system/2fa/disable` | `{ password, code }` |

## 10. Remaining risks and recommendations (need your decision / external action)

| Risk | Description | Recommendation |
|---|---|---|
| Plaintext HTTP transport | If deployed over plaintext HTTP directly, cookies and passwords are unencrypted on the wire | Put an HTTPS reverse proxy in front (self-signed or internal certificate) and add HSTS |
| Single-machine JSON storage | `meta.json` stores only scrypt password hashes, and AI Keys / legacy API Keys are encrypted; but **possessing the file means offline brute-forcing of password hashes** | Restrict file permissions (600), encrypt `meta.json` or use a system keyring; keep the `data/` directory out of version control |
| No Passkey / WebAuthn | Currently password + TOTP | A future version could add WebAuthn passwordless login |
| No off-site backup | The `data/` directory is the only data source | Use "Settings → Backup" to export regularly and store encrypted copies elsewhere |
| Audit log only on this machine | Can be modified by anyone with root | For serious scenarios, export to an external log system |
| Sessions stored in memory | All sessions are invalidated after a container restart (re-login required) | This is a deliberate trade-off (no session persistence); for always-on use, switch to a persistent session table |

## 11. Operations manual

```powershell
# Forgot password / forgot 2FA (reset the admin password directly inside the container)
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

Other common operations:

- **Change your own password**: Settings → Account Security → Change password (requires old password; other devices become invalid afterwards);
- **Create an account for a colleague**: Settings → User Management → New account (choose role operator/viewer);
- **Colleague leaves**: User Management → Disable (sessions immediately invalidated);
- **Enroll 2FA**: Settings → Account Security → Two-factor authentication → Start enrollment (save the secret and recovery codes);
- **Add an API Key for an external script**: Settings → API Key → Generate (plaintext shown only once).

## 12. How check-in credentials (cookie / token / scripts) are stored and protected

> Researched: `binux/qiandao` (`db/user.py`, `db/task.py`, `web/handlers/task.py`, `libs/mcrypto.py`), `whyour/qinglong` (`back/services/env.ts`, `back/config/index.ts`).

### 12.1 How the three products store "check-in resources"

| Dimension | qiandao | qinglong | CheckQ (this project) |
|---|---|---|---|
| Credential container | Per-task `init_env` (cookie/variables) | "Environment variables" table (JD_COOKIE, etc.) + exported `.env` | Flow variables `flow.vars` + notification channels `flow.notify.channels` |
| **Encryption at rest** | ✅ **AES-CBC encrypted in DB**; key = user `userkey` (derived from password via PBKDF2, then stored encrypted with a global `aes_key`) | ❌ **Plaintext in DB**, additionally exported as plaintext `shell/preload/env.sh` / `env.js` / `env.py` for scripts to `source` | ✅ **AES-256-GCM encrypted on disk** (`enc:v1:`), key in `data/.secret` (600) or environment variable `CHECKQ_SECRET` |
| Key bound to password | ✅ Bound (changing password ⇒ old cookie ciphertext cannot be decrypted, must re-enter) | ❌ No (plaintext) | ❌ Not bound (changing password does not affect credentials), but **changing password revokes all sessions** |
| Scripts/code | Template `tpl['tpl']` is also stored encrypted | Scripts are **files** (`data/scripts/`), not secrets | Script node code lives in `flows.json` (plaintext; code is not a secret) |
| Shared templates | Public templates use **one global** key (weaker) | Public env plaintext | Template default variables are **redacted** on export |
| Log redaction | Failure messages stored in DB (`tasklog.msg`) | Has a log system | ✅ URLs, request/response headers, cookies, bodies, extracted values redacted before disk/SSE; sensitive names fully `***` in variable snapshots |
| Backup | DB backup | `data.tgz` (with plaintext env) | ✅ **Backups redacted by default**; a full backup requires re-entering the current password |
| Key file protection | `userkey` encrypted with global `aes_key` | `auth.json`/`env.sh` in `blackFileList` (unreadable/unwritable by scripts) | `data/.secret` with 600 permissions, never returned by any API |

### 12.2 Our approach (implemented)

**Encryption scope** (`server/src/secret.js`):
- **Variables**: names matching `cookie|token|sess|auth|password|passwd|secret|api_key|credential|jwt|bearer|refresh`, or values that look like credentials (long base64/hex, JWT `eyJ…`, cookie strings containing `sess=`/`token=`) → encrypted;
- **HTTP nodes**: when inline credentials are detected, the full request config of that node is encrypted for tasks and templates. Old plaintext config is encrypted on the next storage rewrite and automatically decrypted at runtime. If decryption fails at startup, CheckQ aborts startup and preserves the original data file. Restore a matching `CHECKQ_SECRET` or `.secret` and retry. To fall back to a version that does not support this format, use a password-verified full backup for migration.
- **Notification nodes**: node config with channel credentials is stored encrypted. Webhook and Bark URLs may contain keys in the path, so the entire URL is masked in restricted API responses and redacted exports. On decryption failure the node aborts startup and preserves the original file, like HTTP nodes.
- **Notification channels**: fields such as `token / key / pass / password / secret / url / user` → encrypted (including Telegram bot tokens, SMTP passwords, and signatures in webhook URLs);
- **meta**: `meta.ai.apiKey` (AI assistant model key) and legacy `meta.apiKey` → encrypted; passwords remain scrypt hashes only;
- **Not encrypted**: ordinary variables (e.g. `ua`, `site`), flow graphs, script code, log records — kept readable, diffable, and greppable.

**How it works**:
- Plaintext is kept **in memory** (the dashboard must edit it, the engine must render `{{var}}`), **encrypted before writing to disk, automatically decrypted when read**;
- Legacy data is plaintext → read as-is, automatically becomes ciphertext on the next write (**gradual migration**, no manual migration needed);
- AES-256-GCM with an authentication tag: if the ciphertext is corrupted or the key does not match, startup aborts and the original on-disk file is preserved; silent clearing or overwriting of credentials is refused.

**Key management**:
- Environment variable `CHECKQ_SECRET` is preferred (≥8 characters; a 32-byte key is derived internally via sha256);
- Otherwise `data/.secret` is generated on first launch (32 random bytes, permissions 600), **never stored in the DB, never in backups, never in any API response**;
- ⚠️ Before changing keys, make a "Full Backup" archive; changing or losing the key causes protected data to abort startup on verification failure — restore the original key or re-import from a full backup.

**Export and sharing**:
- `GET /api/system/backup` → **redacted** (sensitive variables cleared, channel keys `***`), safe to share/archive;
- `POST /api/system/backup { password }` → **full package containing plaintext credentials** for your own migration (requires re-entering the password to prevent accidental download/sharing);
- `GET /api/templates/:id/export` → sensitive items in template variables cleared;
- The dashboard's "Backup / Full Backup" buttons correspond to the two levels above.

**Runtime protection**:
- Run logs and variable snapshots automatically redact headers such as `cookie`/`authorization`;
- Login logs do not record credentials; audit logs record only actions and accounts, not values;
- Data directory file permissions tightened to `600` (`meta.json / flows.json / runs.json / templates.json / notifications.json`).

### 12.3 Where we are stronger / weaker than the other two

**Stronger**:
1. Credentials encrypted at rest (AES-256-GCM) + authentication tag — qiandao uses AES-CBC (no authentication tag), qinglong uses plaintext;
2. Default backups mask identified credentials and their known copies in ordinary variables, notes, and run summaries. Run summaries also use historical requests and responses for additional redaction, including old runs whose task no longer exists. Full backups require password re-verification and contain plaintext credentials.
3. The key is independent of the user password (changing the password does not invalidate cookies) and can be injected from the environment (easier centralized management);
4. The key file has 600 permissions and is not exposed in any interface.

**Weaker / trade-offs**:
1. No email verification or email recovery (no mail service);
2. No 2FA QR code (avoids handing the TOTP secret to a third-party QR service);
3. Task variables, notification channels, and HTTP node config with identified inline credentials support encryption at rest. Run history uses log redaction; history files may still retain unidentified values.
4. Encryption happens at the application layer, so **disk backup/snapshot tools (e.g. NAS snapshots) still see ciphertext**, only decryptable with `.secret` — same as qiandao (key and ciphertext on the same machine).

### 12.4 Suggested follow-ups (optional)

| Suggestion | Value | Cost |
|---|---|---|
| Separate "credential vault": extract cookies/tokens into a global credential store, flows reference only credential names | Multiple tasks share one cookie; rotate in one place | Medium (engine variable resolution + dashboard changes) |
| Credential rotation reminders (prompt "time to change cookie" by creation time) | Fewer sudden check-in failures | Low |
| Push login success/failure events to notification channels (qinglong's approach) | Security observability | Low |
| Extend encryption to response bodies in `runs.json` | Full-chain encryption at rest | Medium (large-file encryption overhead + harder searching) |
| Move the key to a system keyring / KMS | Separate key from data | High (deployment-specific) |

## 13. Self-tests

```bash
cd server && node test/auth.test.js     # 39 cases: login/2FA/sessions/user management/security headers/CSRF/audit
cd server && for f in test/*.test.js; do node $f; done   # full suite, 272 cases
```
