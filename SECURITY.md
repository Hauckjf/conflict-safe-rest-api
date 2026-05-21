# Security Policy

## Reporting a vulnerability

If you discover a security issue, please follow **responsible disclosure**:

1. **Do not** open a public GitHub issue. Send a private report instead.
2. Email **contato@fabiodiashauck.com.br** with subject line `SECURITY: <repo>`.
3. Include:
   - A clear description of the issue.
   - Reproduction steps (smallest possible PoC).
   - Affected version(s) / commit SHA.
   - Impact assessment (data exposure, code execution, DoS, etc.).

Optionally, encrypt sensitive details with the maintainer's GPG key (request it
via the same email).

## Response timeline

| Stage | Target |
|---|---|
| Acknowledgement | within 72 hours |
| Assessment + severity classification | within 7 days |
| Fix or mitigation | within 30 days (90 for low severity) |
| Public disclosure | coordinated, typically after fix is released |

We follow [CVSS 4.0](https://www.first.org/cvss/v4-0/) for severity scoring.

## Supported versions

The `main` branch is always supported. Tagged releases follow [Semantic
Versioning](https://semver.org). The current minor's latest patch is supported;
older minors are best-effort.

| Version | Supported |
|---|---|
| Latest minor (main) | ✅ |
| Previous minor | ⚠️ critical fixes only |
| Older | ❌ |

## Out of scope

The following are NOT considered security issues for this project:

- Vulnerabilities in dependencies (report upstream; we update via Dependabot).
- Self-XSS in development tooling.
- Lack of rate limiting on public endpoints (unless trivially exploitable).
- Missing security headers in demo/example deploys.

## Recognition

We don't run a paid bug bounty, but valid reports get public credit (with your
consent) in the release notes of the fixed version.
