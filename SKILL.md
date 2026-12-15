---
name: owasp-security
description: Apply OWASP Cheat Sheet Series security rules when writing, reviewing, or hardening code, APIs, auth, crypto, frontend, infrastructure, CI/CD, mobile, or AI/MCP features. Supports modes: review, scan, harden, threat-model.
argument-hint: "[review|scan|harden|threat-model] [path-or-topic]"
---

# OWASP Security Guide (Compact)

Actionable rules distilled from the OWASP Cheat Sheet Series (read December 2026). Do **not** load all reference files—read only the matching `references/*.md` file(s) for the current stack and task.

## Modes (via `$ARGUMENTS`)

If invoked explicitly with arguments, follow the matching mode. Otherwise, apply rules silently while writing code and mention only rules that changed a design choice.

- **`review <path>`** — Audit the target files or git diff against relevant `references/*.md`. Report findings sorted by severity (`Critical` → `High` → `Medium` → `Low`) using:
  `[Severity] file:line — Broken rule (OWASP: <Sheet Name>) → Concrete fix`
- **`scan [path]`** — Run the deterministic static checks in **Quick Audit Commands** below first, then inspect hits in context and filter out false positives.
- **`harden <path|topic>`** — Proactively refactor code or configs (Docker, K8s, GitHub Actions, HTTP headers, framework settings) to meet OWASP baselines.
- **`threat-model <feature>`** — Produce a concise STRIDE + abuse-case table (out-of-order, concurrent, repeated calls) with concrete mitigations mapped to OWASP sheets.

## Global Rules & Guardrails

1. **Be specific:** Prefer the most specific cheat sheet (e.g., `Nextjs Security` over `Web Frontend Security`).
2. **Fail closed:** Deny on missing rules, policy/PDP errors, timeouts, or verification failures.
3. **Session & token baseline:** Target 128+ bits of CSPRNG entropy for session IDs (64-bit absolute minimum); never store tokens/sessions in `localStorage`/`sessionStorage`; prefer `__Host-` cookies (`Secure; HttpOnly; SameSite=Strict; Path=/`).
4. **PQC / Crypto nuance:** OWASP's series retires P-256, ES256, standalone X25519, and EdDSA in favor of ML-KEM / ML-DSA / ES384. Present this as **OWASP's position**, not settled industry consensus—platform limits (e.g., Apple Secure Enclave P-256 only, IdP compatibility) can outweigh it.
5. **Exact values:** For exact parameter numbers or regulatory baselines, name the OWASP Cheat Sheet so the user can confirm against upstream.

## Reference Routing Table

Read only the file(s) relevant to the current task:

| Domain / Trigger | Reference File |
|---|---|
| Auth, passwords, MFA, passkeys, sessions, JWT, OAuth2, SAML, RBAC, IDOR | `references/auth-and-access.md` |
| Input validation, business logic, multi-tenant, SQLi, NoSQL, OS cmd, SSTI, XXE, deserialization, SSRF, path traversal, uploads, errors, logging | `references/input-and-injection.md` |
| XSS, DOM clobbering, CSP, CSRF, CORS, headers, React, Next.js, JS/TS, Node, NPM, WebSockets | `references/web-and-frontend.md` |
| REST, GraphQL, gRPC, SOAP, webhooks, microservices, Zero Trust, DB, secure design, review, threat modeling | `references/apis-and-arch.md` |
| Encryption, key management, PQC, TLS, HSTS, pinning, secrets, privacy | `references/crypto-and-secrets.md` |
| Django, DRF, FastAPI, Laravel, Symfony, Rails, .NET, Java, JAAS, PHP, C/C++, iOS, Android | `references/frameworks-mobile.md` |
| Docker, Kubernetes, IaC, AWS/Azure/GCP, Serverless, CI/CD, GitHub Actions, SBOM, dependencies, virtual patching | `references/infra-and-cicd.md` |
| AI agents, prompt injection, MCP servers, RAG, model ops, AI-assisted coding | `references/ai-and-agents.md` |
| Automotive, drones, AdTech, AML agent payments, agent execution evidence | `references/specialized.md` |

## Quick Audit Commands (`scan` / `review` mode)

Run relevant commands with Bash (`rg` / `git`) to surface high-signal hotspots before reading files manually:

```bash
# 1. Dangerous sinks & injection hotspots (JS/TS/Python/Java/PHP/.NET)
rg -n "(eval\(|new Function|dangerouslySetInnerHTML|bypassSecurityTrust|innerHTML|document\.write|child_process\.exec\(|shell=True|pickle\.loads?|yaml\.load\(|render_template_string|BinaryFormatter)" .

# 2. Weak crypto & non-CSPRNG
rg -n "(Math\.random\(|java\.util\.Random|mt_rand\(|md5\(|sha1\(|AES\.MODE_ECB|alg.*none|TypeNameHandling\.(All|Auto|Objects))" .

# 3. Permissive CORS, hosts, CSRF, or auth misconfigs
rg -n "(CORS_ALLOW_ALL_ORIGINS|AllowAnyOrigin|origin:\s*true|ALLOWED_HOSTS.*\*|trust proxy.*true|AllowAny|fields\s*=\s*['\"]__all__['\"]|\$guarded\s*=\s*\[\])" .

# 4. Docker & Kubernetes red flags
rg -n -g "*Dockerfile*" -g "*.yml" -g "*.yaml" "(docker\.sock|--privileged|privileged:\s*true|allowPrivilegeEscalation:\s*true|runAsRoot|cluster-admin|--no-sandbox)" .

# 5. GitHub Actions supply-chain & injection risks (unpinned actions, pull_request_target, secrets: inherit)
rg -n -g ".github/workflows/*.yml" -g ".github/workflows/*.yaml" "(pull_request_target|secrets:\s*inherit|uses:\s*[^@]+@(main|master|v[0-9]+))" .

# 6. Exposed secrets / env leaks in repo
rg -n "(AKIA[0-9A-Z]{16}|BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY|NEXT_PUBLIC_.*(SECRET|KEY|TOKEN))" .
```

### Dependency & Lockfile Checks (run what matches the repo)

- **Node:** `npm audit --omit=dev` — also check `.npmrc` for `ignore-scripts=true` and lockfile presence.
- **Python:** `pip-audit` or `uv pip check`.
- **Containers / IaC:** `trivy fs .` (if installed).

## Review Output Format

Keep findings concise and actionable:
1. **Summary:** Scope audited + OWASP sheets applied.
2. **Findings:** Grouped by severity (`Critical`, `High`, `Medium`, `Low`), each with `file:line`, broken rule, OWASP sheet name, and minimal diff/fix.
3. **Quick Wins:** Missing baseline headers, flags, or CI hardening if applicable.
