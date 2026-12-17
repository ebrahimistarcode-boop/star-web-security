# 2. Scanner and request-flood guard + rate limiting

## Global guard: `App\Services\RequestGuardService`

Call site: `core/Application.php::run()` **before** `guardInstallation()` and `router->dispatch()`:

```php
$request = Request::capture();

try {
    RequestGuardService::enforce($request);
    $this->guardInstallation($request);
    $router->dispatch($request);
} catch (...) { ... }
```

### What it catches

1. **It does not block signed-in users**: if `Auth::id() > 0`, the guard returns (their traffic is limited by route throttles, and several users behind one NAT should not block each other).
2. **Active block**: if `request_guard.blocked_until > now`, it returns the same 403.
3. **`blocked_cidrs`**: an IP or CIDR range that is explicitly rejected (for example, ranges of servers that keep scanning).
4. **`scanner_agents`**: if the User-Agent contains one of the strings (case-insensitive), block immediately with an empty 403. The list covers scanning tools, header/SSL checkers, and headless browsers: `sqlmap`, `nikto`, `nmap`, `masscan`, `securityheaders`, `urlscan`, `virustotal`, `lighthouse`, `pagespeed`, `wpscan`, `nuclei`, `burpsuite`, `headlesschrome`, `puppeteer`, `playwright`, `selenium`, and more (full list in `config/security.php`).
5. **Probe detection** (`isProbe`):
   - Path matching `path_patterns`: dotfiles (except `/.well-known/`), `wp-admin`, `phpmyadmin`, `vendor`, `composer.json`, internal paths `app|core|config|routes|resources|storage|database|bootstrap`, `server-status`, `backup`, extensions `bak|old|sql|zip|log|env|key|lock`, and more.
   - Query matching `query_patterns` on the URI that has been `rawurldecode`d **twice**: `union select`, `../`, `/etc/passwd`, `php://`, `eval(`, `<script`, `;curl `, and more.
   - Empty User-Agent.
   - `automation_agents` (python-requests, curl/, ...): not blocked immediately, only counted as a probe.
6. **Atomic counter in `request_guard`** with a single `INSERT ... ON DUPLICATE KEY UPDATE` for two windows: flood (default 60 seconds, max 240 requests) and probe (default 10 minutes, max 4).
   - probe ≥ `max_scan_hits` (4) → block for `scan_block_minutes` (240 minutes).
   - requests > `max_requests` (240) → block for `flood_block_minutes` (60 minutes).
   - scanner/range block: `scanner_block_minutes` (1440 minutes = 1 day).
7. **Cleanup**: with probability 1 in 200, rows older than 24 hours are deleted.
8. **Never breaks the site**: if the table is missing (older install), it creates it with `CREATE TABLE IF NOT EXISTS`; if the database is not ready, it logs `Log::warning('guard.unavailable')` and continues.

### Rejection response

```php
http_response_code(403);
header('Content-Type: text/plain; charset=utf-8');
header('Cache-Control: no-store');
header('Retry-After: ' . max(60, ...));
echo 'Forbidden';
exit;
```

No site template, no links, no explanation — the scanner gets nothing to work with. Blocks are recorded in `Log::security('guard.blocked', ...)`.

### `request_guard` table

In `database/migrations/009_request_guard.sql` and also in the `CREATE_TABLE` constant inside the service:

```sql
CREATE TABLE IF NOT EXISTS request_guard (
    ip VARCHAR(45) NOT NULL,
    requests INT UNSIGNED NOT NULL DEFAULT 0,
    window_started_at DATETIME NOT NULL,
    probes INT UNSIGNED NOT NULL DEFAULT 0,
    scan_started_at DATETIME NOT NULL,
    blocked_until DATETIME NULL,
    reason VARCHAR(64) NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (ip),
    KEY idx_request_guard_blocked (blocked_until)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Implementation notes for a new project

- CIDR validation covers both IP versions (IPv4/IPv6 with `inet_pton`); if you copy the code, keep `inBlockedRange()` intact.
- `scanner_agents` may also block legitimate tools (such as Lighthouse in your own CI or internal curl tests). For tests or internal IPs, use an inverse approach with `blocked_cidrs`, or set `SECURITY_GUARD=0` in development. In the sample code, signed-in users are not blocked, but scanners are usually anonymous.
- Call the guard after `Session::start()` and `securityHeaders()` so the 403 response includes security headers too (if `Application::boot()` has set them).
- If your project has Redis, you can move the counter there; the sample code uses a MySQL table with no extra infrastructure.

## Route rate limiting: `App\Middleware\ThrottleMiddleware`

Registered in `core/Router.php` as middleware named `throttle:max,decayMinutes`:

```php
$router->post('/login', [AuthController::class, 'login'], ['guest', 'throttle:15,5']);
```

### Counting key (`identifier`)

```php
$userId = Auth::id();
if ($userId > 0) return 'u:' . $userId;

if ($request->isPost() && in_array($request->path(), ['/login', '/login/otp'], true)) {
    $account = trim((string) ($request->input('identifier') ?? ''));
    if ($account === '') $account = trim((string) ($request->input('phone') ?? ''));
    if ($account !== '') return 'login:' . hash('sha256', mb_strtolower($account));
}

return 'ip:' . $request->ip();
```

- A signed-in user is counted by **account**, not IP; multiple users behind one shared IP or NAT do not cut each other off (this bug was fixed in the sample code).
- Login attempts are counted by account (SHA-256 hash of the username/number).
- Only anonymous traffic is counted by real IP.

### Atomic counting

```sql
INSERT INTO throttle (bucket, identifier, hits, expires_at)
VALUES (:bucket, :identifier, 1, :expires)
ON DUPLICATE KEY UPDATE
   hits = IF(expires_at <= :now_hit, 1, hits + 1),
   expires_at = IF(expires_at <= :now_window, :expires_next, expires_at)
```

Then `hits > maxAttempts` → `throw new HttpException(429)` (Persian message in `core/HttpException.php`). bucket = `'route:' . $request->path()`.

The `throttle` table is defined in `database/migrations/001_initial_schema.sql` with the unique key `(bucket, identifier)`.

### Rate examples from the sample routes

- Login `15,5`; login SMS code request `6,10`; registration `10,60`; code verification `15,5`; code resend `6,10`.
- File upload `30,10`; video upload `15,10`; form submit `10,10`.
- Chat/call polling `180,10` to `240,10`; message send `30,1`.
- Contact us `5,10`; public tracking `60,10`.

## Login and OTP limits

### Login lock (`AuthController::assertNotLockedOut` + `config/security.php`)

- `login.max_attempts = 5` failed attempts **per account** in `login_attempts`, keyed by `phone` (the username).
- `login.ip_max_attempts = 50` per IP as a spread guard; deliberately much higher than the account limit so users behind one IP are not locked out.
- `login.lockout_minutes = 15`; response `HttpException(429)`.
- In the security log, the identifier is stored masked only (`mb_substr($key,0,4).'****'`).

### OTP policy (`App\Services\OtpService`)

- The code is stored only as a hash (`password_hash`); 6 digits with `random_int`, default validity 3 minutes, max 5 attempts, resend interval 120 seconds.
- 24-hour window per account: requests 1..3 are allowed, after the third wait 15 minutes, the fourth after the wait, the fifth → the account becomes `blocked`, sessions are invalidated, and the `otp_block_count` counter is incremented.
- For a number that does not have an account yet (registration), a separate counter for sent codes: 4 sends and then locked until the 24-hour window ends.
- `otp.dev_show_code = false` in production; the code is shown on the page only in the development environment (`is_dev()`).

## Installer

`App\Controllers\InstallController`:

- Until `storage/private/installed.lock` exists, `guardInstallation()` in `Application.php` sends all routes to `/install` (except `/install` and `/assets/`).
- After installation, `index()` and `run()` redirect to `/login`.
- If the target database already has users (`SELECT COUNT(*) FROM users` > 0), reinstallation is rejected and `Log::security('install.blocked_existing_users')` is recorded (even if the lock file was deleted).
- Limit without a database: max 8 attempts in 10 minutes per IP, stored in `storage/private/install-attempts-<ip>.json` with `LOCK_EX` and `chmod 0640`; response 429.
- Database credentials are written to `config/database.local.php` with `chmod 0640` (and are in `.gitignore`).
- The database name is `[a-zA-Z0-9_]+` only; the admin password uses `password_hash`.
