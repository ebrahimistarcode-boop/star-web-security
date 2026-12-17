# ۷. CSRF، آپلود امن، رمزنگاری داده، IDOR و بازبینی مسیرهای نفوذ

## CSRF

کد مرجع: `core/Router.php`, `core/Csrf.php`, `app/Helpers/functions.php` (`csrf_token()`, `csrf_field()`).

- `Router::add()` برای **هر** متد `POST`, `PUT`, `PATCH`, `DELETE` به‌طور پیش‌فرض middleware `csrf` را اضافه می‌کند؛ مگر اینکه مسیر صریحاً `no-csrf` داشته باشد.
- تنها مسیر `no-csrf` در کد نمونه `POST /v/{token}` است (صفحهٔ عمومی ضبط، بدون نشست). آن مسیر توکن یک‌بارمصرف ۴۸ کاراکتری هش‌شده با انقضا و بررسی `Origin` دارد و اعتبارسنجی می‌کند.
- `Csrf::token()`: توکن حداقل ۴۰ کاراکتری تصادفی (`bin2hex(random_bytes(32))`) در session.
- `Csrf::verify()`:
  - توکن از `_token` یا هدر `X-CSRF-Token`.
  - مقایسه با `hash_equals` (مقاوم به timing).
  - اگر هدر `Origin` وجود داشت، هاست آن باید با `HTTP_HOST` یکی باشد.
- نامعتبر → `HttpException(419)` یا JSON 419؛ در `Application::renderError(419)` توکن CSRF از نشست پاک می‌شود.
- قالب‌ها `<?= csrf_field() ?>` دارند؛ JSها هدر `X-CSRF-Token` را از متای `csrf-token` یا `data-csrf` می‌فرستند.
- **در پروژهٔ جدید**: همهٔ فرم‌ها و fetchهای تغییردهنده را با توکن مجهز کنید. `no-csrf` را فقط برای endpointهایی با احراز هویت جایگزین قوی (توکن یک‌بارمصرف، امضای HMAC) و بررسی Origin بگذارید.

## آپلود امن (`App\Services\FileStorageService`)

مسیر: `app/Services/FileStorageService.php`. فایل‌ها در `storage/private` (بیرون وب‌روت).

### اعتبارسنجی (`validate`)

1. کد خطای آپلود (`UPLOAD_ERR_OK`).
2. اندازه: `> 0` و `<= max` (پیش‌فرض فایل ۵ مگابایت، ویدیو ۶۰ مگابایت، صوت ۱۰ مگابایت؛ قابل تنظیم با `upload_max_document_mb` / `upload_max_video_mb`).
3. `is_uploaded_file($tmp)` (جلوگیری از جعل مسیر).
4. **نوع واقعی فایل با `finfo(FILEINFO_MIME_TYPE)`** — هرگز به `$_FILES['type']` یا پسوند نام کاربر اعتماد نکنید.
5. MIME سفیدلیست از `config/app.php`:
   - `document_mimes`: `image/jpeg`, `image/jpg`, `image/png` → `jpg`/`png`
   - `ticket_mimes`: همان + `application/pdf`
   - `video_mimes`: `video/webm`, `video/mp4`
   - `audio_mimes`: `audio/webm`, `audio/ogg`, `audio/mpeg`, `audio/mp4`, `audio/x-m4a`, `audio/wav`, `video/webm`
6. برای تصاویر: `getimagesize($tmp)` باید موفق باشد (فایل PHP با پسوند jpg رد می‌شود).
7. رد شدن → `Log::security('upload.mime_rejected')` و `ValidationException`.

### ذخیره (`move`)

- پوشهٔ مقصد: `storage/private/files/<userId>`, `storage/private/videos/<userId>`, `storage/private/attachments/<id>`.
- نام فایل: `bin2hex(random_bytes(16)) . '.' . $extension` (پسوند از MIME سفیدلیست، نه از نام کاربر).
- `move_uploaded_file` و `chmod 0640`.
- ساخت خودکار `storage/private/.htaccess` با `Require all denied` و `Deny from all`.
- نام اصلی فقط برای نمایش درست در DB ذخیره می‌شود (`mb_substr` ۲۰۰ کاراکتر) و در stream پاک‌سازی می‌شود.
- مسیر `public/uploads` برای فایل‌های خصوصی استفاده نشود.

### دانلود/نمایش

- فقط از طریق کنترلر با بررسی مالکیت (`UserController::downloadFile`, `StaffController::showFile`, `AdminController::showFile` — نمونه) و ثبت `document_access_logs` و `audit`.
- هدرها: `Content-Disposition` با نام پاک‌شده، `X-Content-Type-Options: nosniff`، `Cache-Control: private, no-store, max-age=0`.
- برای فایل‌های ناشناخته `inline` نکنید؛ `attachment` (`$inline = false`) امن‌تر است. در کد نمونه بعضی فایل‌ها inline سرو می‌شوند تا قابل مشاهده باشند.

### آپلودهای دیگر برای بازبینی

- سرویس‌هایی که فرم یا بستهٔ قابل دانلود آپلود می‌کنند مسیر آپلود جدا دارند و ممکن است فقط پسوند را بررسی کنند؛ در پروژهٔ جدید نوع واقعی فایل را هم با `finfo` چک کنید و محل ذخیره را در `storage/private` نگه دارید.

## رمزنگاری داده‌های حساس (`core/Crypto.php`)

- AES-256-GCM: خروجی `v1:` + `base64(iv(12) . tag(16) . cipher)`.
- کلید ۳۲ بایتی: از `security.app_key` (`APP_KEY` پایهٔ ۶۴) یا فایل `storage/private/app.key` با مجوز `0600`؛ اگر نبود `random_bytes(32)` ساخته می‌شود.
- `hash()` = `hash_hmac('sha256', value, key)` برای جست‌وجوی برابری روی ستون‌های رمزشده (مثل `national_id_hash`).
- `mask()` برای نمایش بخشی از مقدار.
- داده‌های هویتی (کد ملی، شناسنامه، ...) در جداول به‌صورت رمز ذخیره می‌شوند؛ ستون‌های `*_hash` برای جست‌وجو هستند.
- مقادیر قدیمی بدون پیشوند `v1:` در `decrypt` به‌عنوان متن ساده برمی‌گردند (سازگاری با دادهٔ قدیمی).

## جلوگیری از IDOR / مجوز مالکیت

الگوهای تأییدشده در کد:

- **کاربر عادی**: کنترلر کاربر پیش از نمایش/تغییر `(int) $request['user_id'] !== Auth::id()` → ۴۰۴. دانلود فایل: `isOwner = file.user_id === Auth::id()`؛ اگر مالک نبود و دسترسی کارمند هم نداشت `abort(403)` و ثبت `Log::security('file.forbidden_access')`.
- **کارمند**: کنترلر کارمند رکورد را فقط اگر به گروه/کاربر او تعلق دارد می‌پذیرد، وگرنه `Log::security('staff.foreign_record_access')` و `abort(403)`. فایل و ویدیو باید `request_id` برابر همان رکورد داشته باشند (`abort(404)`).
- **مدیر**: فایل/ویدیو با `(int) $file['request_id'] !== (int) $id` → ۴۰۴. دسترسی‌ها در کنترلر مدیر ثبت امنیتی می‌شود.
- **API**: متد `status()` فقط اگر `user_id` رکورد برابر کاربر فعلی باشد نتیجه می‌دهد، و پیام خطا برای «پیدا نشد» و «مالک نیست» یکسان است. متد آپلود ویدیو اگر `request_id` داده شود مالکیت آن را با `user_id` بررسی می‌کند و در غیر این صورت آن را نادیده می‌گیرد. متد خواندن اعلان با `Auth::id()` محدود می‌شود.
- **پیام‌ها**: کنترلرهای `UserMessageController`, `StaffMessageController`, `AdminMessageController` (نمونه) مالکیت گفت‌وگو/رکورد و نقش را بررسی می‌کنند (`HttpException(403)`).
- **توکن ضبط**: توکن ۴۸ کاراکتری hex، در DB فقط `hash('sha256')`، وضعیت `completed`/`cancelled`، انقضا (پیش‌فرض ۲۰ دقیقه)؛ استفادهٔ دوباره `410` و نامعتبر `404`. آپلود `token` فرم را با `hash_equals` بررسی می‌کند و `Origin` را چک می‌کند.
- **صفحهٔ `/v/{token}`** با `no-csrf` است ولی چون نشست ندارد، توکن نقش اعتبارنامه را دارد.
- بررسی کنید هر مسیر `{id}` جدید در پروژهٔ جدید چنین بررسی مالکیتی داشته باشد؛ WAF و CSP جای این بررسی را نمی‌گیرند.

## نشست، محافظت از خروجی و خطاها

- خروجی HTML با `e()` = `htmlspecialchars($v, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')` فرار داده می‌شود. در JSON-LD از `JSON_HEX_TAG | JSON_HEX_AMP` استفاده می‌شود.
- `display_errors=0` در تولید؛ خطاها در `storage/logs` لاگ می‌شوند و به کاربر پیام عمومی نشان داده می‌شود (`Application::renderError(500, ...)`). اگر `app.debug` روشن باشد پیام خطای واقعی برمی‌گردد (در تولید خاموش باشد).
- در خطای اعتبارسنجی ورودی‌های قدیمی برمی‌گردند ولی رمز/OTP/توکن پاک می‌شوند (`sanitizeOld`).
- CSRF/نشست: توکن CSRF به نشست گره خورده و با `hash_equals` مقایسه می‌شود.
- هدرهای امنیتی روی stream فایل‌ها در `FileStorageService` ست می‌شوند (`nosniff`, `no-store`).
- `public/index.php` نسخهٔ PHP کمتر از ۸.۱ را رد می‌کند.

## وابستگی‌ها و به‌روزرسانی

- پروژه فریم‌ورک خارجی ندارد (PHP خالص + PDO پارامتری). اگر وابستگی اضافه کردید، نسخه‌ها را قفل و به‌روز نگه دارید و paket‌های `vendor/` را در مخزن عمومی بدون نیاز نگذارید.
- هر تغییر اسکیمای دیتابیس را در `database/migrations` با دستورهای idempotent بنویسید (نمونهٔ `009_request_guard.sql`).

## چیزهایی که در آزادسازی باید بررسی شود

- `public/check.php` بعد از راه‌اندازی حذف شود.
- `storage/private/installed.lock` و `config/*.local.php` و `storage/private/app.key` در بستهٔ توزیع نباشند (در اسکریپت بسته‌بندی بررسی کنید که این فایل‌ها فقط در نصب محلی/توزیع کنترل‌شده باشند؛ در مخزن عمومی نباید باشند).
- لاگ‌های `storage/logs` شامل IP و رویدادها هستند؛ عمومی نشوند و در مخزن نروند.
- توکن‌ها و کدهای OTP هرگز در لاگ یا پیام خطا چاپ نشوند.
