# Changelog

User-facing change log (new features, improvements, fixes). For the deployment version number, see "Settings → About" and `/api/health`.

## 0.6.6 (2026-11-27)

- Unified the Streamable HTTP MCP endpoint `POST /api/mcp` and stdio MCP to 22 tools (added `flow_validate`, `run_cancel`, and tool behavior annotations); added `PATCH /api/flows/:id/vars` for partial variable merge updates, `POST /api/flows/validate` for static flow pre-checks, and the `wait: false` async trigger mode for `POST /api/flows/:id/run`, with `GET /api/openapi.json` updated accordingly.
- Added a pre-check for lockout on the login endpoint, completed two-factor login replay protection with independent rate limiting; supported matching hexadecimal IPv4-mapped IPv6 address ranges and trusted proxy validation; removed the `/api/cookie-capture` wildcard cross-origin header; tightened restricted API Key permission boundaries across backup, restore, bulk operations, notifications, and metrics endpoints; abort startup when credential ciphertext cannot be decrypted, to preserve the original files.
- Fixed HTTP failure status propagation inside traversed nodes, step limits, and breakpoint log behavior; added protocol restrictions and multi-character-set binary decoding to the cURL execution backend; the script child process now completes result serialization and prototype-property filtering within the timeout window; storage now writes each data domain independently and uses debounced writes for key usage timestamps.
- Fixed interaction issues: quick variable changes on the home page, browser Cookie capture in the editor, and CSV bulk-create hints; the editor now supports `Ctrl/Cmd+S` to save and drag-and-drop history reordering; continuous logs support cancelling in-flight runs; global hints are now event-driven; published the official Docker Hub image `zqs1qiwan/checkq:0.6.6` (`latest` updated as well).

- When a Key without `secrets` permission starts a task, normal responses and SSE start/step/end events mask known credentials, including copies in task and step names.
- HTTP notification channels stop delivery on redirects and prompt you to configure the final address.
- Notification node configs with credentials are stored encrypted. Full Webhook and Bark delivery URLs are masked in exports and restricted responses, including credentials in the path.
- When an encrypted HTTP node cannot be decrypted, CheckQ aborts startup and preserves the original file; retry after restoring the correct key.
- HTTP request configs in tasks and templates with identified inline credentials are stored encrypted. Legacy plaintext configs are migrated on the next storage rewrite.
- Explicitly named business login fields such as `username`, `login_user` are treated as credentials. Task variables are encrypted on disk and redacted in restricted responses, logs, and default exports.
- Pre-AI-generation local checks cover identified HTTP inline credentials in tasks and templates, including descriptions that paste the raw value or common URL-encoded values.
- Run history is filtered by authorized tasks before applying the count limit, so new records from other tasks do not crowd out results visible to the Agent.
- API Keys bound to tasks or groups can only access run history for existing authorized tasks. Records whose owning task is missing are available only to callers with full task scope.
- Default backups add redaction to run summaries based on historical requests and responses, including old runs whose task no longer exists.
- Restricted API Keys reading old runs and continuous logs get additional redaction based on task configuration and requests/responses saved in old records. HAR exports are redacted as well.
- When a Key without `secrets` permission reads task or template lists, known credentials in names, notes, and recent run conclusions are also masked.
- Template sharing, restricted API responses, and redacted backups mask known copies of HTTP inline credentials, including in ordinary variables, notes, and run summaries in backups.
- Notification channel failures show the HTTP status and numeric error code; mail failures show the SMTP phase and status code. Raw upstream error text is no longer returned.
- Notification nodes and task notification templates mask identified credentials before sending, while keeping the auth configuration needed by the channel.
- Run output masks URL-encoded and form-encoded forms of identified credentials, including URL paths, fragments, and variable snapshots in logs.
- HTTP response bodies and variable steps are redacted before log previews are generated, so no fragments of identified credentials survive truncation.
- Credentials extracted from sensitive response headers, JSON, or form fields are redacted in run logs and variable snapshots even when stored in ordinary variables.
- When the site echoes identified request credentials or session cookies, run logs, live push, and variable snapshots are redacted together. Request credentials include request headers, URL query parameters, and JSON and form fields.
- HTTP nodes can bind allowed request origins. After an address is replaced at runtime, CheckQ blocks the request before sending if the protocol, host, or port does not match.
- When an API Key without credential-read permission edits a task or template, existing credential-bearing execution configs are protected. Template updates also check derived tasks.
- Before AI generation, task descriptions are checked locally. Suspected credentials block the request so they are not sent to the model.
- When a model endpoint returns a redirect, CheckQ prompts you to configure the final address. Upstream error bodies do not enter API responses or audit records.
- When an HTTP node carries request headers, a body, URL query parameters, a runtime-replaced URL, or identified credentials, Fetch and cURL only auto-follow same-origin redirects. Cross-origin redirects produce a failure reason.
- An API Key without credential-read permission gets a redacted definition when saving, cloning, or instantiating, and redaction when generating cURL. Legacy single Keys are treated as having no credential-read permission.
- When a restricted API Key reads the task list, summaries and run statistics are generated only for authorized tasks.
- Continuous logs show queued and running states for runs with no steps yet. While pinned to the latest log it follows in-flight runs automatically, and you can manually refresh the latest records.
- Continuous logs read run history page by page; records with zero steps can be paged through completely.
- Continuous log auto-refresh keeps the current records on transient failures and gradually increases the retry interval.
- The "errors only" filter in continuous logs keeps failed runs with no error steps and shows the available failure conclusion.
- Run log exports use the server's status and conclusion. When the full record cannot be fetched, available loaded content is marked "partial log".
- Home-page bulk run submissions show acceptance immediately. Tasks run in the background under the concurrency cap, and each result can be viewed in the corresponding task's logs.
- Updating run status reduces repeated traversal and copying of the entire history; the most recent 500 run records are still kept per task.
- Refreshing the template list aggregates all derived task counts in one pass. Refreshing the task list looks up source templates by ID, reducing repeated scans with many templates.
- The home page reuses the login identity directly, avoiding repeated identity and task-list requests. If the session check or task-list load fails, you can retry in place.
- The canvas editors for flows and templates are loaded only on first open, reducing JavaScript downloaded by the login and home pages.
- The "mark notifications as read" API marks all only when the ID list is omitted. Empty lists and duplicate requests no longer cause a disk write when nothing changes, and save failures can be retried.
- After cancelling a queued run, the original request ends immediately and the queue removes only that record. Other waiting items for the same task keep their order.
- The home page shows running and queued task counts separately. Auto-refresh merges unread-count requests and keeps the last successful data on brief failures.
- With many failing tasks, the daily summary preview and generation reduce repeated scans. Failure reasons and consecutive counts are computed by run time, compatible with legacy ISO timestamps.
- Home-page overview and task list now consistently count finished runs for the server's local day. Refreshing the home page with long histories reduces date conversions and temporary arrays.
- When quickly switching a run's debug panel, the current run's details are always shown. If debug info fails to load, you can retry in place.
- Continuous logs can page through all steps of very long runs and keep cross-page steps in order within the same group.
- Continuous logs show steps of a single run in execution order. You can load older records from the toolbar, the reading position is preserved, and failures can be retried.
- The home-page overview is simplified; task and template counts are consolidated in the tab bar, while the overview keeps run results, next schedule, and similar information.
- When a task group is expanded or collapsed, task-list columns stay aligned and long cron expressions no longer push other columns.
- In-site notifications support marking a single item as read, including daily summaries. The notification center and header unread count refresh together.
- Fixed run history showing "queued" or "running" indefinitely after a service restart. Task lists and logs show "interrupted", old records are preserved, and operators can re-run as needed.
- When reading the latest few run records per task, scanning stops once enough records are found, reducing traversal and temporary array overhead on long histories.
- Run status and in-site notifications are written to their respective data files, reducing disk writes on each run or mark-as-read.

## 0.6.5 (2026-11-20)

### Display and documentation

- **README rebuilt** — single logo plus CI / Pages / License / version / Node badges, table of contents, grouped features, quick start, project structure, documentation matrix, quality gates, contribution and security links; primarily Chinese with an English summary at the end.
- **Community health files** — added `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, Issue Forms, PR template, Dependabot, CodeQL, `.nvmrc`, `.editorconfig`, `.gitattributes`; added the private GitHub Security Advisories reporting channel.
- **Docs site rebuilt** — three-column layout, mobile drawer, on-page table of contents, previous/next page, GitHub edit link, light/dark themes, code copy, sitemap / Open Graph / JSON-LD / 404, and keyboard navigation for search.
- **CI fix** — fixed repeated static-validation failures caused by `docs/SECURITY.md` pointing to a nonexistent file.

### Template management

- **Template settings dialog rebuilt** — variable rows changed to a "variable name | default value | delete" grid, single column on mobile; input fields no longer get squeezed; added empty/duplicate variable-name validation and save feedback.
- **Visual template editing** — template cards now have a visible "Edit" entry; the template editor can directly change nodes, edges, variables, logs, and notifications and save back to the template, with derived tasks' flow graphs and log configs following automatically.
- **Fewer overwrite conflicts** — template autosave no longer submits the whole variable set, avoiding conflicts with instant variable saves; the read-only viewer role hides template write entries.

### AI assistant

- **Permission fix** — `PUT /api/system/ai` and the connection test are admin-only, fixing privilege escalation where any logged-in user could change the LLM endpoint/Key.
- **Connection test and config** — added `POST /api/ai/test`, timeout (5–120 seconds) and max tokens (1–4096) settings, DeepSeek / OpenAI / Ollama presets, auditing, and a 30-per-minute rate limit.
- **Generation hardening** — edges are kept only for existing nodes and deduplicated, cron is limited to 5 fields, dangerous keys are filtered, errors and audits are redacted, and upstream response bodies are size-limited.
- **Documentation completed** — OpenAPI, `docs/API.md`, and `docs/AI-ASSIST.md` updated with AI endpoints, permissions, and error semantics.

### Maintenance

- Unified the version number to `0.6.5`; added `.gitattributes` line-ending policy; `.dockerignore` excludes runtime data and local private content; added the security reporting channel and security policy.

### Release

- **Official Docker Hub image** — added `zqs1qiwan/checkq:0.6.5` (`latest` follows the newest stable release); README and docs-site deployment guides now prefer the image, with source builds still available.

## 0.6.4 (2026-11-18)

### Stronger trusted foundation

- **Runs can be stopped** — queued or running tasks can be cancelled: HTTP requests, curl, delay/random delay, node retries, and task-level backoff are interrupted immediately; the run drawer shows "cancelled" and the home-page history no longer counts it as a failure.
- **Runs have a limit** — a 30-minute default timeout per run (`CHECKQ_RUN_TIMEOUT_MS` adjustable, 60 seconds–24 hours); timeouts are recorded as failures with diagnostics, so a stuck task cannot hold a concurrency slot.
- **In-flight runs are visible** — queued and running records are persisted at start and remain visible after a page refresh or process restart, eliminating "clicked run, got nothing".
- **Scripts no longer run in the main process** — `script` nodes now run in a separate restricted child process: 64MB memory cap, 1-second execution cap, 64KB script and 256KB result caps, no `process` / `require`, and they cannot bring down the server.
- **Hard response-body cap** — HTTP responses are read up to 2MB by default (configurable 64KB–8MB); over-limit responses are aborted immediately instead of being fully loaded into memory.
- **API Keys can be scoped to tasks** — Keys may allow only specified tasks or groups, and a new "read credentials" scope was added; Keys without it only see redacted variables and request headers. Legacy Keys still default to read/write/run but can no longer read plaintext credentials.
- **Save failures no longer mean "running while broken"** — editor save failures are reported explicitly and block runs; concurrent edits use version protection, so a stale page gets a conflict warning instead of silently overwriting someone else's changes.

## 0.6.3 (2026-11-18)

### Security and trust

- **Unified log redaction** — before run logs are written to disk and pushed over SSE, URL query parameters and userinfo, request/response headers, Cookie / Set-Cookie, Authorization, proxy addresses, JSON/form request and response bodies, dynamically extracted values, and keyword summaries are redacted; in-execution variables and extraction chains keep their original values so later steps are not broken.
- **Cleaner default backups** — task/template exports redact inline Cookie, Authorization, request bodies, proxy credentials, notification node keys, and webhook URLs; run records in default backups keep only audit summaries, not raw request/response details.
- **Spoofed source IPs defeated** — `X-Forwarded-For` is trusted by default only for local/private-origin connections; public clients can no longer set a forwarding header to influence the IP blocklist or API Key allowlist; explicitly declare trusted reverse proxies with `CHECKQ_TRUST_PROXY=1` or a CIDR list.
- **Review regressions fixed** — false-positive tests, schedule timezone/expression reconciliation, jitter timer leaks, recovery config merging, debug run retries, empty-scope Keys, legacy Key revocation, response body timeouts, cross-data-directory keys, corrupted storage protection, marketplace same-ID conflicts, missing backup fields, MCP search parameters, and validation script ordering were all addressed.

### Everyday experience

- **Home-page logs connected to diagnostics** — failed runs in continuous logs show a diagnostic card directly: cause, evidence, and next steps; you can expand the request details or jump back to the canvas to fix an assertion.
- **Task status keeps updating** — the home page silently refreshes every 30 seconds and shows "running / queued" per task, instead of updating only on manual refresh.
- **Failure branches now really work** — when an `http` node fails an assertion or network check and the `failed` output is connected, execution follows the failure branch; if it is unconnected, the run still ends in failure instead of silently taking the success path.
- **Cookie jar closer to a browser** — supports Path prefixes, Secure only over https, and Max-Age/Expires expiry deletion; `Domain` must be a suffix of the current host, rejecting cross-site scopes such as `Domain=com`.
- **Log paging no longer skips records** — continuous logs page by "whole run", so the next page starts after the last complete run on the current page; a small `limit` no longer skips runs in between.
- **Sensitive variables fully masked** — run variable snapshots no longer keep the first 12 characters of sensitive values; they are uniformly shown as `***`.

## 0.6.2 (2026-11-17)

### Branding and login experience

- **Official logo and favicon** — added the CheckQ logo: a dark-teal rounded badge with a white check mark and a light-teal Q tail dot; added SVG, ICO, 16/32 PNG, and a 180×180 apple-touch-icon; browser tabs, iOS home screen, and the docs site all use the same graphic.
- **Login page rebuilt** — desktop shows two columns ("brand area + login card"), collapsing to one column on narrow screens; the brand area presents "an open-source visual automation and check-in framework" with three commitments; the login card uses explicit field labels, a clearer primary button, and a footer note.
- **Shared brand components** — added `Logo.jsx`; the header, login page, loading state, and empty state all use the same badge and wordmark; no more "Check Q" split apart by flex gap or each page drawing its own check mark.
- **Home-page details** — header branding standardized to a 22px badge + wordmark; unfiltered empty lists show a low-contrast brand watermark, hidden when a search has no results.
- **Docs and brand assets** — added `docs/BRAND.md` (name, logo, colors, spacing, asset paths, UI usage); README, GitHub Pages docs site, and social preview updated with the logo and favicon; `docs/assets/social-preview.png` can be used directly as the repo's Social preview.

## 0.6.1 (2026-11-17)

### Auto-recovery probe (off by default)

- **Optional recovery after auto-disable** — after a task is auto-disabled, you can enable "auto-recovery probe": silently re-run once at a fixed interval and re-enable scheduling only on success. Off by default, so upgrading will not make any existing task start probing.
- **Risk controls** — probe interval at least 30 minutes, at most 5 probes; a failed probe does not auto-disable again or retry immediately; probing stops at the limit and writes an in-site notification "auto-recovery stopped".
- **Silent probing** — a probe is a real run but sends no task notification and writes to no external channel; each probe executes once and does not inherit task-level retries, to avoid bypassing the "at most N probes" limit; the run drawer shows the attempt count and result for "recovery probe".
- **Consistent in both entry points** — task details and the editor's schedule dialog share the same recovery-probe controls; the auto-disable hint shows the probe interval, next time, and failure count.

### UI fixes

- **Retry preview corrected** — the wait preview for failure retries now uses the real equal-jitter range (~50%–100%) instead of a fixed 0.75 multiplier.
- **Schedule dialog validation** — enabling scheduling with an empty cron now produces an explicit error, no longer a fake "enabled but will not run" state.
- **Complete clone config** — cloning a task no longer loses failure-retry and recovery-probe settings.
- **Paused state visible** — the task list's "paused" tooltip includes recovery-probe info; the schedule dialog now includes the auto-disable hint.
- **Visible run triggers** — the run drawer distinguishes manual / scheduled / debug / recovery probe, so probe records are immediately recognizable.

### Cleanup

- Added `server/src/recovery.js` as the single normalized entry point for recovery config and run state, avoiding separate boundary logic in frontend, API, and scheduler.
- Added `web/src/components/RecoveryFields.jsx`, shared by both scheduling UIs, to avoid inconsistent configuration entry points.

## 0.6.0 (2026-11-17)

### Stability and security

- **AI Key encryption completed** — the AI assistant's API Key and the legacy single API Key are now stored on disk as `enc:v1:` ciphertext like task credentials, decrypted in memory for use, with legacy plaintext migrated automatically on first launch. The initial account password is printed once and no longer written to `meta.json`.
- **Unified notification sending** — 12 channel types consolidated into a single sending path: unified 15-second timeout, parallel delivery, and one channel's failure no longer slows the others; the engine's "notification" node reuses the same implementation, and a non-2xx Webhook response is correctly treated as a failure.
- **Visible notification failures** — each run records `notify: { total, ok, failed[] }`; when all external channels fail, an additional "task notification failed" in-site notification is written. The run drawer shows "Notifications: N/M channels succeeded", with failure reasons on hover.
- **Global concurrency cap** — tasks in the same task remain serial, while up to 4 tasks run concurrently across tasks by default; adjustable via `CHECKQ_MAX_CONCURRENCY` (1–16). `/api/system/stats` adds `maxConcurrency` and `globalWaiting`, so scheduling peaks no longer saturate the outbound connection.

### Cleanup and consistency

- Removed duplicate channel-sending code from `api.js` and `engine.js`, adding single-purpose modules `notify.js`/`concurrency.js`.
- Fixed exception contagion in the same-task queue: after an abnormal run ends, later queued tasks still run instead of being permanently stuck.
- Corrected stale wording such as "five JSON files" in architecture docs and added runtime switches and the `run.notify` field description.

## 0.5.3 (2026-11-16)

### Changes

- **Daily summary becomes a standalone system notification** — summaries no longer borrow any task's notification channels and no longer require selecting "push units". System notifications have their own channel list (`channels.json`, encrypted with the same AES-256-GCM as task credentials); in-site notifications are built in and cannot be removed, with at most 10 external channels. Disabling or deleting tasks does not affect the summary.
- **Settings page revamped** — "Notifications & Push" is split into "UI hints" and "System notifications": you can set switches, send time, timezone, whether to send on empty days, manage channels, view the last result, and save, test, preview, or send now. The old "push units" block is removed entirely; task notifications are configured in the editor under "More → Notification channels".
- **Summary content based on yesterday's stats** — fixed to the server's local time window 00:00–23:59 of the previous day; sent once per day (idempotent by window date), with one catch-up send after startup if missed due to downtime, marked "（补发）"; empty days are skipped by default. The body includes the enabled task count, run count, success rate, up to 5 failures, and paused tasks, capped at 2000 characters.
- **Legacy config auto-migration** — on first launch, the channels of the first still-enabled task in old "push units" are copied as system channels, with a one-time hint in Settings: "summary separated from task 'X'"; the legacy `targetFlowIds` is kept read-only for one version.
- **External channel failure fallback** — if any external channel fails, an additional in-site notification "summary push failed" lists the channel count and error reason; summary sending does not block scheduling and exceptions do not escape the scheduled task.

## 0.5.2 (2026-11-16)

### Fixes

- **Disabled tasks no longer send the daily summary** — the scheduled summary only sends to still-enabled push units; if all selected units are disabled, the push is skipped. Settings marks disabled push units so "the task stopped but the summary keeps coming" no longer happens.
- **Summary no longer carries a task's name** — the in-site daily summary title is fixed to "每日汇总" and no longer reuses a task's notification channel title (previously it appeared under a task's name, looking like that task was still sending); in-site notifications are no longer attached to that task.

## 0.5.1 (2026-11-16)

This release fixes three rough edges in daily use: mismatched icons, groups only typed by hand, and failures that keep repeating.

### Fixes

- **Auto-disable after consecutive failures** — when a scheduled run still fails after retry backoff is exhausted, the task auto-disables scheduling, shows "已暂停" in the status column, and records the disable reason; the inline conclusion and notification append "（已自动停用调度）". Manual and debug runs are unaffected; checking "Enable scheduled runs" in task details restores it and clears the paused flag.
- **Groups can be selected from a list** — the group input in task details and bulk "Group…" becomes a selector with a dropdown: it lists groups already present in the instance and fills one on click; the current group is highlighted, you can "clear (no group)", and you can still type a new group. Previously it used a native datalist with no visible expand button in dialogs, and the editor path could not get the group list.
- **Unified icons** — dropdown arrows, inline "more", and dialog close buttons all switched to SVG (`▾ / ⋯ / ✕` text glyphs retired); theme / docs / help icons narrowed to the same optical size; editor canvas controls and minimap got borders, rounded corners, and consistent button sizes.

### Improvements

- The node "failure unconnected" badge and "loop body collapsed" hint are no longer clipped by the node border.

## 0.5.0 (2026-11-16)

The common theme of this release is **trustworthiness**: the flow graph no longer misleads, failures explain themselves, changed parameters can be re-run in place, and an empty instance can complete a successful run first.

### Added

- **Visible structure** — every output on the canvas is visible: unconnected outputs are hollow dots, an `http` failure output with no connection shows a "failure unconnected" badge and dashed edges, `foreach` loop bodies have a dashed container and a "Loop · N steps" label; a new "Outline" view lists steps in execution order (including indentation inside loops, dangling outputs, and unconnected steps); after saving, a one-time "Structure check" list highlights issues, each with a jump-to. **Hints only; execution semantics are unchanged**.
- **Large graphs collapse loop bodies by default** — at 60 nodes, loop bodies are collapsed by default (the canvas keeps only the traversal node, labeled "Loop · N steps · collapsed"); click "Expand" on the container to reveal them one by one; data and saved content are unaffected.
- **Four create entry points** — the header "+ New" expands into four parallel options: blank flow / from template / import HAR·JSON / import cURL; "More" keeps only advanced actions (quick assembly, etc.).
- **Explainable failures** — on a run failure, the log dock first shows a diagnostic card: a one-sentence cause (e.g. "login credentials expired"), the evidence, and four clickable next steps (view this step's response / change variables / adjust the assertion / copy as a troubleshooting summary). Nine rules cover missing variables, credentials, risk control, assertions, network, 5xx, 4xx, engine, and unknown.
- **Playground** — an empty new instance's home page offers "try a run first": a built-in local demo site (profile / check-in / list), zero sites and zero credentials, completing a successful run in 30 seconds; afterwards, replace the marker with "Use my site" in the editor to turn it into your own task. Demo data lives only in local memory and is discarded after 1 hour. Set `CHECKQ_DEMO=0` to disable.
- **Change and re-run** — the task row's primary action becomes "Run ▾": run now / run with changed variables / view logs only / debug run. "Run with changed variables" lists the task's variables directly (sensitive values masked); edit, save, and run without going into the canvas just to change a cookie. Repeated clicks on a task already running do not double-submit.
- **Template marketplace** — the home page adds "Marketplace": enter an index URL to browse and subscribe; cards show step count, variable count, source, and the first 12 characters of the hash; preview is mandatory before import (variable list, required markers, script warning); the server recomputes the hash and rejects mismatches; re-importing the same template asks whether to "overwrite" or "save a copy". Index protocol: `docs/TEMPLATE-MARKET.md`, with a sample `docs/template-index.example.json` included.
- **Local statistics** — Settings adds a "Statistics" tab: run volume over the last N days, success rate, time to first success (median / p90), time to fix after failure, template reuse count, and daily distribution. All computed locally, **never uploaded or exported with backups**; an empty database shows 0.

### Improvements

- The editor's undo / redo / copy-paste / run are extracted into independent hooks, shrinking the canvas component with no behavior change.
- Home-page task rows hide write entries for the read-only role; empty states always include an action.

### Fixes

- The "contains script" marker in marketplace previews was previously unavailable (field location mismatch); it now appears in both preview and import.
- The first-run duration metric no longer shows NaN when the sample count is 0.

---

## 0.3.17 (2026-11-13)

### Added

- **Task groups / collapse** — tasks can be assigned groups; the list collapses by group, with group headers showing task count, enabled count, today's success/failure/success rate, and next schedule; large groups are collapsed by default and auto-expand on search/filter; supports bulk selection and "Group…" to assign many at once.
- **Export HAR for a single run** — the run drawer's "Export HAR" can be dropped directly into browser DevTools for reproduction; sensitive values (cookie / token / password) are replaced with `***`.
- **Editor efficiency** — undo / redo (Ctrl+Z / Ctrl+Y), node copy-paste (Ctrl+C / Ctrl+V), "arrange" layout by edge level, and a MiniMap; clicking a log step ↔ canvas node locates back and forth.
- **Automatic retry on failure** — task-level backoff retries (default up to 3 attempts, exponential backoff from 5 seconds, random jitter); a task is marked failed only after all attempts fail; each attempt and wait duration is written to run records, logs, and notifications.

### Improvements

- Dialogs/menus now use native browser capabilities: focus management, Esc to close, background inert, and more stable top-layer rendering.
- The narrow-screen header keeps only "Brand / New / More / Settings"; theme, notifications, docs, and identity move into "More"; toolbar groups no longer push buttons onto a new line.
- List headers stick on scroll, numbers align in tabular figures; Settings sections are clearer.

### Fixes

- The delete-task confirmation dialog no longer stays on screen after the operation completes; Cancel / Esc / ✕ all close it.
- Toast hints disappear automatically after 5 seconds instead of needing a manual click.
- After "Save" in a notification channel dialog it closes automatically; "Test send" keeps results in the same dialog.
- Fixed Settings failing to open in some cases; run records no longer show empty when a flow has no log node.

---

> Earlier changes are in the GitHub repository's commit history.
