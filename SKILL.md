---
name: star-web-security
description: Web security layers implemented and tested in a sample PHP project (security headers and CSP, scanner and request-flood guard, rate limiting, real client IP detection behind a proxy, session rotation, CSRF, secure uploads, IDOR prevention, .htaccess, noindex, client-side shield, and installer hardening). Use this skill when you want to harden a new PHP or web project, review the security of an existing site, or implement headers, a guard, sessions, uploads, CSRF, or IDOR checks. Use when hardening a PHP web app, adding security headers/CSP, a scanner guard, rate limiting, trusted-proxy IP detection, secure session rotation, CSRF, secure uploads, IDOR checks, or .htaccess hardening.
---

# Star Web Security

This skill collects all the web security work done and refined in a sample project (PHP 8.1 without a framework, Apache, MySQL/MariaDB). Class names, files, config keys, and values are samples and must be aligned with the target project's structure.

> Core principle: real security comes from the server side (authentication, ownership authorization, input validation, secure uploads, proper sessions, rate limiting). Client-side layers and obfuscation only raise the attacker's cost; they are not a security boundary. Anything a browser displays can be read by whoever controls that browser, so secrets, prices, and business logic must stay on the server.

## Implementation order

1. **HTTPS and infrastructure security**: TLS certificate, only ports 80/443 open, database on loopback only, hide the origin server with a tunnel/firewall (if needed).
2. **Central configuration**: the `config/security.php` file and environment variables (section 8).
3. **Security headers**: in `core/Application.php` → `securityHeaders()` and in `.htaccess` for static files and error pages (section 1).
4. **`.htaccess` at root, `public`, and `storage`**: block access to internal folders and sensitive extensions, forbid TRACE, remove X-Powered-By (section 5).
5. **Guard before the router**: `App\Services\RequestGuardService`, the `request_guard` table, `scanner_agents` and `blocked_cidrs` settings (section 2).
6. **Real IP and rate limiting**: `Core\Request::ip()` with trusted proxies and CIDR, `ThrottleMiddleware`, login and OTP limits (sections 3 and 4).
7. **Sessions**: `core/Session.php` with periodic rotation and a short grace period for the previous record, `Auth::login`, single-session token (section 4).
8. **CSRF**: enabled by default on all mutating methods in `core/Router.php` and `core/Csrf.php` (section 7).
9. **Secure uploads and IDOR prevention**: `App\Services\FileStorageService` and ownership checks in controllers (section 7).
10. **Installer and diagnostic files**: install lock, attempt limit, remove `public/check.php` after setup (sections 5 and 7).
11. **Client-side shield (optional)**: `public/assets/js/shield.js`, as a deterrent only (section 6).
12. **noindex and robots**: error pages, panels, and `check.php` (section 5).
13. **Test checklist**: run section 9.

## Layers and reference files

| Topic | Reference file | Sample code |
|---|---|---|
| Headers, HSTS, CSP, banner removal | `references/01-headers-and-csp.md` | `core/Application.php::securityHeaders()` |
| Scanner and flood guard, table and block policy | `references/02-request-guard-and-throttle.md` | `app/Services/RequestGuardService.php`, `app/Middleware/ThrottleMiddleware.php`, `config/security.php` |
| Real IP behind a proxy and CIDR | `references/03-real-ip-and-proxy.md` | `core/Request.php::ip()`, `isTrustedProxy()` |
| Sessions, login, OTP, account lock | `references/04-session-and-auth.md` | `core/Session.php`, `core/Auth.php`, `app/Controllers/AuthController.php`, `app/Services/OtpService.php` |
| `.htaccess` files, sensitive files, noindex, tunnel/nmap | `references/05-htaccess-and-files.md` | `.htaccess`, `public/.htaccess`, `storage/**/.htaccess`, `app/Controllers/SeoController.php`, `public/check.php` |
| Client-side shield and history of removing the DevTools lock | `references/06-client-shield.md` | `public/assets/js/shield.js`, `public/assets/css/app.css` |
| CSRF, secure uploads, encryption, IDOR, installer | `references/07-uploads-csrf-idor.md` | `core/Csrf.php`, `core/Crypto.php`, `app/Services/FileStorageService.php`, `app/Controllers/InstallController.php` |
| Settings table and environment variables | `references/08-config-and-env.md` | `config/security.php`, `config/app.php`, `.gitignore` |
| Test checklist | `references/09-checklist.md` | — |
| Mistakes and lessons | `references/10-lessons.md` | — |

## Fixed rules of this pattern

- **Closed by default**: every mutating route has CSRF unless it explicitly has `no-csrf` (in the sample code, only `POST /v/{token}`, which works with a one-time token and checks Origin right there).
- **Ownership check in every controller**: only the record owner or an authorized role. Return the same response for "not found" and "not the owner" so record existence does not leak.
- **Server-side validation**: real file type with `finfo`, size, `is_uploaded_file`, random name, stored outside the web root.
- **Rate limiting per user for signed-in users** and per account/IP for login; not just per shared IP, which cuts off users behind NAT.
- **Hide errors, log them**: `display_errors=0` in production, logs redact sensitive fields (`password`, `otp`, `token`, `national_id`).
- **No secrets or credentials in code or the repository**: `*.local.php`, `storage/private/app.key`, `installed.lock`, and logs are in `.gitignore`.
- **Wherever code behavior differs from the docs, treat the code as the truth and record the mismatch** (example: `config/security.php` has the `x_frame_options` key, but `Application::securityHeaders()` always sends `SAMEORIGIN`).
