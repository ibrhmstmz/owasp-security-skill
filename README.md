<div align="center">

# OWASP Security Skill

**A modular, command-driven security skill package distilled from the OWASP Cheat Sheet Series for Claude Code.**

![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OWASP](https://img.shields.io/badge/OWASP-Cheat_Sheet_Series-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Coverage](https://img.shields.io/badge/Coverage-144_Cheat_Sheets-2ea44f?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-9_Reference_Files-0969da?style=for-the-badge)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey?style=for-the-badge&logo=creativecommons&logoColor=white)](https://creativecommons.org/licenses/by-sa/4.0/)

</div>

---

## Table of Contents

- [Installation](#installation)
- [Usage & Command Modes](#usage--command-modes)
- [Structure & Reference Map](#structure--reference-map)
- [License & Attribution](#license--attribution)

---

## Installation

Place the `owasp-security` directory into your project-level or global Claude Code skills folder:

| Scope | Directory Path | Behavior |
| :--- | :--- | :--- |
| **Project-level** | `.claude/skills/owasp-security/` | Active only within the current repository. |
| **Global** | `~/.claude/skills/owasp-security/` | Automatically available across all projects. |

> [!TIP]
> After installation, type `/owasp-security` in a Claude Code session to verify that the skill is recognized.

---

## Usage & Command Modes

Claude **automatically triggers** this skill when writing or reviewing code in covered domains, surfacing only rules that affect a design choice. You can also invoke it explicitly with the following modes:

| Mode | Example Command | Description |
| :--- | :--- | :--- |
| **Review** | `/owasp-security review src/auth/` | Audits target files or git diffs against relevant `references/*.md` rules, sorted by severity (`Critical` to `Low`). |
| **Scan** | `/owasp-security scan .` | Runs deterministic `rg` (ripgrep) security checks first, then inspects matches in context to filter out false positives. |
| **Harden** | `/owasp-security harden Dockerfile` | Proactively refactors code or configurations (Docker, Kubernetes, GitHub Actions, HTTP headers, framework settings) to meet OWASP baselines. |
| **Threat Model** | `/owasp-security threat-model "payment flow"` | Generates a STRIDE + abuse-case table (out-of-order, concurrent, repeated calls) mapped to OWASP sheets. |

---

## Structure & Reference Map

To minimize context usage, rules are split across modular domain files so Claude loads only the reference(s) relevant to the current task:

| File / Directory | Coverage & Responsibility |
| :--- | :--- |
| `SKILL.md` | Core router, command modes, global guardrails, and quick `rg` audit commands. |
| `references/auth-and-access.md` | Authentication, sessions, MFA, passkeys, JWT, OAuth2, SAML, RBAC, and IDOR. |
| `references/input-and-injection.md` | Business logic, multi-tenant, SQLi, NoSQL, OS cmd, SSTI, XXE, deserialization, SSRF, and file uploads. |
| `references/web-and-frontend.md` | XSS, CSP, CSRF, CORS, HTTP headers, React, Next.js, JS/TS, Node.js, NPM, and WebSockets. |
| `references/apis-and-arch.md` | REST, GraphQL, gRPC, SOAP, webhooks, microservices, Zero Trust, DB security, and threat modeling. |
| `references/crypto-and-secrets.md` | Cryptographic storage, key management, PQC, TLS, HSTS, pinning, secrets, and privacy. |
| `references/frameworks-mobile.md` | Django, DRF, FastAPI, Laravel, Symfony, Rails, .NET, Java, JAAS, PHP, C/C++, iOS, and Android. |
| `references/infra-and-cicd.md` | Docker, Kubernetes, IaC, AWS/Azure/GCP, Serverless, CI/CD, GitHub Actions, SBOM, and virtual patching. |
| `references/ai-and-agents.md` | AI agents, prompt injection, MCP servers, RAG, model ops, and secure coding with AI. |
| `references/specialized.md` | Automotive, drones, AdTech, AML agent payments, and third-party agent execution evidence. |

> [!NOTE]
> `scan` and `review` modes perform fastest when `rg` (ripgrep) is installed, and automatically pair with stack-specific dependency auditors such as `npm audit`, `pip-audit`, `uv pip check`, and `trivy`.

---

## License & Attribution

| Attribute | Details |
| :--- | :--- |
| **Upstream Source** | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) |
| **License** | [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) |
| **Terms** | Derivatives and redistributions must provide appropriate attribution and be distributed under the same CC BY-SA 4.0 license. |
