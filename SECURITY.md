# Security Policy

## Supported Versions

Only the latest version on the `main` branch is actively maintained and supported with security and OWASP guidance updates.

| Version | Supported |
| :--- | :--- |
| `main` (latest) | Yes |
| Older commits / tags | No |

## Scope

This repository consists solely of static Markdown instruction files (`SKILL.md` and `references/*.md`) for Claude Code and contains no executable runtime code. However, we take security issues seriously, including:

- **Inaccurate or unsafe security guidance** (e.g., outdated cryptographic defaults, flawed regex/audit commands, or insecure configuration examples).
- **Prompt injection vectors** embedded within skill instructions or reference files.
- **Supply-chain or repository integrity issues** (e.g., compromised links or malicious scripts).

## Reporting a Vulnerability

**Please do not report security vulnerabilities or unsafe guidance through public GitHub issues.**

Instead, please report them privately using one of the following methods:

1. **GitHub Private Vulnerability Reporting (Preferred):** Navigate to the **Security** tab of this repository, select **Advisories**, and click **Report a vulnerability**.
2. **Email:** Send details to `[your-email@example.com]` with the subject line `[SECURITY] owasp-security-skill: <brief summary>`.

### What to Include

- The affected file and line number (e.g., `references/auth-and-access.md`).
- A description of the issue or inaccurate OWASP rule.
- A reference to the relevant [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) page or suggested fix, if available.

## Response Timeline

- **Acknowledgment:** Within 48 hours of receipt.
- **Resolution / Patch:** Confirmed issues will be patched on `main` as soon as possible, typically within 5 business days.
