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

Instead, please submit a private report directly through GitHub:

1. Navigate to the **Security** tab of this repository.
2. Select **Advisories** in the left sidebar.
3. Click **Report a vulnerability** to open a private advisory draft.

### What to Include

- The affected file and line number (e.g., `references/auth-and-access.md`).
- A description of the issue, prompt injection risk, or inaccurate OWASP rule.
- A reference to the relevant [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) page or suggested fix, if available.

## Response Timeline

- **Acknowledgment:** Within 48 hours of receipt.
- **Resolution / Patch:** Confirmed issues will be patched on `main` as soon as possible, typically within 5 business days.
