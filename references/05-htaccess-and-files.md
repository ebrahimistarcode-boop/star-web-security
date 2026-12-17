# ۵. `.htaccess`، فایل‌های حساس، noindex، robots، تونل/API و nmap

## `.htaccess` ریشه

مسیر: `.htaccess` (ریشهٔ پروژه). پروژه می‌تواند در ریشهٔ وب‌روت یا یک زیرپوشه (مثل `/app/`) کار کند و همه‌چیز را به `public/index.php` می‌فرستد.

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On

    # TRACE فقط برای Cross-Site Tracing است؛ این برنامه هیچ نیازی ندارد.
    RewriteCond %{REQUEST_METHOD} ^TRACE$
    RewriteRule .* - [F,L]

    # هرگز داخل برنامه را لو نده.
    RewriteRule ^(app|core|config|routes|resources|storage|database|bootstrap|vendor)(/|$) - [F,L]

    # فایل‌های public مستقیم سرو شوند.
    RewriteRule ^public/ - [L]

    # بقیه به فرانت‌کنترلر.
    RewriteRule ^$ public/index.php [L]
    RewriteRule ^(.*)$ public/$1 [L]
</IfModule>

DirectoryIndex public/index.php

<FilesMatch "\.(sql|log|key|lock|zip|tar|gz|tgz|bak|old|ini|env|json|md|dist)$">
    Require all denied
</FilesMatch>

<IfModule mod_headers.c>
    Header always unset X-Powered-By
    Header always unset X-AspNet-Version
    Header always unset X-AspNetMvc-Version
    Header set X-Content-Type-Options "nosniff"
    Header set X-Frame-Options "SAMEORIGIN"
    Header set Referrer-Policy "strict-origin-when-cross-origin"
    Header set X-Permitted-Cross-Domain-Policies "none"
</IfModule>

Options -Indexes
```

- اگر `mod_rewrite` نباشد، `/public/index.php` مستقیم در دسترس است (در توضیح کد آمده).
- `FilesMatch` پسوندهای `json`، `md`، `dist` و ... را هم می‌بندد (فایل‌های مستندات و بیلد نباید لو بروند). دقت کنید فایل‌های عمومی ضروری با این پسوندها را در `public/` سرو می‌کنید نه ریشه؛ قانون در ریشه اعمال می‌شود ولی در `public/.htaccess` هم قانون جدا دارد.
- **بهتر از این الگو در پروژهٔ جدید**: اگر دسترسی دارید، DocumentRoot را مستقیماً روی `public/` بگذارید تا `app/`, `config/`, `storage/` اصلاً زیر وب‌روت نباشند. `.htaccess` لایهٔ دوم است.

## `public/.htaccess`

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} -f [OR]
    RewriteCond %{REQUEST_FILENAME} -d
    RewriteRule ^ - [L]
    RewriteRule ^ index.php [L]
</IfModule>

<IfModule mod_mime.c>
    AddType font/woff2 .woff2
    AddType font/woff .woff
    AddType image/svg+xml .svg
</IfModule>

Options -Indexes

<IfModule mod_headers.c>
    Header always unset X-Powered-By
    Header always unset X-AspNet-Version
    Header set X-Content-Type-Options "nosniff"
    Header set X-Frame-Options "SAMEORIGIN"
    Header set Referrer-Policy "strict-origin-when-cross-origin"
    Header set X-Permitted-Cross-Domain-Policies "none"
    Header set Cross-Origin-Resource-Policy "same-origin"
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains" env=HTTPS
</IfModule>

<FilesMatch "^\.">
    Require all denied
</FilesMatch>
```

- فایل‌های استاتیک مستقیم سرو می‌شوند، پس هدرهای امنیتی باید اینجا هم ست شوند.
- HSTS با `env=HTTPS` فقط روی HTTPS.
- نقطه‌فایل‌ها (`.env`, `.git`) رد می‌شوند.

## پوشه‌های خصوصی و `.htaccess` داخلی

فایل‌های نمونه:

- `storage/private/.htaccess` و `storage/logs/.htaccess`: `Require all denied`
- `storage/private/forms/.htaccess` و `storage/private/software/.htaccess`: `Require all denied` + `Deny from all` (سازگاری Apache 2.2/2.4)
- `FileStorageService::move()` هنگام اولین آپلود `storage/private/.htaccess` را خودش می‌سازد (لایهٔ اضافی).
- آپلودها با نام تصادفی `bin2hex(random_bytes(16)) . '.' . $extension` ذخیره و `chmod 0640` می‌شوند.
- `public/uploads/` نباید محل نگهداری فایل‌های خصوصی باشد. اگر در پروژهٔ جدید آپلود عمومی در وب‌روت دارید، حتماً `.htaccess` با `Require all denied`، ممنوعیت اجرای PHP (`php_flag engine off` یا `RemoveHandler`) و نام تصادفی بگذارید — یا بهتر، فایل را بیرون وب‌روت نگه دارید و با کنترلر و هدرهای امن stream کنید.

### استریم فایل خصوصی (`FileStorageService::stream`)

```php
$safeName = preg_replace('/[^\p{L}\p{N}._-]/u', '_', $downloadName) ?: 'file';
header('Content-Type: ' . $mime);
header('Content-Length: ' . $size);
header('Content-Disposition: ' . ($inline ? 'inline' : 'attachment') . '; filename="' . $safeName . '"');
header('X-Content-Type-Options: nosniff');
header('Cache-Control: private, no-store, max-age=0');
readfile($absolutePath);
exit;
```

`absolutePath()` هم `..` و `\` را حذف می‌کند و مسیر را به `storage/private` محدود می‌کند. کنترل دسترسی (مالک/کارمند/مدیر) باید **قبل** از stream و در کنترلر انجام شود.

## noindex و robots

- `App\Services\SeoService::noindex()` در صفحه‌های خطای ۴۰۴/۵۰۰ استفاده می‌شود: `robots = noindex,nofollow`.
- `SeoController::robots()` مسیرهای `/robots.txt`:
  - `User-agent: *` / `Allow: /`
  - `Disallow: /dashboard`, `/operator`, `/admin`, `/install`, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify-otp`, `/password/`, `/payment/`, `/v/`, `/logout`
  - `Sitemap: <absolute>/sitemap.xml`
- `public/check.php`: هدر `X-Robots-Tag: noindex, nofollow` و `Cache-Control: no-store, private`.
- برای پنل‌ها و صفحات خصوصی در پروژهٔ جدید متا `noindex,nofollow` یا هدر `X-Robots-Tag` را هم بگذارید؛ `robots.txt` مانع ایندکس‌شدن نمی‌شود، فقط مانع خزیدن است (و صفحات را ایندکس نمی‌کند اگر محتوا از جای دیگر لینک نشده باشد).

## فایل تشخیصی `public/check.php`

- فقط می‌خواند (کانفیگ، دسترسی پوشه‌ها، اتصال دیتابیس، لاگ‌ها) و چیزی تغییر نمی‌دهد.
- برای جلوگیری از دیدن مسیر سرور و نام دیتابیس از اینترنت: بعد از نصب فقط از localhost (`127.0.0.1`, `::1`, یا IP خالی) قابل خواندن است؛ در غیر این صورت `403`. قبل از نصب (نبود `installed.lock`) برای پشتیبانی از راه دور باز است.
- در پروژهٔ جدید: بعد از رفع مشکل حتماً فایل را حذف کنید یا حتی بهتر اصلاً در بستهٔ تولیدی قرار ندهید.

## فایل‌های حساس و مدیریت رازها

- `config/database.local.php` (اعتبارنامهٔ دیتابیس، تولیدشده توسط نصب‌کننده، `chmod 0640`)
- `config/sms.local.php` (نام کاربری و کلید پیامک)
- `storage/private/app.key` (کلید AES-256-GCM، `chmod 0600`)
- `storage/private/installed.lock`
- `storage/logs/*.log`، `storage/uploads/*`، `storage/cache/*`، `storage/private/documents/*`, `storage/private/videos/*`
- `.env`, `.dev.vars`, `vendor/`, `.tools/`, `node_modules/`

همه در `.gitignore` هستند. هرگز رمز دیتابیس، رمز پنل پیامک، کلید، IP یا دامنهٔ شخصی را در کد، مستندات، اسکیل یا مخزن عمومی نگذارید. `Log` فیلدهای `password`, `password_confirmation`, `otp`, `token`, `_token`, `code_hash`, `national_id` را با `[redacted]` جایگزین می‌کند؛ هر فیلد حساس جدید را به `Log::REDACT` اضافه کنید.

## تونل، API و nmap (جمع‌بندی گفتگو)

- **nmap پورت‌های باز را همیشه می‌بیند**. اگر سایت روی ۸۰/۴۴۳ عمومی است، بستن یا مخفی‌کردن آن یعنی از دسترس خارج شدن سایت. «خارج شدن از حالت nmap» برای یک سرویس وب عمومی ممکن نیست.
- کاری که واقعاً کمک می‌کند:
  1. **مخفی‌کردن سرور اصلی (origin)**: ترافیک از تونل/CDN (مثلاً Cloudflare Tunnel) بیاید تا IP و پورت واقعی سرور از بیرون دیده نشود. شرطش این است که فایروال سرور فقط اتصال تونل را بپذیرد وگرنه IP مستقیم تونل را دور می‌زند. این تصمیم زیرساختی و مستقل از کد است.
  2. **بستن پورت‌های غیرضروری**: فقط ۴۴۳ (و ۸۰ برای ریدایرکت)؛ دیتابیس (۳۳۰۶) فقط روی `127.0.0.1`؛ پنل‌های دیتابیس و پورت‌های توسعه هرگز عمومی نباشند.
  3. **پنهان‌کردن بنر سرور**: `ServerTokens Prod` و `ServerSignature Off` در Apache (کاهش fingerprint، نه مخفی‌شدن). این تنظیم در سرور در `httpd.conf`/`apache2.conf` اعمال می‌شود.
  4. **محافظت روی خود API**: در کد نمونه همهٔ مسیرهای `/api/*` در `routes/api.php` داخل گروه با middleware `auth` هستند؛ throttle روی آپلودها؛ بررسی Origin؛ پاسخ یکسان برای «پیدا نشد» و «مالک نیست» تا وجود رکورد لو نرود.
  5. **WAF/محدودیت نرخ لبه**: جلوی اسکن و فازینگ را می‌گیرد، ولی مسیرها را نامرئی نمی‌کند.
- نتیجه: تونل IP/پورت سرور اصلی را پنهان می‌کند، ولی دامنه و مسیرهای API همیشه قابل کشف‌اند. امنیت واقعی از احراز هویت، مجوز مالکیت، throttle و به‌روز نگه داشتن وابستگی‌ها می‌آید.
