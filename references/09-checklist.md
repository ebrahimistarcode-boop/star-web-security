# ۹. چک‌لیست تست امنیتی

این تست‌ها با کد بارش‌شده روی سرور محلی/آزمایشی اجرا شدند. روی محیط خودتان با curl/مرورگر تکرار کنید. هیچ دادهٔ تستی را در دیتابیس اصلی باقی نگذارید.

## هدرها و HTTPS

- [ ] پاسخ صفحهٔ اصلی هدرهای `X-Content-Type-Options: nosniff`، `X-Frame-Options: SAMEORIGIN`، `Referrer-Policy`، `Permissions-Policy`، `X-Permitted-Cross-Domain-Policies: none`، `Cross-Origin-Opener-Policy: same-origin`، `Cross-Origin-Resource-Policy: same-origin`، `X-DNS-Prefetch-Control: off` را دارد.
- [ ] `X-Powered-By` و `X-AspNet-Version` در پاسخ نیستند (هم صفحات PHP هم فایل استاتیک مثل `/assets/css/app.css`).
- [ ] روی HTTPS: `Strict-Transport-Security: max-age=31536000; includeSubDomains` و CSP دارای `upgrade-insecure-requests` است. روی HTTP: این دو فرستاده نمی‌شوند.
- [ ] CSP کنسول مرورگر خطای بلاک اسکریپت/استایل نمی‌دهد. اسکریپت‌های inline و `onclick=` را جست‌وجو کنید (`grep -R "<script" resources/views` جز اسکریپت‌های دارای `src` و JSON-LD).
- [ ] اگر ابزار سوم‌طرف (Analytics، نشان اعتماد، ...) دارید، دامنه‌هایش در CSP مجاز است و کار می‌کند.

## `.htaccess` و فایل‌های حساس

- [ ] درخواست `TRACE /` با ۴۰۳/۴۰۵ رد می‌شود.
- [ ] `/app/`, `/core/`, `/config/`, `/storage/`, `/database/`, `/routes/`, `/resources/`, `/vendor/` پاسخ ۴۰۳ می‌دهند.
- [ ] فایل‌هایی مثل `/README.md`, `/composer.json`, `/config/security.php`, `/storage/private/app.key`, `/storage/logs/app-*.log`، فایل `.env`، `.bak`، `.sql`، `.zip` از وب قابل خواندن نیستند.
- [ ] فهرست پوشه‌ها (`Options -Indexes`) در `/assets/` و `/uploads/` نمایش داده نمی‌شود.
- [ ] `public/check.php` از اینترنت بعد از نصب ۴۰۳ می‌دهد؛ در نهایت فایل حذف شده است.
- [ ] `public/uploads` خالی است یا دسترسی/اجرا بسته است.
- [ ] `config/*.local.php` و `storage/private/app.key` مجوز محدود (`0640`/`0600`) دارند و در git نیستند (`git status --ignored`).

## گارد ضد اسکنر و سیل

- [ ] درخواست با UA `sqlmap/...` یا `Mozilla/5.0 (compatible; SecurityHeaders/2.0)` یا `urlscan` → `403` با متن `Forbidden` و بدون قالب سایت.
- [ ] درخواست به `/.env`, `/wp-admin`, `/phpmyadmin`, `/config/...`, `/backup.zip` → ۴۰۳ (probe) و بعد از ۴ probes همان IP بلاک می‌شود.
- [ ] query شامل `union select` یا `../` → probe حساب می‌شود.
- [ ] UA خالی → probe.
- [ ] بیش از ۲۴۰ درخواست ناشناس در ۶۰ ثانیه از یک IP → بلاک سیل با ۴۰۳ (و `Retry-After`).
- [ ] کاربر لاگین‌شده از گارد معاف است ولی throttle مسیرش کار می‌کند.
- [ ] `request_guard` بعد از تست پاک‌سازی شود (`DELETE FROM request_guard WHERE ip = ...`).
- [ ] با `SECURITY_GUARD=0` گارد خاموش می‌شود.
- [ ] اگر جدول `request_guard` نبود، گارد بدون خطای ۵۰۰ جدول را می‌سازد یا رد می‌شود (`guard.unavailable` در لاگ).

## IP واقعی و throttle

- [ ] درخواست مستقیم با هدر جعلی `X-Forwarded-For: 1.2.3.4` وقتی `REMOTE_ADDR` مورد اعتماد نیست → IP همان `REMOTE_ADDR` است.
- [ ] از پروکسی مورد اعتماد (`TRUSTED_PROXIES` شامل IP/CIDR آن): زنجیرهٔ `client, proxy` از راست خوانده می‌شود و IP کلاینت واقعی برمی‌گردد.
- [ ] زنجیرهٔ خراب (`X-Forwarded-For: garbage` یا IP نامعتبر) → برمی‌گردد به `REMOTE_ADDR`.
- [ ] `X-Real-IP` فقط وقتی `X-Forwarded-For` نباشد استفاده می‌شود و باید IP معتبر باشد.
- [ ] دو کاربر لاگین‌شدهٔ مختلف با یک IP، هر کدام سهم throttle خودشان را دارند (429 یکی روی دیگری اثر ندارد).
- [ ] تلاش ورود اشتباه ۵ بار برای یک حساب → 429 به مدت ۱۵ دقیقه؛ حساب‌های دیگر همان IP قفل نمی‌شوند (تا سقف ۵۰).
- [ ] مقادیر CIDR معتبر و نامعتبر (بیت خارج از بازه، IPv4 با IPv6) باعث خطای ۵۰۰ نمی‌شوند.

## نشست و ورود

- [ ] کوکی نشست `HttpOnly`، `SameSite=Lax`، و روی HTTPS `Secure` دارد؛ `use_strict_mode` فعال است.
- [ ] پس از ورود، شناسهٔ نشست عوض می‌شود (`Session::regenerate`).
- [ ] چرخش نشست هر ۱۵ دقیقه (یا با `SESSION_ROTATION_MINUTES`) انجام می‌شود و درخواست‌های موازی با شناسهٔ قبلی در ۵ ثانیهٔ مهلت کاربر را بیرون نمی‌اندازند (تست پولینگ چت/داشبورد با چند درخواست همزمان).
- [ ] پس از پایان مهلت `rotation_grace_seconds`، رکورد قبلی حذف می‌شود و دیگر پذیرفته نمی‌شود.
- [ ] خروج یا «خروج از همهٔ دستگاه‌ها» توکن `session_token` را عوض می‌کند و نشست‌های قدیمی را باطل می‌کند.
- [ ] کاربر با `must_change_password = 1` تا تغییر رمز به `password/change` هدایت می‌شود.
- [ ] نشست با UA/IP عوض‌شده باطل می‌شود (fingerprint).
- [ ] حساب با ۵ درخواست OTP در ۲۴ ساعت مسدود می‌شود؛ فاصلهٔ ارسال مجدد ۱۲۰ ثانیه رعایت می‌شود.
- [ ] رمز عبور فقط با هش (`password_hash`) ذخیره و با `password_verify` بررسی می‌شود.

## CSRF

- [ ] POST بدون `_token`/`X-CSRF-Token` → ۴۱۹ (یا JSON 419).
- [ ] POST با توکن اشتباه → ۴۱۹.
- [ ] POST از Origin متفاوت (با توکن معتبر) → ۴۱۹.
- [ ] توکن با `hash_equals` مقایسه می‌شود و ۳۲ بایت تصادفی است.
- [ ] مسیرهای `no-csrf` فقط همان‌هایی هستند که توکن/امضای جایگزین قوی دارند (در کد نمونه `POST /v/{token}`).

## آپلود و IDOR

- [ ] فایل PHP با نام `x.jpg` و محتوای PHP → رد می‌شود (MIME واقعی `text/x-php` یا `application/x-httpd-php` نیست در سفیدلیست؛ و برای تصویر `getimagesize` هم رد می‌کند).
- [ ] فایل jpg واقعی با پسوند `.php` → نوع واقعی تصویر است ولی پسوند ذخیره‌شده از MIME سفیدلیست (`jpg`) انتخاب می‌شود؛ در `storage/private` اجرا نمی‌شود.
- [ ] فایل بزرگ‌تر از سقف → خطای حجم؛ آپلود با `UPLOAD_ERR` نامعتبر → رد.
- [ ] فایل ذخیره‌شده نام تصادفی و `storage/private/...` دارد و از وب قابل دسترسی مستقیم نیست؛ `storage/private/.htaccess` وجود دارد.
- [ ] آپلود به `public/uploads` نمی‌رود.
- [ ] کاربر A با تغییر `{id}` رکورد/فایل/ویدیو/پیام/تیکت کاربر B را نمی‌بیند یا تغییر نمی‌دهد (۴۰۳/۴۰۴ بدون افشای وجود رکورد).
- [ ] کارمند رکورد گروه دیگری را نمی‌بیند (`staff.foreign_record_access` در لاگ امنیتی).
- [ ] مدیر فقط فایل/ویدیوی متعلق به همان رکورد را می‌بیند (`request_id` تطابق).
- [ ] لینک `/v/{token}`: توکن نامعتبر ۴۰۴؛ استفاده‌شده ۴۱۰؛ منقضی ۴۱۰؛ ارسال token اشتباه یا Origin غریبه رد می‌شود؛ توکن در DB فقط هش `sha256` است.
- [ ] در API پیام «یافت نشد» و «مالک نیست» یکسان است.
- [ ] `check.php` مسیر سرور/نام دیتابیس را به کاربر غیر localhost بعد از نصب نشان نمی‌دهد.

## خطا، لاگ و noindex

- [ ] `APP_DEBUG=false` است و خطای ۵۰۰ جزئیات فنی/stack trace نشان نمی‌دهد.
- [ ] خطای اعتبارسنجی رمز/OTP/توکن را در input قدیمی برنمی‌گرداند.
- [ ] فایل لاگ فیلدهای `password`, `otp`, `token`, `national_id` را redact می‌کند.
- [ ] صفحات خطا و پنل‌ها `robots: noindex,nofollow` دارند (`SeoService::noindex`).
- [ ] `/robots.txt` مسیرهای `/dashboard`, `/staff`, `/admin`, `/install`, `/login`, `/v/`, `/checkout/` و ... را Disallow کرده و به `Sitemap` اشاره دارد.
- [ ] `/sitemap.xml` فقط مسیرهای عمومی را دارد.

## نصب‌کننده

- [ ] بعد از نصب، `/install` به `/login` می‌رود.
- [ ] اگر `installed.lock` پاک شود ولی دیتابیس کاربر دارد، نصب مجدد رد می‌شود.
- [ ] بیش از ۸ تلاش نصب از یک IP در ۱۰ دقیقه → ۴۲۹.
- [ ] `config/database.local.php` با `0640` نوشته می‌شود و از وب خوانده نمی‌شود.

## سپر سمت کلاینت (اختیاری)

- [ ] `shield.js` با خطای ۲۰۲/۲۰۰ سرو می‌شود (در Apache از `public/.htaccess`؛ در `php -S` ممکن است به‌خاطر هارنس ۴۰۴ بدهد).
- [ ] روی صفحات عمومی راست‌کلیک/کپی بسته است ولی در فیلد ورودی کپی/چسباندن کار می‌کند.
- [ ] در پنل (`body.panel-body`) انتخاب و کپی آزاد است.
- [ ] هیچ قفل تار/DevTools یا صفحهٔ Escape وجود ندارد (طبق تصمیم فعلی).
- [ ] تغییر زوم مرورگر صفحه را قفل نمی‌کند.
