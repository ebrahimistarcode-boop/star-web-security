# ۱. هدرهای امنیتی، HSTS و CSP

کد مرجع: `core/Application.php` → `securityHeaders()` و `isHttps()`.
هدرها در `boot()` بعد از شروع نشست و بررسی حالت تعمیر، و پیش از مسیریابی فرستاده می‌شوند.

## چه هدرهایی و چرا

| هدر | مقدار پیشنهادی | دلیل |
|---|---|---|
| `X-Powered-By` | `header_remove` | نسخهٔ PHP و ASP.NET را لو نده. `expose_php=Off` در php.ini مکمل آن است. |
| `X-AspNet-Version` | `header_remove` | حذف اثر سرور |
| `X-Content-Type-Options` | `nosniff` | جلوگیری از حدس نوع فایل توسط مرورگر |
| `X-Frame-Options` | `SAMEORIGIN` | جلوگیری از Clickjacking |
| `X-XSS-Protection` | `0` | فیلتر قدیمی مرورگر می‌تواند خودش آسیب‌زا باشد؛ CSP کار را می‌کند |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | نشت مسیر و پارامتر به سایت دیگر |
| `Permissions-Policy` | `camera=(self), microphone=(self), geolocation=()` | فقط خود سایت به دوربین و میکروفون دسترسی دارد (برای ضبط ویدیوی احراز هویت لازم است؛ در سایت جدید محدودترش کنید) |
| `X-Permitted-Cross-Domain-Policies` | `none` | جلوگیری از خواندن فایل‌های سیاستی توسط Flash/PDF قدیمی |
| `Cross-Origin-Opener-Policy` | `same-origin` | جداسازی پنجره از سایت‌های دیگر |
| `Cross-Origin-Resource-Policy` | `same-origin` | جلوگیری از جاسازی منابع این سایت در سایت دیگر |
| `X-DNS-Prefetch-Control` | `off` | جلوگیری از DNS prefetch ناخواسته |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | فقط روی HTTPS فرستاده شود |
| `Content-Security-Policy` | رشتهٔ زیر | محدودکردن منابع اجرا و ارتباط |

## HSTS

```php
$maxAge = (int) config('security.headers.hsts_max_age', 31536000);
if ($maxAge > 0 && $this->isHttps()) {
    $value = 'max-age=' . $maxAge;
    if ((bool) config('security.headers.hsts_include_subdomains', true)) {
        $value .= '; includeSubDomains';
    }
    header('Strict-Transport-Security: ' . $value);
}
```

- HSTS فقط روی HTTPS معنا دارد و مرورگر روی HTTP آن را نادیده می‌گیرد؛ پس روی میزبان توسعهٔ HTTP فرستاده نمی‌شود.
- با `HSTS_MAX_AGE=0` می‌توان خاموشش کرد. مراقب باشید: پس از یک بار ارسال با `includeSubDomains`، زیردامنه‌های HTTP هم مجبور به HTTPS می‌شوند.
- تشخیص HTTPS در کد نمونه: `$_SERVER['HTTPS']` غیر از `'off'` یا پورت `443`. اگر پشت پروکسی TLS-terminating هستید، `trusted_proxies` و هدر پروکسی را در این تشخیص هم لحاظ کنید (یا `APP_URL` و پیکربندی وب‌سرور).

## CSP

مقدار فعلی در `Application.php`:

```
default-src 'self';
img-src 'self' data: blob: https://badge.example.net https://*.badge.example.net;
media-src 'self' blob:;
font-src 'self' data:;
style-src 'self' 'unsafe-inline';
script-src 'self' https://badge.example.net https://*.badge.example.net;
connect-src 'self' https://*.badge.example.net;
frame-src 'self' https://badge.example.net https://*.badge.example.net;
frame-ancestors 'self';
base-uri 'self';
form-action 'self';
object-src 'none'
```

- دامنه‌های `badge.example.net` فقط نمونهٔ یک نشان یا ابزار شخص ثالث‌اند. در پروژهٔ جدید آن‌ها را بردارید و منابع واقعی خود را جایگزین کنید (مثلاً اگر Google Analytics دارید، `script-src` و `connect-src` باید `https://www.googletagmanager.com` و `https://www.google-analytics.com` را اجازه دهند).
- `object-src 'none'` و `base-uri 'self'` و `form-action 'self'` جلوی `<object>`، `<base>` تزریقی و ارسال فرم به مقصد مهاجم را می‌گیرند.
- `frame-ancestors 'self'` جای مدرن‌تر `X-Frame-Options` است؛ هر دو را نگه دارید.
- فقط روی HTTPS، `; upgrade-insecure-requests` اضافه می‌شود (روی HTTP بی‌اثر است).

```php
$csp = "default-src 'self'; ... ; object-src 'none'";

if ($this->isHttps()) {
    $csp .= '; upgrade-insecure-requests';
}

header('Content-Security-Policy: ' . $csp);
```

## دام CSP و اسکریپت inline (مهم)

- `script-src 'self'` اسکریپت inline و attributeهای `onclick`/`onsubmit` را **مسدود می‌کند**.
- در کد نمونه اسکریپت‌ها به فایل‌های جدا منتقل شدند (`app.js`, `validation.js`, `shield.js`, ...) و در `.htaccess` هم فقط همین سبک استفاده می‌شود.
- با این حال در کد نمونه هنوز دو اسکریپت inline وجود دارد: یکی در قالب سرصفحه برای کد Analytics (`gtag`) و JSON-LD، و یکی در یک صفحهٔ مدیریتی برای پرکردن لیست شهرها. اینها با CSP فعلی مسدود می‌شوند. راه‌حل درست: انتقال به فایل `.js` جدا، یا استفاده از nonce/hash و افزودن nonce به CSP. JSON-LD با `type="application/ld+json"` داده است نه کد، ولی مرورگرها بسته به نسخه با CSP به آن هم سخت می‌گیرند؛ یا آن را با nonce بفرستید یا از یک مسیر/اسکریپت جدا سرو کنید.
- اگر `style-src` را سخت‌تر می‌کنید، استایل‌های inline (خصوصاً attributeهای `style=` و CSS inline در قالب‌ها) را اول به کلاس/فایل منتقل کنید؛ در کد نمونه `'unsafe-inline'` برای استایل باقی مانده است.
- بعد از هر تغییر CSP کنسول مرورگر را ببینید؛ یک بلاک شدن اسکریپت می‌تواند فرم، آپلود یا پرداخت را بی‌صدا خراب کند.

## هدرها روی فایل‌های استاتیک و صفحات خطا

هدرهای PHP روی فایل‌های استاتیک که Apache مستقیم سرو می‌کند اعمال نمی‌شود. برای همین در `.htaccess` ریشه و `public/.htaccess` با `mod_headers` همان هدرها (بدون CSP کامل) ست می‌شوند و `X-Powered-By` و `X-AspNet-Version` unset می‌شود. جزئیات در `05-htaccess-and-files.md`.

## نکتهٔ تنظیمات

در `config/security.php` کلیدهای `headers.x_frame_options` و `headers.referrer_policy` هست، اما `securityHeaders()` از آن‌ها استفاده نمی‌کند و مقدار ثابت می‌فرستد. یا کد را به خواندن از config تغییر دهید یا بدانید که این دو کلید فعلاً بی‌اثرند.
