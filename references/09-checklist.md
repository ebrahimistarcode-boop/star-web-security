# 9. Security test checklist

These tests were run against the deployed code on a local/staging server. Repeat them on your own environment with curl or a browser. Do not leave any test data in the production database.

## Headers and HTTPS

- [ ] The home page response has `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, `X-Permitted-Cross-Domain-Policies: none`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`, and `X-DNS-Prefetch-Control: off`.
- [ ] `X-Powered-By` and `X-AspNet-Version` are not in the response (neither on PHP pages nor on static files like `/assets/css/app.css`).
- [ ] Over HTTPS: `Strict-Transport-Security: max-age=31536000; includeSubDomains` and the CSP includes `upgrade-insecure-requests`. Over HTTP: neither is sent.
- [ ] The CSP shows no script/style block errors in the browser console. Search for inline scripts and `onclick=` (`grep -R "<script" resources/views`, excluding scripts with `src` and JSON-LD).
- [ ] If you use third-party tools (Analytics, trust badges, ...), their domains are allowed in CSP and work.

## `.htaccess` and sensitive files

- [ ] `TRACE /` is rejected with 403/405.
- [ ] `/app/`, `/core/`, `/config/`, `/storage/`, `/database/`, `/routes/`, `/resources/`, `/vendor/` return 403.
- [ ] Files such as `/README.md`, `/composer.json`, `/config/security.php`, `/storage/private/app.key`, `/storage/logs/app-*.log`, `.env`, `.bak`, `.sql`, `.zip` cannot be read from the web.
- [ ] Directory listings (`Options -Indexes`) do not show under `/assets/` and `/uploads/`.
- [ ] `public/check.php` returns 403 from the internet after installation; it is eventually removed.
- [ ] `public/uploads` is empty or its access and execution are locked down.
- [ ] `config/*.local.php` and `storage/private/app.key` have restricted permissions (`0640`/`0600`) and are not in git (`git status --ignored`).

## Scanner and flood guard

- [ ] A request with UA `sqlmap/...`, `Mozilla/5.0 (compatible; SecurityHeaders/2.0)`, or `urlscan` → `403` with the body `Forbidden` and no site template.
- [ ] Requests to `/.env`, `/wp-admin`, `/phpmyadmin`, `/config/...`, `/backup.zip` → 403 (probe), and after 4 probes that IP is blocked.
- [ ] A query containing `union select` or `../` counts as a probe.
- [ ] An empty UA → probe.
- [ ] More than 240 anonymous requests from one IP in 60 seconds → flood block with 403 (and `Retry-After`).
- [ ] A signed-in user is exempt from the guard, but route throttles still work.
- [ ] Clean up `request_guard` after testing (`DELETE FROM request_guard WHERE ip = ...`).
- [ ] `SECURITY_GUARD=0` turns the guard off.
- [ ] If the `request_guard` table is missing, the guard creates it without a 500 error or skips (`guard.unavailable` in the log).

## Real IP and throttle

- [ ] A direct request with a forged `X-Forwarded-For: 1.2.3.4` when `REMOTE_ADDR` is not trusted → the IP is still `REMOTE_ADDR`.
- [ ] From a trusted proxy (`TRUSTED_PROXIES` includes its IP/CIDR): the `client, proxy` chain is read from the right and the real client IP is returned.
- [ ] A malformed chain (`X-Forwarded-For: garbage` or an invalid IP) → falls back to `REMOTE_ADDR`.
- [ ] `X-Real-IP` is used only when there is no `X-Forwarded-For`, and it must be a valid IP.
- [ ] Two different signed-in users on the same IP each get their own throttle share (a 429 for one does not affect the other).
- [ ] 5 failed login attempts for one account → 429 for 15 minutes; other accounts on the same IP are not locked (up to the limit of 50).
- [ ] Valid and invalid CIDR values (out-of-range bits, IPv4 with IPv6) do not cause a 500 error.

## Sessions and login

- [ ] The session cookie is `HttpOnly`, `SameSite=Lax`, and `Secure` over HTTPS; `use_strict_mode` is on.
- [ ] After login, the session ID changes (`Session::regenerate`).
- [ ] Session rotation happens every 15 minutes (or per `SESSION_ROTATION_MINUTES`), and parallel requests with the previous ID within the 5-second grace period do not log the user out (test chat/dashboard polling with several simultaneous requests).
- [ ] After `rotation_grace_seconds` ends, the previous record is deleted and no longer accepted.
- [ ] Logout or "log out of all devices" changes the `session_token` and invalidates old sessions.
- [ ] A user with `must_change_password = 1` is redirected to `password/change` until the password is changed.
- [ ] A session with a changed UA/IP is invalidated (fingerprint).
- [ ] An account is blocked after 5 OTP requests in 24 hours; the 120-second resend interval is enforced.
- [ ] Passwords are stored only as hashes (`password_hash`) and verified with `password_verify`.

## CSRF

- [ ] POST without `_token`/`X-CSRF-Token` → 419 (or JSON 419).
- [ ] POST with a wrong token → 419.
- [ ] POST from a different Origin (with a valid token) → 419.
- [ ] The token is compared with `hash_equals` and is 32 random bytes.
- [ ] `no-csrf` routes are only those with a strong alternative token/signature (in the sample code, `POST /v/{token}`).

## Uploads and IDOR

- [ ] A PHP file named `x.jpg` with PHP content → rejected (the real MIME `text/x-php` or `application/x-httpd-php` is not in the allowlist; and for an image, `getimagesize` rejects it too).
- [ ] A real jpg file with a `.php` extension → the real type is an image, but the stored extension comes from the MIME allowlist (`jpg`); it does not execute in `storage/private`.
- [ ] A file over the size limit → size error; upload with a bad `UPLOAD_ERR` → rejected.
- [ ] The stored file has a random name and lives in `storage/private/...`, is not directly reachable from the web, and `storage/private/.htaccess` exists.
- [ ] Uploads do not go to `public/uploads`.
- [ ] User A cannot view or change user B's record/file/video/message/ticket by changing `{id}` (403/404 without revealing that the record exists).
- [ ] Staff cannot see records from another group (`staff.foreign_record_access` in the security log).
- [ ] Admin sees only files/videos that belong to that same record (`request_id` matches).
- [ ] `/v/{token}`: invalid token 404; used 410; expired 410; wrong form token or foreign Origin rejected; only a `sha256` hash of the token is in the DB.
- [ ] In the API, "not found" and "not the owner" messages are identical.
- [ ] `check.php` does not show the server path or database name to non-localhost users after installation.

## Errors, logs, and noindex

- [ ] `APP_DEBUG=false` and a 500 error shows no technical details or stack trace.
- [ ] Validation errors do not restore password/OTP/token in old input.
- [ ] The log file redacts `password`, `otp`, `token`, and `national_id`.
- [ ] Error pages and panels have `robots: noindex,nofollow` (`SeoService::noindex`).
- [ ] `/robots.txt` disallows `/dashboard`, `/staff`, `/admin`, `/install`, `/login`, `/v/`, `/checkout/`, and so on, and points to the `Sitemap`.
- [ ] `/sitemap.xml` contains public routes only.

## Installer

- [ ] After installation, `/install` redirects to `/login`.
- [ ] If `installed.lock` is deleted but the database has users, reinstallation is rejected.
- [ ] More than 8 install attempts from one IP in 10 minutes → 429.
- [ ] `config/database.local.php` is written with `0640` and is not readable from the web.

## Client-side shield (optional)

- [ ] `shield.js` is served with status 202/200 (via `public/.htaccess` in Apache; with `php -S` it may return 404 because of the harness).
- [ ] On public pages, right-click/copy is blocked, but copy/paste works in input fields.
- [ ] In the panel (`body.panel-body`), selection and copy are free.
- [ ] There is no blur/DevTools lock or Escape page (per the current decision).
- [ ] Changing browser zoom does not lock the page.
