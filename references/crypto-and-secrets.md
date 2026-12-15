# Cryptography, TLS, Secrets and Privacy

### Cryptographic Storage
- Use AES-256 (128 minimum) in GCM or CCM; else CTR or CBC with Encrypt-then-MAC.
- Never use ECB or custom algorithms; let the library generate IVs.
- Use a CSPRNG (`SecureRandom`, `secrets`, `crypto/rand`); reject `Math.random()`, `java.util.Random`, `mt_rand()`, `uniqid()`, `math/rand`.

### Key Management
- Use each key for one purpose; wrap keys only with equal or stronger keys.
- Limit AES-GCM with random 96-bit IVs to 2^32 encryptions per key.

### Post Quantum Cryptography
- Default to ML-KEM-768 for key establishment and ML-DSA-65 for signatures.
- OWASP's position: retire P-256 and ES256 now; deprecate standalone X25519, X448 and EdDSA.
- Accept `X25519MLKEM768` and `SecP384r1MLKEM1024`; reject `SecP256r1MLKEM768`.

### Transport Layer Security
- Default to TLS 1.3; allow TLS 1.2 only for compatibility.
- Allow only AES-GCM or ChaCha20-Poly1305; disable `TLS_RSA_*`, static `TLS_DH_*` and `TLS_ECDH_*`.
- In OpenSSL 3.5+ set `Groups = X25519MLKEM768/secp384r1`.
- Keep 0-RTT off; if on, answer unsafe requests with `425 Too Early`.
- Set `Secure` and the `__Secure-` prefix on all cookies.
- On sign-out send `Clear-Site-Data: "cache", "cookies", "storage"`.

### HTTP Strict Transport Security
- Target `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`.

### Pinning
- Do not pin by default; pin only in native clients, never in web apps.
- Pin the SHA-256 of the `SubjectPublicKeyInfo` plus a backup pin.
- In OpenSSL match against `SSL_get0_verified_chain()`, never `SSL_get_peer_cert_chain()`.
- In Electron `ses.setCertificateVerifyProc`, return `callback(-3)` on match, `-2` on mismatch, never `0`.

### Secrets Management
- Avoid environment variables; never use Docker `ENV` or `ARG` or bake secrets into images.
- In CI use short-lived OIDC workload-identity tokens scoped to job and stage.
- Zero secrets with `memset_s()`, `explicit_bzero()` or `SecureZeroMemory()`.
- In Java, .NET and Go hold credentials in mutable byte arrays, not strings.

### Cloud Secrets Management
- Grant no blanket read on all secrets; prefer temporary credentials.
- Allow no open `iam:PassRole`-style grants.

### User Privacy Protection
- Show users their active sessions and let them revoke any.
- Block third-party remote content in user-generated material by default, or let users block it.
