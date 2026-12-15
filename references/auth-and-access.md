# Authentication, Sessions, Federation and Authorization

### Authentication
- Require 8+ character passwords with MFA, 15+ without; allow at least 64.
- Return identical text, HTTP status and timing for unknown user, wrong password and locked account.
- Count login failures per account, not per IP.
- Validate OIDC ID token `iss`, `aud`, `exp` and signature via JWKS.
- Key federated identities on `iss` + `sub`; never auto-link on `email`.

### Authentication Patterns
- Make the sidecar strip or overwrite every inbound identity header.
- Authenticate external actors at the edge and issue a signed internal JWT.

### Multifactor Authentication
- Generate OTPs with a CSPRNG: short-lived, single use, attempt-limited, stored hashed, never logged.
- Use a 30-second TOTP step; accept the current step plus at most one previous.
- For passkeys as MFA, check the UV flag server-side.

### Passkey Security
- Use a maintained WebAuthn library; never hand-write assertion verification.
- Use an exact origin allowlist, never request headers.
- Generate challenges with a CSPRNG: 16+ bytes, short expiry, single use.
- OWASP's position: prefer ML-DSA or ES384; allow RS256 only with 2048+ bit modulus.

### Password Storage
- Default to Argon2id: `m=19456`, `t=2`, `p=1`, or `m=47104`, `t=1`, `p=1`.
- Otherwise use scrypt: `N=2^17`, `r=8`, `p=1`.
- Use bcrypt for legacy only: work factor 10+, maximum input 72 bytes.
- For FIPS-140 use PBKDF2: HMAC-SHA256 at 600,000 iterations or HMAC-SHA512 at 220,000.

### Forgot Password
- Return the same message and response time for existing and unknown accounts.
- Make tokens CSPRNG, single use, expiring, bound to one user and stored hashed.
- Never build the reset link from the `Host` header.
- After reset, do not log the user in automatically; invalidate existing sessions.

### Choosing and Using Security Questions
- Do not use security questions in new systems.
- Hash answers like passwords; lowercase before hashing and comparison.

### Credential Stuffing Prevention
- Require MFA for risky logins: new device, browser, IP or unusual country.
- Verify the whole PIN or memorable word, never selected characters.

### Session Management
- Set `Set-Cookie: __Host-SessionID=<value>; Secure; HttpOnly; SameSite=Strict; Path=/`; leave `Domain` unset.
- Generate IDs with a CSPRNG: target 128+ bits of entropy (64 bits absolute minimum).
- Regenerate the ID on login and every privilege change.
- On logout, invalidate server-side and send `Clear-Site-Data: "cache", "cookies", "storage"`.
- Never keep session IDs, JWTs or refresh tokens in `localStorage` or `sessionStorage`.

### Cookie Theft Mitigation
- On a suspicious session, block with HTTP 403 and require re-authentication, then issue a new cookie.
- Never accept a solved CAPTCHA as validation.

### JSON Web Token
- Hardcode an algorithm allowlist at verification, such as `algorithms=["ES384"]`; reject `alg: none`.
- Never trust `jwk`, `jku`, `x5u` or `x5c` from the token; sanitise `kid`.
- Require and validate `exp`, `iss` and `aud`.
- OWASP's position: prefer ES384; ES256, RS256-512 and EdDSA are not recommended.

### OAuth2
- Use Authorization Code with PKCE (`response_type=code`); never Implicit, Password Credentials or plain PKCE.
- Allow no open redirects and no `http` redirect URIs except native-app loopback.
- Sender-constrain tokens with DPoP or mTLS; rotate refresh tokens.

### SAML Security
- Require a signed Assertion or Response; verify against a local per-partner key, ignoring `KeyInfo`.
- Select security elements by absolute XPath, never `getElementsByTagName`.
- Reject `rsa-sha1`, `hmac-sha1`, SHA-1 `DigestMethod` and XMLEnc RSA 1.5.
- Check `Destination`, `<saml:Audience>`, `NotBefore`, `NotOnOrAfter`, `Recipient` and `InResponseTo`.

### Identity Propagation Patterns
- For JWTs check signature, allowed algorithm, issuer, audience, token type and validity.
- Never use an OIDC ID token as an API access token.
- With a trusted proxy header, strip client-supplied copies and authenticate the proxy.

### Workload Identity Federation
- Replace long-lived cloud keys in CI/CD with OIDC federation; then revoke the keys.
- Pin exact `iss`, `aud` and `sub` in the trust policy; use no wildcards.
- Set `id-token: write` at job level, only where needed.

### Authorization
- Deny any request that matches no rule.
- Check every request server-side through one global mechanism; client-side checks are UX only.
- Avoid hard-coded chains such as `user.hasAnyRole("SUPERUSER", "ADMIN", "ACCT_MANAGER")`.

### Authorization Decisions And Output Handling
- Never treat an empty or truncated authorized-ID list as "no restriction".
- Cover list, search, export, count, aggregate and direct reads.
- Bind filter values as parameters; allowlist field names and operators.
- Deny on PDP error, timeout or absent filter.

### Authorization Patterns
- Use gateways for coarse checks only; keep object-level checks in the service.
- Deny on PDP errors and timeouts; never enable allow-on-failure.

### Authorization Policy And Data Distribution
- Derive identity, roles, ownership and tenant from trusted sources, never the end-user request.
- At startup serve nothing protected until policy and data are valid.

### Authorization Regression Testing
- User B tries read, update and delete on user A's object; assert `403` or `404`.

### Authorization Testing Automation
- Assert status codes only: `200` allowed, `403` denied, anything else fails.
- Disable `external-general-entities`, `external-parameter-entities` and `load-external-dtd` in the matrix XML parser.

### Insecure Direct Object Reference Prevention
- Rails: use `@current_user.projects.find(params[:id])`, not `Project.find(params[:id])`.
- Spring Data: use `findByIdAndOwnerId(id, currentUser().getId())`, not `findById(id)`.
- Return the same `404` for missing and forbidden when existence is sensitive.
- `@PreAuthorize` needs `@EnableMethodSecurity` on a `@Configuration` class.

### Legacy Application Management
- Require authentication by the application, an IdP or a VPN in front.
