# ۴. نشست، ورود، چرخش شناسه و احراز هویت

کد مرجع: `core/Session.php`، `core/Auth.php`، `core/Router.php` (میان‌افزارهای `auth`, `guest`, `role`, `permission`, `password.changed`, `verified`)، `app/Controllers/AuthController.php`.

## نشست امن (`core/Session.php`)

### تنظیمات شروع نشست

```php
$secure = (bool) ($config['secure'] ?? false)
    || (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off');

session_name((string) ($config['name'] ?? 'app_session'));
session_set_cookie_params([
    'lifetime' => $lifetime,       // 0 یا 30 روز با "مرا به خاطر بسپار"
    'path' => '/',
    'domain' => '',
    'secure' => $secure,
    'httponly' => true,
    'samesite' => 'Lax',
]);

ini_set('session.use_strict_mode', '1');    // شناسهٔ ناشناخته را رد می‌کند (جلوگیری از fixation)
ini_set('session.use_only_cookies', '1');   // شناسه در URL نه
ini_set('session.cookie_httponly', '1');
ini_set('session.gc_maxlifetime', (string) $gcLifetime);
session_start();
```

- `security.session.name` (پیش‌فرض `app_session`)، `lifetime_minutes = 120`، `secure` را در تولید پشت HTTPS حتماً true کنید (یا از تشخیص HTTPS استفاده می‌شود).
- `remember`/`remembered`: کوکی `app_remember=1` فقط ترجیح را نگه می‌دارد و راز نیست؛ عمر نشست را ۳۰ روز می‌کند.
- **fingerprint**: `sha256(UA | REMOTE_ADDR)` در `_fingerprint`؛ اگر عوض شود نشست نابود و نشست تازه بدون ورود ساخته می‌شود. (محدودیت پشت پروکسی در فایل ۳ آمده است.)

### چرخش شناسهٔ نشست — باگ و راه‌حل

- `regenerate()` برای **ورود** است: `session_regenerate_id(true)`؛ رکورد قبلی فوراً حذف می‌شود (جلوگیری از session fixation). در `Auth::login()` صدا زده می‌شود.
- `enforceTimeout()` در `Auth::touchActivity()` (روی مسیرهای `auth`) اجرا می‌شود:
  - انقضای بی‌کاری ۱۲۰ دقیقه (مگر remember).
  - `rotation_minutes` (پیش‌فرض ۱۵) → `rotate()`.
- `rotate()` با `session_regenerate_id(false)` شناسه را عوض می‌کند **ولی رکورد قبلی را نگه می‌دارد** و آن را در `_retired` با مهلت `rotation_grace_seconds` (پیش‌فرض ۵ ثانیه) ثبت می‌کند. فایل رکورد قبلی هم `touch` می‌شود تا GC خود PHP آن را بعد از مهلت جمع کند؛ درخواست بعدی `purgeRetired()` فایل منقضی را حذف می‌کند (حداکثر ۱۰ رکورد آخر).

**چه اتفاقی افتاده بود (مهم)**: قبلاً چرخش با `session_regenerate_id(true)` بود و رکورد قدیمی فوراً حذف می‌شد. صفحه‌ها و پولینگ چت/تماس به‌صورت موازی درخواست می‌فرستند؛ درخواست‌هایی که هنوز شناسهٔ قدیمی را داشتند با رکورد حذف‌شده به نشست خالی می‌رسیدند و `use_strict_mode` کوکی خالی تازه می‌داد که کوکی معتبر را بازنویسی می‌کرد → کاربر دقیقهٔ ۱۵ از حساب بیرون می‌افتاد. راه‌حل: grace period کوتاه (۵ ثانیه) به جای حذف فوری یا نگه‌داشتن ۱۲۰ دقیقه‌ای.

```php
private static function rotate(): void
{
    self::put('_rotated_at', time());     // قبل از چرخش تا درخواست همزمان دوباره نچرخاند
    $previousId = session_id();

    if (!session_regenerate_id(false)) {
        return;
    }

    self::put('_rotated_at', time());
    self::retire($previousId);            // ثبت شناسهٔ قبلی با مهلت ۵ ثانیه
}
```

`rotation_minutes = 0` فقط برای تست است (چرخش هر درخواست).

## احراز هویت (`core/Auth.php`)

- `attempt()`: کاربر با نام کاربری یا شمارهٔ موبایل `^09\d{9}$` (الگوی نمونه)؛ `password_verify`؛ `password_needs_rehash` و به‌روزرسانی هش؛ حساب غیرفعال/مسدود رد می‌شود (به‌جز ثبت‌نام تأییدنشده که مسیر ارسال کد تازه دارد).
- `login()`:
  - `Session::regenerate()` (حذف رکورد قبلی)
  - `auth_user_id`, `_last_activity`, `_rotated_at`
  - توکن تک‌نشستی: `bin2hex(random_bytes(32))` در نشست و `hash('sha256', $token)` در ستون `users.session_token`. در `user()` هر درخواست مقایسه با `hash_equals`؛ اگر توکن نشست با DB نخواند، کاربر خارج می‌شود. «خروج از همهٔ دستگاه‌ها» با عوض‌کردن این توکن انجام می‌شود.
  - ثبت `user_sessions` و `user_activities`.
- `logout()`: ثبت رویداد، `Session::destroy()` (پاک‌کردن `$_SESSION`، حذف کوکی با پارامترهای امن، `session_destroy`).
- `mustChangePassword()` + میان‌افزار `password.changed`: اگر `users.must_change_password = 1` باشد همهٔ مسیرها به `/password/change` هدایت می‌شوند (به‌جز خود تغییر رمز و خروج).
- `verified` middleware: `is_active === 1`.
- نقش و مجوز: `role` و `permission` middleware روی گروه‌های `/admin`, `/operator`, `/dashboard`؛ `Auth::can()` با `role_user` و `permission_role`؛ `super_admin` همه‌کاره.
- **در `Auth::user()`** اگر کاربر حذف/غیرفعال شده باشد شناسهٔ نشست از session پاک می‌شود.

## ورود با کد پیامکی و بازیابی رمز

- کد یک‌بارمصرف با هش ذخیره می‌شود، بعد از ۵ تلاش یا انقضا باطل است (جزئیات در `OtpService` و فایل ۲).
- مسیرهای `verify-otp` و `reset-password` با throttle محافظت شده‌اند؛ `guest` middleware جلوی ورود کاربر لاگین‌شده به صفحات ورود/ثبت‌نام را می‌گیرد.
- شناسهٔ کاربر در حال ثبت‌نام/بازیابی در session (`pending_user_id`, `reset_user_id`) و پس از پایان پاک می‌شود.

## کنترلر ورود

- پاسخ قفل ورود `HttpException(429)` و ثبت `Log::security('auth.lockout')` با شناسهٔ ماسک‌دار.
- `sanitizeOld()` در `Application.php` هنگام خطای اعتبارسنجی `password`, `password_confirmation`, `_token`, `otp` را از ورودی قدیمی بازگردانده‌شده حذف می‌کند.
- خطای 419 توکن CSRF نشست را پاک می‌کند تا صفحهٔ بعدی توکن تازه بگیرد.
