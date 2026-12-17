---
name: star-web-security
description: لایه‌های امنیتی وب که در یک پروژهٔ نمونهٔ PHP پیاده و آزمایش شده‌اند (هدرهای امنیتی و CSP، گارد ضد اسکنر و سیل درخواست، محدودیت نرخ، تشخیص IP واقعی از پروکسی، چرخش نشست، CSRF، آپلود امن، جلوگیری از IDOR، .htaccess، noindex، سپر سمت کلاینت و سخت‌سازی نصب‌کننده). وقتی می‌خواهید یک پروژهٔ PHP یا وب جدید را سخت‌سازی کنید، امنیت یک سایت موجود را مرور کنید، یا هدر/گارد/نشست/آپلود/CSRF/IDOR را پیاده کنید از این اسکیل استفاده کنید. Use when hardening a PHP web app, adding security headers/CSP, a scanner guard, rate limiting, trusted-proxy IP detection, secure session rotation, CSRF, secure uploads, IDOR checks, or .htaccess hardening.
---

# Star Web Security

این اسکیل همهٔ کارهای امنیتی وب را که در یک پروژهٔ نمونه (PHP 8.1 بدون فریم‌ورک، Apache، MySQL/MariaDB) انجام و اصلاح شده جمع می‌کند. نام کلاس‌ها، فایل‌ها، کلیدهای تنظیمات و مقادیر نمونه‌اند و باید با ساختار پروژهٔ مقصد هماهنگ شوند.

> اصل کلی: امنیت واقعی از سمت سرور می‌آید (احراز هویت، مجوز مالکیت، اعتبارسنجی ورودی، آپلود امن، نشست درست، محدودیت نرخ). لایهٔ سمت کلاینت و پنهان‌کردن فقط هزینهٔ کار مهاجم را بالا می‌برد و مرز امنیتی نیست. هر چیزی که مرورگر نمایش می‌دهد برای صاحب مرورگر قابل خواندن است؛ پس رمز، قیمت و منطق کسب‌وکار باید روی سرور بماند.

## ترتیب پیاده‌سازی

1. **HTTPS و امنیت زیرساخت**: گواهی TLS، پورت‌های باز فقط ۸۰/۴۴۳، دیتابیس فقط روی loopback، پنهان‌کردن سرور اصلی با تونل/فایروال (اگر لازم است).
2. **تنظیمات مرکزی**: فایل `config/security.php` و متغیرهای محیطی (بخش ۸).
3. **هدرهای امنیتی**: در `core/Application.php` → `securityHeaders()` و در `.htaccess` برای فایل‌های استاتیک و صفحات خطا (بخش ۱).
4. **`.htaccess` ریشه، `public` و `storage`**: بستن دسترسی به پوشه‌های داخلی و پسوندهای حساس، ممنوعیت TRACE، حذف X-Powered-By (بخش ۵).
5. **گارد پیش از روتر**: `App\Services\RequestGuardService`، جدول `request_guard`، تنظیم `scanner_agents` و `blocked_cidrs` (بخش ۲).
6. **IP واقعی و محدودیت نرخ**: `Core\Request::ip()` با پروکسی مورد اعتماد و CIDR، `ThrottleMiddleware`، محدودیت ورود و OTP (بخش ۳ و ۴).
7. **نشست**: `core/Session.php` با چرخش دوره‌ای و مهلت کوتاه برای رکورد قبلی، `Auth::login`، توکن تک‌نشستی (بخش ۴).
8. **CSRF**: فعال‌سازی پیش‌فرض روی همهٔ متدهای تغییردهنده در `core/Router.php` و `core/Csrf.php` (بخش ۷).
9. **آپلود امن و جلوگیری از IDOR**: `App\Services\FileStorageService` و بررسی مالکیت در کنترلرها (بخش ۷).
10. **نصب‌کننده و فایل‌های تشخیصی**: قفل نصب، محدودیت تلاش، حذف `public/check.php` پس از راه‌اندازی (بخش ۵ و ۷).
11. **سپر سمت کلاینت (اختیاری)**: `public/assets/js/shield.js` فقط به‌عنوان بازدارنده (بخش ۶).
12. **noindex و robots**: صفحات خطا، پنل‌ها و `check.php` (بخش ۵).
13. **چک‌لیست تست**: بخش ۹ را اجرا کنید.

## لایه‌ها و فایل‌های مرجع

| موضوع | فایل مرجع | کد نمونه |
|---|---|---|
| هدرها، HSTS، CSP، حذف بنر | `references/01-headers-and-csp.md` | `core/Application.php::securityHeaders()` |
| گارد ضد اسکنر و سیل، جدول و سیاست بلاک | `references/02-request-guard-and-throttle.md` | `app/Services/RequestGuardService.php`, `app/Middleware/ThrottleMiddleware.php`, `config/security.php` |
| IP واقعی از پروکسی و CIDR | `references/03-real-ip-and-proxy.md` | `core/Request.php::ip()`, `isTrustedProxy()` |
| نشست، ورود، OTP، قفل حساب | `references/04-session-and-auth.md` | `core/Session.php`, `core/Auth.php`, `app/Controllers/AuthController.php`, `app/Services/OtpService.php` |
| `.htaccess`ها، فایل‌های حساس، noindex، تونل/nmap | `references/05-htaccess-and-files.md` | `.htaccess`, `public/.htaccess`, `storage/**/.htaccess`, `app/Controllers/SeoController.php`, `public/check.php` |
| سپر سمت کلاینت و تاریخچهٔ حذف قفل DevTools | `references/06-client-shield.md` | `public/assets/js/shield.js`, `public/assets/css/app.css` |
| CSRF، آپلود امن، رمزنگاری، IDOR، نصب‌کننده | `references/07-uploads-csrf-idor.md` | `core/Csrf.php`, `core/Crypto.php`, `app/Services/FileStorageService.php`, `app/Controllers/InstallController.php` |
| جدول تنظیمات و متغیرهای محیطی | `references/08-config-and-env.md` | `config/security.php`, `config/app.php`, `.gitignore` |
| چک‌لیست تست | `references/09-checklist.md` | — |
| اشتباه‌ها و درس‌ها | `references/10-lessons.md` | — |

## قواعد ثابت این الگو

- **پیش‌فرض بسته**: هر مسیر تغییردهنده CSRF دارد مگر با `no-csrf` صریح (در کد نمونه فقط `POST /v/{token}` که با توکن یک‌بارمصرف کار می‌کند و همان‌جا بررسی Origin دارد).
- **بررسی مالکیت در هر کنترلر**: فقط صاحب رکورد یا نقش مجاز. برای «پیدا نشد» و «مالک نیست» پاسخ یکسان بده تا وجود رکورد لو نرود.
- **اعتبارسنجی سمت سرور**: نوع واقعی فایل با `finfo`، اندازه، `is_uploaded_file`، نام تصادفی، ذخیره خارج از وب‌روت.
- **محدودیت نرخ بر اساس کاربر برای کاربران واردشده** و بر اساس حساب/IP برای ورود؛ نه فقط IP مشترک که کاربران پشت NAT را قطع می‌کند.
- **خطا را پنهان کن، لاگ کن**: `display_errors=0` در تولید، لاگ با حذف فیلدهای حساس (`password`, `otp`, `token`, `national_id`).
- **هیچ راز و اعتبارنامه‌ای در کد یا مخزن نباشد**: فایل‌های `*.local.php`، `storage/private/app.key`، `installed.lock` و لاگ‌ها در `.gitignore`.
- **هر جایی که رفتار کد با مستندات فرق دارد، کد را درست بگیر و اختلاف را ثبت کن** (نمونه: `config/security.php` کلید `x_frame_options` دارد ولی `Application::securityHeaders()` مقدار `SAMEORIGIN` را ثابت می‌فرستد).
