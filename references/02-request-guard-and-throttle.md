# ۲. گارد ضد اسکنر و سیل درخواست + محدودیت نرخ

## گارد سراسری: `App\Services\RequestGuardService`

محل فراخوانی: `core/Application.php::run()` **قبل از** `guardInstallation()` و `router->dispatch()`:

```php
$request = Request::capture();

try {
    RequestGuardService::enforce($request);
    $this->guardInstallation($request);
    $router->dispatch($request);
} catch (...) { ... }
```

### چه چیزی را می‌گیرد

1. **کاربر واردشده را رد نمی‌کند**: اگر `Auth::id() > 0` باشد گارد برمی‌گردد (ترافیک او با throttle مسیرها محدود است و چند نفر پشت یک NAT نباید هم را بلاک کنند).
2. **بلاک فعال**: اگر `request_guard.blocked_until > now` باشد همان ۴۰۳.
3. **`blocked_cidrs`**: IP یا محدودهٔ CIDR که صریحاً رد می‌شود (مثلاً محدودهٔ سرورهایی که مدام اسکن می‌کنند).
4. **`scanner_agents`**: اگر User-Agent شامل یکی از رشته‌ها باشد (حساس به حروف کوچک) بلاک فوری با ۴۰۳ خالی. لیست شامل ابزار اسکن و چکر هدر/SSL و مرورگرهای headless است: `sqlmap`, `nikto`, `nmap`, `masscan`, `securityheaders`, `urlscan`, `virustotal`, `lighthouse`, `pagespeed`, `wpscan`, `nuclei`, `burpsuite`, `headlesschrome`, `puppeteer`, `playwright`, `selenium` و ... (لیست کامل در `config/security.php`).
5. **تشخیص probe** (`isProbe`):
   - مسیر با `path_patterns`: dotfileها (به جز `/.well-known/`)، `wp-admin`، `phpmyadmin`، `vendor`، `composer.json`، مسیرهای داخلی `app|core|config|routes|resources|storage|database|bootstrap`، `server-status`، `backup`، پسوندهای `bak|old|sql|zip|log|env|key|lock` و ...
   - query با `query_patterns` روی URI که **دو بار** `rawurldecode` شده: `union select`, `../`, `/etc/passwd`, `php://`, `eval(`, `<script`, `;curl ` و ...
   - User-Agent خالی.
   - `automation_agents` (python-requests، curl/ و ...): فوری بلاک نمی‌شوند، فقط یک probe حساب می‌شوند.
6. **شمارش اتمیک در `request_guard`** با یک `INSERT ... ON DUPLICATE KEY UPDATE` برای دو پنجره: سیل (پیش‌فرض ۶۰ ثانیه، حداکثر ۲۴۰ درخواست) و probe (پیش‌فرض ۱۰ دقیقه، حداکثر ۴).
   - probe ≥ `max_scan_hits` (۴) → بلاک `scan_block_minutes` (۲۴۰ دقیقه).
   - requests > `max_requests` (۲۴۰) → بلاک `flood_block_minutes` (۶۰ دقیقه).
   - بلاک اسکنر/محدوده: `scanner_block_minutes` (۱۴۴۰ دقیقه = ۱ روز).
7. **پاکسازی**: با احتمال ۱ از ۲۰۰ ردیف‌های قدیمی‌تر از ۲۴ ساعت حذف می‌شوند.
8. **هرگز سایت را نمی‌شکند**: اگر جدول نبود (نصب قدیمی) با `CREATE TABLE IF NOT EXISTS` می‌سازد؛ اگر دیتابیس آماده نبود `Log::warning('guard.unavailable')` و عبور می‌کند.

### پاسخ رد

```php
http_response_code(403);
header('Content-Type: text/plain; charset=utf-8');
header('Cache-Control: no-store');
header('Retry-After: ' . max(60, ...));
echo 'Forbidden';
exit;
```

بدون قالب سایت، بدون لینک و بدون توضیح — اسکنر چیزی برای کار کردن نمی‌گیرد. بلاک شدن در `Log::security('guard.blocked', ...)` ثبت می‌شود.

### جدول `request_guard`

در `database/migrations/009_request_guard.sql` و همچنین در ثابت `CREATE_TABLE` داخل سرویس:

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

### نکات پیاده‌سازی برای پروژهٔ جدید

- اعتبارسنجی CIDR دو نسخه‌ای است (IPv4/IPv6 با `inet_pton`)؛ اگر کد را کپی می‌کنید `inBlockedRange()` را دست‌نخورده بردارید.
- `scanner_agents` ممکن است ابزار مشروع (مانند Lighthouse در CI خودتان یا curl تست‌های داخلی) را هم بلاک کند. برای تست‌ها یا IP داخلی از `blocked_cidrs` معکوس استفاده کنید یا در محیط توسعه `SECURITY_GUARD=0` بگذارید. در کد نمونه کاربر واردشده رد نمی‌شود ولی اسکنر معمولاً ناشناس است.
- گارد را بعد از `Session::start()` و `securityHeaders()` صدا بزنید تا پاسخ ۴۰۳ هدرهای امنیتی را هم داشته باشد (اگر `Application::boot()` هدرها را ست کرده باشد).
- اگر پروژه‌تان Redis دارد می‌توانید شمارنده را به Redis منتقل کنید؛ در کد نمونه بدون زیرساخت اضافه با جدول MySQL این کار انجام شده است.

## محدودیت نرخ مسیرها: `App\Middleware\ThrottleMiddleware`

در `core/Router.php` به‌صورت middleware با نام `throttle:max,decayMinutes` ثبت شده است:

```php
$router->post('/login', [AuthController::class, 'login'], ['guest', 'throttle:15,5']);
```

### شناسهٔ شمارش (`identifier`)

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

- کاربر واردشده بر اساس **حساب** شمرده می‌شود، نه IP؛ چند کاربر پشت یک IP مشترک یا NAT هم را قطع نمی‌کنند (این باگ در کد نمونه رفع شد).
- تلاش ورود بر اساس حساب (هش SHA-256 نام کاربری/شماره) شمرده می‌شود.
- فقط ترافیک ناشناس بر اساس IP واقعی شمرده می‌شود.

### شمارش اتمی

```sql
INSERT INTO throttle (bucket, identifier, hits, expires_at)
VALUES (:bucket, :identifier, 1, :expires)
ON DUPLICATE KEY UPDATE
   hits = IF(expires_at <= :now_hit, 1, hits + 1),
   expires_at = IF(expires_at <= :now_window, :expires_next, expires_at)
```

سپس `hits > maxAttempts` → `throw new HttpException(429)` (پیام فارسی در `core/HttpException.php`). bucket = `'route:' . $request->path()`.

جدول `throttle` در `database/migrations/001_initial_schema.sql` با کلید یکتای `(bucket, identifier)` تعریف شده است.

### نمونه‌های نرخ در مسیرهای کد نمونه

- ورود `15,5`؛ درخواست کد پیامکی ورود `6,10`؛ ثبت‌نام `10,60`؛ تأیید کد `15,5`؛ ارسال مجدد کد `6,10`.
- آپلود فایل `30,10`؛ آپلود ویدیو `15,10`؛ ارسال فرم `10,10`.
- پولینگ چت/تماس `180,10` تا `240,10`؛ ارسال پیام `30,1`.
- تماس با ما `5,10`؛ پیگیری عمومی `60,10`.

## محدودیت ورود و OTP

### قفل ورود (`AuthController::assertNotLockedOut` + `config/security.php`)

- `login.max_attempts = 5` تلاش ناموفق **برای هر حساب** در `login_attempts` با کلید `phone` (نام کاربری).
- `login.ip_max_attempts = 50` برای هر IP به‌عنوان محافظ spread؛ عمداً خیلی بالاتر از حساب تا کاربران پشت یک IP قفل نشوند.
- `login.lockout_minutes = 15`؛ پاسخ `HttpException(429)`.
- در لاگ امنیتی، شناسه فقط با ماسک (`mb_substr($key,0,4).'****'`) ثبت می‌شود.

### سیاست OTP (`App\Services\OtpService`)

- ذخیرهٔ کد فقط به‌صورت هش (`password_hash`)؛ طول ۶ رقم با `random_int`، اعتبار پیش‌فرض ۳ دقیقه، حداکثر ۵ تلاش، فاصلهٔ ارسال مجدد ۱۲۰ ثانیه.
- پنجرهٔ ۲۴ ساعته برای هر حساب: درخواست ۱..۳ مجاز، بعد از سومی ۱۵ دقیقه صبر، چهارمی پس از صبر، پنجمی → حساب `blocked` می‌شود، نشست‌ها باطل و شمارندهٔ `otp_block_count` زیاد می‌شود.
- برای شماره‌ای که هنوز حساب ندارد (ثبت‌نام)، شمارندهٔ مستقل از کدهای ارسال‌شده: ۴ ارسال و سپس قفل تا خروج از پنجرهٔ ۲۴ ساعته.
- `otp.dev_show_code = false` در تولید؛ کد فقط در محیط توسعه روی صفحه نمایش داده می‌شود (`is_dev()`).

## نصب‌کننده

`App\Controllers\InstallController`:

- تا وقتی `storage/private/installed.lock` نباشد، `guardInstallation()` در `Application.php` همهٔ مسیرها را به `/install` می‌فرستد (به جز `/install` و `/assets/`).
- بعد از نصب، `index()` و `run()` به `/login` ریدایرکت می‌کنند.
- اگر دیتابیس مقصد از قبل کاربر داشته باشد (`SELECT COUNT(*) FROM users` > 0) نصب مجدد رد و `Log::security('install.blocked_existing_users')` ثبت می‌شود (حتی اگر قفل پاک شده باشد).
- محدودیت بدون دیتابیس: حداکثر ۸ تلاش در ۱۰ دقیقه برای هر IP، ذخیره در `storage/private/install-attempts-<ip>.json` با `LOCK_EX` و `chmod 0640`؛ پاسخ ۴۲۹.
- اعتبارنامه‌های دیتابیس در `config/database.local.php` با `chmod 0640` نوشته می‌شوند (و در `.gitignore` هستند).
- نام دیتابیس فقط `[a-zA-Z0-9_]+`؛ رمز مدیر با `password_hash`.
