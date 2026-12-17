# 7. CSRF, secure uploads, data encryption, IDOR, and attack-path review

## CSRF

Reference code: `core/Router.php`, `core/Csrf.php`, `app/Helpers/functions.php` (`csrf_token()`, `csrf_field()`).

- `Router::add()` adds the `csrf` middleware by default for **every** `POST`, `PUT`, `PATCH`, `DELETE` method, unless the route explicitly has `no-csrf`.
- The only `no-csrf` route in the sample code is `POST /v/{token}` (a public recording page, no session). That route has a 48-character one-time token, hashed with an expiry, and checks `Origin`, and validates it.
- `Csrf::token()`: a random token of at least 40 characters (`bin2hex(random_bytes(32))`) stored in the session.
- `Csrf::verify()`:
  - Token from `_token` or the `X-CSRF-Token` header.
  - Comparison with `hash_equals` (timing-resistant).
  - If an `Origin` header is present, its host must match `HTTP_HOST`.
- Invalid → `HttpException(419)` or JSON 419; in `Application::renderError(419)` the CSRF token is cleared from the session.
- Templates include `<?= csrf_field() ?>`; JS sends the `X-CSRF-Token` header from the `csrf-token` meta tag or `data-csrf`.
- **In a new project**: equip every form and mutating fetch with a token. Use `no-csrf` only for endpoints with a strong alternative authentication (one-time token, HMAC signature) and an Origin check.

## Secure uploads (`App\Services\FileStorageService`)

Path: `app/Services/FileStorageService.php`. Files are stored in `storage/private` (outside the web root).

### Validation (`validate`)

1. Upload error code (`UPLOAD_ERR_OK`).
2. Size: `> 0` and `<= max` (default file 5 MB, video 60 MB, audio 10 MB; configurable via `upload_max_document_mb` / `upload_max_video_mb`).
3. `is_uploaded_file($tmp)` (prevents path spoofing).
4. **Real file type with `finfo(FILEINFO_MIME_TYPE)`** — never trust `$_FILES['type']` or the user's extension.
5. MIME allowlist from `config/app.php`:
   - `document_mimes`: `image/jpeg`, `image/jpg`, `image/png` → `jpg`/`png`
   - `ticket_mimes`: the same + `application/pdf`
   - `video_mimes`: `video/webm`, `video/mp4`
   - `audio_mimes`: `audio/webm`, `audio/ogg`, `audio/mpeg`, `audio/mp4`, `audio/x-m4a`, `audio/wav`, `video/webm`
6. For images: `getimagesize($tmp)` must succeed (a PHP file with a .jpg extension is rejected).
7. Rejection → `Log::security('upload.mime_rejected')` and `ValidationException`.

### Storage (`move`)

- Target folders: `storage/private/files/<userId>`, `storage/private/videos/<userId>`, `storage/private/attachments/<id>`.
- File name: `bin2hex(random_bytes(16)) . '.' . $extension` (extension from the MIME allowlist, not from the user's name).
- `move_uploaded_file` and `chmod 0640`.
- Automatically creates `storage/private/.htaccess` with `Require all denied` and `Deny from all`.
- The original name is stored in the DB only for correct display (`mb_substr` 200 characters) and sanitized when streaming.
- Do not use `public/uploads` for private files.

### Download/display

- Only through a controller with an ownership check (`UserController::downloadFile`, `StaffController::showFile`, `AdminController::showFile` — examples) and with `document_access_logs` and `audit` records.
- Headers: `Content-Disposition` with a sanitized name, `X-Content-Type-Options: nosniff`, `Cache-Control: private, no-store, max-age=0`.
- Do not use `inline` for unknown files; `attachment` (`$inline = false`) is safer. In the sample code some files are served inline so they can be viewed.

### Other uploads to review

- Services that upload a form or downloadable package have their own upload path and may only check the extension; in a new project, check the real file type with `finfo` as well and keep the storage location in `storage/private`.

## Encrypting sensitive data (`core/Crypto.php`)

- AES-256-GCM: output `v1:` + `base64(iv(12) . tag(16) . cipher)`.
- 32-byte key: from `security.app_key` (`APP_KEY`, base64) or the `storage/private/app.key` file with `0600` permissions; if missing, `random_bytes(32)` generates it.
- `hash()` = `hash_hmac('sha256', value, key)` for equality lookups on encrypted columns (such as `national_id_hash`).
- `mask()` to show part of a value.
- Identity data (national ID, birth certificate number, ...) is stored encrypted in tables; `*_hash` columns are for lookups.
- Legacy values without the `v1:` prefix are returned as plaintext in `decrypt` (backward compatibility with old data).

## IDOR prevention / ownership authorization

Patterns verified in the code:

- **Regular user**: the user controller checks `(int) $request['user_id'] !== Auth::id()` before showing/changing → 404. File download: `isOwner = file.user_id === Auth::id()`; if not the owner and without staff access, `abort(403)` and record `Log::security('file.forbidden_access')`.
- **Staff**: the staff controller accepts a record only if it belongs to their group/user, otherwise `Log::security('staff.foreign_record_access')` and `abort(403)`. Files and videos must have a `request_id` matching that record (`abort(404)`).
- **Admin**: file/video with `(int) $file['request_id'] !== (int) $id` → 404. Access in the admin controller is recorded as a security event.
- **API**: the `status()` method returns a result only if the record's `user_id` matches the current user, and the error message for "not found" and "not the owner" is identical. The video upload method checks ownership against `user_id` if `request_id` is given; otherwise it ignores it. The notification read method is limited by `Auth::id()`.
- **Messages**: the `UserMessageController`, `StaffMessageController`, and `AdminMessageController` controllers (examples) check conversation/record ownership and role (`HttpException(403)`).
- **Recording token**: a 48-character hex token, only `hash('sha256')` in the DB, status `completed`/`cancelled`, expiry (default 20 minutes); reuse gives `410` and invalid gives `404`. The upload validates the form `token` with `hash_equals` and checks `Origin`.
- The `/v/{token}` page is `no-csrf`, but since it has no session, the token serves as the credential.
- Make sure every new `{id}` route in a new project has such an ownership check; WAF and CSP do not replace this check.

## Sessions, output protection, and errors

- HTML output is escaped with `e()` = `htmlspecialchars($v, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`. JSON-LD uses `JSON_HEX_TAG | JSON_HEX_AMP`.
- `display_errors=0` in production; errors are logged in `storage/logs` and the user sees a generic message (`Application::renderError(500, ...)`). If `app.debug` is on, the real error message is returned (turn it off in production).
- On validation errors, old input is restored but passwords/OTP/tokens are cleared (`sanitizeOld`).
- CSRF/session: the CSRF token is bound to the session and compared with `hash_equals`.
- Security headers are set on file streams in `FileStorageService` (`nosniff`, `no-store`).
- `public/index.php` rejects PHP versions below 8.1.

## Dependencies and updates

- The project has no external framework (plain PHP + parameterized PDO). If you add dependencies, lock versions, keep them up to date, and do not ship `vendor/` packages in a public repository unless needed.
- Write every database schema change in `database/migrations` with idempotent statements (example: `009_request_guard.sql`).

## Things to check before release

- Remove `public/check.php` after setup.
- `storage/private/installed.lock`, `config/*.local.php`, and `storage/private/app.key` must not be in the distribution package (check in the packaging script that these files exist only in local/controlled installs; they must not be in the public repository).
- `storage/logs` contains IPs and events; do not make it public and do not commit it.
- Tokens and OTP codes must never be printed in logs or error messages.
