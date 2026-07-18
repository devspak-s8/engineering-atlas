# Monitoring Checklist

> A practical observability checklist: metrics, logging, tracing, alerting, and dashboards that actually help you sleep.

## Table of Contents
- [Strategy & SLOs](#strategy--slos)
- [Metrics](#metrics)
- [Logging](#logging)
- [Distributed Tracing](#distributed-tracing)
- [Alerting](#alerting)
- [Dashboards](#dashboards)
- [Synthetic & Black-Box](#synthetic--black-box)
- [Incident Support](#incident-support)
- [Cost & Hygiene](#cost--hygiene)
- [References](#references)

## Strategy & SLOs
- [ ] [BLOCKER] SLOs defined per critical user journey (availability, latency).
- [ ] [BLOCKER] Error budgets agreed with product.
- [ ] [BLOCKER] The four golden signals covered: latency, traffic, errors, saturation.
- [ ] [BLOCKER] Ownership of each dashboard/alert assigned.
- [ ] Monitoring covers all tiers (edge, app, data, queue, dependencies).

## Metrics
- [ ] [BLOCKER] RED metrics per service: Rate, Errors, Duration.
- [ ] [BLOCKER] USE metrics per resource: Utilization, Saturation, Errors (CPU, mem, disk, FD, conn pool).
- [ ] [BLOCKER] Business metrics instrumented (orders, jobs, signups).
- [ ] [BLOCKER] Queue depth / consumer lag monitored.
- [ ] [BLOCKER] Dependency health (DB, cache, downstream) measured.
- [ ] Histograms (not just averages) for latency percentiles (p50/p95/p99).
- [ ] Cardinality controlled (no unbounded label values like user_id).

## Logging
- [ ] [BLOCKER] Structured logs (JSON) with `service`, `level`, `trace_id`, `request_id`.
- [ ] [BLOCKER] Correlation ID propagated across services.
- [ ] [BLOCKER] No secrets/PII in logs (scan enforced).
- [ ] [BLOCKER] Log level policy (what is ERROR vs WARN vs INFO).
- [ ] [BLOCKER] Centralized aggregation with retention policy.
- [ ] Slow-query and 5xx logs easily queryable.
- [ ] Log volume alerted (sudden spike = incident signal).

## Distributed Tracing
- [ ] [BLOCKER] Tracing enabled across all service boundaries.
- [ ] [BLOCKER] Spans include the critical path and DB/cache calls.
- [ ] [BLOCKER] Trace sampling tuned (100% for errors, sampled for normal).
- [ ] [BLOCKER] Trace IDs link to logs and metrics.
- [ ] Bottleneck spans identifiable in the UI.

## Alerting
- [ ] [BLOCKER] Alerts on symptoms (user impact), not just causes.
- [ ] [BLOCKER] Every alert has a runbook link and a clear owner.
- [ ] [BLOCKER] No alert without an action (else it's noise).
- [ ] [BLOCKER] Multi-level: page vs ticket vs Slack.
- [ ] [BLOCKER] Alert thresholds validated (not firing constantly, not silent).
- [ ] Dead-man's switch: alert if the monitor itself stops reporting.
- [ ] Flapping/duplicate alerts deduplicated.

## Dashboards
- [ ] [BLOCKER] On-call dashboard shows health at a glance.
- [ ] [BLOCKER] Dashboards use consistent naming and units.
- [ ] [BLOCKER] Deep links from alerts to the relevant dashboard.
- [ ] [BLOCKER] Per-service and cross-service (dependency) views exist.
- [ ] Dashboards tested during game day.

## Synthetic & Black-Box
- [ ] [BLOCKER] Synthetic checks for critical user journeys (login, checkout).
- [ ] [BLOCKER] External/black-box probing from multiple regions.
- [ ] [BLOCKER] SSL certificate expiry monitored.
- [ ] [BLOCKER] DNS and endpoint health checked externally.

## Incident Support
- [ ] [BLOCKER] Incident channel + status page integration.
- [ ] [BLOCKER] Automated context (recent deploys, error spike) attached to alerts.
- [ ] [BLOCKER] Post-incident review template ready.
- [ ] [BLOCKER] Metrics/logs retained long enough for trend analysis.

## Cost & Hygiene
- [ ] [BLOCKER] Metric/log ingestion cost reviewed (drop low-value data).
- [ ] [BLOCKER] Unused dashboards/alerts pruned periodically.
- [ ] [BLOCKER] Retention vs cost balanced and documented.

## References
- [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [The Four Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/#x9f0fIGmWBIO)
- [Pre-Deployment Checklist](./pre-deployment.md)
- [Debugging Prompt](../prompts/debugging.md)

---

⬅️ [Previous: Security](./security.md) | ➡️ [Next: Docker](./docker.md)
