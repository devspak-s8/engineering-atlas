# Authentication Systems

A production-focused deep dive into designing authentication systems: how modern services verify identity, issue credentials, scale to millions of users, and survive real-world failure.

## Table of Contents

- [Overview](#overview)
- [Problem](#problem)
- [Requirements](#requirements)
- [Architecture](#architecture)
- [Scaling](#scaling)
- [Failure Scenarios](#failure-scenarios)
- [High Availability](#high-availability)
- [Trade-offs](#trade-offs)
- [Security](#security)
- [Performance](#performance)
- [Caching](#caching)
- [Databases](#databases)
- [Queues](#queues)
- [Storage](#storage)
- [Monitoring](#monitoring)
- [Logging](#logging)
- [Deployment](#deployment)
- [Real Companies Using Similar Architectures](#real-companies-using-similar-architectures)
- [Comparisons](#comparisons)
- [Best Practices](#best-practices)
- [Common Mistakes](#common-mistakes)
- [Code Examples](#code-examples)
- [References](#references)
- [Further Reading](#further-reading)

## Overview

Authentication is the process of verifying that a principal (a user, service, or device) is who they claim to be. It is distinct from **authorization** (what an authenticated principal is allowed to do), though the two are often conflated. A robust authentication system answers one question reliably: *"Are you actually the owner of these credentials?"*

Modern authentication systems are composed of several cooperating services rather than a single monolithic check:

- **Identity provider (IdP):** the source of truth for users, credentials, and identity attributes.
- **Credential validator:** verifies passwords, OTPs, WebAuthn assertions, or federated tokens.
- **Token service:** mints, signs, and verifies access and refresh tokens.
- **Session manager:** tracks active sessions when stateful sessions are used.
- **Federation layer:** bridges external identity providers via OAuth2 / OIDC / SAML.

Authentication has shifted from "a password in a database" to a layered, multi-factor, token-based discipline. The dominant patterns in 2024–2026 are:
- **Stateless JWT access tokens** (short-lived, signed) + **opaque refresh tokens** (long-lived, stored server-side).
- **OAuth2 / OpenID Connect** for delegated and federated access.
- **WebAuthn / passkeys** (FIDO2) for phishing-resistant, passwordless login.

This document focuses on the system design of such a stack, not on product UX. For complementary material on protecting credentials and secrets, see [Security](../prompts/security.md).

## Problem

Authentication solves a deceptively hard problem: establishing trust over an untrusted network where the other party may be an attacker. The concrete problems it addresses:

1. **Impersonation.** Without authentication, anyone can claim to be anyone. This is the root of account takeover, data exfiltration, and financial fraud.
2. **Credential theft at scale.** Password reuse, phishing, and database breaches mean a single leaked password compromises many accounts. Authentication must limit blast radius.
3. **Session hijacking.** A stolen session cookie lets an attacker act as the user until expiry. Systems need revocation and rotation.
4. **Cross-service trust.** A microservice architecture needs a way for service A to call service B on behalf of a user without re-prompting for credentials.
5. **Compliance.** SOC 2, PCI-DSS, GDPR, and HIPAA require demonstrable identity controls, audit trails, and MFA for sensitive access.
6. **Federation.** Users expect to "Log in with Google/Apple/GitHub." You must trust external assertions without owning the credential.

A naive `SELECT * FROM users WHERE password = ?` design fails all of these simultaneously.

## Requirements

### Functional Requirements

| ID | Requirement | Notes |
|----|-------------|-------|
| FR-1 | Register new accounts with email/username + password | Enforce strength policy; prevent enumeration |
| FR-2 | Authenticate via password + optional MFA | TOTP, SMS, WebAuthn, push |
| FR-3 | Issue short-lived access token + long-lived refresh token | Access ≤ 15 min, refresh ≤ 30 days |
| FR-4 | Refresh access tokens without re-entering password | Rotation required (see Security) |
| FR-5 | Revoke tokens / logout / "kill all sessions" | Must propagate quickly |
| FR-6 | Support federated login (Google, Apple, GitHub) | OIDC / OAuth2 |
| FR-7 | Password reset via email with single-use, expiring token | No plaintext password in email |
| FR-8 | Account lockout / rate limiting after failed attempts | Throttling, not hard lock |
| FR-9 | Audit log of auth events | Login, MFA, reset, revocation |
| FR-10 | Multi-device session visibility and revocation | "This device" list |

### Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-1 | Availability | ≥ 99.95% (auth is on the critical path) |
| NFR-2 | Latency (login) | p99 < 300 ms |
| NFR-3 | Throughput | Support 10k+ logins/sec at peak |
| NFR-4 | Security | Argon2id hashing, TLS 1.2+, signed tokens |
| NFR-5 | Scalability | Horizontal scale, no single-node state |
| NFR-6 | Compliance | SOC 2 / PCI-DSS / GDPR auditability |
| NFR-7 | Observability | Per-request traces, metrics, structured logs |
| NFR-8 | Portability | Works across web, mobile, and service-to-service |

## Architecture

### Components and Responsibilities

- **API Gateway / Load Balancer:** TLS termination, rate limiting at the edge, routing to auth services.
- **Auth Service:** Orchestrates login, MFA, token issuance, and refresh. Stateless except for refresh-token storage.
- **User Store (PostgreSQL):** Users, credential hashes, MFA enrollments, recovery codes.
- **Token Store (Redis):** Refresh tokens, session state, revocation/jti deny-list. Low-latency, TTL-native.
- **Credential Hashing Worker:** Offloads Argon2id/bcrypt work; protects request threads from CPU-bound hashing.
- **Email/Notification Service:** Password reset, MFA codes, new-device alerts (via [Queues](#queues)).
- **Federation Adapter:** Validates external IdP tokens (Google/Apple OIDC).
- **Monitoring/Logging Stack:** Metrics, traces, and audit logs (see [Monitoring](#monitoring), [Logging](#logging)).

### Data Flow

1. Client sends credentials to the Auth Service (over TLS).
2. Auth Service loads the user record from the User Store.
3. Password is verified against the Argon2id hash (constant-time compare).
4. If MFA is enrolled, a challenge is issued; client submits the factor.
5. On success, the Token Service mints a signed JWT access token (short-lived) and an opaque refresh token (stored in Redis with TTL).
6. Client stores the access token in memory and the refresh token in an HttpOnly, Secure, SameSite cookie.
7. On each API call, the resource server verifies the JWT signature locally (no network call) and checks the `jti` against the revocation set.

### Request Flow (Login + Refresh)

```mermaid
flowchart LR
    C[Client] -->|HTTPS POST /login| LB[Load Balancer]
    LB --> AS[Auth Service]
    AS --> US[(User Store\nPostgreSQL)]
    AS --> HW[Hashing Worker\nArgon2id]
    AS --> TS[Token Service]
    TS --> RS[(Token Store\nRedis)]
    TS -->|JWT access + refresh| C
    C -->|Bearer access token| API[Resource Server]
    API -->|verify signature| JWKS[JWKS / public key]
```

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as Auth Service
    participant US as User Store
    participant HW as Hashing Worker
    participant RS as Token Store (Redis)
    participant API as Resource Server

    Note over C,AS: Login
    C->>AS: POST /login {email, password}
    AS->>US: Load user by email
    US-->>AS: user + Argon2id hash
    AS->>HW: Verify password (constant-time)
    HW-->>AS: match / no-match
    alt MFA enrolled
        AS->>C: 401 + MFA challenge
        C->>AS: POST /mfa {totp}
        AS->>AS: Verify TOTP
    end
    AS->>RS: Store refresh token (opaque, TTL 30d)
    AS-->>C: 200 {access JWT (15m), Set-Cookie refresh}
    C->>API: GET /me (Bearer access)
    API->>API: Verify JWT signature + exp

    Note over C,RS: Refresh
    C->>AS: POST /refresh (refresh cookie)
    AS->>RS: Lookup + validate refresh token
    AS->>RS: Rotate: revoke old, issue new
    AS-->>C: 200 {new access JWT, new refresh cookie}
```

## Scaling

Authentication is read-heavy (every API call verifies a token) and write-light (login/refresh). Scaling strategy:

- **Stateless token verification.** Resource servers verify JWTs locally using cached public keys (JWKS). This removes auth from the per-request critical path and lets you scale resource services independently.
- **Horizontal Auth Service.** The Auth Service is stateless except for Redis-backed refresh tokens, so it scales linearly behind the load balancer.
- **Read replicas for the User Store.** Login reads hit a read replica; writes (registration, password change) go to the primary.
- **Redis clustering.** The token store shards by `jti`/user ID. Use Redis Cluster or a managed equivalent (ElastiCache, Memorystore) with multi-AZ.
- **Edge rate limiting.** Push brute-force throttling to the CDN/WAF (Cloudflare, AWS WAF) to absorb L7 attacks before they reach the Auth Service.
- **Connection pooling.** Pool PostgreSQL and Redis connections; hashing is CPU-bound, so size worker pools to vCPU count, not request count.
- **Asynchronous side effects.** Password-reset emails, audit events, and device alerts go through [Queues](#queues) so they never block the login response.

## Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|------------|
| User Store (PostgreSQL) unavailable | New logins and password changes fail; existing valid JWTs still work until expiry | Read replicas, failover primary, cached JWKS for verification |
| Redis (token store) unavailable | Refresh and logout fail; cannot revoke | Redis Cluster multi-AZ, graceful degradation to DB-backed store, short access-token TTL limits blast radius |
| JWKS endpoint down | Resource servers can't fetch rotating keys | Cache public keys with generous TTL + stale-while-revalidate |
| Hashing worker saturated | Login latency spikes | Backpressure, queue depth alerts, autoscaling on CPU |
| Clock skew between services | JWT `exp`/`nbf` rejected | NTP sync, allow small leeway (≤ 30s), `iat` validation |
| IdP (Google/Apple) outage | Federated login fails | Allow password fallback, show clear error, retry with backoff |
| Token signing key compromise | Forged tokens | Key rotation (JWKS `kid`), revoke old `kid`, short access TTL |

## High Availability

- **Multi-AZ / multi-region deployment.** Run the Auth Service and its dependencies across ≥ 2 availability zones; for global apps, deploy regional auth with a global user directory.
- **No single point of failure.** Load balancers, Auth Service, Redis, and PostgreSQL all have redundant nodes.
- **Graceful degradation.** If refresh storage is down, continue verifying existing access tokens (short-lived) rather than failing all traffic.
- **Health checks and circuit breakers.** Liveness/readiness probes remove unhealthy nodes; breakers open when the User Store or Redis is unreachable.
- **Key rotation without downtime.** Publish new signing keys to JWKS while old keys remain valid until their tokens expire.
- **Disaster recovery.** Point-in-time recovery for PostgreSQL; Redis configured with AOF/replication. RTO < 15 min, RPO < 5 min for credential data.

## Trade-offs

### JWT vs Sessions

| Dimension | JWT (stateless) | Server Sessions (stateful) |
|-----------|-----------------|----------------------------|
| Server state | None (signature is the state) | Session row in store |
| Revocation | Hard — needs deny-list or short TTL | Instant — delete the row |
| Scalability | Excellent, no shared lookup | Needs shared store (Redis) |
| Size | Larger (base64 payload in header) | Small (opaque ID) |
| Debugging | Self-describing claims | Must query store |
| Best for | APIs, microservices, mobile | Classic web apps, strict logout |

### REST vs gRPC (for internal auth calls)

| Dimension | REST/JSON | gRPC/Protobuf |
|-----------|-----------|---------------|
| Human debuggability | High (curl, browser) | Low (binary) |
| Performance | Higher overhead | Lower latency, smaller payloads |
| Streaming | Limited | First-class |
| Tooling | Ubiquitous | Needs codegen |
| Best for | Public/external APIs | Internal service-to-service |

Most teams use **REST for external auth APIs** and **gRPC internally** between the Auth Service and resource services.

## Security

### Multi-Factor Authentication (MFA)

MFA requires a second factor beyond the password:
- **TOTP (RFC 6238):** time-based codes via authenticator apps. Store the secret encrypted; show recovery codes once.
- **WebAuthn / passkeys (FIDO2):** phishing-resistant, cryptographic, no shared secret. Preferred for high-security accounts.
- **Push approval:** mobile app prompt; vulnerable to MFA-fatigue attacks, so require number-matching.
- **SMS/email OTP:** weakest; use only as fallback (SIM-swap risk).

### Password Hashing

Never store plaintext or reversible encryption. Use a memory-hard, salted KDF:
- **Argon2id** (OWASP primary recommendation) — tune memory (≥ 19 MiB), iterations, and parallelism.
- **bcrypt** — widely supported; set cost factor ≥ 12.
- **PBKDF2-HMAC-SHA256** — acceptable where Argon2/bcrypt are unavailable (e.g., FIPS environments).

Each hash must include a unique per-user salt. Verification must be constant-time to avoid timing attacks.

### Token Storage

- **Access token:** keep in memory (SPA) or short-lived cookie; never in `localStorage` (XSS-exfiltratable).
- **Refresh token:** `HttpOnly`, `Secure`, `SameSite=Strict` (or `Lax` with CSRF defenses) cookie; opaque random value stored server-side.
- **Never** put refresh tokens in `localStorage` or in the JWT body.

### XSS and CSRF

- **XSS:** `HttpOnly` cookies prevent JS from reading tokens; set CSP, output-encode, sanitize input.
- **CSRF:** `SameSite` cookies + double-submit CSRF tokens for state-changing requests; prefer `SameSite=Strict` for auth cookies.

### Refresh Token Rotation

On every refresh, issue a new refresh token and **revoke the old one**. If a reused (revoked) refresh token is presented, treat it as a theft signal: revoke the entire token family and force re-login. This contains stolen-refresh-token attacks.

### Additional Controls

- TLS 1.2+ everywhere; HSTS enabled.
- Constant-time credential comparison.
- Rate limit login, MFA, and password reset endpoints.
- Bind refresh tokens to device/IP fingerprint where appropriate (with graceful handling of CGNAT/mobile IP changes).

## Performance

- **Token verification is O(1)** with cached public keys — no DB hit per request.
- **Login is CPU-bound** due to hashing; isolate it in a worker pool so it doesn't starve request threads.
- Target p99 login < 300 ms including one DB read + one hash verify.
- Use **JWKS caching** (e.g., 24h TTL with background refresh) to avoid per-request key fetches.
- Avoid synchronous external calls (email, analytics) in the login path — defer via [Queues](#queues).

## Caching

- **JWKS public keys:** cache at the resource server for hours; refresh in the background.
- **User records:** short-TTL cache (e.g., 60s) for hot login paths; invalidate on credential change.
- **Revocation deny-list:** cache `jti` sets in memory with a short TTL; reconcile against Redis.
- **Do NOT cache** password hashes or MFA secrets.

## Databases

- **PostgreSQL (primary):** users, credential hashes, MFA secrets (encrypted at rest), recovery codes, audit rows. Use UUIDs or ULIDs for user IDs to avoid enumeration via sequential IDs.
- **Schema essentials:** `users`, `credential` (hash + salt + algorithm + version), `mfa_enrollment`, `refresh_token` (or keep in Redis), `audit_event`.
- **Indexes:** unique on email (case-insensitive), on `refresh_token.jti`, on `audit_event(user_id, created_at)`.
- **Migrations:** version the hashing algorithm per credential row so you can upgrade Argon2 parameters without a global rehash.

## Queues

- **Password reset / MFA email:** publish to a durable queue (e.g., SQS, Kafka, RabbitMQ) consumed by the notification worker. Decouples delivery latency from login.
- **Audit events:** stream to a log pipeline (Kafka → warehouse) for compliance and anomaly detection.
- **Suspicious-activity signals:** enqueue failed-login spikes for downstream risk scoring.
- Use **at-least-once** delivery with idempotent consumers (dedupe by event ID).

## Storage

- **Secrets (MFA, recovery codes):** encrypted at rest (KMS / envelope encryption); never in plaintext logs.
- **Signing keys:** stored in a KMS or secrets manager (AWS KMS, HashiCorp Vault); the Auth Service fetches keys by `kid`, never embeds them in images.
- **Audit logs:** retained per compliance window (e.g., 1 year for SOC 2), stored in immutable/append-only storage.
- **Backups:** encrypted PostgreSQL backups with tested restore; Redis persistence for token store.

## Monitoring

Key metrics (export via Prometheus; visualize in Grafana):
- Login success/failure rate and ratio.
- p50/p95/p99 login and token-verify latency.
- MFA challenge failure rate.
- Refresh-token rotation count and reuse-detection count (theft signal).
- Rate-limit hit count per IP/account.
- Redis and PostgreSQL connection/latency saturation.
- JWT validation failure reasons (`exp`, `sig`, `aud`, `iss`).
- Alert on anomalous spikes (e.g., 10x baseline failed logins = credential-stuffing).

## Logging

- **Structured JSON logs** with correlation/trace IDs.
- **Auth events to audit log:** login, MFA, password reset requested/completed, token refresh, logout, revocation, device added.
- **Never log:** passwords, MFA secrets, refresh tokens, full JWTs (log `jti`/`sub` only), PII beyond what's needed.
- Ship logs to a centralized, access-controlled store; apply retention and masking.

## Deployment

- **Containerized** Auth Service behind a managed load balancer; horizontal autoscaling on CPU and queue depth.
- **Blue/green or canary** deploys — critical because a bad auth deploy locks everyone out.
- **Config via environment / secrets manager**, not in code or images.
- **Migrations** run before app deploy; backward-compatible (add column, backfill, then switch).
- **Zero-downtime key rotation:** new `kid` in JWKS before old one expires.
- CI runs security tests: hash-parameter checks, constant-time verification, dependency CVE scans.

## Real Companies Using Similar Architectures

- **Auth0 (Okta):** hosted IdP using JWT/OPAQUE tokens, OIDC, MFA, breached-password detection; multi-tenant, global edge.
- **Okta:** enterprise IdP with OIDC/SAML, adaptive MFA, and a global token service; high-availability SLA focus.
- **Google:** Account authentication with Security Keys (FIDO/WebAuthn), risk-based step-up, and signed OAuth2 access tokens; >1B accounts.
- **Stripe:** uses short-lived API keys and signed tokens, scoped credentials, and rigorous secret handling for [Payment Systems](./payments.md); MFA for dashboard access.
- **GitHub:** TOTP + WebAuthn/passkeys, SSH key management, and OAuth tokens for the API.
- **Cloudflare:** Access/Zero Trust uses short-lived tokens and device posture checks.

## Comparisons

### JWT vs Sessions
(See [Trade-offs](#trade-offs) for the full table.) In short: JWTs scale and decouple verification but make revocation harder; sessions revoke instantly but need a shared store. A hybrid — JWT access + server-side refresh — captures most benefits.

### OAuth2 vs Session Cookies
| Dimension | OAuth2 (Bearer/JWT) | Session Cookie |
|-----------|---------------------|----------------|
| Cross-domain / API | Native | Limited (same-site) |
| Third-party delegation | Yes (scopes) | No |
| Mobile / SPA | First-class | Awkward |
| Revocation | Needs extra machinery | Trivial |
| Best for | APIs, federated, microservices | Traditional web apps |

### Redis vs Database for Session Store
| Dimension | Redis | Relational DB |
|-----------|-------|---------------|
| Latency | Sub-ms | Single-digit ms |
| TTL/expiry | Native | Manual cleanup |
| Durability | Configurable (AOF) | Strong |
| Cost at scale | Memory-bound | Disk-backed, cheaper |
| Best for | Hot refresh tokens, deny-lists | Cold/durable session data |

## Best Practices

- Use Argon2id with per-user salts; version the algorithm per credential.
- Short access tokens (5–15 min) + rotating opaque refresh tokens in `HttpOnly` cookies.
- Enforce MFA for sensitive actions and privileged accounts.
- Rate limit and monitor all auth endpoints; detect credential stuffing.
- Encrypt secrets at rest with KMS; rotate signing keys regularly.
- Centralize audit logging; retain per compliance needs.
- Prefer WebAuthn/passkeys where possible (phishing-resistant).
- Validate `iss`, `aud`, `exp`, `nbf`, and `kid` on every JWT.
- Use `SameSite` + CSRF tokens; keep tokens out of `localStorage`.
- Canary every auth deploy; test key rotation in staging.

## Common Mistakes

- Storing passwords with fast hashes (MD5/SHA) or no salt.
- Putting JWTs or refresh tokens in `localStorage` (XSS theft).
- Long-lived access tokens "for convenience" (no revocation).
- No refresh-token rotation (stolen refresh = permanent access).
- Soft "lockout" that enables account-enumeration or DoS.
- Logging secrets or full tokens.
- Trusting the `alg` field from the client (accepting `alg: none` or RS256→HS256 confusion).
- Not validating `aud`/`iss`, allowing token reuse across services.
- Using predictable sequential user IDs enabling enumeration.
- Skipping clock sync, causing spurious `exp` rejections.

## Code Examples

### Password hashing with Argon2id (Node.js)

```js
const argon2 = require('argon2');

async function hashPassword(password) {
  // Argon2id, OWASP-recommended defaults; tune memory/parallelism per hardware
  return argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 19456, // ~19 MiB
    timeCost: 2,
    parallelism: 1,
  });
}

async function verifyPassword(hash, password) {
  // Constant-time comparison handled by argon2.verify
  return argon2.verify(hash, password);
}
```

### Login + JWT issuance + refresh rotation (Go)

```go
func (s *AuthService) Login(w http.ResponseWriter, r *http.Request) {
    var creds struct{ Email, Password string }
    json.NewDecoder(r.Body).Decode(&creds)

    u, err := s.users.ByEmail(r.Context(), creds.Email)
    if err != nil || !argon2.Verify(u.PasswordHash, []byte(creds.Password)) {
        http.Error(w, "invalid credentials", http.StatusUnauthorized)
        return
    }

    access, err := s.tokens.NewAccess(u.ID)            // signed JWT, 15m
    if err != nil { http.Error(w, "internal", 500); return }

    rt, err := s.refresh.Issue(r.Context(), u.ID)      // opaque, stored in Redis, 30d
    if err != nil { http.Error(w, "internal", 500); return }

    http.SetCookie(w, &http.Cookie{
        Name: "refresh", Value: rt, HttpOnly: true,
        Secure: true, SameSite: http.SameSiteStrictMode, Path: "/refresh",
    })
    json.NewEncoder(w).Encode(map[string]string{"access_token": access})
}

func (s *AuthService) Refresh(w http.ResponseWriter, r *http.Request) {
    rt, err := r.Cookie("refresh")
    if err != nil { http.Error(w, "unauthorized", 401); return }

    newRT, family, err := s.refresh.Rotate(r.Context(), rt.Value) // revokes old, issues new
    if err == ErrRefreshReused {
        s.refresh.RevokeFamily(r.Context(), family) // theft suspected
        http.Error(w, "reuse detected, re-auth", 401); return
    }
    if err != nil { http.Error(w, "unauthorized", 401); return }

    http.SetCookie(w, &http.Cookie{
        Name: "refresh", Value: newRT, HttpOnly: true,
        Secure: true, SameSite: http.SameSiteStrictMode, Path: "/refresh",
    })
    access, _ := s.tokens.NewAccess(family.UserID)
    json.NewEncoder(w).Encode(map[string]string{"access_token": access})
}
```

### JWT verification (Python / PyJWT)

```python
import jwt
from jwt import PyJWKClient

jwks = PyJWKClient("https://auth.example.com/.well-known/jwks.json")

def verify(token: str) -> dict:
    signing_key = jwks.get_signing_key_from_jwt(token)
    return jwt.decode(
        token,
        signing_key.key,
        algorithms=["RS256"],
        audience="api://default",
        issuer="https://auth.example.com",
    )
```

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 7519 — JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 7517 — JSON Web Key (JWK)](https://datatracker.ietf.org/doc/html/rfc7517)
- [WebAuthn / FIDO2 (W3C)](https://www.w3.org/TR/webauthn-3/)
- [RFC 6238 — TOTP](https://datatracker.ietf.org/doc/html/rfc6238)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [Argon2 (PHC / RFC 9106)](https://datatracker.ietf.org/doc/html/rfc9106)

## Further Reading

- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [Auth0 Architecture](https://auth0.com/docs)
- [Okta Developer Docs](https://developer.okta.com/docs/)
- [Google Account Security](https://safety.google/authentication/)
- [Stripe API Authentication](https://stripe.com/docs/api/authentication)
- [Security](../prompts/security.md) — complementary secrets and threat-modeling guidance
- [Payment Systems](./payments.md) — how auth scopes protect financial flows

---

⬅️ [Back to Architecture Index](../README.md#architecture) | ➡️ [Next: Payment Systems](./payments.md)
