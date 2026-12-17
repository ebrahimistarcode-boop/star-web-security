# ۶. سپر سمت کلاینت (بازدارنده، نه مرز امنیتی)

کد مرجع: `public/assets/js/shield.js` و استایل‌های `body.shield-on` در `public/assets/css/app.css`.
بارگذاری: `resources/views/layouts/public.php`, `layouts/auth.php`, `layouts/panel.php`, `layouts/mobile.php` با `<script src=".../js/shield.js" defer></script>`.

## هدف

بالا بردن هزینهٔ بازرسی کنجکاوانه در مرورگر:

- مسدود کردن کلیک راست روی متن صفحه (ولی **داخل input/textarea/select/contenteditable** آزاد است تا چسباندن کد یک‌بارمصرف و کپی کد پیگیری ممکن باشد).
- مسدود کردن `dragstart` و `copy` در صفحات عمومی و ورود (با `body.shield-on` انتخاب متن غیرفعال می‌شود ولی در فیلدها فعال است).
- مسدود کردن میان‌برها: `F12`, `Ctrl/Cmd+U` (view-source), `Ctrl/Cmd+S` (save), `Ctrl/Cmd+Shift+I/J/C/K`.
- تشخیص صفحه‌های پنل کارمندان: `body.panel-body` → `staffArea`؛ کارمند انتخاب و کپی را برای کار روزمره دارد و فقط میان‌برها بسته است.

## محدودیت مهم (در خود کد نوشته شده)

> «این یک بازدارنده است، نه مرز امنیتی. هر چیزی که مرورگر نمایش می‌دهد در نهایت برای کسی که مرورگر را کنترل می‌کند خواندنی است؛ پس رازها، قیمت‌ها و قواعد کسب‌وکار باید روی سرور بمانند.»

- با غیرفعال کردن جاوااسکریپت، خواندن فایل JS یا ابزار روزنامه‌نگار مرورگر همه دور زده می‌شود.
- این فایل با CSP سازگار است چون اسکریپت خارجی (`script-src 'self'`) است، نه inline.

## تاریخچهٔ تغییرات و درس‌ها

1. **نسخهٔ اولیه** علاوه بر میان‌برها، با اختلاف `outerWidth - innerWidth > 220` تشخیص DevTools داشت و صفحه را با `html.shield-locked` تار و قفل می‌کرد و پیام «برای ادامه، ابزار بازرسی مرورگر را ببندید» نشان می‌داد.
2. **مشکل زوم مرورگر**: با تغییر زوم، اختلاف اندازه از آستانه رد می‌شد و برای کاربر عادی هم فعال می‌شد و صفحه را تار و بی‌استفاده می‌کرد. اصلاح شد به کالیبراسیون خط پایه و تشخیص جهش بیش از `JUMP_PX = 240` با `settle` و ری‌کالیبراسیون هنگام تغییر `devicePixelRatio`.
3. **صفحهٔ «Escape بزنید»**: برای اینکه کاربر عادی گیر نکند، کلید Escape قفل را آزاد می‌کرد و پیام «... یا کلید Escape را بزنید» شد.
4. **حذف کامل قفل DevTools**: در کد فعلی `shield.js` هیچ تشخیص DevTools، هیچ `root.classList`، هیچ overlay تار و هیچ پیام Escape وجود ندارد. فقط بازدارنده‌های میان‌بر/راست‌کلیک/کپی مانده‌اند. دلیل: قفل کردن صفحه بر اساس حدس اندازهٔ پنجره قابل اعتماد نیست، تجربهٔ کاربر عادی را خراب می‌کند و امنیت واقعی هم نمی‌آورد (دور زدنش ساده است).
5. **نسخهٔ کارمند**: کپی و انتخاب برای `body.panel-body` باز شد تا کارمندان بتوانند اطلاعات درخواست‌ها را کپی کنند.

## اگر می‌خواهید در پروژهٔ جدید استفاده کنید

- فقط به‌عنوان بازدارندهٔ سبک: بلوک `shield.js` را بردارید و در چیدمان‌ها با `defer` بار کنید. هیچ منطق امنیتی، اعتبارسنجی، قیمت یا دسترسی را به آن نسپارید.
- از قفل‌کردن صفحه با تشخیص DevTools پرهیز کنید؛ اگر لازم شد، برای کاربر یک راه فرار واضح بگذارید و خطای مثبت کاذب (زوم، پنجرهٔ کوچک، افزونه‌ها) را در نظر بگیرید.
- هرگز اسکریپت inline اضافه نکنید چون با CSP سخت‌گیرانهٔ `script-src 'self'` بلاک می‌شود.
- در پروژهٔ جدید، CSS مربوط به `body.shield-on` را هم همراه فایل ببرید (`public/assets/css/app.css` بلوک client shield).

## نمونهٔ مینیمال (بدون تشخیص DevTools)

```js
(function () {
    'use strict';
    var doc = document;
    var input = function (el) {
        if (!el || !el.tagName) return false;
        var t = el.tagName.toLowerCase();
        return t === 'input' || t === 'textarea' || t === 'select' || el.isContentEditable === true;
    };
    doc.addEventListener('contextmenu', function (e) { if (!input(e.target)) e.preventDefault(); }, true);
    doc.addEventListener('keydown', function (e) {
        var k = String(e.key || '').toLowerCase();
        var m = e.ctrlKey || e.metaKey;
        if (k === 'f12') { e.preventDefault(); return; }
        if (m && e.shiftKey && ['i','j','c','k'].indexOf(k) !== -1) e.preventDefault();
        if (m && (k === 'u' || k === 's')) e.preventDefault();
    }, true);
})();
```
