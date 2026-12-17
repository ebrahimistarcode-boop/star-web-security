# 4. Sessions, login, ID rotation, and authentication

Reference code: `core/Session.php`, `core/Auth.php`, `core/Router.php` (the `auth`, `guest`, `role`, `permission`, `password.changed`, and `verified` middleware), `app/Controllers/AuthController.php`.

## Secure session (`core/Session.php`)

### Session start settings

```php
$secure = (bool) ($config['secure'] ?? false)
    || (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off');

session_name((string) ($config['name'] ?? 'app_session'));
session_set_cookie_params([
    'lifetime' => $lifetime,       // 0, or 30 days with "remember me"
    'path' => '/',
    'domain' => '',
    'secure' => $secure,
    'httponly' => true,
    'samesite' => 'Lax',
]);

ini_set('session.use_strict_mode', '1');    // rejects unknown IDs (prevents fixation)
ini_set('session.use_only_cookies', '1');   // no ID in the URL
ini_set('session.cookie_httponly', '1');
ini_set('session.gc_maxlifetime', (string) $gcLifetime);
session_start();
```

- `security.session.name` (default `app_session`), `lifetime_minutes = 120`; in production behind HTTPS make `secure` true for sure (or rely on HTTPS detection).
- `remember`/`remembered`: the `app_remember=1` cookie only keeps the preference and is not a secret; it extends the session lifetime to 30 days.
- **Fingerprint**: `sha256(UA | REMOTE_ADDR)` in `_fingerprint`; if it changes, the session is destroyed and a fresh unauthenticated session is created. (The proxy limitation is covered in file 3.)

### Session ID rotation — bug and fix

- `regenerate()` is for **login**: `session_regenerate_id(true)`; the old record is deleted immediately (prevents session fixation). It is called in `Auth::login()`.
- `enforceTimeout()` runs in `Auth::touchActivity()` (on `auth` routes):
  - 120-minute idle expiry (unless remember).
  - `rotation_minutes` (default 15) → `rotate()`.
- `rotate()` uses `session_regenerate_id(false)`, which changes the ID **but keeps the old record**, and stores it in `_retired` with a `rotation_grace_seconds` deadline (default 5 seconds). The old record's file is also `touch`ed so PHP's GC collects it after the deadline; the next request's `purgeRetired()` deletes expired files (at most the last 10 records).

**What went wrong (important)**: rotation used to call `session_regenerate_id(true)`, which deleted the old record immediately. Pages and chat/call polling fire requests in parallel; requests still carrying the old ID hit a deleted record and landed on an empty session, and `use_strict_mode` issued a fresh empty cookie that overwrote the valid one → users were logged out at the 15-minute mark. The fix: a short grace period (5 seconds) instead of deleting immediately or keeping the record for 120 minutes.

```php
private static function rotate(): void
{
    self::put('_rotated_at', time());     // before rotating so a concurrent request doesn't rotate again
    $previousId = session_id();

    if (!session_regenerate_id(false)) {
        return;
    }

    self::put('_rotated_at', time());
    self::retire($previousId);            // store the previous ID with a 5-second deadline
}
```

`rotation_minutes = 0` is for testing only (rotates on every request).

## Authentication (`core/Auth.php`)

- `attempt()`: user by username or mobile number `^09\d{9}$` (sample pattern); `password_verify`; `password_needs_rehash` and hash update; disabled/blocked accounts are rejected (except unverified registration, which has a path to resend a fresh code).
- `login()`:
  - `Session::regenerate()` (deletes the old record)
  - `auth_user_id`, `_last_activity`, `_rotated_at`
  - Single-session token: `bin2hex(random_bytes(32))` in the session and `hash('sha256', $token)` in the `users.session_token` column. `user()` compares it on every request with `hash_equals`; if the session token does not match the DB, the user is logged out. "Log out of all devices" works by changing this token.
  - Records `user_sessions` and `user_activities`.
- `logout()`: records the event, `Session::destroy()` (clears `$_SESSION`, deletes the cookie with secure params, `session_destroy`).
- `mustChangePassword()` + `password.changed` middleware: if `users.must_change_password = 1`, all routes redirect to `/password/change` (except the password change itself and logout).
- `verified` middleware: `is_active === 1`.
- Roles and permissions: `role` and `permission` middleware on the `/admin`, `/operator`, `/dashboard` groups; `Auth::can()` with `role_user` and `permission_role`; `super_admin` can do everything.
- **In `Auth::user()`**, if the user has been deleted or disabled, the session's user ID is cleared.

## Login by SMS code and password reset

- The one-time code is stored hashed, becomes invalid after 5 attempts or on expiry (details in `OtpService` and file 2).
- The `verify-otp` and `reset-password` routes are protected by throttle; `guest` middleware keeps signed-in users out of login/registration pages.
- The user ID during registration/reset is kept in the session (`pending_user_id`, `reset_user_id`) and cleared when done.

## Login controller

- Login lockout responds with `HttpException(429)` and logs `Log::security('auth.lockout')` with the masked identifier.
- `sanitizeOld()` in `Application.php` removes `password`, `password_confirmation`, `_token`, and `otp` from old input restored on validation errors.
- A 419 CSRF error clears the session CSRF token so the next page gets a fresh token.
