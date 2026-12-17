# 1. Security headers, HSTS, and CSP

Reference code: `core/Application.php` → `securityHeaders()` and `isHttps()`.
Headers are sent in `boot()` after the session starts and the maintenance-mode check, and before routing.

## Which headers and why

| Header | Suggested value | Reason |
|---|---|---|
| `X-Powered-By` | `header_remove` | Do not leak the PHP or ASP.NET version. `expose_php=Off` in php.ini complements it. |
| `X-AspNet-Version` | `header_remove` | Remove the server fingerprint |
| `X-Content-Type-Options` | `nosniff` | Stop the browser from guessing file types |
| `X-Frame-Options` | `SAMEORIGIN` | Prevent clickjacking |
| `X-XSS-Protection` | `0` | The old browser filter can itself be harmful; CSP does the job |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Prevents leaking paths and parameters to other sites |
| `Permissions-Policy` | `camera=(self), microphone=(self), geolocation=()` | Only this site can access camera and microphone (needed for identity-verification video recording; restrict it further in a new site) |
| `X-Permitted-Cross-Domain-Policies` | `none` | Prevents old Flash/PDF from reading policy files |
| `Cross-Origin-Opener-Policy` | `same-origin` | Isolates the window from other sites |
| `Cross-Origin-Resource-Policy` | `same-origin` | Prevents other sites from embedding this site's resources |
| `X-DNS-Prefetch-Control` | `off` | Prevents unwanted DNS prefetch |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Send over HTTPS only |
| `Content-Security-Policy` | string below | Restrict execution sources and connections |

## HSTS

```php
$maxAge = (int) config('security.headers.hsts_max_age', 31536000);
if ($maxAge > 0 && $this->isHttps()) {
    $value = 'max-age=' . $maxAge;
    if ((bool) config('security.headers.hsts_include_subdomains', true)) {
        $value .= '; includeSubDomains';
    }
    header('Strict-Transport-Security: ' . $value);
}
```

- HSTS only makes sense over HTTPS; browsers ignore it over HTTP, so it is not sent on an HTTP development host.
- Set `HSTS_MAX_AGE=0` to turn it off. Be careful: once it is sent with `includeSubDomains`, HTTP subdomains are forced to HTTPS too.
- HTTPS detection in the sample code: `$_SERVER['HTTPS']` not equal to `'off'`, or port `443`. If you are behind a TLS-terminating proxy, account for `trusted_proxies` and the proxy header in this check too (or use `APP_URL` and the web server configuration).

## CSP

Current value in `Application.php`:

```
default-src 'self';
img-src 'self' data: blob: https://badge.example.net https://*.badge.example.net;
media-src 'self' blob:;
font-src 'self' data:;
style-src 'self' 'unsafe-inline';
script-src 'self' https://badge.example.net https://*.badge.example.net;
connect-src 'self' https://*.badge.example.net;
frame-src 'self' https://badge.example.net https://*.badge.example.net;
frame-ancestors 'self';
base-uri 'self';
form-action 'self';
object-src 'none'
```

- The `badge.example.net` domains are only samples for a third-party badge or tool. Remove them in a new project and substitute your real sources (for example, with Google Analytics, `script-src` and `connect-src` must allow `https://www.googletagmanager.com` and `https://www.google-analytics.com`).
- `object-src 'none'`, `base-uri 'self'`, and `form-action 'self'` block injected `<object>` and `<base>`, and form submission to an attacker's destination.
- `frame-ancestors 'self'` is the modern replacement for `X-Frame-Options`; keep both.
- Only over HTTPS, `; upgrade-insecure-requests` is appended (it has no effect over HTTP).

```php
$csp = "default-src 'self'; ... ; object-src 'none'";

if ($this->isHttps()) {
    $csp .= '; upgrade-insecure-requests';
}

header('Content-Security-Policy: ' . $csp);
```

## CSP scope and inline scripts (important)

- `script-src 'self'` **blocks** inline scripts and `onclick`/`onsubmit` attributes.
- In the sample code, scripts were moved to separate files (`app.js`, `validation.js`, `shield.js`, ...), and `.htaccess` follows the same approach.
- Nevertheless, the sample code still has two inline scripts: one in the header template for Analytics (`gtag`) and JSON-LD, and one in an admin page that fills the city list. These get blocked by the current CSP. The right fix: move them to a separate `.js` file, or use a nonce/hash and add the nonce to CSP. JSON-LD with `type="application/ld+json"` is data, not code, but depending on the browser version CSP can be strict about it too; either send it with a nonce or serve it from a separate route/script.
- If you tighten `style-src`, first move inline styles (especially `style=` attributes and inline CSS in templates) to classes/files; in the sample code `'unsafe-inline'` remains for styles.
- After every CSP change, check the browser console; one blocked script can silently break a form, upload, or payment.

## Headers on static files and error pages

PHP headers do not apply to static files served directly by Apache. That is why the same headers (without the full CSP) are set with `mod_headers` in the root `.htaccess` and `public/.htaccess`, and `X-Powered-By` and `X-AspNet-Version` are unset. Details are in `05-htaccess-and-files.md`.

## Configuration note

In `config/security.php`, the keys `headers.x_frame_options` and `headers.referrer_policy` exist, but `securityHeaders()` does not use them and sends hardcoded values. Either change the code to read from config, or know that these two keys currently have no effect.
