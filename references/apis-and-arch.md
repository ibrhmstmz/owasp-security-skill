# APIs, Services, Architecture and Secure Design

### REST Security
- Reject JWTs with `{"alg":"none"}`; take the algorithm from config, never the token header.
- Check `iss`, `aud` and `exp`; on logout, denylist the `jti` until expiry.
- Return `401` for a bad API key, `403` for no access, `405`, `413`, `415`, `429`.
- Send `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` and `Strict-Transport-Security`.

### REST Assessment
- Swap object IDs between two accounts for `GET`, `PUT`, `PATCH` and `DELETE`.
- Add out-of-contract fields like role to writes, then read back to confirm.

### GraphQL
- Limit query depth and cost with `graphql-depth-limit` and `graphql-cost-analysis`.
- Authorise in every resolver, per field; audit `node`/`nodes` fields.
- Cap operations per batch; disable batching for login and OTP.
- Disable introspection, GraphiQL and "did you mean" suggestions in production.

### gRPC Security
- Add a stream interceptor; a unary interceptor does not cover streaming RPCs.
- Use a per-method permission map; return `PermissionDenied` for unknown methods.
- Set `MaxRecvMsgSize` and `MaxSendMsgSize`; cap server deadlines with `context.WithTimeout`.
- Rate limit by authenticated identity, not forwarded headers; disable reflection in production.

### Web Service Security
- Validate SOAP against an XSD with maximum length and character set per parameter.
- Block XML bombs and external entities; cap SOAP message size.

### Webhook Security
- Sign event ID, timestamp and raw body with HMAC-SHA256 and a random 32-byte secret.
- Verify over the raw body captured before framework parsing.
- Compare with `hmac.compare_digest`, `crypto.timingSafeEqual` or `MessageDigest.isEqual`, never `==`.
- Reject timestamps outside about 5 minutes; cache event IDs for twice that.
- As publisher, allow `https://` only, pin the resolved IP and disable redirects.

### Microservices Security
- Make every service enforce its own authorisation, even for internal callers.
- Fail closed when validation cannot complete.
- Derive minimum scopes and store grants from recorded service-to-storage relations.

### Zero Trust Architecture
- Avoid SMS; a biometric alone is not MFA.
- Enforce access control in server-side code; a WAF never grants access.

### Network Segmentation
- Never let a public web server reach the database directly.
- Never let a database host reach the Internet.

### Database Security
- Never connect as `root`, `sa` or `SYS`; never let the application account own the database.
- Grant only needed statements, usually `SELECT`, `UPDATE` and `DELETE`.
- On MS SQL, disable `xp_cmdshell`, `xp_dirtree`, CLR and Mixed Mode authentication unless required.
- On MySQL, run `mysql_secure_installation` and revoke `FILE` from all users.

### Secure Product Design
- Authenticate and authorise every request, including internal ones.
- Validate type, format, length and business constraints, and still parameterise SQL.
- Fail into a defined secure state.

### Secure Code Review
- Grep for hardcoded secrets, `eval`, `exec`, `innerHTML` and `document.write`.
- Require session tokens with at least 128 bits of entropy (64 bits absolute minimum).
- Set `HttpOnly`, `Secure` and `SameSite` on cookies.
- Use authenticated AES and SHA-256 or stronger.
- OWASP's position: use ML-KEM for key establishment and ML-DSA or SLH-DSA for new long-lived signatures.
- Give CBC unpredictable IVs and GCM IVs unique per key.
- Check TOCTOU, atomicity and rules bypassable by calling the API directly.

### Threat Modeling
- Identify threats with STRIDE.
- Use abuse cases for workflows run out of order, repeatedly or concurrently.

### Attack Surface Analysis
- Remove parallel versions, unused features, stale backups and dead code.
- Store no confidential data you do not need.

### Vulnerability Disclosure
- Serve `/.well-known/security.txt` per RFC 9116 with `Contact` and `Expires`.

### Security Terminology
- Treat encoding as representation, not protection: Base64 gives no confidentiality.
- Sanitise HTML with a maintained allow-list sanitiser, not by stripping `<script>` tags.
- Add no separate prehash before signing unless the algorithm and API require it.
