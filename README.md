Modular OWASP Cheat Sheet Series security skill for Claude Code with review, scan, harden, and threat-model commands.

**# OWASP Security Skill for Claude Code**

A compact, modular security skill for **Claude Code** built from the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) (December 2026).

Instead of loading hundreds of rules into every conversation, this skill splits the guidance into 9 focused reference files. Claude reads only the file(s) needed for your current tech stack and task, keeping context usage low and answers sharp.

---

**## Features**

- **Context-friendly structure:** `SKILL.md` acts as a lightweight router to domain-specific `references/*.md` files.
- **4 interactive modes:** Run targeted security reviews, static scans, config hardening, or STRIDE threat models.
- **Built-in static checks:** Uses fast `rg` (ripgrep) queries and dependency audit commands before manual code review.
- **Practical guardrails:** Distinguishes OWASP's strict positions (such as Post-Quantum Cryptography and retiring P-256/ES256) from platform limits (like Apple Secure Enclave).

---

**## Installation**

Unzip the package and place the `owasp-security` folder in your Claude Code skills directory:

- **Project-level (this repo only):**
  ```text
  .claude/skills/owasp-security-skill/


⚬ Global (all projects):
  ~/.claude/skills/owasp-security-skill/
  

**Usage**

**Automatic Mode**

When you write or edit code, Claude automatically applies the matching OWASP rules in the background and only mentions rules that changed a design choice.

**Command Modes**

You can invoke the skill directly with a mode and a target path or topic:

Command	What It Does
/owasp-security review <path>	Audits files or a git diff against relevant OWASP sheets and reports findings sorted by severity.
/owasp-security scan [path]	Runs built-in rg static security checks first, then reviews matches in context to filter out false positives.
/owasp-security harden <path|topic>	Refactors code or configs (Docker, Kubernetes, GitHub Actions, HTTP headers, frameworks) to meet OWASP baselines.
/owasp-security threat-model <feature>	Builds a concise STRIDE and abuse-case table (concurrent, repeated, or out-of-order calls) with OWASP mitigations.

**Examples**

/owasp-security review src/auth/
/owasp-security scan .
/owasp-security harden Dockerfile
/owasp-security threat-model "checkout and payment flow"


What scan and review Check Automatically

Before reading files manually, Claude runs targeted rg commands to catch high-signal issues:

1. Injection & Dangerous Sinks: eval(), new Function, dangerouslySetInnerHTML, innerHTML, document.write, child_process.exec(), shell=True, pickle.load, yaml.load(), render_template_string, BinaryFormatter.
2. Weak Crypto & Randomness: Math.random(), java.util.Random, mt_rand(), md5(), sha1(), AES.MODE_ECB, JWT alg: none, unsafe Json.NET TypeNameHandling.
3. Permissive Framework & CORS Configs: CORS_ALLOW_ALL_ORIGINS, AllowAnyOrigin, origin: true, ALLOWED_HOSTS *, trust proxy: true, DRF AllowAny / fields = "__all__", Laravel $guarded = [].
4. Docker & Kubernetes Red Flags: docker.sock, --privileged, allowPrivilegeEscalation: true, runAsRoot, cluster-admin, --no-sandbox.
5. GitHub Actions Supply-Chain Risks: pull_request_target, secrets: inherit, and unpinned actions using @main, @master, or @v* instead of a full commit SHA.
6. Exposed Secrets & Env Leaks: AWS access keys (AKIA...), private key blocks, and NEXT_PUBLIC_ secret/token variables.

**Dependency & Lockfile Checks**

Depending on your project, the skill also checks:

⚬ Node.js: npm audit --omit=dev, lockfile presence, and ignore-scripts=true in .npmrc.
⚬ Python: pip-audit or uv pip check.
⚬ Containers / IaC: trivy fs . (if installed).

**Review Output Format**

Audit results are structured in three clear parts:

1. Summary: Audited scope and the OWASP cheat sheets applied.
2. Findings: Grouped by severity (Critical → High → Medium → Low) using:
   [Severity] file:line — Broken rule (OWASP: <Sheet Name>) → Concrete fix
   
3. Quick Wins: Missing baseline security headers, compiler/runtime flags, or CI hardening steps.

**Repository Structure**

owasp-security/
├── SKILL.md                          # Main router, modes, global rules, and audit commands
├── README.md                         # Setup and usage guide
└── references/
    ├── auth-and-access.md            # Auth, passwords, MFA, passkeys, sessions, JWT, OAuth2, SAML, RBAC, IDOR
    ├── input-and-injection.md        # Business logic, multi-tenant, SQLi, NoSQL, OS cmd, SSTI, XXE, SSRF, uploads, logging
    ├── web-and-frontend.md           # XSS, CSP, CSRF, CORS, HTTP headers, React, Next.js, JS/TS, Node, NPM, WebSockets
    ├── apis-and-arch.md              # REST, GraphQL, gRPC, SOAP, webhooks, microservices, Zero Trust, DB, threat modeling
    ├── crypto-and-secrets.md         # Encryption, key management, PQC, TLS, HSTS, pinning, secrets, privacy
    ├── frameworks-mobile.md          # Django, DRF, FastAPI, Laravel, Symfony, Rails, .NET, Java, PHP, C/C++, iOS, Android
    ├── infra-and-cicd.md             # Docker, Kubernetes, IaC, Cloud, Serverless, CI/CD, GitHub Actions, SBOM
    ├── ai-and-agents.md              # AI agents, prompt injection, MCP servers, RAG, model ops, AI-assisted coding
    └── specialized.md                # Automotive, drones, AdTech, AML agent payments, agent execution evidence


**Core Guardrails**

⚬ Fail closed: Deny access on missing rules, policy errors, timeouts, or failed checks.
⚬ Session baseline: Target 128+ bits of CSPRNG entropy (64-bit minimum), use __Host- cookies (Secure; HttpOnly; SameSite=Strict; Path=/), and never store tokens in localStorage or sessionStorage.
⚬ Verify exact values: Whenever exact parameters or compliance baselines matter, the skill names the source OWASP Cheat Sheet so you can confirm against the latest upstream documentation.
