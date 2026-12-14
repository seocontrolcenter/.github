# Security Policy

## Supported Versions

Security fixes are applied to the latest minor release of **SEO Control Center**.

| Version | Supported |
| --- | --- |
| Latest release (`2.x` / `3.x`) | Yes |
| Older releases | Please upgrade to latest |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, report vulnerabilities privately using **GitHub Security Advisories**:
1. Go to the affected repository's **Security** tab (e.g., `https://github.com/seocontrolcenter/seo-control-center/security/advisories/new`).
2. Provide a clear description of the vulnerability, affected endpoints/files, reproduction steps, and potential impact.

### What to Expect
- **Acknowledgment:** Within 48 hours.
- **Triage & Fix Plan:** Within 5 business days for verified issues.
- **Scope Highlights:** Multi-tenant isolation bypasses, OAuth 2.1 / MCP token or scope bypasses, SSRF, SQL injection, XSS / CSV formula injection, prompt injection leading to unauthorized writes, and credential exposure.
