# 3. Real client IP detection behind a proxy (with CIDR support)

Reference code: `core/Request.php` → `ip()` and `isTrustedProxy()`.
Config: `config/security.php` → `trusted_proxies` (from `TRUSTED_PROXIES`, default `127.0.0.1,::1`).

## The rule

The `X-Forwarded-For` and `X-Real-IP` headers are read **only when** `REMOTE_ADDR` (the direct connection neighbor) is in the trusted proxies list. Otherwise a client can send a forged header, change its IP, bypass the throttle/guard, or get someone else blocked.

```php
public function ip(): string
{
    $remote = (string) ($this->server['REMOTE_ADDR'] ?? '0.0.0.0');

    if (!self::isTrustedProxy($remote)) {
        return $remote;
    }

    $forwarded = trim((string) $this->header('X-Forwarded-For'));

    if ($forwarded === '') {
        $real = trim((string) $this->header('X-Real-IP'));
        return filter_var($real, FILTER_VALIDATE_IP) !== false ? $real : $remote;
    }

    foreach (array_reverse(explode(',', $forwarded)) as $candidate) {
        $candidate = trim($candidate);
        if ($candidate === '') continue;
        if (filter_var($candidate, FILTER_VALIDATE_IP) === false) break;
        if (self::isTrustedProxy($candidate)) continue;
        return $candidate;
    }

    return $remote;
}
```

## Why right to left

Each proxy appends the previous connection to `X-Forwarded-For`: `client, proxy1, proxy2`. If you read from the left, an attacker can forge the beginning of the list. We start from the right, skip our own proxies, and the first valid untrusted IP is the real client. If the chain is malformed (`filter_var` fails), we do not trust the rest and fall back to `REMOTE_ADDR`.

## CIDR support

`isTrustedProxy()` accepts both a plain IP and a range (`10.0.0.0/8`, `172.16.0.0/12`, `fc00::/7`):

- Uses `inet_pton` for both IPv4 and IPv6.
- Byte lengths must match (do not compare IPv4 with IPv6).
- Boundary bits are checked with a mask on the edge byte (`$mask = (0xFF << (8 - $remainder)) & 0xFF`).

## Correct configuration

- If you use Cloudflare or a proxy/CDN: put that service's published CIDR ranges in `TRUSTED_PROXIES`. **Never** trust `*` or all IPs.
- If the server connects directly to the internet: keep the loopback default or leave it empty.
- In `.env` or the web server config: `TRUSTED_PROXIES="173.245.48.0/20,...,127.0.0.1,::1"` (sample value; take the ranges from your service's documentation).

## Places in the sample code that still use `REMOTE_ADDR` directly (review these in a new project)

These cases do not use `$request->ip()`, so behind a proxy they may log the proxy IP or break the session fingerprint:

- `core/Session.php::fingerprint()`: `hash('sha256', HTTP_USER_AGENT . '|' . REMOTE_ADDR)`. Behind a CDN with changing proxy IPs this can invalidate sessions for no reason; if you are behind a CDN, switch to the real IP or to UA only.
- `core/Auth.php::login()`: `last_login_ip` and `user_sessions.ip_address` come from `REMOTE_ADDR`.
- `app/Services/FileStorageService.php::logAccess()`, `app/Services/OtpService.php::issue()`, `core/Log.php`, and the video recording service also use `REMOTE_ADDR` directly.
- `core/Csrf.php` does the Origin check against `HTTP_HOST`, not IP.

In a new project, make `Request::ip()` the single source of IP from the start and replace these cases with it (or accept them knowingly).
