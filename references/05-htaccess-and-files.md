# 5. `.htaccess`, sensitive files, noindex, robots, tunnel/API, and nmap

## Root `.htaccess`

Path: `.htaccess` (project root). The project can run at the web root or in a subfolder (such as `/app/`) and sends everything to `public/index.php`.

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On

    # TRACE is only useful for Cross-Site Tracing; this app never needs it.
    RewriteCond %{REQUEST_METHOD} ^TRACE$
    RewriteRule .* - [F,L]

    # Never expose the internals of the app.
    RewriteRule ^(app|core|config|routes|resources|storage|database|bootstrap|vendor)(/|$) - [F,L]

    # Serve public files directly.
    RewriteRule ^public/ - [L]

    # Everything else goes to the front controller.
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

- Without `mod_rewrite`, `/public/index.php` is reachable directly (this is mentioned in the code comments).
- The `FilesMatch` rule also blocks `json`, `md`, `dist`, and similar extensions (docs and build files should not leak). Make sure public files that need those extensions are served from `public/`, not the root; the rule applies at the root, while `public/.htaccess` has its own rule.
- **A better approach for a new project**: if you have access, point DocumentRoot directly at `public/` so `app/`, `config/`, and `storage/` are not under the web root at all. `.htaccess` is a second layer.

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

- Static files are served directly, so security headers must be set here too.
- HSTS uses `env=HTTPS` so it applies only over HTTPS.
- Dotfiles (`.env`, `.git`) are denied.

## Private folders and inner `.htaccess` files

Sample files:

- `storage/private/.htaccess` and `storage/logs/.htaccess`: `Require all denied`
- `storage/private/forms/.htaccess` and `storage/private/software/.htaccess`: `Require all denied` + `Deny from all` (Apache 2.2/2.4 compatibility)
- `FileStorageService::move()` creates `storage/private/.htaccess` itself on the first upload (an extra layer).
- Uploads are stored with a random name `bin2hex(random_bytes(16)) . '.' . $extension` and `chmod 0640`.
- `public/uploads/` must not be used to store private files. If a new project must have public uploads under the web root, add a `.htaccess` with `Require all denied`, disable PHP execution (`php_flag engine off` or `RemoveHandler`), and use random names — or better, keep files outside the web root and stream them through a controller with secure headers.

### Streaming a private file (`FileStorageService::stream`)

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

`absolutePath()` strips `..` and `\` and confines the path to `storage/private`. Access control (owner/staff/admin) must happen **before** streaming, in the controller.

## noindex and robots

- `App\Services\SeoService::noindex()` is used on 404/500 error pages: `robots = noindex,nofollow`.
- `SeoController::robots()` handles `/robots.txt`:
  - `User-agent: *` / `Allow: /`
  - `Disallow: /dashboard`, `/operator`, `/admin`, `/install`, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify-otp`, `/password/`, `/payment/`, `/v/`, `/logout`
  - `Sitemap: <absolute>/sitemap.xml`
- `public/check.php`: headers `X-Robots-Tag: noindex, nofollow` and `Cache-Control: no-store, private`.
- For panels and private pages in a new project, also add the `noindex,nofollow` meta tag or the `X-Robots-Tag` header; `robots.txt` does not prevent indexing, it only prevents crawling (and pages are not indexed if nothing else links to them).

## Diagnostic file `public/check.php`

- It only reads (config, folder permissions, database connection, logs) and changes nothing.
- To avoid exposing the server path and database name to the internet: after installation, it is readable only from localhost (`127.0.0.1`, `::1`, or an empty IP); otherwise `403`. Before installation (no `installed.lock`), it is open for remote support.
- In a new project: after fixing the issue, remove the file for sure, or even better, do not include it in the production package at all.

## Sensitive files and secret management

- `config/database.local.php` (database credentials, generated by the installer, `chmod 0640`)
- `config/sms.local.php` (SMS username and key)
- `storage/private/app.key` (AES-256-GCM key, `chmod 0600`)
- `storage/private/installed.lock`
- `storage/logs/*.log`, `storage/uploads/*`, `storage/cache/*`, `storage/private/documents/*`, `storage/private/videos/*`
- `.env`, `.dev.vars`, `vendor/`, `.tools/`, `node_modules/`

All are in `.gitignore`. Never put a database password, SMS panel password, key, personal IP, or domain in code, docs, the skill, or a public repository. `Log` replaces the fields `password`, `password_confirmation`, `otp`, `token`, `_token`, `code_hash`, and `national_id` with `[redacted]`; add any new sensitive field to `Log::REDACT`.

## Tunnel, API, and nmap (summary of the discussion)

- **nmap always sees open ports**. If the site is publicly reachable on 80/443, closing or hiding those ports means taking the site offline. "Getting out of nmap's view" is not possible for a public web service.
- What actually helps:
  1. **Hide the origin server**: route traffic through a tunnel/CDN (such as Cloudflare Tunnel) so the server's real IP and port are not visible from outside. The condition is that the server firewall accepts only tunnel connections; otherwise the direct IP bypasses the tunnel. This is an infrastructure decision, independent of the code.
  2. **Close unnecessary ports**: only 443 (and 80 for redirects); the database (3306) on `127.0.0.1` only; database panels and development ports must never be public.
  3. **Hide the server banner**: `ServerTokens Prod` and `ServerSignature Off` in Apache (reduces fingerprinting, not hiding). This setting is applied on the server in `httpd.conf`/`apache2.conf`.
  4. **Protect the API itself**: in the sample code, all `/api/*` routes in `routes/api.php` are in a group with `auth` middleware; throttle on uploads; Origin checks; the same response for "not found" and "not the owner" so record existence does not leak.
  5. **Edge WAF/rate limiting**: stops scanning and fuzzing, but does not make paths invisible.
- Bottom line: a tunnel hides the origin server's IP/port, but domains and API paths are always discoverable. Real security comes from authentication, ownership authorization, throttling, and keeping dependencies up to date.
