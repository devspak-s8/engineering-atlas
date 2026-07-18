# Pre-Deployment Checklist

> A practical, copy-pasteable checklist to run before every production deployment. Keep it in your PR template or deploy runbook.

## Table of Contents
- [Overview](#overview)
- [Code & Build](#code--build)
- [Configuration & Secrets](#configuration--secrets)
- [Database & Migrations](#database--migrations)
- [Testing & Quality](#testing--quality)
- [Security](#security)
- [Observability](#observability)
- [Performance & Capacity](#performance--capacity)
- [Rollout & Rollback](#rollout--rollback)
- [Post-Deployment](#post-deployment)
- [References](#references)

## Overview

Run this checklist for every deploy. Items marked **[BLOCKER]** must be green before production traffic touches the change.

## Code & Build
- [ ] [BLOCKER] Build passes in CI with no warnings treated as errors.
- [ ] [BLOCKER] All tests pass (unit + integration + contract).
- [ ] [BLOCKER] No `TODO`/`FIXME`/debug code (`print`, commented-out blocks) left in.
- [ ] [BLOCKER] No secrets, API keys, or tokens committed (scan with `gitleaks`/`trufflehog`).
- [ ] Code reviewed by at least one human (or the [Code Review prompt](../prompts/code-review.md)).
- [ ] Linting and static analysis (SAST) pass.
- [ ] Dependency versions pinned; lockfile committed.
- [ ] License check passed for new dependencies (no GPL contamination if restrictive).
- [ ] Feature flag in place for reversible rollout (if applicable).

## Configuration & Secrets
- [ ] [BLOCKER] All new env vars documented in the service README.
- [ ] [BLOCKER] Secrets sourced from the secrets manager, not env files in git.
- [ ] [BLOCKER] Default config is safe (fails closed, not open).
- [ ] Config changes validated against all environments (dev/staging/prod).
- [ ] No hardcoded URLs/endpoints pointing at the wrong environment.
- [ ] Secret rotation plan exists for any new secret.

## Database & Migrations
- [ ] [BLOCKER] Migrations are backward-compatible (expand/contract); old code still runs.
- [ ] [BLOCKER] Migrations tested on a production-like dataset (size + shape).
- [ ] [BLOCKER] Long-running migrations use online/`CONCURRENTLY` to avoid locks.
- [ ] [BLOCKER] A rollback migration exists and is tested.
- [ ] Data backfill script reviewed and reversible.
- [ ] Index additions validated with `EXPLAIN` on real data.
- [ ] Connection pool limits verified against the new query pattern.

## Testing & Quality
- [ ] [BLOCKER] New behavior has tests (happy + failure path).
- [ ] [BLOCKER] Critical paths have integration tests against real dependencies (or realistic mocks).
- [ ] Load/soak test passed for the changed path (see [Performance](./pre-deployment.md#performance--capacity)).
- [ ] Chaos/failure test for the new component (what happens when its dependency is down?).
- [ ] Accessibility/contract checks pass if the change affects a public API.

## Security
- [ ] [BLOCKER] Security review done (or [Security prompt](../prompts/security.md)).
- [ ] [BLOCKER] Input validation on all new boundaries.
- [ ] [BLOCKER] Authn/authz verified on every new endpoint.
- [ ] [BLOCKER] No injection vectors (SQL, command, template, XSS).
- [ ] [BLOCKER] Rate limiting present on expensive/unauthenticated endpoints.
- [ ] Dependency CVE scan clean (or known issues accepted with rationale).
- [ ] Logs do not leak PII or secrets.

## Observability
- [ ] [BLOCKER] New code paths emit metrics (count, latency, error rate).
- [ ] [BLOCKER] Structured logging with `request_id`/`trace_id` correlation.
- [ ] [BLOCKER] Dashboards updated for the new component.
- [ ] [BLOCKER] Alerts defined with correct thresholds and an on-call owner.
- [ ] Distributed tracing covers the new cross-service call.
- [ ] Error budgets / SLOs defined for the changed surface.

## Performance & Capacity
- [ ] [BLOCKER] p95/p99 latency within SLO for the changed path.
- [ ] [BLOCKER] Throughput validated at expected peak (e.g. 2x current traffic).
- [ ] [BLOCKER] No new N+1 queries; DB load reviewed.
- [ ] Memory/CPU profile acceptable under load; no leak.
- [ ] Cache strategy defined (what, TTL, invalidation).
- [ ] Capacity scaled (replicas, shard, partition) for projected growth.
- [ ] External API calls have timeouts + budgets.

## Rollout & Rollback
- [ ] [BLOCKER] Rollback plan documented and tested (not just "redeploy old").
- [ ] [BLOCKER] Deployment is zero-downtime (rolling/canary/blue-green).
- [ ] Canary plan: % traffic → metrics gate → full rollout.
- [ ] Database rollback rehearsed (the riskiest step).
- [ ] Feature flag allows instant disable without redeploy.
- [ ] On-call engineer assigned and aware of the deploy window.
- [ ] Maintenance/status page updated if user-visible.

## Post-Deployment
- [ ] [BLOCKER] Health checks green in all regions.
- [ ] [BLOCKER] Error rate flat or improved vs baseline.
- [ ] [BLOCKER] Latency p99 within SLO.
- [ ] [BLOCKER] No spike in 5xx, timeouts, or ResourceExhausted.
- [ ] Queue depth / consumer lag normal.
- [ ] Business metrics (conversion, jobs processed) as expected.
- [ ] Logs show expected behavior; no new warning storms.
- [ ] Document the change in the changelog / runbook.

## References
- [Security Checklist](./security.md)
- [Monitoring Checklist](./monitoring.md)
- [CI/CD Checklist](./ci-cd.md)
- [Google SRE: Configuration Design](https://sre.google/sre-book/configuration-design-and-implementation/)

---

⬅️ [Back to Checklists Index](../README.md#production-checklists) | ➡️ [Next: Security](./security.md)
