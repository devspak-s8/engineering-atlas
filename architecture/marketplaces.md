# Marketplaces

A two-sided marketplace connects distinct groups of users — supply (sellers, hosts, drivers) and demand (buyers, guests, riders) — through listings, discovery, matching, booking, and settlement. This document is a production-focused system design covering the architecture, scaling, failure handling, and operational practices used by companies like Uber, Airbnb, eBay, and Etsy.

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
- [Prev/Next](#prevnext)

## Overview

A marketplace is fundamentally a coordinating system. It must:

1. Let suppliers publish **listings** (a car, a room, an item) with availability, price, and metadata.
2. Let demand-side users **discover** those listings through search and browse.
3. **Match** demand to supply by relevance, proximity, price, and constraints.
4. Convert intent into a **booking/order** with inventory guarantees (no oversell).
5. **Settle** money between parties, holding funds where trust or timing requires it.
6. Build **trust** through reviews, identity, and fraud controls.
7. **Notify** both sides of state changes asynchronously.

The hard part is not any single feature — it is coordinating state across services that each have different consistency, latency, and scale profiles. Inventory correctness (no double-booking) and search freshness (new listings appear quickly) pull in opposite directions, and the architecture has to make that tension explicit.

## Problem

Consider a short-term rental marketplace. A host publishes a listing for a specific date range. Two guests search at the same time, both see it available, and both try to book. Naive implementations let both succeed, producing an oversold night and a refund/compensation incident. Meanwhile, search must surface the listing within seconds of publication, payments must be idempotent and auditable, and reviews must resist manipulation.

The core engineering problems:

- **Inventory correctness under concurrency.** Bookings are a scarce resource; double-sell destroys trust instantly.
- **Discovery at scale.** Millions of listings, geospatial and faceted queries, low-latency ranking.
- **Asynchronous coordination.** Payments, notifications, and analytics cannot block the booking path.
- **Trust and safety.** Fraud, fake listings, and review manipulation are existential.
- **Money movement.** Funds hold, splits, refunds, and chargebacks require strong auditing and idempotency.

## Requirements

### Functional Requirements

| # | Requirement | Notes |
|---|-------------|-------|
| FR1 | Publish, edit, and deactivate listings | CRUD with media, pricing, availability calendar |
| FR2 | Search and browse listings | Text, geo, filters (price, dates, category) |
| FR3 | Rank/match listings to a user query | Relevance, personalization, business rules |
| FR4 | Create a booking/order | Atomic inventory reservation |
| FR5 | Process payment and hold/split funds | Escrow where applicable |
| FR6 | Submit and display reviews | Moderation, fraud scoring |
| FR7 | Send notifications | Email, push, SMS, in-app |
| FR8 | Cancel, refund, dispute | State machine with audit trail |

### Non-Functional Requirements

| # | Requirement | Target |
|---|-------------|--------|
| NFR1 | Search latency | p95 < 200 ms |
| NFR2 | Booking write availability | > 99.95% |
| NFR3 | Listing publish-to-search | < 10 s (eventual) |
| NFR4 | Payment idempotency | Exactly-once effect |
| NFR5 | Durability | No booking or payment loss |
| NFR6 | Horizontal scalability | Independent scaling of read/search |
| NFR7 | Auditability | Immutable record of money moves |

## Architecture

### Components

- **Listing/Inventory service** — source of truth for listing metadata and availability. Owns the calendar and reservation state. Relational store (PostgreSQL/MySQL) with row-level locking or optimistic concurrency for availability.
- **Search/Discovery** — denormalized read model in a search engine (Elasticsearch/OpenSearch/Solr). Consumes listing-change events and indexes documents. Handles geo, facets, and full-text.
- **Matching/Recommendation** — ranking layer on top of search results. Uses feature stores, ML models, and business rules (boosting, diversification). Often a separate service behind the search path.
- **Booking/Order service** — orchestrates reservation, payment capture, and downstream events. Issues a `BookingCreated` event.
- **Payments** — dedicated service handling authorization, capture, holds, splits, refunds. Talks to PSPs (Stripe, Adyen, Braintree) and maintains an internal ledger.
- **Reviews/Trust** — stores reviews, computes trust signals, runs fraud/abuse models. Moderation queue.
- **Notifications** — consumes events and dispatches through channels (push, email, SMS). Template + preference aware.

### Responsibilities and Data Flow

The Listing service is the write authority. On any change it emits domain events (`ListingCreated`, `AvailabilityChanged`) to a log (Kafka). Search indexes these events into its read model. The Booking service, on a user action, reads availability from the Listing service (authoritative), reserves inventory with optimistic locking, then emits `BookingCreated`, which Payments, Notifications, and Analytics consume. Search never decides availability; it only displays.

### Request Flow (booking)

1. Client calls Booking service `POST /bookings`.
2. Booking service checks availability with Listing service (or direct DB reservation).
3. On success, Booking service reserves inventory (optimistic lock), writes booking row, publishes `BookingCreated`.
4. Payments service authorizes/captures funds, writes ledger entries, publishes `PaymentSettled`.
5. Notifications service emails both parties.
6. Search is untouched (availability is enforced at write time, not search time).

```mermaid
flowchart LR
    C[Client] --> B[Booking Service]
    B --> L[Listing / Inventory]
    B --> P[Payments]
    B --> N[Notifications]
    L -. events .-> S[Search Index]
    B -. BookingCreated .-> K[Kafka]
    K --> P
    K --> N
    K --> A[Analytics]
    L --> DB[(PostgreSQL)]
    S --> ES[(Elasticsearch)]
```

```mermaid
sequenceDiagram
    participant U as User
    participant B as Booking Service
    participant L as Listing/Inventory
    participant K as Kafka
    participant P as Payments
    participant N as Notifications

    U->>B: POST /bookings {listingId, dates}
    B->>L: Reserve(listingId, dates, version)
    alt version matches
        L-->>B: OK (reserved)
        B->>B: write booking (PENDING)
        B->>K: publish BookingCreated
        K->>P: consume
        P->>P: authorize + capture
        P->>K: publish PaymentSettled
        K->>N: consume
        N->>U: email confirmation
        B-->>U: 201 Created
    else conflict
        L-->>B: 409 Conflict
        B-->>U: 409 Booking conflict
    end
```

## Scaling

Marketplaces are overwhelmingly **read-heavy**. Search and listing views dominate traffic; writes (bookings, publishes) are a small fraction.

- **Read replicas.** Point listing reads and analytics at read replicas. The search index is itself a giant read replica of listings.
- **Sharding.** Shard the Listing DB by `listing_id` or by geographic region for rentals. Bookings shard by `user_id` or `listing_id` depending on query patterns. Choose the shard key by the dominant access path.
- **CQRS.** Separate the write model (normalized, strongly consistent) from read models (search index, cached listing pages, recommendation features). Writes go to the relational source of truth; reads hit purpose-built projections. This lets you scale search and reads independently and evolve the read side without touching booking correctness.
- **Stateless services.** Booking, Search, and Notification services are stateless and horizontally scaled behind load balancers. Only the data tier holds state.

## Failure Scenarios

| Scenario | Cause | Mitigation |
|----------|-------|------------|
| Double booking | Lost update on availability | Optimistic locking / reservation row with unique constraint |
| Search outage | ES cluster down or lagging | Serve cached listing pages; degrade to DB-backed browse by region |
| Payment failure | PSP timeout after reservation | Reservation has TTL; reconcile via `PaymentSettled`/timeout job; release inventory if unpaid |
| Notification loss | Consumer down | At-least-once delivery with idempotent handlers; retry with backoff |
| Stale availability | Search shows booked as free | Never trust search for booking; re-check authoritative inventory at write time |

The reservation-with-TTL pattern is essential: when a booking is created, inventory is tentatively held for a window (e.g., 15 minutes) pending payment. A reconciliation job releases holds whose payment never settled, returning inventory to the pool.

## High Availability

- **Multi-AZ deployment** for every stateful tier (DB, search, queue).
- **Database** with synchronous replication to a standby; automated failover.
- **Search** with replicas and shard allocation awareness across zones.
- **Queues** replicated; consumers idempotent so redelivery is safe.
- **Bulkheads** isolate booking writes from search traffic so a search spike cannot exhaust DB connections needed for reservations.
- **Circuit breakers** on PSP and downstream calls; fall back to async payment capture when the PSP is degraded.

## Trade-offs

| Dimension | Monolith | Microservices |
|-----------|----------|---------------|
| Consistency | Easy (single DB) | Hard (distributed txns) |
| Deploy velocity | Slow at scale | Independent per team |
| Blast radius | Large | Contained |
| Ops complexity | Low | High |
| Best for | Early stage, <10 engineers | Scale, many teams |

| Dimension | SQL | NoSQL |
|-----------|-----|-------|
| Transactions | Strong (ACID) | Often eventual |
| Schema | Rigid, enforced | Flexible |
| Query power | Rich (joins, aggregations) | Limited, key/query oriented |
| Best for | Bookings, payments, ledger | Sessions, raw event logs, wide-column metrics |

The pragmatic answer most marketplaces land on: **SQL for money and inventory, search engine for discovery, a log (Kafka) as the integration backbone, and object storage for media.** This is not monolith-vs-microservices dogma — it is right-tool-per-concern.

## Security

- **Fraud.** Velocity checks, device fingerprinting, ML risk scoring at publish and booking time. Flag new-account + high-value-booking patterns.
- **Fake listings.** Verify identity (KYC-lite), require phone/email confirmation, image hashing to detect reused scam photos, and community/report signals.
- **Auth.** OAuth2/OIDC for the app, scoped API keys for partners, mTLS between internal services. Short-lived tokens, refresh rotation.
- **PII.** Encrypt PII at rest and in transit. Tokenize payment data (never store PANs — use PSP tokens). Apply field-level access controls; minimize what customer support can see. Honor deletion requests (GDPR/CCPA) with crypto-shredding or hard delete of the tokenized record.

## Performance

- Keep the booking write path lean: one availability check, one insert, one event publish. Everything else is async.
- Use **connection pooling** (PgBouncer) to protect the DB from connection storms.
- Offload ranking to a precomputed feature store and a lightweight scoring service rather than heavy joins at request time.
- Set strict timeouts on every downstream call; a slow PSP should not block the booking confirmation.

## Caching

| Cache | What | TTL | Invalidation |
|-------|------|-----|--------------|
| CDN | Listing detail pages, images | Minutes–hours | Versioned URLs, purge on edit |
| App cache (Redis) | Hot listings, availability snapshots | Seconds | Event-driven eviction |
| Search index | All searchable listings | Continuous reindex | Event stream |

Avoid caching **availability** for booking decisions — only the search display. The authoritative check always hits the DB.

## Databases

- **Relational (PostgreSQL/MySQL)** — listings, availability calendar, bookings, payments ledger. Enforces invariants with constraints and transactions.
- **Search index (Elasticsearch/OpenSearch)** — denormalized read model for discovery. Fed by the event log.
- **CQRS projections** — materialized read models (e.g., a host's dashboard) built from events, not queried live from the write DB.

Availability is typically modeled as a table of `(listing_id, date, status, version)` with a unique constraint on `(listing_id, date)` so two reservations for the same night collide at the DB, not in app logic.

## Queues

- **Kafka** as the durable event log and integration bus: `ListingCreated`, `AvailabilityChanged`, `BookingCreated`, `PaymentSettled`. Enables replay and CQRS.
- **Async notifications** consume booking/payment events and dispatch via push/email/SMS with idempotent handlers (dedupe by `event_id`).
- **Matching** can be event-driven: when a high-intent search occurs with no good result, publish a signal for the recommendation pipeline to improve future ranking.

## Storage

Listing photos and videos go to **object storage** (S3/GCS) behind a **CDN**. Never store media on local disks or block storage — object storage gives durability, scale, and cheap egress via CDN. Generate multiple resolutions (thumbnails, previews) asynchronously on upload. Store only object keys (URLs) in the DB, not bytes.

## Monitoring

Track both system and business metrics:

- **System:** search p95 latency, booking success rate, DB connection saturation, queue consumer lag, payment authorization rate.
- **Business:** bookings/hour, GMV, listing publish rate, cancellation rate, search-to-book conversion.

Set SLOs (e.g., booking success > 99.95%) and alert on error budgets, not raw thresholds.

## Logging

- Structured JSON logs with `trace_id` propagated across services via headers.
- Log at boundaries: inbound request, outbound downstream call (with latency and status), and state transitions (`BookingCreated`, `PaymentSettled`).
- **Never log PII or PANs.** Redact by default; use tokenized references.
- Centralized aggregation (ELK/OpenSearch/Loki) with correlated trace search.

## Deployment

- Containerized services on Kubernetes; one deployment per service.
- Blue/green or canary for the Booking and Payments services — never big-bang a money path.
- Database migrations are backward-compatible (expand/contract): add columns before code reads them, migrate data, then drop old columns in a later release.
- Feature flags for ranking changes and new fraud rules so they can be rolled back instantly.

## Real Companies Using Similar Architectures

- **Uber** — dispatch marketplace matching riders and drivers; heavy use of geo-sharded services, Kafka, and a rider/driver app split. Settlement splits fares in real time.
- **Airbnb** — listings, search (Solr/Elasticsearch), booking with availability guarantees, payments with holds, and a trust/reviews system. Strong CQRS between write and search.
- **eBay** — auction/listing marketplace with massive search and browse, bidding state machines, and payment processing via managed PSPs.
- **Etsy** — long-tail marketplace with faceted search, seller tools, and a payments ledger; emphasizes search relevance and seller trust.

## Comparisons

| Topic | Option A | Option B | Takeaway |
|-------|----------|----------|----------|
| Monolith vs Microservices | Single deployable | Many services | Start monolith; split the money/search boundaries first |
| SQL vs NoSQL | ACID, joins | Flexible, scale | SQL for truth; NoSQL/search for reads |
| CDN vs Cache | Edge static delivery | In-memory hot data | Use both: CDN for media/pages, Redis for hot reads |
| Object Storage vs Block Storage | S3/GCS, durable, cheap egress | Disk volumes, low latency | Object for media; block only for DB volumes |
| Kafka vs RabbitMQ | Log, replay, high throughput | Queue, routing, simpler | Kafka for event backbone/CQRS; RabbitMQ for simple task queues |

## Best Practices

- **Idempotency everywhere.** Payments and notifications must be safe to retry. Use idempotency keys on booking and payment requests; dedupe events by `event_id`.
- **Trust and safety as a first-class concern**, not a filter bolted on later. Model risk at publish and booking.
- **CQRS from day one for search.** Emit events; never let search become the source of truth for availability.
- **Search indexing via the event log** so reindexing and replay are trivial and consistent.
- **Reserve-with-TTL** for inventory so unpaid holds auto-release.
- **Backward-compatible migrations** to enable zero-downtime deploys.

## Common Mistakes

- Trusting the **search index for availability**, causing oversells when it lags.
- **Synchronous payment capture** in the booking path, making bookings fail when the PSP is slow.
- **No idempotency** on payments, leading to double charges on retry.
- **Tight DB coupling** between search and booking, so a search spike takes down reservations.
- **Storing media on block storage** and running out of capacity or losing it on instance termination.
- **Logging PII** "for debugging," creating a compliance incident.

## Code Examples

### Availability check with optimistic locking (prevent double-booking)

```sql
-- availability table
CREATE TABLE availability (
    listing_id  BIGINT,
    date        DATE,
    status      SMALLINT,   -- 0 = free, 1 = reserved, 2 = booked
    version     BIGINT,     -- optimistic lock
    PRIMARY KEY (listing_id, date)
);
```

```java
@Transactional
public BookingResult reserve(Long listingId, List<LocalDate> dates, Long expectedVersion) {
    for (LocalDate d : dates) {
        int updated = jdbcTemplate.update(
            "UPDATE availability SET status = 1, version = version + 1 " +
            "WHERE listing_id = ? AND date = ? AND status = 0 AND version = ?",
            listingId, d, expectedVersion);
        if (updated == 0) {
            throw new ConflictException("Dates no longer available");
        }
    }
    Booking booking = bookingRepo.save(new Booking(listingId, dates, PENDING));
    eventPublisher.publish(new BookingCreated(booking.getId(), listingId, dates));
    return BookingResult.ok(booking.getId());
}
```

The `UPDATE ... WHERE status = 0 AND version = ?` makes the reservation atomic at the DB. Two concurrent bookings for the same night: only one `UPDATE` affects the row, the other returns 0 and fails with a conflict.

### Search query (Elasticsearch)

```json
{
  "size": 20,
  "query": {
    "bool": {
      "filter": [
        { "term": { "city": "lisbon" } },
        { "range": { "price": { "gte": 40, "lte": 150 } } },
        { "geo_distance": {
            "distance": "5km",
            "location": { "lat": 38.72, "lon": -9.14 }
        } }
      ],
      "must": [
        { "match": { "title": "ocean view" } }
      ]
    }
  },
  "sort": [ { "_geo_distance": {
      "location": { "lat": 38.72, "lon": -9.14 },
      "order": "asc" } } ]
}
```

### Event publish (Kafka, idempotent)

```java
public void publishBookingCreated(Booking booking) {
    ProducerRecord<String, String> rec = new ProducerRecord<>(
        "booking-events",
        booking.getId().toString(),           // key = partition by booking
        objectMapper.writeValueAsString(new BookingCreated(
            booking.getId(),
            booking.getListingId(),
            booking.getDates(),
            UUID.randomUUID().toString())));  // event_id for dedupe
    kafkaTemplate.send(rec);
}
```

```python
# Idempotent consumer (notifications)
def handle(event):
    if redis.set(f"seen:{event.event_id}", "1", nx=True, ex=86400):
        dispatch(event)
    # else: duplicate, skip
```

## References

- Uber Engineering Blog — https://www.uber.com/blog/engineering/
- Airbnb Engineering & Data Science — https://medium.com/airbnb-engineering
- eBay Engineering — https://tech.ebayinc.com/
- Etsy Code as Craft — https://www.etsy.com/codeascraft/
- Elasticsearch Documentation — https://www.elastic.co/guide/index.html
- Apache Kafka Documentation — https://kafka.apache.org/documentation/
- Stripe Docs (Payments, idempotency) — https://stripe.com/docs
- AWS S3 / Object Storage — https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
- Related internal docs: [AI Systems](./ai-systems.md), [Search Engines](./search-engines.md), [Security](../prompts/security.md)

## Further Reading

- *Designing Data-Intensive Applications* (Kleppmann) — CQRS, logs, consistency.
- *Building Microservices* (Newman) — service boundaries and deployment.
- *Site Reliability Engineering* (Google) — SLOs, error budgets, monitoring.
- Pattern: Reservation with timeout / saga for distributed bookings.
- Pattern: Event sourcing for auditability of money movements.

## Prev/Next

⬅️ [Previous: AI Systems](./ai-systems.md) | ➡️ [Next: Social Media](./social-media.md)
