# Docker Checklist

> A practical checklist for building secure, small, reproducible, and production-ready Docker images.

## Table of Contents
- [Image Build](#image-build)
- [Base Images & Supply Chain](#base-images--supply-chain)
- [Secrets](#secrets)
- [Runtime & Security](#runtime--security)
- [Health & Lifecycle](#health--lifecycle)
- [Resource Limits](#resource-limits)
- [Registry & Distribution](#registry--distribution)
- [Networking & Storage](#networking--storage)
- [Compose / Local Dev](#compose--local-dev)
- [References](#references)

## Image Build
- [ ] [BLOCKER] Pin base image by digest (`image@sha256:...`), not just `:latest`.
- [ ] [BLOCKER] Multi-stage builds; build tools excluded from final image.
- [ ] [BLOCKER] Minimal base (distroless / alpine / slim) where feasible.
- [ ] [BLOCKER] Only one concern per container (no "vm-in-a-container").
- [ ] [BLOCKER] Deterministic builds (pinned versions, lockfiles).
- [ ] `.dockerignore` excludes `.git`, secrets, local config, `node_modules` where rebuilt.
- [ ] No `apt-get upgrade` without pinning; clean package caches (`rm -rf /var/lib/apt/lists/*`).
- [ ] `COPY` then `RUN` layering optimized for cache reuse.

## Base Images & Supply Chain
- [ ] [BLOCKER] Image scanned for CVEs in CI (Trivy, Grype, Snyk).
- [ ] [BLOCKER] Built from trusted, maintained base images.
- [ ] [BLOCKER] SBOM generated and stored.
- [ ] [BLOCKER] No packages installed from unverified sources.
- [ ] Signed images / provenance (cosign, Sigstore) verified at admission.
- [ ] Base image rebuild automated on upstream CVEs.

## Secrets
- [ ] [BLOCKER] No secrets baked into the image (scan the image for secrets).
- [ ] [BLOCKER] Secrets mounted at runtime via secrets manager / orchestrator secrets.
- [ ] [BLOCKER] Build args do not carry secrets (they persist in image metadata).
- [ ] [BLOCKER] Image registry access is authenticated and least-privilege.

## Runtime & Security
- [ ] [BLOCKER] Container runs as non-root (`USER` directive).
- [ ] [BLOCKER] Read-only root filesystem where possible.
- [ ] [BLOCKER] `cap_drop: ALL`; add back only required capabilities.
- [ ] [BLOCKER] No privileged mode in production.
- [ ] [BLOCKER] `no-new-privileges` enabled.
- [ ] [BLOCKER] Vulnerabilities addressed; no critical CVEs in the running image.
- [ ] Seccomp/AppArmor profiles applied.

## Health & Lifecycle
- [ ] [BLOCKER] `HEALTHCHECK` defined (or orchestrator probe equivalent).
- [ ] [BLOCKER] App handles `SIGTERM` for graceful shutdown (drain connections).
- [ ] [BLOCKER] Startup probe prevents premature traffic before readiness.
- [ ] [BLOCKER] Logs go to stdout/stderr (not a file inside the container).
- [ ] [BLOCKER] Crash behavior deterministic; no silent restart loops masking bugs.

## Resource Limits
- [ ] [BLOCKER] CPU and memory limits set (prevents noisy-neighbor / OOM storms).
- [ ] [BLOCKER] Memory request/limit tuned to real usage (avoid OOMKill).
- [ ] [BLOCKER] File descriptor and connection limits considered.
- [ ] [BLOCKER] Horizontal scaling validated (statelessness confirmed).

## Registry & Distribution
- [ ] [BLOCKER] Images tagged with immutable version (+ git SHA).
- [ ] [BLOCKER] Registry scanned and access-controlled.
- [ ] [BLOCKER] Pull policy prevents surprise `:latest` in prod.
- [ ] [BLOCKER] Image promotion flow dev → staging → prod.
- [ ] Vulnerable-tag deletion policy defined.

## Networking & Storage
- [ ] [BLOCKER] Only required ports exposed.
- [ ] [BLOCKER] Stateful data on mounted volumes, never in the container layer.
- [ ] [BLOCKER] No host-network mode unless explicitly required.
- [ ] [BLOCKER] Volume permissions correct for the non-root user.

## Compose / Local Dev
- [ ] Dev compose mirrors prod networking/secrets shape (without real secrets).
- [ ] Local images built identically to CI (same Dockerfile).
- [ ] `docker-compose` healthchecks gate dependent services.

## References
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [CI/CD Checklist](./ci-cd.md)
- [Pre-Deployment Checklist](./pre-deployment.md)

---

⬅️ [Previous: Monitoring](./monitoring.md) | ➡️ [Next: CI/CD](./ci-cd.md)
