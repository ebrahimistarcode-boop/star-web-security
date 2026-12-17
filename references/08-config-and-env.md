# ۸. تنظیمات مرکزی و متغیرهای محیطی

کد مرجع: `config/security.php` و `config/app.php`. مقادیر زیر مقادیر پیش‌فرض نمونه هستند؛ در پروژهٔ جدید متناسب با ترافیک و ریسک خود تنظیم کنید.

## `config/security.php`

| کلید | پیش‌فرض | معنا |
|---|---|---|
| `app_key` | `getenv('APP_KEY') ?: ''` | کلید ۳۲ بایتی base64 برای AES-256-GCM؛ اگر خالی باشد از `storage/private/app.key` ساخته/خوانده می‌شود |
| `session.name` | `app_session` | نام کوکی نشست (در پروژهٔ جدید نام بومی خودتان) |
| `session.secure` | `false` | در تولید پشت HTTPS `true`؛ کد خودش HTTPS را هم تشخیص می‌دهد |
| `session.lifetime_minutes` | `120` | انقضای بی‌کاری |
| `session.rotation_minutes` | `SESSION_ROTATION_MINUTES` یا `15` | فاصلهٔ چرخش شناسهٔ نشست؛ ۰ فقط برای تست |
| `session.rotation_grace_seconds` | `SESSION_ROTATION_GRACE_SECONDS` یا `5` | چند ثانیه رکورد قبلی بعد از چرخش معتبر بماند |
| `trusted_proxies` | `TRUSTED_PROXIES` یا `127.0.0.1,::1` | لیست IP/CIDR پروکسی‌های مورد اعتماد برای خواندن X-Forwarded-For / X-Real-IP |
| `guard.enabled` | `SECURITY_GUARD` یا `1` | `0` = خاموش‌کردن گارد |
| `guard.window_seconds` | `60` | پنجرهٔ شمارش سیل |
| `guard.max_requests` | `240` | حداکثر درخواست ناشناس در پنجره |
| `guard.scan_window_minutes` | `10` | پنجرهٔ شمارش probe |
| `guard.max_scan_hits` | `4` | تعداد probe تا بلاک |
| `guard.flood_block_minutes` | `60` | مدت بلاک سیل |
| `guard.scan_block_minutes` | `240` | مدت بلاک probe |
| `guard.scanner_block_minutes` | `1440` | مدت بلاک اسکنر/محدودهٔ مسدود |
| `guard.blocked_cidrs` | `SECURITY_GUARD_BLOCKED_CIDRS` | لیست IP/CIDR برای رد فوری |
| `guard.scanner_agents` | آرایهٔ ثابت | UAهایی که فوراً ۴۰۳ می‌گیرند |
| `guard.automation_agents` | آرایهٔ ثابت | UA کتابخانه‌های HTTP که فقط probe حساب می‌شوند |
| `guard.path_patterns` | آرایهٔ regex | مسیرهای probe |
| `guard.query_patterns` | آرایهٔ رشته | الگوهای تزریق در query/URI |
| `login.max_attempts` | `5` | تلاش ناموفق هر حساب تا قفل |
| `login.ip_max_attempts` | `50` | تلاش ناموفق هر IP (محافظ spread، عمداً بالا) |
| `login.lockout_minutes` | `15` | مدت قفل ورود |
| `throttle.otp_per_hour` | `5` | (کلید تنظیمات؛ سیاست واقعی OTP در `OtpService` با ۲۴ ساعت است) |
| `throttle.tracking_per_hour` | `30` | (کلید تنظیمات؛ throttle واقعی مسیر `/tracking` با middleware `throttle:60,10` است) |
| `throttle.register_per_hour` | `10` | (کلید تنظیمات؛ throttle واقعی مسیر ثبت‌نام `throttle:10,60` است) |
| `headers.x_frame_options` | `SAMEORIGIN` | در کد فعلی `Application` مقدار ثابت می‌فرستد |
| `headers.referrer_policy` | `strict-origin-when-cross-origin` | در کد فعلی `Application` مقدار ثابت می‌فرستد |
| `headers.hsts_max_age` | `HSTS_MAX_AGE` یا `31536000` | ۰ = خاموش؛ فقط روی HTTPS فرستاده می‌شود |
| `headers.hsts_include_subdomains` | `true` | افزودن `; includeSubDomains` |

> نکته: بعضی کلیدهای `throttle` و `headers` در config هستند ولی مسیرها/کد فعلی مقادیر خودشان را دارند. در پروژهٔ جدید یا کد را به خواندن از config وصل کنید یا کلیدهای بی‌استفاده را حذف کنید تا گمراه‌کننده نباشند.

## متغیرهای محیطی (نمونه، بدون مقدار واقعی)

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

- در کد نمونه `config/database.local.php` و `config/sms.local.php` جایگزین متغیرهای محیطی هم می‌شوند (`array_merge`/`array_replace_recursive`).
- `.env`, `config/*.local.php`, `storage/private/app.key`, `storage/private/installed.lock`, `storage/logs/*.log`, `storage/uploads/*`, `storage/cache/*`, `storage/private/documents/*`, `storage/private/videos/*`, `vendor/`, `.tools/`, `node_modules/`, `.dev.vars` در `.gitignore` هستند.

## `config/app.php` — بخش امنیتی مرتبط

- `debug`: از `APP_DEBUG` (پیش‌فرض false).
- `tracking_pattern`: `/^TRK-\d{4}-\d{4,8}$/` (الگوی نمونه برای کد پیگیری، اعتبارسنجی قبل از query).
- `upload`: `max_document_mb = 5`, `max_video_mb = 60`, MIMEهای سفیدلیست (بالا)، `file_types` سفیدلیست نوع فایل.
- `otp`: `length = 6`, `ttl_minutes = 3`, `max_attempts = 5`, `resend_seconds = 120`, `dev_show_code = false`.
- `video_session`: `ttl_minutes = 20`, `max_upload_mb = 60`.
- `sms`: رازها از `sms.local.php`/محیط؛ `base_url` و `endpoint` سرویس پیامک (نمونه است؛ مقدار واقعی را در اسکیل/مخزن عمومی نگذارید).
