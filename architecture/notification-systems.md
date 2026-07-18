# Notification Systems

> A deep-dive system design for multi-channel notification platforms that deliver email, SMS, push, and in-app messages reliably, at scale, and without spamming users.

## Table of Contents

- [Overview](#overview)
- [Problem](#problem)
- [Requirements](#requirements)
  - [Functional Requirements](#functional-requirements)
  - [Non-Functional Requirements](#non-functional-requirements)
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

---

## Overview

A **notification system** is the subsystem responsible for turning *events* inside your platform ("order shipped", "Jane mentioned you", "payment failed") into *deliveries* across multiple channels — email, SMS, push, and in-app. It is the connective tissue between your business logic and your users' attention.

A production notification platform is not a single `send_email()` call. It is a pipeline that must:

- Decide **which channels** a user should be notified on.
- Respect **user preferences and quiet hours**.
- **Render** channel-specific content from shared templates.
- **Route** through third-party providers (SendGrid, Twilio, FCM, APNs).
- **Track delivery** (queued → sent → delivered → bounced/complained).
- **Retry** transient failures with backoff.
- **De-duplicate** so a single event doesn't spam the user ten times.
- **Throttle** so you don't blow your provider quota or annoy users.

The defining characteristic of a good notification system is that it is **event-driven and idempotent**: business services emit a fact ("user X was mentioned in comment Y"), and the notification platform decides *if, how, and when* to tell the user.

## Problem

Without a dedicated notification system, teams embed `send_email()` calls directly in product code. This creates several problems:

1. **Coupling.** Product services now depend on email/SMS provider SDKs and their outages.
2. **No preferences.** There is no central place to say "don't email me at night."
3. **No dedupe.** A retry or a re-published event sends the same email twice.
4. **No observability.** You can't answer "did our users get the password-reset email?"
5. **Provider lock-in in the worst place.** Swapping providers means editing dozens of services.
6. **Compliance risk.** Unsubscribe, CAN-SPAM, and GDPR requirements are scattered and easy to miss.

A notification platform solves this by introducing a clear contract: *emit a typed event, and the platform handles the rest.*

## Requirements

### Functional Requirements

| # | Requirement | Notes |
| --- | --- | --- |
| FR1 | Accept notification events from any producer | Typed, schema-validated events |
| FR2 | Resolve recipient(s) and their channel preferences | Per-user, per-notification-type |
| FR3 | Render content per channel from templates | Localization-aware |
| FR4 | Deliver via email, SMS, push, in-app | Pluggable channel adapters |
| FR5 | Track delivery state end-to-end | queued → sent → delivered/bounced |
| FR6 | Honor unsubscribe / opt-out / quiet hours | Hard compliance requirement |
| FR7 | Retry transient failures with backoff | Per-channel policy |
| FR8 | De-duplicate identical notifications | Idempotency key per event |
| FR9 | Provide delivery analytics | Bounce, complaint, open, click |

### Non-Functional Requirements

| # | Requirement | Target |
| --- | --- | --- |
| NFR1 | Delivery latency (event → send) | < 5s p95 for interactive; < 60s batch |
| NFR2 | Availability | 99.9% for the ingest + orchestration path |
| NFR3 | Throughput | Handle bursts (e.g. 1M events in minutes) |
| NFR4 | At-least-once delivery, exactly-once intent | Idempotent sends |
| NFR5 | Provider isolation | One provider outage must not block others |
| NFR6 | Auditability | Immutable record of every send for compliance |
| NFR7 | Multi-tenant safety | Tenant A cannot see tenant B's recipients |

## Architecture

A notification platform is composed of these components:

| Component | Responsibility |
| --- | --- |
| **Event Ingest** | Receive typed events over HTTP/Kafka; validate schema; assign idempotency key. |
| **Notification Orchestrator** | The brain: fetch preferences, apply rules (quiet hours, frequency caps), fan out to channels, schedule. |
| **Preference / Subscription Store** | Per-user, per-type channel preferences and unsubscribe tokens. |
| **Template Engine** | Renders channel-specific content (HTML email, SMS text, push payload) from shared data. |
| **Channel Adapters** | One adapter per channel/provider (SendGrid, Twilio, FCM/APNs, in-app WS). Normalizes provider APIs. |
| **Scheduler** | Defers delivery to respect quiet hours and to spread load. |
| **Delivery Tracker** | Consumes provider webhooks (delivered, bounced, complained) and updates state. |
| **Dead-letter Queue (DLQ)** | Captures undeliverable events for manual replay. |

### Component diagram

```mermaid
flowchart LR
    P[Producers] -->|event| ING[Event Ingest]
    ING -->|validated event| ORCH[Notification Orchestrator]
    ORCH --> PREF[(Preference Store)]
    ORCH --> SCHED[Scheduler]
    SCHED --> ORCH
    ORCH --> TPL[Template Engine]
    TPL --> ADAPT[Channel Adapters]
    ADAPT -->|email| SG[SendGrid]
    ADAPT -->|sms| TW[Twilio]
    ADAPT -->|push| FCM[FCM/APNs]
    ADAPT -->|in-app| WS[WebSocket Gateway]
    SG -->|webhook| TRK[Delivery Tracker]
    TW -->|webhook| TRK
    FCM -->|webhook| TRK
    TRK --> LOG[(Delivery Log)]
    ORCH --> DLQ[(Dead-letter Queue)]
```

### Request flow (event → multi-channel delivery)

```mermaid
sequenceDiagram
    participant S as Producer Service
    participant I as Event Ingest
    participant O as Orchestrator
    participant P as Preference Store
    participant T as Template Engine
    participant A as Channel Adapter
    participant V as Provider (SendGrid)
    participant D as Delivery Tracker

    S->>I: POST /events {type: order.shipped, userId, idempotencyKey}
    I->>I: Validate schema, dedupe by idempotencyKey
    I->>O: Enqueue event
    O->>P: Get preferences(userId, "order.shipped")
    P-->>O: {email: true, sms: false, push: true, quietHours: 22-07}
    O->>O: Apply rules (skip SMS, defer if in quiet hours)
    O->>T: Render email + push from template
    T-->>O: channel payloads
    O->>A: send(email, payload)
    A->>V: POST /v3/mail/send
    V-->>A: 202 Accepted (messageId)
    A-->>O: deliveryId
    V->>D: webhook: delivered (messageId)
    D->>D: Update delivery log state=DELIVERED
```

## Scaling

Notification systems are **bursty and write-heavy**. Typical scaling levers:

- **Partition the event stream by tenant or notification type** so one hot tenant can't starve others. Consumer groups let you scale workers horizontally.
- **Separate the hot path (ingest + decide) from the slow path (provider calls).** Provider API calls are the bottleneck (rate limits, latency); buffer them in a queue with a token-bucket rate limiter per provider.
- **Precompute preferences** in a fast cache (Redis) keyed by `userId:type` to avoid a DB round-trip per event.
- **Batch provider calls** where the provider supports it (e.g. SendGrid bulk send) to reduce per-request overhead.
- **Shard the delivery log** by time (daily partitions) since queries are usually "last 30 days for this user."

The classic scaling mistake is calling the provider **synchronously inside the request that emitted the event**. That couples your product's latency and availability to Twilio's. Always decouple via a queue.

## Failure Scenarios

| Failure | Blast radius | Mitigation |
| --- | --- | --- |
| Provider API outage | One channel stops delivering | Multi-provider failover; events buffered in queue; DLQ after retries exhausted |
| Duplicate event published | User gets two emails | Idempotency key on ingest; dedupe store (Redis SETNX) |
| Bounce / invalid email | Single user | Track bounce, suppress future sends, update preference |
| Spam complaint | Sender reputation | Immediately suppress; alert; review content |
| Template render error | Notification not sent | Catch, log, send to DLQ, alert on error rate |
| Clock skew breaks quiet hours | Wrong-time delivery | Use UTC internally; convert to user timezone at send time |

## High Availability

- The **orchestrator and adapters are stateless** and run as multiple replicas behind a load balancer.
- The **queue (Kafka/RabbitMQ)** is the durability boundary: if a worker dies mid-processing, the message is redelivered.
- **Provider failover:** configure a secondary provider per channel; on repeated 5xx/timeout, shift traffic.
- **Graceful degradation:** if the preference store is down, fall back to a safe default (e.g. in-app only, no email) rather than failing the whole event.
- **DLQ replay:** operations can replay failed events after a fix without re-emitting from producers.

## Trade-offs

| Decision | Chosen (typical) | Rejected | Cost accepted |
| --- | --- | --- | --- |
| Push vs Email vs SMS | Use all three, gated by preference | Single channel | More code, more provider cost |
| Sync vs async provider call | Async via queue | Sync in request | Slightly higher delivery latency |
| Monolith vs Microservices | Orchestrator + adapters as services | One giant service | More deployment units |
| Store delivery log in SQL vs warehouse | SQL (operational) + export to warehouse | Warehouse only | Dual-write / CDC needed for analytics |

**Push vs Email vs SMS** quick guide:

| Channel | Best for | Cost | Latency | Reliable delivery? |
| --- | --- | | --- | --- |
| In-app | Interactive, logged-in users | Free | Instant | Only if online |
| Push | Re-engagement, time-sensitive | Low | Seconds | Needs device token, can be disabled |
| Email | Transactions, digests, compliance | Low | Seconds–minutes | High, but can go to spam |
| SMS | Critical (2FA, security) | High | Seconds | Very high, but expensive & regulated |

## Security

- **Unsubscribe tokens** must be unguessable (random 128-bit), not an enum/ID. Validate on use and one-time-invalidate.
- **PII minimization:** the notification log should not store full email/phone longer than needed; hash or tokenize.
- **Tenant isolation:** every query is scoped by `tenantId`; a missing scope is a critical bug.
- **Provider API keys** live in a secrets manager, rotated regularly; never in code or env files committed to git.
- **Content injection:** template data must be escaped per channel (HTML-escape emails, length-limit SMS). Never `format()` untrusted input into a template.
- **Abuse prevention:** rate-limit per user and per IP for triggerable notifications (e.g. "mention" spam).

## Performance

- The **ingest path must be fast** (< 50ms p95). Do only validation + enqueue there; do everything else asynchronously.
- **Template rendering** can be cached when content is static per event type; render once, reuse across channels where possible.
- **Provider rate limits** are the real throughput ceiling. Model capacity as `min(provider_limit, worker_throughput)` and alert at 70% utilization.
- **Backpressure:** when the queue is deep, shed non-critical batch notifications (digests) before interactive ones.

## Caching

| What | Store | TTL | Why |
| --- | --- | --- | --- |
| User preferences | Redis | 5 min | Avoid DB per event |
| Rendered templates | Redis / in-memory | Until template version changes | Expensive to render |
| Provider rate-limit tokens | Redis | Per window | Coordinate across workers |

Invalidate preferences on change via an event, not a lazy TTL alone, to avoid sending to a just-unsubscribed user.

## Databases

- **Preference store:** a relational table `user_notification_preferences(tenant_id, user_id, type, channel, enabled, quiet_hours)` with a unique key on `(tenant_id, user_id, type, channel)`.
- **Delivery log:** append-only, partitioned by day. Columns: `delivery_id, event_id, user_id, channel, provider, state, provider_message_id, created_at, updated_at`.
- **Subscriptions / unsubscribe tokens:** stored with expiry and single-use flag.
- Use the operational DB for live queries; **export to a warehouse** for analytics (bounce rates, engagement) via CDC.

## Queues

Queues are the heart of the system.

- **Ingest queue:** decouples producers from the orchestrator. Use Kafka for high throughput + replay, or RabbitMQ for simpler routing.
- **Per-channel send queues:** isolate channels so an SMS provider outage doesn't block email.
- **Retry with exponential backoff + jitter.** Cap retries (e.g. 5) then route to DLQ.
- **Delivery semantics:** aim for **at-least-once** at the infrastructure level and **exactly-once effect** via idempotent sends (idempotency key + provider idempotency header where supported).

## Storage

- Long-term delivery logs can be moved to **object storage / cold warehouse** after 90 days for compliance and cost.
- Templates are **versioned** (content-addressed) so a past notification can be reconstructed for audit.

## Monitoring

| Signal | Why it matters |
| --- | --- |
| Events ingested/sec | Traffic health |
| Send success rate per channel | Provider health |
| Provider 5xx / timeout rate | Failover trigger |
| Queue depth / consumer lag | Backpressure early warning |
| Bounce rate & complaint rate | Reputation risk |
| DLQ size | Something is systematically broken |

Alert on bounce/complaint rate spikes immediately — they threaten your ability to deliver *anything*.

## Logging

- Log every decision: "skipped SMS because preference disabled", "deferred due to quiet hours", "failed after 5 retries → DLQ."
- Include `event_id`, `delivery_id`, `tenant_id`, `user_id` (or hashed), `channel`, `provider`, `state` in every log line for correlation.
- The **delivery log is the source of truth** for "did the user get it?"; structured logs feed dashboards.

## Deployment

- **Stateless services** deploy with rolling updates; zero downtime.
- **Queue consumers** should drain (finish in-flight) before termination (`SIGTERM` handling).
- **Template changes** deploy independently of code; support instant rollback of a bad template.
- **Provider config** (keys, endpoints, failover order) is environment-specific and injected at runtime.
- **Scheme migrations** for the preference/delivery tables use expand/contract to avoid locks.

## Real Companies Using Similar Architectures

- **SendGrid / Twilio** — provider-scale email/SMS with webhook-based delivery tracking.
- **Firebase Cloud Messaging (FCM) / Apple Push (APNs)** — push delivery at planet scale.
- **Slack** — in-app + email + push with rich preference controls.
- **Uber** — trip-state notifications across push/email/SMS with precise timing.
- **Netflix** — personalized, high-volume notification with frequency capping.

## Comparisons

### Kafka vs RabbitMQ for notification events

| Dimension | Kafka | RabbitMQ |
| --- | --- | --- |
| Throughput | Very high (millions/sec) | High (hundreds of thousands/sec) |
| Replay | Native (offset) | Manual (need mirror queue) |
| Routing | Topic/partition | Rich exchange bindings |
| Operational complexity | Higher | Lower |
| Best for | High-volume event backbone | Simpler, routed task queues |

### Polling vs Webhooks for delivery status

| | Polling | Webhooks |
| --- | --- | --- |
| Latency | Poor (depends on interval) | Near real-time |
| Provider load | High (you call them) | Low (they call you) |
| Reliability | You control it | Depends on provider retries |
| Best for | Status you must reconcile | Live delivery events |

Most production systems use **webhooks for live status + periodic reconciliation poll** as a safety net.

### CDN vs Cache

A **CDN** sits at the network edge and serves static assets (images in emails) to global users with low latency. An **application cache** (Redis) sits close to your services and stores computed data (preferences, rendered templates). They solve different problems; you typically use both.

## Best Practices

1. **Idempotency first.** Generate a stable `idempotencyKey` per logical event and dedupe at ingest.
2. **Preferences are sacred.** Never send to a channel the user disabled. Ever.
3. **Quiet hours + frequency caps.** Respect time zones; cap "mention" storms to N per hour.
4. **One event, many channels.** Emit once; let the platform fan out.
5. **Provider abstraction.** Adapters hide provider differences so you can fail over or switch.
6. **Track everything.** Delivery state drives retries, suppression, and analytics.
7. **Unsubscribe must work.** It's legally required and reputation-critical.
8. **Degrade gracefully.** Missing preference store → safe default, not a crash.
9. **Separate interactive from batch.** A password reset must not wait behind a digest job.
10. **Reconcile.** Webhooks can be lost; a periodic poll keeps the delivery log honest.

## Common Mistakes

- **Calling the provider synchronously in product code** → coupled latency and outages.
- **No idempotency** → duplicate emails on retry or re-publish.
- **Forgetting quiet hours / time zones** → waking users at 3am.
- **Ignoring bounce/complaint** → burned sender reputation, all mail to spam.
- **Storing PII in logs** → compliance violation.
- **Single provider, no failover** → total notification blackout on provider incident.
- **No DLQ** → silent loss of notifications with no way to replay.

## Code Examples

### Publishing a notification event (idempotent)

```python
import uuid, json, hashlib
from kafka import KafkaProducer

producer = KafkaProducer(bootstrap_servers="kafka:9092")

def emit_notification(tenant_id, user_id, ntype, payload):
    # Stable idempotency key derived from the business fact, NOT a random uuid.
    key_parts = f"{tenant_id}:{user_id}:{ntype}:{payload['ref_id']}"
    idempotency_key = hashlib.sha256(key_parts.encode()).hexdigest()

    event = {
        "idempotency_key": idempotency_key,
        "tenant_id": tenant_id,
        "user_id": user_id,
        "type": ntype,
        "payload": payload,
        "occurred_at": payload["occurred_at"],
    }
    producer.send("notifications.events", key=str(tenant_id).encode(),
                  value=json.dumps(event).encode())
```

### Channel adapter with retry + backoff

```python
import time, random
from sendgrid import SendGridAPIClient
from sendgrid.helpers.mail import Mail

def send_email_with_backoff(to, subject, html, idempotency_key, max_retries=5):
    mail = Mail(from_email="noreply@example.com", to_emails=to,
                subject=subject, html_content=html)
    for attempt in range(max_retries):
        try:
            sg = SendGridAPIClient(api_key=settings.SENDGRID_KEY)
            # SendGrid supports idempotency to avoid duplicates on retry.
            sg.client.mail.send.post(request_body=mail.get(),
                headers={"Idempotency-Key": idempotency_key})
            return "SENT"
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            sleep = (2 ** attempt) + random.uniform(0, 1)  # exp backoff + jitter
            time.sleep(sleep)
```

### Preference check + unsubscribe token

```python
import secrets

def get_preferences(tenant_id, user_id, ntype):
    return db.query(
        "SELECT channel, enabled FROM user_notification_preferences "
        "WHERE tenant_id=%s AND user_id=%s AND type=%s",
        (tenant_id, user_id, ntype)
    )

def issue_unsubscribe_token(user_id):
    # 128-bit random, unguessable, stored with single-use flag + expiry.
    return secrets.token_urlsafe(16)

def unsubscribe(token):
    row = db.query("SELECT user_id, used FROM unsub_tokens WHERE token=%s", (token,))
    if not row or row.used:
        return False
    db.execute("UPDATE user_notification_preferences SET enabled=false "
               "WHERE user_id=%s", (row.user_id,))
    db.execute("UPDATE unsub_tokens SET used=true WHERE token=%s", (token,))
    return True
```

## References

- [SendGrid Documentation](https://docs.sendgrid.com/)
- [Twilio Messaging Docs](https://www.twilio.com/docs/messaging)
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Apple Push Notifications](https://developer.apple.com/documentation/usernotifications)
- [CAN-SPAM Act (FTC)](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [GDPR — Right to object / erase](https://gdpr-info.eu/)

## Further Reading

- [Designing a Scalable Notification System (engineering blogs)](https://engineering.linkedin.com/)
- [Queues & idempotency](../architecture/streaming.md)
- [Security prompt for notification PII](../prompts/security.md)
- [Production monitoring checklist](../production-checklists/monitoring.md)

---

⬅️ [Previous: File Storage](./file-storage.md) | ➡️ [Next: Streaming](./streaming.md)
