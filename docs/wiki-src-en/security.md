# Accounts and Security

CheckQ is single-machine self-hosted by default: accounts, sessions, API keys, and credentials all stay local. The security boundary is layered as "account → session → key → network → data".

## 1. Users and Roles

| Role | Permissions | UI label |
|---|---|---|
| `admin` | Everything, including user management, audit, AI configuration, full backup | Administrator |
| `operator` | Tasks / runs / templates / notifications / system settings; cannot manage accounts | Operator |
| `viewer` | Read-only; any write operation returns 403 | Read-only |

Protection rules:

- Cannot lower your own admin privileges.
- Cannot deactivate or delete yourself.
- At least one admin must remain.
- Admins can reset another user's password / 2FA; both revoke all of that user's sessions and write an audit entry.

## 2. Passwords

| Item | Fact |
|---|---|
| Storage | scrypt (N=16384, r=8, p=1), 32-byte output, 16-byte random salt |
| Comparison | `timingSafeEqual`; an equivalent scrypt is still run when the user does not exist |
| Plaintext | Never written to disk; the initial password is printed once in the startup log |
| Policy | ≥10 characters; at least two character classes; weak-password list; must not contain the username |
| Change | Requires the old password; the new password cannot match the current one; all other sessions expire immediately |

## 3. Two-Factor Authentication (TOTP)

| Item | Fact |
|---|---|
| Parameters | HMAC-SHA1 / 30 seconds / 6 digits |
| Compatibility | Google Authenticator, Authy, Aegis, 1Password, etc. |
| Secret | 20 random bytes, shown in Base32, `otpauth://` URI |
| Enrollment | Password → generate secret → enter 6-digit code → enable + 10 recovery codes |
| Verification | Allows ±1 time step; records `lastLoginStep` to prevent replay |
| Recovery codes | 10 codes, `XXXX-XXXX-XXXX`; server stores only sha256, single use |
| Disable / reset | Requires password + current TOTP code; admins can reset another user's 2FA |
| Rate limit | 5 failed 2FA confirm / disable / reset attempts per 10 minutes → 429 |

## 4. Sessions

| Item | Fact |
|---|---|
| Cookie | `qsid`, `httpOnly` + `SameSite=Strict`, 7 days |
| Server side | In-memory Map: user, creation time, last activity, IP, UA, expiry |
| Expiry | Absolute 7 days + idle 24 hours |
| Management | List, revoke a single session, sign out all devices |
| Revocation on | Deactivate / delete account / password change / 2FA reset / username change |
| Restart | Sessions are not persisted; all are invalidated after a restart |

> The app itself listens only on HTTP, so cookies have no `Secure` flag. Public deployments must put an HTTPS reverse proxy in front and add HSTS and Secure at the proxy layer.

## 5. API Keys

| Item | Fact |
|---|---|
| Generation | `cq_` + 24 random bytes in base64url; server stores only sha256 |
| Plaintext | Returned only once at creation |
| Scopes | `read` / `run` / `write` / `secrets` |
| Legacy keys | Without declared scopes, default to `read/run/write`, excluding `secrets` |
| Task scope | `flowIds` or `groups`, union; both empty = all |
| Restricted keys | Cannot create / clone tasks or templates; cannot bulk-change groups; cannot export a full backup |
| Expiry date | `expiresAt`; expired keys are invalidated and deleted automatically, returning 401 |
| IP allowlist | Each key can set IP / CIDR; 403 if outside the list |
| Statistics | Use count, last used time, last used IP; first use is audited |
| Management | List, create, modify, revoke |

## 6. IP Controls

| Capability | Fact |
|---|---|
| Key-level allowlist | Empty = unrestricted; supports IPv4 / IPv6 + CIDR |
| Global blocklist | Blocks both login and API keys; 403 on match |
| Source IP | By default, when the connection comes from localhost / a private range, take the first `X-Forwarded-For` address; direct public connections are untrusted |
| Trust switch | `CHECKQ_TRUST_PROXY=1/0/CIDR list` |
| UI | Settings → Account Security → Access Control; API Key edit → Allowed IPs / CIDRs |

Behind Docker NAT, the source address seen by the container is often the gateway address (e.g. `172.17.0.1`); to restrict by real client IP, have the reverse proxy pass XFF or use host networking.

## 7. Credential Encryption

| Item | Fact |
|---|---|
| Algorithm | AES-256-GCM (with authentication tag), format `enc:v1:<base64(iv, tag, cipher)>` |
| Key | Prefer `CHECKQ_SECRET` (≥8 characters, sha256-derived); otherwise `data/.secret` (32 random bytes, mode 600) |
| Encrypted scope | Sensitive-name variables, HTTP nodes with inline credentials, notification nodes with credentials, notification channel token / key / pass / secret / url / user, AI API keys |
| Not encrypted | Ordinary variables, flow diagrams, script code, log records |
| How it works | Plaintext in memory, encrypted on write, decrypted on read; legacy plaintext is migrated gradually |
| Decryption failure | Abort startup and keep the original file; never silently clear it |
| Backup | `.secret` is excluded from web backups; cold backups must include it |

## 8. Audit

| Item | Fact |
|---|---|
| Storage | `meta.audit`, at most 500 entries, newest first |
| Content | Time, action, details (≤300 characters), operator |
| Typical actions | Login success / failure, 2FA failure, password change, user add/update/delete, API keys, IP rules, AI configuration, full backup, daily notifications |
| Viewing | `GET /api/system/audit`, admins only, 100 entries by default |
| Boundary | Records only actions and accounts, not values |

## 9. Web Hardening

| Item | Fact |
|---|---|
| Response headers | `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`, `Permissions-Policy` disabling geolocation / microphone / camera |
| CSP | `default-src 'self'`; scripts only self; `frame-ancestors 'none'` |
| COOP | `same-origin`, sent only over HTTPS or localhost |
| CSRF | Write operations verify Origin and Host are same-origin; cross-site 403 |
| Cookie | `httpOnly` + `SameSite=Strict` |
| Injection surface | Template expressions go through an allowlist of functions + jexl, not eval |
| Login rate limit | By IP: 5 failures in 10 minutes → 429; by account: 8 consecutive failures → 15-minute lockout |

## 10. Known Risks and Trade-offs

| Risk | Notes |
|---|---|
| Plaintext HTTP | With direct HTTP, cookies / passwords travel in cleartext; HTTPS must be placed in front |
| Single-machine JSON | Possession of `meta.json` allows offline brute-forcing of password hashes; use mode 600, encryption, and keep it out of version control |
| No Passkey | Only password + TOTP |
| No offsite backup | `data/` is the only source of truth |
| Local audit | Can be modified by root |
| In-memory sessions | Invalidated on restart (deliberate trade-off) |
| Container root | The Dockerfile still runs as root |
| No email recovery | Forgotten passwords require an admin reset or editing `meta.json` inside the container |

## 11. Hardening Checklist

- Public access: HTTPS reverse proxy + HSTS; do not expose 8888 directly.
- Admins: strong password + TOTP; store recovery codes offline.
- API keys: minimum scopes, restricted task scope, expiry dates and IP allowlists.
- Data: mode 600 for `data/`; back up `.secret` together with the JSON.
- Network: open only necessary ports; do not expose the container to the public internet with `--network host`.
- Audit: regularly review failed logins, key usage and backup records.
