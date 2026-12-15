# Languages, Frameworks and Mobile

### Django Security
- Read `SECRET_KEY` and `ALLOWED_HOSTS` from the environment with no fallback.
- Set `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE`; name cookies `__Host-sessionid` and `__Host-csrftoken`.
- Avoid `safe` and `mark_safe()`; pass data to JS with `json_script`.

### Django REST Framework
- Replace the `AllowAny` default in `DEFAULT_PERMISSION_CLASSES`.
- Call `self.check_object_permissions(self.request, obj)` in every `get_object()` override.
- Never use `fields = "__all__"` or `Meta.exclude`.

### FastAPI Security
- Verify the token in the dependency; `OAuth2PasswordBearer` validates nothing.
- Decode JWTs with a fixed `algorithms=[...]` list and `options={"require": ["exp", "iss", "aud"]}`.
- Set `ConfigDict(extra="forbid")`; set `response_model` to hide `password_hash`.

### Laravel
- Never pass `$request->all()` to models or set `$guarded = []`.
- Add `throttle:10,1`; the Laravel 11+ `api` group has no default throttle.

### Symfony
- Check `isCsrfTokenValid('delete-post', $token)` on a POST-only route before any state change.
- Check paths with `realpath()` and `str_starts_with` including `DIRECTORY_SEPARATOR`.

### Ruby on Rails
- Never `redirect_to params[...]`; use `url_from` with a fixed fallback.
- Anchor host regexes with `\A` and `\z`, not `^` and `$`.

### DotNet Security
- Pass `lockoutOnFailure: true` to `PasswordSignInAsync`.
- Never use `BinaryFormatter`; never reuse an `AesGcm` nonce.

### Java Security
- Never deserialize untrusted data, including database-stored data, with Java native serialization.

### JAAS
- In `commit()`, add principals and credentials only if this module's login succeeded.
- Keep passwords in `char[]` and wipe after use; never hold them in a `String`.

### PHP Configuration
- Set `allow_url_include = Off` and a dedicated `open_basedir`.
- Set `session.use_strict_mode = 1` and `session.cookie_samesite = Strict`.

### C-Based Toolchain Hardening
- Compile with `-fstack-protector-strong -fstack-clash-protection -D_FORTIFY_SOURCE=3 -fPIE -pie -fcf-protection=full`.
- Link with `-Wl,-z,relro -Wl,-z,now -Wl,-z,noexecstack`.

### Mobile Application Security
- Keep revocable, device-specific tokens in Keychain on iOS or Keystore on Android.
- Android: build keys with `KeyGenParameterSpec.Builder` and `.setIsStrongBoxBacked(true)`; fall back to TEE.
- Android: set `.setUserAuthenticationRequired(true)` on sensitive keys.
- Android: use Play Integrity API with server-side verdict validation, not SafetyNet.
- iOS: create keys with `SecKeyCreateRandomKey` and `kSecAttrTokenIDSecureEnclave`.
- iOS: gate key use with `kSecAccessControlBiometryAny` or `kSecAccessControlUserPresence`.
- iOS: verify `DCAppAttestService` assertions server-side.
- iOS: set App Intent `authenticationPolicy = .requiresLocalDeviceAuthentication`.
- iOS: never treat `isProtectedDataAvailable` as an authentication check.
- iOS: mark widgets `privacySensitive(_:)`; set `NSFileProtectionComplete` on the extension.
