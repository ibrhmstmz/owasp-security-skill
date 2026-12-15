# Browser Security, Frontend and JavaScript Ecosystem

### Cross Site Scripting Prevention
- Flag `dangerouslySetInnerHTML`, `bypassSecurityTrustAs*`, `unsafeHTML` and `inner-h-t-m-l` in review.
- Sanitise user HTML with DOMPurify, JSoup or AntiSamy; never mutate it afterwards.
- Enforce Trusted Types with `require-trusted-types-for 'script'` and a `trusted-types` allowlist.

### DOM based XSS Prevention
- Keep untrusted data out of `eval`, `Function`, string `setTimeout`/`setInterval` and `on*` handlers.
- Do not treat `JSON.stringify` as output encoding; neutralise `</script` for inline scripts.

### DOM Clobbering Prevention
- Set DOMPurify `SANITIZE_NAMED_PROPS: true`; keep `SANITIZE_DOM` on.
- Type-check `document.*` and `window.*` values with `instanceof` before use.

### XSS Filter Evasion
- Do not defend with blocklists or regex filters; they fail structurally.
- Allowlist schemes and hosts after parsing; block `javascript:` and `data:`.

### Content Security Policy
- Prefer strict policy: `script-src 'nonce-{RANDOM}' 'strict-dynamic'; object-src 'none'; base-uri 'none'`.
- Generate a fresh random nonce per response; set it only on trusted script tags.
- Set `frame-ancestors`, `form-action` and `base-uri` explicitly; they do not inherit `default-src`.

### Cross-Site Request Forgery Prevention
- For stateless apps, use a signed double-submit cookie with HMAC-SHA-256 and a server secret.
- Reject `Sec-Fetch-Site: cross-site` on non-safe methods; allow `same-origin` and `none`.
- Set `SameSite=Strict` or `Lax` with `Secure`; prefer the `__Host-` prefix.

### Clickjacking Defense
- Send `Content-Security-Policy: frame-ancestors 'none'`, or `'self'`, or an explicit list.
- Add `X-Frame-Options: DENY` or `SAMEORIGIN` as legacy fallback; never use `ALLOW-FROM`.

### CORS Security
- Echo `Origin` only on exact match against a fixed allowlist; send `Vary: Origin`.
- Never combine `Access-Control-Allow-Credentials: true` with `*` or a reflected origin.
- Flag Express `origin: true`, ASP.NET `AllowAnyOrigin`, `SetIsOriginAllowed(_ => true)` and Django `CORS_ALLOW_ALL_ORIGINS`.

### HTML5 Security
- Pass an exact target origin to `postMessage`, never `*`; compare `event.origin` by full-string equality.
- Keep session identifiers, tokens and secrets out of `localStorage` and `sessionStorage`; use `HttpOnly` cookies.

### HTTP Headers
- Set `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`.
- Set `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`.
- Omit `X-XSS-Protection` or send `0`.

### XS Leaks
- Reject `Sec-Fetch-Site: cross-site` on sensitive endpoints.
- Set `SameSite` explicitly; `Lax` still sends cookies on top-level GET navigation.

### Third Party Javascript Management
- Add `integrity="sha384-..."` with `crossorigin="anonymous"` to vendor script tags.
- Isolate vendor code in a cross-origin `sandbox` iframe; check `event.origin` exactly.

### Web Frontend Security
- Write text with `textContent`; pass rich HTML through `DOMPurify.sanitize()` before `innerHTML`.
- Ban `eval()` and `new Function()`.
- Return JSON with an object outermost; wrap arrays as `{"result": [...]}`.

### Micro Frontend Security
- Put less-trusted features in a cross-origin iframe with minimal `sandbox` tokens.
- Never combine `allow-scripts` with `allow-same-origin` for host-origin content.
- Use exact `targetOrigin`, match `event.origin` exactly, and check `event.source` against the frame's `contentWindow`.

### Browser Extension Vulnerabilities
- Set `content_security_policy.extension_pages` to `default-src 'self'; script-src 'self'; object-src 'none';`.
- Extension storage is unencrypted; use `chrome.storage.session` for sensitive data.
- In the service worker, verify `sender.id === chrome.runtime.id`.

### React Security
- Before `dangerouslySetInnerHTML`, run DOMPurify with `SANITIZE_NAMED_PROPS: true`.
- Allow-list `href` schemes `https:` and `http:`; never `javascript:` or `data:`.
- Never spread untrusted objects into JSX.
- Authenticate and authorize inside every Server Function.

### Nextjs Security
- Use `proxy.ts` or `middleware.ts` for optimistic redirects only; patch CVE-2025-29927.
- Treat each Server Action as a public POST endpoint; keep `serverActions.allowedOrigins` narrow.
- `NEXT_PUBLIC_` values and `getServerSideProps` props are client-visible.
- Fully specify `images.remotePatterns`; omitted fields are wildcards.

### JavaScript and TypeScript Security
- Ban `eval`, `Function`, `with`, and string arguments to `setTimeout` or `setInterval`.
- Reject key segments `__proto__`, `constructor`, `prototype`.
- Use `unknown` not `any`; enable `strict` and `noUncheckedIndexedAccess`.

### Nodejs Security
- Set body limits per route, for example `express.json({ limit: '100kb' })`.
- `req.query` values may be strings, arrays or nested objects; use `hpp`.
- Set `trust proxy` to a hop count or proxy list, never `true`.
- Avoid `child_process.exec`; `node:vm` is not a sandbox.

### NPM Security
- Install with `npm ci` or `yarn install --frozen-lockfile`.
- Set `ignore-scripts=true` in the root `.npmrc`; allow-list with `@lavamoat/allow-scripts`.
- Verify every package, especially AI-suggested names, with `npm view <name>`.

### NodeJS Docker
- Pin `FROM node:lts-alpine@sha256:<digest>`; run as `USER node`.
- Use `RUN apk add dumb-init` and `CMD ["dumb-init", "node", "server.js"]`.
- Never pass `NPM_TOKEN` through `ENV` or `ARG`; use `RUN --mount=type=secret`.

### Subdomain Takeover Prevention
- Remove or repoint the DNS record, wait the TTL, then delete the resource.
- Scope session cookies to the exact FQDN with the `__Host-` prefix.
- Use no `*.example.com` in CSP; exact-match CORS origins and OAuth redirect URIs.

### WebSocket Security
- Use `wss://` only; validate `Origin` on every handshake against an exact allow-list.
- In Node `ws`, set `perMessageDeflate: false` and `maxPayload: 64 * 1024`.
- Send tokens in the first message, not the URL query string.
