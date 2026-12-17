![Star Web Security](banner.jpg)

# Star Web Security

الگوی امنیتی وب عمومی که از یک پروژهٔ نمونه استخراج شده است: هدرهای امنیتی و CSP، گارد ضد اسکنر و سیل، محدودیت نرخ، IP واقعی پشت پروکسی، چرخش نشست، CSRF، آپلود امن، جلوگیری از IDOR، `.htaccess` و noindex.

## ساختار

```
skills/star-web-security/
├── SKILL.md                    # ورودی اصلی اسکیل (frontmatter + نقشهٔ لایه‌ها + ترتیب پیاده‌سازی)
├── README.md                   # همین فایل
└── references/
    ├── 01-headers-and-csp.md
    ├── 02-request-guard-and-throttle.md
    ├── 03-real-ip-and-proxy.md
    ├── 04-session-and-auth.md
    ├── 05-htaccess-and-files.md
    ├── 06-client-shield.md
    ├── 07-uploads-csrf-idor.md
    ├── 08-config-and-env.md
    ├── 09-checklist.md
    └── 10-lessons.md
```

## استفاده در GitHub / پروژه‌های دیگر

1. کل پوشهٔ `skills/star-web-security/` را در مخزن یا پوشهٔ اسکیل‌های خود کپی کنید.
2. اگر ابزار شما اسکیل را از پوشهٔ `skills/` می‌خواند، همین ساختار کافی است: `SKILL.md` با frontmatter `name: star-web-security` و `description`.
3. برای استفاده در یک پروژهٔ جدید، از `SKILL.md` شروع کنید و بخش‌های لازم را از `references/` بردارید. کدها نمونهٔ قابل تطبیق‌اند؛ نام کلاس‌ها و مسیرها را با ساختار پروژهٔ مقصد هماهنگ کنید.
4. قبل از استقرار، `references/09-checklist.md` را اجرا کنید.

## نکات مهم

- این پوشه هیچ دادهٔ حساسی ندارد: بدون رمز دیتابیس، نام کاربری واقعی، رمز پیامک، کلید، دامنه یا IP شخصی. مقادیر نمونه‌اند (`example.com`, `<db-password>`, ...).
- محتوای اسکیل توصیهٔ عمومی است، نه تضمین امنیت. هر پروژه باید مالکیت رکوردها، ورودی‌ها و وابستگی‌های خودش را جداگانه بازبینی کند.
- موارد باز و محدودیت‌ها (مانند اسکریپت‌های inline باقی‌مانده و `REMOTE_ADDR` مستقیم در بعضی سرویس‌ها) در `references/10-lessons.md` آمده‌اند.
