# CI/CD Checklist

> A practical checklist for building a CI/CD pipeline that is fast, safe, and trustworthy.

## Table of Contents
- [Pipeline Design](#pipeline-design)
- [Source & Triggers](#source--triggers)
- [Build](#build)
- [Testing](#testing)
- [Security in CI](#security-in-ci)
- [Artifact & Versioning](#artifact--versioning)
- [Deployment](#deployment)
- [Environment Promotion](#environment-promotion)
- [Rollback](#rollback)
- [Observability of the Pipeline](#observability-of-the-pipeline)
- [References](#references)

## Pipeline Design
- [ ] [BLOCKER] Pipeline is defined as code (committed, reviewed).
- [ ] [BLOCKER] Fast feedback: lint/typecheck before slow tests.
- [ ] [BLOCKER] Builds are reproducible (same input → same output).
- [ ] [BLOCKER] Caching used to keep pipelines fast (deps, layers).
- [ ] [BLOCKER] Secrets injected at runtime, never in the pipeline definition.
- [ ] [BLOCKER] Pipeline fails closed (red = no deploy).

## Source & Triggers
- [ ] [BLOCKER] Protected branches; no direct pushes to `main`/`master`.
- [ ] [BLOCKER] PR required with passing checks before merge.
- [ ] [BLOCKER] Required reviewers / CODEOWNERS enforced.
- [ ] [BLOCKER] Triggers scoped (don't run full suite on docs-only changes).
- [ ] Commit signatures / verified identities where required.

## Build
- [ ] [BLOCKER] Build once, promote same artifact across environments (no rebuild per env).
- [ ] [BLOCKER] Dependencies pinned; lockfile present.
- [ ] [BLOCKER] Compiler warnings treated as errors for critical paths.
- [ ] [BLOCKER] Deterministic version stamped into the artifact (git SHA).
- [ ] [BLOCKER] Build isolation (no shared mutable state between runs).

## Testing
- [ ] [BLOCKER] Unit tests run and gate merge.
- [ ] [BLOCKER] Integration tests run against realistic dependencies.
- [ ] [BLOCKER] Tests are hermetic and not flaky (quarantine flaky tests).
- [ ] [BLOCKER] Coverage threshold enforced for changed code (not vanity global).
- [ ] [BLOCKER] Contract tests for cross-service changes.
- [ ] [BLOCKER] E2E / smoke tests in a staging environment before prod.

## Security in CI
- [ ] [BLOCKER] Secret scanning (gitleaks/trufflehog) on every push.
- [ ] [BLOCKER] SAST (static analysis) in the pipeline.
- [ ] [BLOCKER] Dependency CVE scan; build fails on critical.
- [ ] [BLOCKER] Container image scan in CI (if Dockerized).
- [ ] [BLOCKER] IaC scan (Checkov/Tfsec) for Terraform/K8s manifests.
- [ ] [BLOCKER] License compliance check for new dependencies.

## Artifact & Versioning
- [ ] [BLOCKER] Immutable artifact version (semver + git SHA).
- [ ] [BLOCKER] Artifact stored in a registry with retention policy.
- [ ] [BLOCKER] Artifact provenance / SBOM attached.
- [ ] [BLOCKER] No `:latest` promotion to production.

## Deployment
- [ ] [BLOCKER] Zero-downtime strategy (rolling / blue-green / canary).
- [ ] [BLOCKER] Database migrations run automatically and safely (or gated).
- [ ] [BLOCKER] Health checks verified before traffic shift.
- [ ] [BLOCKER] Canary gates on metrics (error rate, latency) before full rollout.
- [ ] [BLOCKER] Deploy scoped and reversible.

## Environment Promotion
- [ ] [BLOCKER] Same artifact promoted dev → staging → prod.
- [ ] [BLOCKER] Environment-specific config externalized (not baked in).
- [ ] [BLOCKER] Staging mirrors prod topology closely enough to catch issues.
- [ ] [BLOCKER] Promotion requires passing previous environment's gates.

## Rollback
- [ ] [BLOCKER] One-command rollback to last-good version.
- [ ] [BLOCKER] Rollback rehearsed (not just documented).
- [ ] [BLOCKER] Database rollback/forward path tested (expand/contract).
- [ ] [BLOCKER] Feature flags allow disable without redeploy.
- [ ] [BLOCKER] Rollback does not require a new build.

## Observability of the Pipeline
- [ ] [BLOCKER] Build/deploy status visible to the team.
- [ ] [BLOCKER] Deploy events feed monitoring/alerting.
- [ ] [BLOCKER] Pipeline duration tracked; regressions addressed.
- [ ] [BLOCKER] Failed-deploy alerts reach on-call.

## References
- [Google DevOps / DORA Metrics](https://dora.dev/)
- [Continuous Delivery — Humble & Farley](https://continuousdelivery.com/)
- [Docker Checklist](./docker.md)
- [Pre-Deployment Checklist](./pre-deployment.md)
- [Deployment prompt context](../prompts/architecture.md)

---

⬅️ [Previous: Docker](./docker.md) | [Back to Checklists Index](../README.md#production-checklists)
