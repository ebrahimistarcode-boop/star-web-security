# 8. Central configuration and environment variables

Reference code: `config/security.php` and `config/app.php`. The values below are sample defaults; tune them to your traffic and risk in a new project.

## `config/security.php`

| Key | Default | Meaning |
|---|---|---|
| `app_key` | `getenv('APP_KEY') ?: ''` | 32-byte base64 key for AES-256-GCM; if empty, it is generated/read from `storage/private/app.key` |
| `session.name` | `app_session` | Session cookie name (use your own name in a new project) |
| `session.secure` | `false` | `true` in production behind HTTPS; the code also detects HTTPS itself |
| `session.lifetime_minutes` | `120` | Idle expiry |
| `session.rotation_minutes` | `SESSION_ROTATION_MINUTES` or `15` | Session ID rotation interval; 0 is for testing only |
| `session.rotation_grace_seconds` | `SESSION_ROTATION_GRACE_SECONDS` or `5` | How many seconds the previous record stays valid after rotation |
| `trusted_proxies` | `TRUSTED_PROXIES` or `127.0.0.1,::1` | List of trusted proxy IPs/CIDRs for reading X-Forwarded-For / X-Real-IP |
| `guard.enabled` | `SECURITY_GUARD` or `1` | `0` disables the guard |
| `guard.window_seconds` | `60` | Flood counting window |
| `guard.max_requests` | `240` | Max anonymous requests per window |
| `guard.scan_window_minutes` | `10` | Probe counting window |
| `guard.max_scan_hits` | `4` | Number of probes before blocking |
| `guard.flood_block_minutes` | `60` | Flood block duration |
| `guard.scan_block_minutes` | `240` | Probe block duration |
| `guard.scanner_block_minutes` | `1440` | Scanner/blocked-range block duration |
| `guard.blocked_cidrs` | `SECURITY_GUARD_BLOCKED_CIDRS` | List of IPs/CIDRs to reject immediately |
| `guard.scanner_agents` | fixed array | User-Agents that immediately get 403 |
| `guard.automation_agents` | fixed array | HTTP library User-Agents that only count as a probe |
| `guard.path_patterns` | array of regex | Probe paths |
| `guard.query_patterns` | array of strings | Injection patterns in the query/URI |
| `login.max_attempts` | `5` | Failed attempts per account before lockout |
| `login.ip_max_attempts` | `50` | Failed attempts per IP (spread guard, deliberately high) |
| `login.lockout_minutes` | `15` | Login lockout duration |
| `throttle.otp_per_hour` | `5` | (Config key; the real OTP policy in `OtpService` uses a 24-hour window) |
| `throttle.tracking_per_hour` | `30` | (Config key; the real throttle on `/tracking` is the `throttle:60,10` middleware) |
| `throttle.register_per_hour` | `10` | (Config key; the real registration throttle is `throttle:10,60`) |
| `headers.x_frame_options` | `SAMEORIGIN` | `Application` currently sends a hardcoded value |
| `headers.referrer_policy` | `strict-origin-when-cross-origin` | `Application` currently sends a hardcoded value |
| `headers.hsts_max_age` | `HSTS_MAX_AGE` or `31536000` | 0 disables it; sent only over HTTPS |
| `headers.hsts_include_subdomains` | `true` | Append `; includeSubDomains` |

> Note: some `throttle` and `headers` keys exist in config, but the routes/current code use their own values. In a new project, either wire the code to read from config, or remove unused keys so they are not misleading.

## Environment variables (samples, no real values)

```
APP_ENV=production
APP_DEBUG=false
APP_URL=https://example.com
APP_KEY=<base64-32-byte-key>
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=<db-name>
DB_USERNAME=<db-user>
DB_PASSWORD=<db-password>
SMS_PROVIDER=
SMS_USERNAME=
SMS_API_KEY=
TRUSTED_PROXIES=127.0.0.1,::1
SECURITY_GUARD=1
SECURITY_GUARD_BLOCKED_CIDRS=
SESSION_ROTATION_MINUTES=15
SESSION_ROTATION_GRACE_SECONDS=5
HSTS_MAX_AGE=31536000
GOOGLE_SITE_VERIFICATION=
GOOGLE_ANALYTICS_ID=
```

- In the sample code, `config/database.local.php` and `config/sms.local.php` also override environment variables (`array_merge`/`array_replace_recursive`).
- `.env`, `config/*.local.php`, `storage/private/app.key`, `storage/private/installed.lock`, `storage/logs/*.log`, `storage/uploads/*`, `storage/cache/*`, `storage/private/documents/*`, `storage/private/videos/*`, `vendor/`, `.tools/`, `node_modules/`, `.dev.vars` are in `.gitignore`.

## `config/app.php` — related security section

- `debug`: from `APP_DEBUG` (default false).
- `tracking_pattern`: `/^TRK-\d{4}-\d{4,8}$/` (sample pattern for the tracking code, validated before querying).
- `upload`: `max_document_mb = 5`, `max_video_mb = 60`, allowlisted MIMEs (above), `file_types` file type allowlist.
- `otp`: `length = 6`, `ttl_minutes = 3`, `max_attempts = 5`, `resend_seconds = 120`, `dev_show_code = false`.
- `video_session`: `ttl_minutes = 20`, `max_upload_mb = 60`.
- `sms`: secrets from `sms.local.php`/environment; `base_url` and `endpoint` of the SMS service (samples; never put real values in the skill/public repository).
