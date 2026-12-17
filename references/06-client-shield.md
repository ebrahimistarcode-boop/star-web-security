# 6. Client-side shield (a deterrent, not a security boundary)

Reference code: `public/assets/js/shield.js` and the `body.shield-on` styles in `public/assets/css/app.css`.
Loading: `resources/views/layouts/public.php`, `layouts/auth.php`, `layouts/panel.php`, `layouts/mobile.php` with `<script src=".../js/shield.js" defer></script>`.

## Goal

Raise the cost of casual inspection in the browser:

- Block right-click on page text (but **inside input/textarea/select/contenteditable** it is allowed so pasting a one-time code and copying a tracking code still work).
- Block `dragstart` and `copy` on public and login pages (with `body.shield-on`, text selection is disabled but stays enabled in fields).
- Block shortcuts: `F12`, `Ctrl/Cmd+U` (view-source), `Ctrl/Cmd+S` (save), `Ctrl/Cmd+Shift+I/J/C/K`.
- Detect staff panel pages: `body.panel-body` → `staffArea`; staff can select and copy for daily work, and only the shortcuts are blocked.

## Important limitation (stated in the code itself)

> "This is a deterrent, not a security boundary. Anything a browser displays is ultimately readable by whoever controls the browser; secrets, prices, and business rules must stay on the server."

- Disable JavaScript, read the JS file directly, or use browser devtools, and all of it is bypassed.
- This file is CSP-compatible because it is an external script (`script-src 'self'`), not inline.

## Change history and lessons

1. **First version** also detected DevTools via the `outerWidth - innerWidth > 220` difference, blurred and locked the page with `html.shield-locked`, and showed the message "Close browser devtools to continue".
2. **Browser zoom problem**: changing zoom pushed the size difference past the threshold and triggered it for normal users too, leaving the page blurred and unusable. It was fixed with baseline calibration and a jump detection over `JUMP_PX = 240` with `settle` and recalibration on `devicePixelRatio` changes.
3. **The "press Escape" page**: so normal users would not get stuck, the Escape key released the lock and the message became "... or press the Escape key".
4. **Complete removal of the DevTools lock**: in the current `shield.js` there is no DevTools detection, no `root.classList`, no blur overlay, and no Escape message. Only the shortcut/right-click/copy deterrents remain. Reason: locking the page based on a guess about window size is unreliable, ruins the experience for normal users, and does not bring real security either (it is easy to bypass).
5. **Staff version**: copy and selection were enabled for `body.panel-body` so staff can copy request information.

## If you want to use it in a new project

- Only as a light deterrent: take the `shield.js` block and load it in layouts with `defer`. Do not delegate any security logic, validation, pricing, or access control to it.
- Avoid locking the page with DevTools detection; if you must, give the user a clear way out and account for false positives (zoom, small windows, extensions).
- Never add inline scripts, because a strict `script-src 'self'` CSP blocks them.
- In a new project, bring along the CSS for `body.shield-on` as well (`public/assets/css/app.css`, client shield block).

## Minimal sample (no DevTools detection)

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
