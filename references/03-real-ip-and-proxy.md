# ۳. تشخیص IP واقعی پشت پروکسی (با پشتیبانی CIDR)

کد مرجع: `core/Request.php` → `ip()` و `isTrustedProxy()`.
تنظیم: `config/security.php` → `trusted_proxies` (از `TRUSTED_PROXIES`، پیش‌فرض `127.0.0.1,::1`).

## قاعده

هدرهای `X-Forwarded-For` و `X-Real-IP` **فقط وقتی** خوانده می‌شوند که `REMOTE_ADDR` (همسایهٔ مستقیم اتصال) در لیست پروکسی‌های مورد اعتماد باشد. در غیر این صورت کلاینت می‌تواند با فرستادن هدر جعلی، IP خود را عوض کند و throttle/گارد را دور بزند یا دیگری را بلاک کند.

```php
public function ip(): string
{
    $remote = (string) ($this->server['REMOTE_ADDR'] ?? '0.0.0.0');

    if (!self::isTrustedProxy($remote)) {
        return $remote;
    }

    $forwarded = trim((string) $this->header('X-Forwarded-For'));

    if ($forwarded === '') {
        $real = trim((string) $this->header('X-Real-IP'));
        return filter_var($real, FILTER_VALIDATE_IP) !== false ? $real : $remote;
    }

    foreach (array_reverse(explode(',', $forwarded)) as $candidate) {
        $candidate = trim($candidate);
        if ($candidate === '') continue;
        if (filter_var($candidate, FILTER_VALIDATE_IP) === false) break;
        if (self::isTrustedProxy($candidate)) continue;
        return $candidate;
    }

    return $remote;
}
```

## چرا از راست به چپ

هر پروکسی اتصال قبلی را به `X-Forwarded-For` اضافه می‌کند: `client, proxy1, proxy2`. اگر از چپ بخوانید، مهاجم می‌تواند ابتدای لیست را جعل کند. از راست شروع می‌کنیم، پروکسی‌های خودی را رد می‌کنیم و اولین IP غیرقابل‌اعتماد معتبر همان کلاینت واقعی است. اگر زنجیره ساختار خراب داشت (`filter_var` رد شد) بقیه را قبول نمی‌کنیم و به `REMOTE_ADDR` برمی‌گردیم.

## پشتیبانی CIDR

`isTrustedProxy()` هم IP ساده و هم محدوده (`10.0.0.0/8`, `172.16.0.0/12`, `fc00::/7`) را قبول می‌کند:

- با `inet_pton` هم IPv4 و هم IPv6.
- طول بایت‌ها باید یکی باشد (IPv4 با IPv6 مقایسه نشود).
- بیت‌ها با ماسک روی بایت مرزی بررسی می‌شوند (`$mask = (0xFF << (8 - $remainder)) & 0xFF`).

## پیکربندی درست

- اگر Cloudflare یا پروکسی/CDN دارید: بازه‌های CIDR اعلام‌شدهٔ همان سرویس را در `TRUSTED_PROXIES` بگذارید. **هرگز** `*` یا همهٔ IPها را مورد اعتماد نکنید.
- اگر سرور مستقیم به اینترنت است: پیش‌فرض loopback را نگه دارید یا خالی بگذارید.
- در `.env` یا تنظیم وب‌سرور: `TRUSTED_PROXIES="173.245.48.0/20,...,127.0.0.1,::1"` (مقدار نمونه؛ بازه‌ها را از مستندات سرویس خود بردارید).

## جاهایی که در کد نمونه هنوز `REMOTE_ADDR` مستقیم است (برای بازبینی در پروژهٔ جدید)

این موارد از `$request->ip()` استفاده نمی‌کنند و پشت پروکسی ممکن است IP پروکسی را ثبت کنند یا fingerprint نشست را اشتباه کنند:

- `core/Session.php::fingerprint()`: `hash('sha256', HTTP_USER_AGENT . '|' . REMOTE_ADDR)`. پشت CDN با IP متغیر پروکسی می‌تواند نشست را بی‌دلیل باطل کند؛ اگر پشت CDN هستید به IP واقعی یا فقط UA تغییر دهید.
- `core/Auth.php::login()`: `last_login_ip` و `user_sessions.ip_address` از `REMOTE_ADDR`.
- `app/Services/FileStorageService.php::logAccess()`، `app/Services/OtpService.php::issue()`، `core/Log.php` و سرویس ضبط ویدیو هم `REMOTE_ADDR` مستقیم دارند.
- `core/Csrf.php` بررسی Origin با `HTTP_HOST` انجام می‌شود، نه IP.

در پروژهٔ جدید همان ابتدا `Request::ip()` را تنها منبع IP کنید و این موارد را با آن جایگزین کنید (یا آگاهانه بپذیرید).
