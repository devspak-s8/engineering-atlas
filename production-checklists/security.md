# Security Checklist

> A practical security checklist for shipping and operating production services. Pair with the [Security prompt](../prompts/security.md).

## Table of Contents
- [Authentication & Authorization](#authentication--authorization)
- [Secrets & Credentials](#secrets--credentials)
- [Data Protection](#data-protection)
- [Input & Output Handling](#input--output-handling)
- [Network & Transport](#network--transport)
- [Dependencies & Supply Chain](#dependencies--supply-chain)
- [Logging & Monitoring](#logging--monitoring)
- [Application Hardening](#application-hardening)
- [Compliance & Audit](#compliance--audit)
- [Incident Readiness](#incident-readiness)
- [References](#references)

## Authentication & Authorization
- [ ] [BLOCKER] All endpoints require authentication unless explicitly public.
- [ ] [BLOCKER] Authorization checked per-resource, not just per-route.
- [ ] [BLOCKER] Passwords hashed with Argon2id / bcrypt / scrypt (never MD5/SHA1/plain).
- [ ] [BLOCKER] MFA enforced for privileged accounts.
- [ ] [BLOCKER] Session/token expiry configured; refresh tokens rotated.
- [ ] [BLOCKER] Failed-login rate limiting + account lockout/backoff.
- [ ] JWT signature verified (algorithm not attacker-controlled; no `alg: none`).
- [ ] Principle of least privilege applied to service identities.
- [ ] OAuth2/OIDC implemented per spec; redirect URIs validated.

## Secrets & Credentials
- [ ] [BLOCKER] No secrets in source, env files, or CI logs.
- [ ] [BLOCKER] Secrets stored in a manager (Vault, AWS Secrets Manager, etc.).
- [ ] [BLOCKER] Secrets rotated on a schedule and on staff departure.
- [ ] [BLOCKER] DB/API credentials are scoped (least privilege) per service.
- [ ] No long-lived static keys where short-lived tokens work.
- [ ] Secret access audited; access logs retained.

## Data Protection
- [ ] [BLOCKER] TLS 1.2+ everywhere (in transit); TLS 1.0/1.1 disabled.
- [ ] [BLOCKER] Sensitive data encrypted at rest (KMS-managed keys).
- [ ] [BLOCKER] PII minimized and access-controlled.
- [ ] [BLOCKER] Backups encrypted and access-restricted.
- [ ] Field-level encryption for the most sensitive columns (tokens, SSNs).
- [ ] Data retention policy enforced (delete what you don't need).

## Input & Output Handling
- [ ] [BLOCKER] All inputs validated (type, length, range, allowlist).
- [ ] [BLOCKER] Parameterized queries; no string-built SQL.
- [ ] [BLOCKER] Output encoded/escaped per context (HTML, JSON, SQL, shell).
- [ ] [BLOCKER] File uploads validated (type, size, content, stored out of webroot).
- [ ] [BLOCKER] XML parsing hardened against XXE.
- [ ] Deserialization restricted to trusted types (no `pickle`/`yaml.load` on untrusted data).
- [ ] CSRF tokens on state-changing requests; CORS allowlist strict.

## Network & Transport
- [ ] [BLOCKER] Default-deny security groups / firewall rules.
- [ ] [BLOCKER] Public exposure minimized; bastion/private subnets used.
- [ ] [BLOCKER] Internal traffic mTLS where supported.
- [ ] [BLOCKER] Rate limiting on all unauthenticated/expensive endpoints.
- [ ] WAF in front of public web apps.
- [ ] DDoS protection / edge filtering enabled for internet-facing services.

## Dependencies & Supply Chain
- [ ] [BLOCKER] Dependency CVE scan in CI (Dependabot, Snyk, Trivy).
- [ ] [BLOCKER] Container images scanned; built from minimal base.
- [ ] [BLOCKER] Lockfiles committed; provenance reviewed for new deps.
- [ ] [BLOCKER] No installation of packages over plaintext/unverified sources.
- [ ] SBOM generated and stored.
- [ ] Outdated/unmaintained libraries flagged for upgrade.

## Logging & Monitoring
- [ ] [BLOCKER] Auth failures, permission denials, and admin actions logged.
- [ ] [BLOCKER] Logs do not contain secrets or raw PII.
- [ ] [BLOCKER] Security-relevant alerts wired to on-call.
- [ ] [BLOCKER] Audit trail immutable and retained per policy.
- [ ] Anomaly detection for unusual access patterns.
- [ ] Centralized log aggregation with access controls.

## Application Hardening
- [ ] [BLOCKER] Security headers set (CSP, HSTS, X-Content-Type-Options, etc.).
- [ ] [BLOCKER] Errors return generic messages; details only in logs.
- [ ] [BLOCKER] Server/version banners hidden.
- [ ] [BLOCKER] Idempotency keys on state-changing writes (prevent replay/double-charge).
- [ ] Resource limits (memory, CPU, request size) enforced.
- [ ] Subresource integrity on third-party scripts.

## Compliance & Audit
- [ ] [BLOCKER] Meets applicable regulation (GDPR/CCPA/HIPAA/PCI as relevant).
- [ ] [BLOCKER] Data subject request (access/erase) process exists.
- [ ] [BLOCKER] Penetration test passed for high-risk changes.
- [ ] Access reviews performed periodically (least privilege re-confirmed).
- [ ] Compliance evidence retained.

## Incident Readiness
- [ ] [BLOCKER] IR runbook exists (containment, eradication, comms).
- [ ] [BLOCKER] On-call security contact defined.
- [ ] [BLOCKER] Breach notification process and legal contacts ready.
- [ ] Secrets can be rotated quickly under incident.
- [ ] Game-day / tabletop exercise done at least annually.

## References
- [OWASP Top 10 (2021)](https://owasp.org/Top10/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
- [Pre-Deployment Checklist](./pre-deployment.md)

---

⬅️ [Previous: Pre-Deployment](./pre-deployment.md) | ➡️ [Next: Monitoring](./monitoring.md)
