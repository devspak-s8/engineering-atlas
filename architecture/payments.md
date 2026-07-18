# Payment Systems

> Production-focused engineering deep-dive for software engineers building payment infrastructure. Covers architecture, failure modes, security, and real-world trade-offs.

---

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

A payment system is the infrastructure that moves money from a payer to a payee while maintaining strict consistency, auditability, and compliance. It sits at the intersection of financial services, distributed systems, and regulatory requirements. Unlike typical CRUD applications, payment systems must handle partial failures, network timeouts, duplicate requests, and regulatory reporting without losing or creating money.

At its core, a modern payment system ingests a payment authorization request, validates it, communicates with external card networks or bank rails, records the transaction immutably, settles funds between accounts, reconciles internal and external records, and notifies stakeholders of state changes. The entire pipeline must operate under the constraint that financial accuracy is non-negotiable.

This document focuses on the architecture of production payment systems handling card payments, bank transfers, and digital wallets. For authentication mechanisms used to secure payment APIs, see [Authentication](./authentication.md). For broader security patterns, see [Security Prompts](../prompts/security.md).

---

## Problem

Payment systems solve the problem of transferring value reliably in an unreliable world. The fundamental challenges are:

1. **Consistency across distributed boundaries**: A charge involves your system, a payment gateway, a card network (Visa/Mastercard), a issuing bank, and a acquiring bank. Each component can fail independently.
2. **Duplicate prevention**: Network retries during a timeout can cause double charges. The system must guarantee exactly-once semantics or compensate with refunds.
3. **Financial accuracy**: Every cent must be accounted for. Rounding errors, currency conversions, and fee splits must be reconciled to the penny.
4. **Regulatory compliance**: PCI-DSS, PSD2, and local regulations mandate specific data handling, audit trails, and dispute resolution workflows.
5. **Observability**: When a payment fails, engineers and support staff must determine whether money moved, was refunded, or is stuck in an intermediate state.

Traditional databases and synchronous request/response patterns are insufficient because external payment rails are inherently asynchronous and unreliable.

---

## Requirements

### Functional Requirements

- **Authorization**: Validate payment method, check available balance/funds, reserve amount.
- **Capture**: Transfer reserved funds to merchant account (immediately or later).
- **Void**: Release an authorization before capture.
- **Refund**: Return captured funds to the payer.
- **Settlement**: Batch transfer funds between accounts, typically T+1 or T+2.
- **Reconciliation**: Match internal ledger entries against bank statements and processor reports.
- **Webhooks**: Push payment status updates to merchants asynchronously.
- **Dispute management**: Handle chargebacks and representment workflows.
- **Fee calculation**: Split payments among platform, merchant, and tax authorities.
- **Idempotency**: Accept idempotency keys to prevent duplicate charges on retry.

### Non-Functional Requirements

- **Durability**: Once a payment is confirmed, the record must never be lost or silently altered.
- **Latency**: Authorization should complete in < 2 seconds for 99th percentile.
- **Throughput**: Handle peak events like Black Friday or product launches without degradation.
- **Auditability**: Immutable logs for every state transition, queryable for 7+ years.
- **Compliance**: PCI-DSS Level 1 for card data handling; GDPR/CCPA for PII.
- **Availability**: 99.99% uptime for authorization endpoints; settlement can tolerate slightly lower availability.

---

## Architecture

A production payment system decomposes into six core components:

### Components

**Payment Gateway**
The entry point for payment requests. It validates input, enforces rate limits, and coordinates the authorization flow with external processors. The gateway maintains TLS connections to card networks and bank APIs. It is the only component that touches sensitive payment credentials.

**Ledger**
A double-entry bookkeeping system recording every financial event as immutable, balanced entries. Debits and credits must always sum to zero. The ledger is the source of truth for account balances and transaction history.

**Settlement**
Responsible for batching authorized transactions and instructing bank transfers or card network settlements. Settlement runs on a schedule (typically daily) and generates settlement files for acquiring banks.

**Reconciliation**
Compares the internal ledger against external reports from payment processors, banks, and card networks. Reconciliation identifies missing, duplicate, or mismatched transactions and triggers alerts or automated corrections.

**Fraud / Risk Engine**
Evaluates payment requests in real time using rules (velocity limits, geolocation mismatches) and machine learning models (transaction embeddings, behavioral biometrics). The engine returns an approve / review / block decision that the gateway enforces before authorization.

**Idempotency Layer**
Stores idempotency keys and their corresponding responses. On duplicate requests within the key's validity window (typically 24 hours), the layer returns the cached response instead of re-executing the charge.

### Data Flow

```
Customer -> Merchant API -> Payment Gateway -> Fraud/Risk Engine -> External Processor
                                                                         |
Merchant <- Webhook Dispatcher <- State Machine <- Ledger <---------------
```

1. Merchant sends a charge request with an idempotency key.
2. Payment Gateway validates the request and checks the Idempotency Layer.
3. Fraud/Risk Engine evaluates the transaction.
4. If approved, the Gateway forwards the request to the external processor (Stripe, Adyen, or direct network connection).
5. The processor returns an authorization result.
6. The Gateway writes a double-entry Ledger record and updates the internal state.
7. Settlement batches approved captures for end-of-day processing.
8. Reconciliation runs overnight comparing ledger and processor reports.
9. Webhook Dispatcher pushes status updates to merchant endpoints.

### Request Flow (Charge)

```mermaid
sequenceDiagram
    participant C as Customer
    participant M as Merchant App
    participant G as Payment Gateway
    participant F as Fraud/Risk Engine
    participant P as External Processor
    participant L as Ledger
    participant W as Webhook Dispatcher

    C->>M: Initiate payment
    M->>G: POST /v1/charges (idempotency_key: abc123)
    G->>G: Check idempotency cache
    G->>F: Evaluate risk
    F-->>G: Approve
    G->>P: Authorize $49.99
    P-->>G: 200 OK (auth_code: xyz789)
    G->>L: Insert double-entry record
    L-->>G: Confirmed
    G-->>M: 200 OK (status: succeeded)
    W->>M: POST /webhooks (charge.succeeded)
```

### Reconciliation Flow

```mermaid
sequenceDiagram
    participant S as Settlement Job
    participant P as External Processor (report)
    participant R as Reconciliation Engine
    participant L as Ledger
    participant A as Alerting System

    S->>P: Request daily settlement report
    P-->>S: Return report (CSV/ISO 20022)
    S->>R: Feed report into reconciler
    R->>L: Query transactions for period
    L-->>R: Return internal records
    R->>R: Match on amount, currency, timestamp, auth_code
    alt All matched
        R->>S: Mark batch reconciled
    else Unmatched
        R->>A: Trigger investigation alert
        R->>R: Queue for manual review
    end
```

### Mermaid Component Diagram

```mermaid
graph TD
    A[Customer] --> B[Merchant API]
    B --> C[Payment Gateway]
    C --> D[Fraud/Risk Engine]
    C --> E[External Processor]
    E --> F[Card Networks / Banks]
    C --> G[Idempotency Layer]
    C --> H[(Ledger)]
    H --> I[Settlement Engine]
    I --> J[Bank Accounts]
    H --> K[Reconciliation Engine]
    K --> L[Processor Reports]
    K --> M[Alerting]
    C --> N[Webhook Dispatcher]
    N --> B
```

---

## Scaling

Payment systems scale horizontally across stateless gateway nodes while keeping stateful components carefully partitioned.

**Gateway**: Scale behind a load balancer. Gateways are stateless aside from short-lived idempotency lookups, which can be sharded by key hash. Use connection pooling to external processors to avoid exhausting TCP sockets.

**Ledger**: Partition by account ID or merchant ID. Use a distributed relational database with strong consistency (see [Databases](#databases)). Write throughput can be increased by sharding the ledger table, but cross-shard transactions for a single payment should be avoided.

**Settlement and Reconciliation**: These are batch-oriented. Run them as distributed cron jobs with partitioned merchant IDs. Settlement throughput is bounded by external file transfer limits, not internal CPU.

**Webhooks**: Decouple webhook delivery from the authorization path. Use a queue (see [Queues](#queues)) to buffer webhook payloads and a dispatcher pool to consume them. This prevents webhook endpoint latency from affecting payment authorization latency.

**Fraud/Risk Engine**: This is typically the highest latency dependency. Cache risk scores for identical request fingerprints (same card, same IP, same amount) for short durations (30–60 seconds). Run the engine asynchronously for low-risk signals, synchronously only for high-risk rules.

---

## Failure Scenarios

### Double Charges

**Cause**: Network timeout between Gateway and External Processor. The Gateway times out and retries, but the original request succeeded.

**Mitigation**: Idempotency keys. The Gateway sends the same key on retry. The External Processor deduplicates and returns the original result. If the External Processor does not support idempotency, the Ledger must detect duplicates by comparing auth_code, amount, and timestamp before inserting.

### Partial Failures

**Cause**: Authorization succeeds, Ledger write fails, or Webhook fails. The system state diverges.

**Mitigation**: Saga pattern with compensating transactions. If Ledger write fails after Processor authorization, trigger a Void. If Webhook delivery fails after 5 attempts, flag for manual retry and alert support. Every asynchronous step must have a dead-letter queue and a backfill job.

### Network Partitions During Settlement

**Cause**: The Settlement Engine cannot reach the acquiring bank's SFTP endpoint. Funds are not transferred, but the Ledger shows captured transactions.

**Mitigation**: Idempotent settlement file generation. Re-running the settlement job for a given date produces the same file and sends it only once (tracked by a settlement_batch table). If the bank receives the file twice, they reconcile it on their side. Never mark a transaction as settled until the bank confirms receipt.

### Processor Outage

**Cause**: External Processor is down. Authorization requests queue up or fail.

**Mitigation**: Circuit breaker pattern. After N consecutive failures, the Gateway opens the circuit and returns a `503 Service Unavailable` immediately. Periodically probe the Processor with a health check request. Fallback to a secondary processor if configured (multi-processor routing).

### Clock Skew

**Cause**: Servers disagree on time. Idempotency keys with TTLs expire prematurely or timestamps on ledger entries are out of order.

**Mitigation**: NTP on all nodes. Use monotonic clocks for timers. Store all timestamps in UTC.

---

## High Availability

Payment systems target 99.99% availability (52 minutes of downtime per year). Key patterns:

**Multi-zone deployment**: Run gateway and worker nodes across at least three availability zones. Use database replicas in separate zones. Cross-zone replication lag must be < 100ms.

**Database HA**: Primary-replica topology with automatic failover. Use a consensus protocol (Raft or Paxos) for leader election. Write-ahead logs must be replicated synchronously to at least one replica before acknowledging the write.

**Stateless services**: All mutable state lives in the Ledger or Idempotency Layer. This means any gateway node can handle any request. Rolling restarts are possible without dropping traffic.

**Graceful degradation**: If the Fraud/Risk Engine is unavailable, fail open (allow the payment) or fail closed (block and queue for review) based on business risk appetite. The decision must be explicit, not a 500 error.

**Backup processors**: Maintain a secondary payment processor. Route traffic based on cost, latency, or availability. Failover should be automatic but tested weekly in staging.

---

## Trade-offs

### Monolith vs Microservices for Payments

| Dimension | Monolith | Microservices |
|-----------|----------|---------------|
| **Consistency** | ACID transactions across all components in a single database. Strong consistency is trivial. | Requires distributed transactions or sagas. Eventual consistency is common; compensation logic is mandatory. |
| **Latency** | Low inter-component latency (in-process calls). | Higher latency due to network calls (1–10ms per hop). |
| **Deployment risk** | A bug in settlement can bring down authorization. | Blast radius is limited to the affected service. |
| **Compliance scope** | Entire codebase is in PCI-DSS scope. | Smaller services can be scoped out; only gateway and ledger need full PCI-DSS. |
| **Team autonomy** | Teams step on each other's changes. | Teams own services end-to-end. |
| **Operational cost** | Simple to run (one deployable, one database). | High: service mesh, observability, CI/CD per service, distributed tracing. |

**Recommendation**: Start with a modular monolith. Extract microservices only when team size or compliance boundaries demand it.

### Sync vs Async Settlement

| Dimension | Synchronous Settlement | Asynchronous Settlement |
|-----------|------------------------|-------------------------|
| **Merchant experience** | Funds available immediately after capture. | Funds available T+1 or T+2. |
| **Risk** | Merchant gets money before it is collected from customer. Platform bears settlement risk. | Platform collects funds before paying merchant. |
| **Complexity** | Requires real-time liquidity management and risk underwriting. | Simpler cash flow; matches standard card network behavior. |
| **Use case** | Wallet balances, instant payouts, gig economy. | Standard e-commerce, marketplace payouts. |

---

## Security

### PCI-DSS

Payment Card Industry Data Security Standard (PCI-DSS) Level 1 is required for any system that stores, processes, or transmits cardholder data. Key requirements:

- **Network segmentation**: Cardholder Data Environment (CDE) must be isolated from general corporate networks.
- **Encryption in transit**: TLS 1.2+ with strong cipher suites. Disable SSL and TLS 1.0/1.1.
- **Encryption at rest**: Database encryption, encrypted backups, encrypted object storage.
- **Access control**: Role-based access control (RBAC) with least privilege. No shared accounts. MFA for all CDE access.
- **Vulnerability management**: Quarterly external scans, annual on-site assessment, patch management within 30 days of release.
- **Logging and monitoring**: Retain logs for 12 months, with 3 months immediately available.

### Tokenization

Replace Primary Account Numbers (PANs) with tokens issued by the payment processor. The token has no intrinsic value outside the processor's context. The system stores tokens instead of card numbers. This reduces PCI-DSS scope drastically.

### Encryption

- **At rest**: AES-256 for database columns and files.
- **In transit**: TLS 1.3 preferred, TLS 1.2 required.
- **Secrets management**: API keys, processor credentials, and encryption keys stored in a secrets manager (HashiCorp Vault, AWS Secrets Manager). Never in code or environment variables in plaintext.

### Least Privilege

Database accounts used by application services should have only `INSERT`, `SELECT`, and `UPDATE` on specific tables. No `DROP`, `ALTER`, or cross-database access. Audit database permissions quarterly.

### Audit Logs

Every administrative action (refund > $X, configuration change, user role change) must produce an immutable audit log entry. Logs should include actor, timestamp, action, target, and IP address.

---

## Performance

Payment authorization latency is dominated by external processor round-trips. Internal processing should be < 50ms to keep total latency < 2 seconds.

**Optimization targets**:
- **Gateway processing**: < 20ms (validation, idempotency lookup, risk call).
- **Fraud engine**: < 100ms synchronous; async for model inference > 200ms.
- **Ledger write**: < 10ms (indexed insert, single partition).
- **End-to-end P99**: < 2000ms including network and processor latency.

**Database tuning**:
- Covering indexes on `ledger` for queries by `merchant_id`, `created_at`, and `status`.
- Connection pool sizing: 2–4 connections per gateway instance.
- Avoid N+1 queries when loading transaction history.

**Caching**: See [Caching](#caching).

**Load testing**: Simulate peak traffic (e.g., 10,000 requests/second for 5 minutes) before major sales events. Measure P50, P95, P99, and error rates. Test failure scenarios by killing processor connections mid-test.

---

## Caching

Caching in payment systems is limited because consistency is paramount. Use caching only where stale data is acceptable.

**Idempotency cache**: Store idempotency key -> response mappings in Redis with a 24-hour TTL. This prevents duplicate charges. The cache is a write-through cache: write to Ledger first, then cache the result. On cache miss, always fall back to Ledger.

**Fraud/Risk cache**: Cache risk decisions for identical request fingerprints for 30–60 seconds. Key: `sha256(card_token + ip + amount + merchant_id)`. TTL must be short to allow rapid risk model updates.

**Settlement status cache**: Merchant-facing settlement status can be cached for 5 minutes. Stale data here is low risk.

**What NOT to cache**:
- Account balances (use the Ledger; cache only for display with a 1-second TTL and explicit refresh).
- Authorization states (always read from Ledger for financial decisions).
- Webhook delivery status (queue-based; do not cache).

---

## Databases

### Double-Entry Ledger

Every financial event is recorded as a balanced pair of entries: one debit and one credit. The sum of all entries for a transaction must equal zero.

```
Transaction: Charge $49.99 for Merchant M1
Entry 1: Debit  Customer   $49.99
Entry 2: Credit  Merchant M1  $49.99
```

Account balances are derived by summing entries per account, not stored as a cached column (or stored as a column with a compensating entry on every update).

**Schema principles**:
- Immutable rows. No `UPDATE` or `DELETE` on ledger entries.
- All amounts stored in smallest currency unit (cents) as integers to avoid floating point errors.
- Currency column on every entry to support multi-currency operations.
- `transaction_id` groups related entries; `entry_id` is the primary key.
- Index on `account_id`, `created_at`, and `transaction_id`.

### Transactional Consistency

Payment systems require strong consistency for writes. Use a relational database with serializable isolation or at least repeatable read. Avoid read-your-writes anomalies.

- All Ledger writes for a single transaction happen in one database transaction.
- If any write fails, the entire transaction rolls back.
- No eventual consistency for balance calculations.

### Event Sourcing

Treat the Ledger as an append-only event store. Every state change (authorized, captured, refunded, disputed) is an event. The current state of a payment is derived by replaying events.

**Benefits**:
- Complete audit trail by default.
- Temporal queries: "What was the state at time T?"
- Easy rebuild of projections (settlement reports, balance queries) from events.

**Trade-offs**:
- Event schemas must be versioned carefully.
- Projections (read models) must be rebuilt on schema changes.
- Storage grows linearly with transaction volume; plan for archival.

---

## Queues

Queues decouple asynchronous steps from the critical authorization path.

**Settlement Queue**: Settlement jobs pull from this queue. Each item represents a capture eligible for settlement. Retry with exponential backoff (1s, 2s, 4s, up to 1 hour). Dead-letter queue after 5 failures.

**Webhook Queue**: Push webhook delivery to a queue. Consumer attempts delivery with exponential backoff. After 10 failures over 72 hours, move to dead-letter queue and alert the merchant via email/dashboard.

**Retry Queue**: For processor calls that return transient errors (502, 503, 504), queue the request for retry. Do not retry synchronously in the hot path; return 202 Accepted to the client.

**Technology choice**:
- **Kafka**: High throughput, partitioned log, good for replay and stream processing. Use for settlement events and audit streams.
- **RabbitMQ**: Lower latency, routing flexibility, per-message TTL. Use for webhook delivery and short-lived retry tasks.

See [Comparisons](#comparisons) for detailed Kafka vs RabbitMQ analysis.

---

## Storage

Payment data has three storage tiers:

**Hot storage**: Ledger and recent transactions. Stored in SSD-backed relational database (PostgreSQL or MySQL). Retention: 2–7 years depending on regulation.

**Warm storage**: Archived transactions older than 2 years. Stored in compressed columnar format (Parquet on S3 or equivalent). Used for batch reporting and reconciliation. Retention: 7 years.

**Cold storage**: Compliance archives. Immutable object storage with write-once-read-many (WORM) policy. Retention: 7–10 years.

**Object storage for files**: Settlement reports, chargeback evidence, and KYC documents stored in S3-compatible object storage with server-side encryption (SSE-S3 or SSE-KMS).

---

## Monitoring

Monitor the health of every component and every external dependency.

**SLIs (Service Level Indicators)**:
- Authorization success rate (target: 99.95%).
- Authorization latency P99 (target: < 2000ms).
- Settlement completion rate (target: 100% within SLA).
- Reconciliation match rate (target: 99.9%).
- Webhook delivery success rate (target: 99.5%).
- Fraud false positive rate (target: < 1%).

**SLOs (Service Level Objectives)**:
- 99.99% availability for `/v1/charges` endpoint.
- 99.9% of settlements completed within 4 hours of scheduled time.

**Dashboards**:
- Real-time authorization volume and error rate.
- Ledger write latency histogram.
- Processor latency and error breakdown by endpoint.
- Queue depth for settlement, webhooks, and retries.
- Reconciliation gap: unmatched transactions by merchant and amount.

**Alerts**:
- Authorization error rate > 0.1% for 2 minutes.
- Ledger write latency P99 > 500ms for 5 minutes.
- Reconciliation gap > $10,000 for any merchant.
- Webhook dead-letter queue depth > 1000.
- Processor circuit breaker open for > 1 minute.

---

## Logging

### Append-Only, Immutable Audit Trail

Every state transition in a payment must produce a log entry that cannot be altered or deleted.

**Log schema**:
```json
{
  "event_id": "uuid",
  "timestamp": "2026-07-18T12:00:00Z",
  "actor": "system|user_id|service",
  "action": "charge.authorized|charge.captured|refund.created",
  "target_type": "payment",
  "target_id": "ch_123456789",
  "changes": {"status": {"old": "authorized", "new": "captured"}},
  "metadata": {"ip_address": "1.2.3.4", "processor": "stripe", "auth_code": "xyz789"}
}
```

**Properties**:
- Append-only. Logs are written sequentially and never modified.
- Immutable. No delete or update operations. Retention enforced by lifecycle policies.
- Structured. JSON format for queryability.
- Tamper-evident. Optionally hash logs in batches and anchor hashes to a blockchain or write to WORM storage.

**Retention**: 7 years for financial audit. Regulatory requirements vary by jurisdiction.

---

## Deployment

### Zero-Downtime Deployment

Payment systems cannot tolerate downtime during deployments.

**Strategy**:
1. Deploy new gateway instances behind the load balancer before draining old instances.
2. Run database migrations backward-compatible first:
   - Add new columns as nullable.
   - Deploy code that writes to both old and new columns.
   - Backfill data.
   - Deploy code that reads from new columns.
   - Remove old columns in a later deployment.
3. Ledger schema changes require careful planning. Prefer adding new tables over altering existing ones.

**Blue/Green or Canary**:
- Canary deployment: Route 1% of traffic to the new version. Monitor error rates and latency for 15 minutes. Ramp to 10%, 50%, 100%.
- Rollback trigger: If authorization error rate increases by > 0.05% or P99 latency increases by > 200ms, roll back automatically.

**Rollback**:
- Database migrations must be reversible. Every `up` migration has a tested `down` migration.
- Feature flags for risky changes. Disable the flag to roll back behavior without redeploying.
- Run rollback drills quarterly.

---

## Real Companies Using Similar Architectures

### Stripe

Stripe uses a microservices architecture with a custom double-entry ledger ([Stripe Ledger](https://stripe.com/blog/ledger)). Their architecture separates the payment gateway from the ledger and uses event sourcing for financial accuracy. They emphasize idempotency keys as a first-class API feature and run continuous reconciliation between their ledger and external processors.

### Adyen

Adyen operates a single-integration platform that routes payments to the optimal acquiring bank based on cost and success rate. Their architecture emphasizes risk management and local payment methods. They use a unified ledger for all payment methods and currencies, simplifying reconciliation.

### PayPal

PayPal processes billions in transactions with a service-oriented architecture. They emphasize real-time fraud detection with deep neural networks and maintain extensive audit trails for regulatory compliance. Their settlement system handles complex multi-currency flows and compliance reporting.

### Square

Square's architecture bridges point-of-sale and online payments. They use a unified transaction model across channels and emphasize hardware-level encryption (Square Reader) combined with tokenization in the cloud. Their ledger supports instant payouts and real-time balance updates.

---

## Comparisons

### Monolith vs Microservices

| Aspect | Monolith | Microservices |
|--------|----------|---------------|
| **Consistency model** | Strong ACID | Distributed transactions / Sagas |
| **PCI-DSS scope** | Entire application | Narrowed to gateway and ledger |
| **Deployment frequency** | Lower (coordinated releases) | Higher (independent services) |
| **Failure isolation** | Poor (one bug affects all) | Good (circuit breakers per service) |
| **Debugging complexity** | Single stack trace, single DB | Distributed tracing required |
| **Team coordination** | High (shared codebase) | Low (service ownership) |
| **Recommended stage** | Early stage / < 10 engineers | Scale / > 50 engineers |

### SQL vs NoSQL for Ledger

| Aspect | SQL (PostgreSQL / MySQL) | NoSQL (Cassandra / DynamoDB) |
|--------|--------------------------|------------------------------|
| **ACID guarantees** | Strong (serializable isolation) | Eventual (tunable per query) |
| **Schema flexibility** | Rigid (migrations required) | Flexible (schemaless) |
| **Query patterns** | Complex joins, aggregations | Key-value, wide rows |
| **Auditability** | Mature, proven | Varies by implementation |
| **Multi-currency sums** | `NUMERIC` type handles precision | Client-side precision required |
| **Regulatory acceptance** | Standard for financial systems | Rare; requires extra validation |

**Verdict**: Use SQL for the Ledger. Financial systems require strong consistency and mature tooling.

### Kafka vs RabbitMQ for Payment Events

| Aspect | Apache Kafka | RabbitMQ |
|--------|--------------|----------|
| **Throughput** | Millions of messages/second | Tens of thousands/second |
| **Retention** | Log-based, configurable retention | Message deleted after ACK |
| **Ordering** | Per-partition ordering | Per-queue ordering |
| **Replay** | Easy (offset-based) | Not designed for replay |
| **Latency** | 5–50ms | < 1ms |
| **Complexity** | High (ZooKeeper / KRaft, partitions) | Low (single binary, management UI) |

**Verdict**: Kafka for settlement events and audit streams (high volume, replay needed). RabbitMQ for webhook delivery and retries (low latency, routing flexibility).

### Polling vs Webhooks for Payment Status

| Aspect | Polling | Webhooks |
|--------|---------|----------|
| **Latency** | High (minutes to hours) | Low (seconds) |
| **Efficiency** | Wastes resources on empty responses | Event-driven, only on change |
| **Complexity** | Simple (GET request) | Requires public endpoint, retry logic, signature verification |
| **Reliability** | Always works (client controls timing) | Requires handling failures, dead-letter queues |
| **Best for** | Simple integrations, internal systems | Merchant integrations, real-time updates |

**Verdict**: Use webhooks for external merchant notifications. Use polling only as a fallback for merchants who cannot receive webhooks.

---

## Best Practices

### Idempotency Keys

Require every charge request to include an idempotency key. The key should be generated client-side (merchant server) and scoped to the intent (e.g., `charge:order-12345`). Store the key and response for 24 hours. On duplicate key, return the cached response with a `200 OK` and an `Idempotent-Replay: true` header.

### Exactly-Once via Idempotency

Network calls are unreliable. Design every external interaction to be safely retried:
- Payment Gateway -> Processor: idempotency key in request header.
- Ledger writes: Check for existing `transaction_id` before insert.
- Webhook delivery: Deduplicate on `event_id` at the merchant endpoint.

### Reconciliation

Reconciliation is not optional. Run it daily:
1. Pull settlement report from processor.
2. Query Ledger for all transactions in the settlement batch.
3. Match by `amount`, `currency`, `auth_code`, and `timestamp`.
4. Investigate gaps: unmatched ledger entries, unmatched processor entries.
5. Automate resolution for trivial mismatches (e.g., rounding < 1 cent). Escalate larger gaps.

### Ledgers

Use double-entry bookkeeping. Never use a single `balance` column that is incremented or decremented. Derive balances by summing entries. This prevents balance corruption due to lost updates and provides a complete audit trail.

---

## Common Mistakes

1. **Storing PANs or CVV codes**: Violates PCI-DSS and increases breach impact. Use tokenization.
2. **Using floating point for currency**: Use integers (cents) or `NUMERIC`/`DECIMAL`. Floating point introduces rounding errors.
3. **Synchronous settlement**: Blocks the customer experience and exposes the platform to settlement risk. Use async settlement with a separate payout flow.
4. **No idempotency keys**: Retries cause double charges and support burden.
5. **Weak idempotency scoping**: Using a global idempotency key without merchant scoping allows one merchant to block another's payment.
6. **Skipping reconciliation**: Leads to silent balance drift that compounds over months.
7. **Logging sensitive data**: Never log full card numbers, CVV, or magnetic stripe data. Mask to first 6 / last 4 digits.
8. **Trusting client-provided amounts**: Always validate amounts server-side. Client-side tampering should not affect ledger entries.
9. **Ignoring processor webhooks**: Relying solely on polling webhook endpoints causes delays and missed status updates.
10. **Over-caching balances**: Stale balance caches lead to overspending and disputes. Cache with short TTL or compute on demand.

---

## Code Examples

### Idempotent Charge Endpoint (Python / Flask)

```python
import os
import uuid
from flask import Flask, request, jsonify
import psycopg2
from psycopg2.extras import RealDictCursor

app = Flask(__name__)

DB_DSN = os.environ["PAYMENTS_DB_DSN"]
PROCESSOR_API_KEY = os.environ["PROCESSOR_API_KEY"]


def get_connection():
    return psycopg2.connect(DB_DSN)


@app.route("/v1/charges", methods=["POST"])
def create_charge():
    conn = get_connection()
    try:
        # 1. Extract idempotency key
        idempotency_key = request.headers.get("Idempotency-Key")
        if not idempotency_key:
            return jsonify({"error": "missing_idempotency_key"}), 400

        merchant_id = request.json["merchant_id"]
        amount = request.json["amount"]  # in cents
        currency = request.json["currency"]
        payment_method_token = request.json["payment_method_token"]

        # 2. Check idempotency cache / Ledger
        with conn.cursor(cursor_factory=RealDictCursor) as cur:
            cur.execute(
                """
                SELECT response, created_at FROM idempotency_keys
                WHERE key = %s AND created_at > NOW() - INTERVAL '24 hours'
                """,
                (idempotency_key,),
            )
            row = cur.fetchone()
            if row:
                return jsonify(row["response"]), 200

            # 3. Call external processor
            processor_response = call_processor(
                amount=amount,
                currency=currency,
                payment_method_token=payment_method_token,
                idempotency_key=idempotency_key,
            )

            # 4. Write Ledger (double-entry)
            transaction_id = str(uuid.uuid4())
            cur.execute(
                """
                INSERT INTO ledger_entries (entry_id, transaction_id, account_id, direction, amount_cents, currency, created_at)
                VALUES (%s, %s, %s, 'debit', %s, %s, NOW())
                """,
                (str(uuid.uuid4()), transaction_id, f"customer:{payment_method_token}", amount, currency),
            )
            cur.execute(
                """
                INSERT INTO ledger_entries (entry_id, transaction_id, account_id, direction, amount_cents, currency, created_at)
                VALUES (%s, %s, %s, 'credit', %s, %s, NOW())
                """,
                (str(uuid.uuid4()), transaction_id, f"merchant:{merchant_id}", amount, currency),
            )

            # 5. Record charge status
            cur.execute(
                """
                INSERT INTO charges (charge_id, merchant_id, amount_cents, currency, status, processor_auth_code, created_at)
                VALUES (%s, %s, %s, %s, %s, %s, NOW())
                """,
                (str(uuid.uuid4()), merchant_id, amount, currency, "succeeded", processor_response["auth_code"]),
            )

            # 6. Cache idempotency response
            response_body = {
                "charge_id": processor_response["charge_id"],
                "status": "succeeded",
                "amount": amount,
                "currency": currency,
            }
            cur.execute(
                """
                INSERT INTO idempotency_keys (key, response, created_at)
                VALUES (%s, %s, NOW())
                """,
                (idempotency_key, json.dumps(response_body)),
            )
            conn.commit()
            return jsonify(response_body), 201
    except Exception as e:
        conn.rollback()
        return jsonify({"error": "internal_error", "detail": str(e)}), 500
    finally:
        conn.close()


def call_processor(amount, currency, payment_method_token, idempotency_key):
    import requests
    resp = requests.post(
        "https://api.processor.example/v1/charges",
        headers={
            "Authorization": f"Bearer {PROCESSOR_API_KEY}",
            "Idempotency-Key": idempotency_key,
        },
        json={
            "amount": amount,
            "currency": currency,
            "source": payment_method_token,
        },
        timeout=10,
    )
    resp.raise_for_status()
    return resp.json()
```

### Double-Entry Ledger Insert (SQL)

```sql
BEGIN;

-- Charge $49.99 from customer card token
INSERT INTO ledger_entries (
    entry_id,
    transaction_id,
    account_id,
    direction,
    amount_cents,
    currency,
    created_at
) VALUES (
    gen_random_uuid(),
    'txn_abc123',
    'customer:pm_1NqIC4KrV1KrV1KrV1KrV1Kr',
    'debit',
    4999,
    'USD',
    NOW()
);

-- Credit merchant account
INSERT INTO ledger_entries (
    entry_id,
    transaction_id,
    account_id,
    direction,
    amount_cents,
    currency,
    created_at
) VALUES (
    gen_random_uuid(),
    'txn_abc123',
    'merchant:acct_1NqIC4KrV1KrV1Kr',
    'credit',
    4999,
    'USD',
    NOW()
);

-- Platform fee ($1.50)
INSERT INTO ledger_entries (
    entry_id,
    transaction_id,
    account_id,
    direction,
    amount_cents,
    currency,
    created_at
) VALUES (
    gen_random_uuid(),
    'txn_abc123',
    'platform:fees',
    'credit',
    150,
    'USD',
    NOW()
);

-- Net to merchant ($48.49)
INSERT INTO ledger_entries (
    entry_id,
    transaction_id,
    account_id,
    direction,
    amount_cents,
    currency,
    created_at
) VALUES (
    gen_random_uuid(),
    'txn_abc123',
    'merchant:acct_1NqIC4KrV1KrV1Kr',
    'credit',
    4849,
    'USD',
    NOW()
);

COMMIT;
```

### Webhook Signature Verification (Node.js / Express)

```javascript
const crypto = require("crypto");
const express = require("express");

const app = express();
const WEBHOOK_SECRET = process.env.WEBHOOK_SECRET;

app.post("/webhooks", express.raw({ type: "application/json" }), (req, res) {
    const signature = req.headers["x-webhook-signature"];
    const timestamp = req.headers["x-webhook-timestamp"];
    const payload = req.body;

    if (!signature || !timestamp) {
        return res.status(400).send("Missing signature or timestamp");
    }

    // Reject stale requests (> 5 minutes)
    const timestamp_age = Math.floor(Date.now() / 1000) - parseInt(timestamp, 10);
    if (timestamp_age > 300) {
        return res.status(400).send("Stale request");
    }

    // Compute expected signature
    const signedPayload = `${timestamp}.${payload}`;
    const expectedSignature = crypto
        .createHmac("sha256", WEBHOOK_SECRET)
        .update(signedPayload)
        .digest("hex");

    // Constant-time comparison to prevent timing attacks
    const isValid = crypto.timingSafeEqual(
        Buffer.from(signature),
        Buffer.from(expectedSignature)
    );

    if (!isValid) {
        return res.status(401).send("Invalid signature");
    }

    // Idempotency check: deduplicate on event_id
    const event = JSON.parse(payload);
    if (await isDuplicateWebhook(event.id)) {
        return res.status(200).send("Duplicate");
    }

    // Process event
    await handleWebhookEvent(event);
    await markWebhookProcessed(event.id);

    res.status(200).send("OK");
});

async function isDuplicateWebhook(eventId) {
    // Check webhook_events table
    // ...
}

async function handleWebhookEvent(event) {
    // Route by event.type: charge.succeeded, charge.failed, refund.created, etc.
    // Update Ledger or trigger downstream workflows
}
```

---

## References

1. **Stripe Documentation**: [Payments API](https://stripe.com/docs/api), [Idempotency](https://stripe.com/docs/idempotency), [Ledger](https://stripe.com/blog/ledger).
2. **PCI-DSS v4.0**: [PCI Security Standards Council](https://www.pcisecuritystandards.org/).
3. **ISO 20022**: Financial messaging standard for payment initiation and settlement.
4. **Adyen Documentation**: [Integration Guide](https://docs.adyen.com/).
5. **PayPal Developer**: [REST APIs](https://developer.paypal.com/docs/api/).
6. **Square Developer**: [Payments API](https://developer.squareup.com/reference/square/payments-api).
7. **Martin Kleppmann**: *Designing Data-Intensive Applications* — chapters on transactions, distributed systems, and event sourcing.
8. **NIST SP 800-52**: Guidelines for TLS implementation.
9. **PSD2 / SCA**: [European Banking Authority](https://www.eba.europa.eu/regulation-and-policy/payment-services-and-electronic-money/psd2).

---

## Further Reading

- [Authentication](./authentication.md) — securing API access to payment endpoints.
- [Security Prompts](../prompts/security.md) — general security engineering patterns.
- [Chat Systems](./chat-systems.md) — next document in this series.
- *The Art of Scalability* (Abbott & Fisher) — scaling patterns applicable to payment infrastructure.
- *Site Reliability Engineering* (Google) — SLOs, error budgets, and incident response.

---

⬅️ [Previous: Authentication](./authentication.md) | ➡️ [Next: Chat Systems](./chat-systems.md)
