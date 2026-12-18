# Security Policy

## Supported Versions

Security updates are applied to the latest commit on the `main` branch.

| Version | Supported |
| --- | --- |
| `main` (latest) | ✅ Yes |
| Older commits | ❌ No |

## Reporting a Vulnerability

If you discover a security vulnerability, exposed credential, or unsafe behavior in this repository, **please do not open a public GitHub issue** with exploit details.

Instead, report it privately using one of the following channels:

1. **GitHub Security Advisories** (Preferred): Navigate to the repository's **Security** tab -> **Advisories** -> **Report a vulnerability**.
2. **Direct Contact**: Reach out via the contact details listed on [@lokeshpkz](https://github.com/lokeshpkz).

### What to Include

- A clear description of the vulnerability and its potential impact.
- Steps to reproduce or a minimal proof of concept.
- Affected file paths, endpoints, or configuration settings.
- Any suggested fix or mitigation if available.

### Response Expectations

- Reports are reviewed as soon as possible, typically within **48–72 hours**.
- Once confirmed, a fix will be prioritized and credited (if desired) upon release.

## Security Best Practices for Self-Hosting

- Never commit `.env` files, API keys, database URIs, or account credentials to version control.
- Rotate any secrets immediately if you suspect accidental exposure.
- Always run behind HTTPS and enforce rate limiting when deploying public APIs.
