# 10. Mistakes, limitations, and lessons (from the history of a sample project)

## 1) Session rotation and sudden user logouts

- **Mistake**: rotating the session ID every 15 minutes with `session_regenerate_id(true)`, which deleted the old record immediately.
- **Symptom**: users were logged out at the 15-minute mark, because chat/call polling and page loads run in parallel and in-flight requests with the old ID hit the deleted record, and `use_strict_mode` issued a fresh empty cookie.
- **Fix**: `rotate()` uses `session_regenerate_id(false)` and keeps the previous record for `rotation_grace_seconds` (5 seconds) via `_retired` and an mtime update for GC; login still uses `regenerate()` with immediate deletion.
- **Lesson**: test any session rotation/invalidation mechanism with concurrent requests, not just one request at a time.

## 2) Rate limiting based on a shared IP

- **Mistake**: throttling signed-in users by IP and reading the IP only from `REMOTE_ADDR`.
- **Symptom**: with several users behind one NAT/shared network, polling hit 429 and users cut each other off; behind a CDN everyone looked like the same IP.
- **Fix**: signed-in user key `u:<id>`, login attempts by account with a hash, only anonymous traffic by IP; read `X-Forwarded-For`/`X-Real-IP` only from `trusted_proxies` with CIDR and walk the chain right to left.
- **Lesson**: "one user = one bucket" for signed-in users; keep the IP cap high as a spread guard, not the main lockout. Never read proxy headers blindly.

## 3) CSP and inline scripts

- **Mistake/risk**: CSP with `script-src 'self'` was added while some pages still had inline scripts or `onclick`; the browser silently blocked them and forms/interactions broke.
- **Fix/rule**: move scripts to separate files (`app.js`, `validation.js`, `shield.js`, ...); after every CSP change, check the browser console. If inline is required, use a nonce or hash and add the nonce to CSP.
- **Current state**: the sample code still has two inline scripts (one for Analytics in the header template and one in an admin page) that are incompatible with the current CSP. Move them or add nonces before relying on CSP.
- **Lesson**: test CSP together with all real pages and tools (Analytics, trust badges, ...); include the tool domains in `script-src`/`connect-src`/`img-src`/`frame-src`.

## 4) Locking the page with DevTools detection (the "press Escape" page)

- **Mistake**: detecting open DevTools from the `outerWidth/innerWidth` difference and blurring/locking the whole page.
- **Symptom**: browser zoom or window size changes caused false positives for normal users too and made the page blurred and unusable.
- **First attempt**: baseline calibration, a 240-pixel threshold, recalibration on `devicePixelRatio` changes, and releasing with the Escape key with the message "... or press the Escape key".
- **Final decision**: remove the lock and DevTools detection completely. The current `shield.js` only keeps the right-click/copy/shortcut block.
- **Lesson**: any client-side "protection" that ruins the normal user's experience and can be bypassed costs more than it is worth. Record the decision in the docs so it is not repeated.

## 5) The guard and online scanners

- **Need**: online header-checking and site-scanning tools send repeated requests, and scanners try unrelated paths.
- **Solution**: immediately block known scanner UAs + count probes (path/query/empty UA/HTTP libraries) + flood detection with an atomic upsert and a temporary block in `request_guard`; empty 403 response. `blocked_cidrs` for noisy ranges.
- **Limitation**: UA can be spoofed; a skilled attacker with a real browser UA is only caught by probe/flood counting (and can still evade by changing IP). The guard is not a replacement for authentication and authorization.
- **Lesson**: the scanner list can be extended, but exclude your own test tools (Lighthouse in CI, curl) in development with `SECURITY_GUARD=0` or an exempt IP. The guard must never take the site down with a 500 error (fail-open only when the database/table is missing, with a log entry).

## 6) Tunnel, nmap, and API

- **Misconception**: "a tunnel hides the site from nmap".
- **Reality**: the public port and domain are always visible. A tunnel only hides the origin server's IP/port, and even that works only with a correct firewall (blocking direct access to the server). The database must listen only on `127.0.0.1`. The API needs authentication, ownership authorization, throttling, and uniform error responses. `ServerTokens Prod` and `ServerSignature Off` only reduce fingerprinting.
- **Lesson**: hiding from scanners is not the right goal; the goal is "what is reachable from outside and what protection it has".

## 7) Sensitive information in web-accessible files

- **Risk**: `config/database.local.php`, `config/sms.local.php`, `storage/private/app.key`, logs, `installed.lock`, and `zip/json/md` files in the project root.
- **Solution**: keep them outside `public`, layered `.htaccess` (root, `public`, `storage/private`, `storage/logs`, the `forms`/`software` subfolders), `FilesMatch` for sensitive extensions, `Options -Indexes`, `.gitignore` for local files and secrets, `chmod 0640/0600`, removing `check.php` after setup, and redacting logs.
- **Lesson**: even if a file is PHP, a misconfigured Apache/PHP server can serve it as text. The best approach is separating DocumentRoot from the code; `.htaccess` is a second layer.

## 8) Installer

- **Risk**: reinstalling over an existing database or brute-forcing `/install`.
- **Solution**: the `storage/private/installed.lock` lock, checking whether users already exist in the database, a limit of 8 attempts/10 minutes per IP with a file in `storage/private`, database name regex validation, writing credentials with restricted permissions, and redirecting all routes to `/install` until installed.
- **Reminder**: do not ship `installed.lock` in the distribution package or public repository.

## 9) Open items to review in a new project

- Direct use of `$_SERVER['REMOTE_ADDR']` in some services instead of `$request->ip()` (behind a proxy).
- The two remaining inline scripts in templates that are incompatible with the current CSP.
- The `headers.*` and `throttle.*` keys in `config/security.php` that are unused in the current code.
- Admin uploads (downloadable forms and install packages) that must be reviewed for real file type and storage location.
- Ownership review for every new `{id}` route; copy the pattern from existing controllers.
