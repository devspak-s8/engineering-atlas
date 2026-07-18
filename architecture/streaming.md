# Streaming

A practical system-design reference for building production event-streaming and real-time data pipelines: Kafka-style logs, stream processors (Flink/Spark), change data capture (CDC), and real-time analytics. The goal is to give engineers a concrete mental model of how data moves from a producer to a durable, queryable sink — and what breaks, why, and how to recover.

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
- [Navigation](#navigation)

## Overview

Event streaming treats data as an immutable, append-only log of facts that happened in the world. The log is the source of truth; everything else (databases, caches, search indexes, analytics) is a derived view. This inversion — "the log is primary, state is derived" — is the core idea behind systems like Kafka, Pulsar, and Kinesis.

Three related but distinct concepts:

- **Event streaming**: Producers append events to a partitioned log; consumers read them independently and at their own pace. Decoupling producer from consumer in time and space is the whole point. Events are retained (often for days or weeks), so a new consumer can replay history.
- **Stream processing**: Continuous computation over unbounded data — aggregations, joins, windowing, enrichment. Tools: Apache Flink, Spark Structured Streaming, Kafka Streams. Output is usually another topic or a sink.
- **Change Data Capture (CDC)**: Capturing row-level changes from a database's write-ahead log (binlog/redo log) and streaming them as insert/update/delete events. Debezium is the standard open-source implementation. CDC lets you build downstream read models without dual-writes or application-level hooks.

The log abstraction is powerful because it is simple: append, read by offset, retain by time/size. Everything else — ordering guarantees, replay, "temporal decoupling" — falls out of that one primitive.

## Problem

Traditional request/response architectures couple a write to all of its downstream effects. An order-service that must directly call inventory, email, analytics, and fraud in a single request is fragile: one slow dependency stalls the user, and every new consumer requires a code change and a redeploy.

The problems a streaming system solves:

1. **Decoupling**: Producers emit a fact; they do not know or care who consumes it. Adding a new consumer is a config change, not a code change.
2. **Backpressure & burst absorption**: Traffic spikes are absorbed by the log; consumers drain at their own rate instead of falling over.
3. **Replayability**: Because events are retained, you can rebuild a stateful view by reprocessing history — essential for fixing bugs or adding new derived views.
4. **Real-time analytics**: Sub-second latency from event to insight, instead of nightly batch ETL.
5. **Integration**: CDC bridges operational databases to the rest of the platform without polluting application code.

## Requirements

### Functional Requirements

- Ingest events from many producers at high volume.
- Guarantee ordering within a partition / key.
- Deliver events to subscribed consumers with configurable semantics (at-least-once, exactly-once).
- Support schema validation and evolution (add/remove optional fields without breaking consumers).
- Route malformed or unprocessable events to a dead-letter topic instead of halting the pipeline.
- Allow new consumers to start from the beginning (replay) or the latest offset.
- Support stream transformations: filter, map, windowed aggregation, join, enrichment.
- Persist events durably for a configurable retention window.
- Expose metrics for lag, throughput, and error rate.

### Non-Functional Requirements

- **Throughput**: Millions of messages/sec aggregate; hundreds of MB/s per broker.
- **Latency**: End-to-end p99 under 100ms for most interactive use cases (single-digit ms intra-cluster).
- **Durability**: No data loss on single-broker failure; configurable replication factor (typically 3).
- **Availability**: 99.95%+ for the broker cluster; consumers can restart without losing their place.
- **Scalability**: Linear scale-out by adding brokers and partitions.
- **Operability**: Self-describing schemas, dead-letter handling, and observable lag.
- **Security**: Authentication, authorization, encryption in transit, and schema enforcement.

## Architecture

### Components

- **Producers**: Applications or CDC connectors that append events. They choose a partition key (e.g., `user_id`) so related events land on the same partition and stay ordered.
- **Broker / Log (Kafka)**: A cluster of brokers holding partitioned, replicated, append-only topics. Each partition is an ordered, immutable sequence of records; each record has an offset.
- **Stream Processors (Flink / Spark / Kafka Streams)**: Read one or more topics, apply stateful or stateless transforms, and write results. Flink provides event-time windowing, watermarks, and exactly-once state via checkpointing.
- **Consumers**: Read from topics, advance their committed offset, and write to sinks. Often run as a **consumer group** for parallel, partitioned consumption.
- **Schema Registry**: A central service (Confluent Schema Registry, Apicurio) storing Avro/Protobuf/JSON Schema definitions. Producers register/validate; consumers fetch and deserialize. Enables safe evolution.
- **Dead-letter (DLQ)**: A separate topic for records that fail validation or processing after N retries. Prevents poison messages from blocking a partition.
- **Storage / Sink**: The derived state — a warehouse, OLAP store, search index, cache, or operational database. Writes are typically idempotent upserts keyed by event key + version.

### Responsibilities

| Component | Responsibility |
|-----------|----------------|
| Producer | Serialize, partition by key, batch, retry with backoff |
| Broker | Durably append, replicate, serve reads by offset, enforce retention |
| Stream Processor | Transform, aggregate, join, maintain state, checkpoint |
| Consumer | Read, deserialize, write to sink idempotently, commit offset |
| Schema Registry | Store/validate schemas, enforce compatibility rules |
| DLQ | Isolate poison messages, preserve original context + reason |
| Sink | Persist derived view, expose queries/analytics |

### Data Flow

`producer → topic partition (broker, replicated) → stream processor (optional) → consumer → sink`, with a parallel path `malformed/failed → DLQ`.

### Request Flow

Produce → persist → (optionally) process → consume → sink. The sequence below shows the happy path with one processor stage.

```mermaid
flowchart LR
    P[Producer] -->|append(key,event)| B[(Kafka Broker\npartition-3)]
    B -->|replicate RF=3| R[(Replicas)]
    B -->|poll| SP[Stream Processor\nFlink]
    SP -->|write result| T2[(Result Topic)]
    T2 -->|poll| C[Consumer]
    C -->|idempotent upsert| S[(Sink DB)]
    C -->|on failure x3| DLQ[(Dead-Letter Topic)]
    SR[Schema Registry] -.validate.-> P
    SR -.fetch schema.-> C
```

```mermaid
sequenceDiagram
    participant Prod as Producer
    participant Broker as Kafka Broker
    participant SR as Schema Registry
    participant Proc as Flink Processor
    participant Cons as Consumer
    participant Sink as Sink DB
    participant DLQ as Dead-Letter

    Prod->>SR: Get latest schema (key=user_id)
    Prod->>Broker: Produce(topic, key, value)
    Broker-->>Prod: Ack(offset=1024)
    Broker->>Proc: Poll records
    Proc->>Proc: Transform / window / enrich
    Proc->>Broker: Produce(result-topic)
    Broker->>Cons: Poll(result-topic)
    Cons->>Sink: Idempotent upsert(key, value, version)
    alt Sink write fails 3x or invalid
        Cons->>DLQ: Route original + reason
    else Success
        Cons->>Broker: Commit offset
    end
```

## Scaling

- **Partitioning**: A topic is split into N partitions. Throughput scales with partition count because partitions are the unit of parallelism. Choose partition count based on peak target throughput / single-consumer throughput (e.g., 10 MB/s per consumer task → 200 MB/s needs ~20 partitions). Over-partition modestly; too many partitions increases per-broker file handles and rebalance cost.
- **Consumer groups**: A group spreads partitions across member consumers. Kafka guarantees each partition is consumed by exactly one member of a group. Adding consumers scales consumption until consumers == partitions (extra consumers sit idle).
- **Rebalancing**: When a consumer joins/leaves/fails, the group coordinator reassigns partitions. This causes a brief stop-the-world pause (older "eager" rebalance) or a smoother incremental rebalance (Cooperative Sticky assignor). Keep sessions/heartbeats tuned so transient GC pauses don't trigger rebalances. Minimize partition count and use cooperative rebalancing to reduce impact.
- **Brokers**: Add brokers and run `kafka-reassign-partitions` to rebalance leadership and data across the cluster. Replication factor stays constant; ISR (in-sync replicas) shrinks under load and must be monitored.

## Failure Scenarios

| Scenario | Cause | Symptom | Mitigation |
|----------|-------|---------|------------|
| Consumer lag | Sink slow, spikes, bad code | Lag grows, SLA breach | Scale consumers, fix sink, add partitions |
| Partition leader failure | Broker down | Producer/consumer failover to ISR | RF≥3, min.insync.replicas=2 |
| Duplicate events | Retry after ack loss | Double charges, double counts | Idempotent consumer / producer |
| Out-of-order events | Network, retries, multi-thread | Wrong windowed result | Partition by key, use watermarks, dedupe |
| Poison message | Bad payload | Consumer stuck / crash loop | DLQ after bounded retries |
| Schema incompatibility | Bad producer deploy | Deserialization errors | Registry compatibility checks |

## High Availability

- **Replication**: Each partition has a leader and followers. Writes go to the leader; followers pull and replicate. `acks=all` + `min.insync.replicas=2` ensures a write is durable on at least 2 replicas before ack.
- **ISR**: Only in-sync replicas are eligible to become leader, preventing data loss on failover.
- **Controller**: One broker is the controller; it manages leader election. ZooKeeper/KRaft handles controller election.
- **Geo / multi-AZ**: Run brokers across availability zones; clients use multiple bootstrap servers. For disaster recovery, MirrorMaker 2 replicates between clusters.
- **No SPOF in consumers**: Consumer groups restart from committed offsets, so losing a consumer just rebalances its partitions.

## Trade-offs

| Dimension | Kafka | RabbitMQ |
|-----------|-------|----------|
| Model | Distributed log (replayable) | Broker queue (ack-to-delete) |
| Throughput | Very high (MB/s–GB/s) | Moderate (lower at scale) |
| Ordering | Per partition | Per queue (harder with sharding) |
| Replay | Native (retention) | Not native (messages deleted on ack) |
| Routing | Topic/partition (pub-sub) | Exchanges, bindings, routing keys |
| Best for | Event sourcing, CDC, analytics | Task queues, RPC-like work distribution |

| Dimension | Batch | Stream |
|-----------|-------|--------|
| Latency | Minutes–hours | Milliseconds–seconds |
| Cost/byte | Lower (amortized) | Higher (always-on) |
| Replay | Re-run job | Replay log |
| Complexity | Lower | Higher (state, watermarks) |
| Best for | Reporting, ML training | Alerting, real-time dashboards |

## Security

- **Authentication**: SASL/PLAIN, SASL/SCRAM, SASL/GSSAPI (Kerberos), or mTLS client certs. Brokers require auth on listeners.
- **Authorization**: ACLs on topics/consumer-groups (who can read/write/describe). For multi-tenant clusters, scope per topic prefix.
- **Encryption in transit**: TLS on all client↔broker and broker↔broker traffic. Encrypt at rest via disk/cloud volume encryption.
- **Schema validation**: Producers/consumers validate against the registry. Confluent's Schema Registry can enforce validation at the broker via a validation interceptor; otherwise validate in the client. Reject incompatible schemas before they enter the log.
- **Secrets**: Never embed credentials in client config in source control; use a secrets manager and short-lived tokens.

## Performance

- **Throughput**: Driven by batching (`linger.ms`, `batch.size`), compression (`zstd`/`lz4`), and avoiding tiny synchronous sends. Sequential disk writes + `sendfile` zero-copy reads make Kafka I/O efficient.
- **Latency**: Lower `linger.ms` reduces produce latency at the cost of throughput. End-to-end latency = produce → replication → consume → sink. p99 is dominated by the slowest stage (often the sink or GC pauses).
- **Tuning knobs**: `fetch.min.bytes`/`fetch.max.wait.ms` trade latency for efficiency on the consumer side; `num.io.threads`/`num.network.threads` size broker concurrency; `compression.type` cuts network/disk.

## Caching

- Streams often feed a **read-through or write-through cache** (Redis) for hot keys. Because the log is the source of truth, cache invalidation is driven by the same events that update the sink — no separate invalidation channel needed.
- Use the event's version/offset as the cache value's version to detect staleness.
- For windowed aggregates, the processor can write precomputed results to cache (e.g., "top products last 5 min") so the API reads O(1).

## Databases

- **Sinks** vary by query pattern:
  - OLTP operational DB (Postgres) for transactional read models.
  - OLAP/columnar (ClickHouse, BigQuery, Snowflake) for analytics.
  - Search (OpenSearch/Elasticsearch) for full-text.
- **Materialized views**: The sink is effectively a materialized view of the log. Rebuild by replaying the topic from offset 0 into a fresh table, then cut over.
- Idempotent upserts keyed by `(entity_id, version)` prevent duplicates from corrupting state. Use upsert/MERGE, not blind INSERT.

## Queues

- The broker itself is a durable queue, but unlike RabbitMQ it does not delete on consume — consumers track their own offset. This is what enables replay and multiple independent consumer groups on the same topic.
- **Delivery semantics**:
  - **At-most-once**: Commit offset before processing. Risk: lose events on crash.
  - **At-least-once**: Process then commit. Risk: duplicates if commit fails after processing (the common default).
  - **Exactly-once**: Requires idempotent producer + transactional writes + idempotent consumer, or an idempotent sink keyed by a unique event id. True EOS in Kafka uses transactions + `isolation.level=read_committed`.

## Storage

- **Log segments**: Each partition is a set of segment files (e.g., 1 GB) plus an index. Old segments are deleted or compacted based on retention (`retention.ms`, `retention.bytes`).
- **Log compaction**: For keyed topics, Kafka keeps only the latest value per key — turning the topic into a changelog/state snapshot. Ideal for CDC and rebuilding materialized views.
- **Sinks**: Long-term storage may be object storage (S3) for cheap replay, or a warehouse for querying. Tiered storage offloads old segments to S3 to cut broker disk cost.

## Monitoring

- **Consumer lag**: `consumer-group` lag = committed offset vs. high-water mark per partition. Alert when lag exceeds a threshold or grows monotonically. This is the single most important streaming metric.
- **Throughput**: Bytes/sec and messages/sec in/out per topic and broker.
- **Broker health**: Under-replicated partitions, offline partitions, ISR shrink rate, request queue size, disk usage.
- **End-to-end latency**: Emit a timestamp in the event and measure at the sink; or use a synthetic heartbeat topic.
- Tools: Prometheus + Grafana, Kafka Exporter, Burrow for lag, JMX for broker internals.

## Logging

- Log at the boundaries: producer send result (with offset/partition), consumer poll/batch size, DLQ routing with reason, and sink write outcome.
- Include `topic`, `partition`, `offset`, `key`, and a correlation id in structured (JSON) logs for traceability.
- Avoid logging full payloads at scale (PII/volume); log metadata + a truncated hash. Use a tracing system (OpenTelemetry) to follow an event across producer → processor → sink.

## Deployment

- **Brokers**: Run as a StatefulSet in Kubernetes or on dedicated VMs with fast local disks (NVMe). Size memory for page cache (the OS cache does most of the read work) and heap modestly (~6 GB).
- **Producers/consumers**: Stateless deployments; consumers as horizontally scaled groups.
- **Schema Registry**: Highly available, 3 nodes, backed by its own Kafka topic.
- **Connect / CDC**: Run Kafka Connect workers for Debezium and sink connectors; scale workers with tasks.
- **IaC**: Define topics, ACLs, and schemas as code (Terraform, topicctl). Never create topics manually in prod.
- **KRaft** (ZooKeeper-less metadata) is the current default for new clusters; migrate off ZooKeeper.

## Real Companies Using Similar Architectures

- **LinkedIn (Kafka's origin)**: Built Kafka to unify activity tracking and operational metrics; now moves trillions of messages/day.
- **Netflix**: Keystone pipeline ingests trillions of events for real-time monitoring and personalization; uses Kafka + Flink + S3.
- **Uber**: Uses Kafka for everything from trip events to CDC into their warehouse; built uReplicator to scale replication.
- **Confluent**: Commercializes Kafka, runs managed clusters, and advances exactly-once and tiered storage.

## Comparisons

- **Kafka vs RabbitMQ**: See [Trade-offs](#trade-offs). Use Kafka for replayable event logs and analytics; RabbitMQ for work queues where messages are consumed-once and discarded.
- **Batch vs Stream**: Batch is cheaper and simpler for non-time-sensitive work; stream for low-latency. Many systems do both (lambda/kappa) — modern practice favors kappa (one stream, replay to rebuild).
- **Polling vs Webhooks**: Polling wastes cycles and adds latency; webhooks push but require a reliable, retryable endpoint. A stream is the durable, replayable superset of webhooks for internal systems.
- **SQL vs NoSQL for sinks**: Use SQL/relational for strongly consistent transactional reads and joins; NoSQL/columnar (ClickHouse) for high-write, analytical, schema-flexible workloads. CDC + stream processing lets you maintain both from one source.

## Best Practices

- **Idempotent consumers**: Make the sink write idempotent (upsert by key, or dedupe by event id in a dedup table). This converts at-least-once into effectively-exactly-once without transactions.
- **Schema evolution**: Use Avro/Protobuf with a registry. Add optional fields, never rename/remove required ones; enforce BACKWARD compatibility so old consumers read new data.
- **Partition key choice**: Key by the entity whose ordering matters (`order_id`, `user_id`). Avoid high-cardinality random keys if you need per-key ordering; avoid a single hot key that overloads one partition.
- **Backpressure**: Let the log absorb spikes; don't make producers block on consumers. On the consumer side, bound in-flight batches and shed load rather than OOM.
- **Exactly-once via idempotency**: Prefer idempotent sinks over Kafka transactions when possible — simpler and works across heterogeneous sinks. Use transactions only when you must atomically write to Kafka + commit offset.
- Set `acks=all`, `enable.idempotence=true` on producers, and a sane `retries`.

## Common Mistakes

- Choosing a partition key that creates hotspots (e.g., keying by a constant "event_type").
- Committing offsets before processing (data loss) or after an unbounded batch (huge rewind on failure).
- No DLQ — a single poison message stalls an entire partition forever.
- Over-partitioning (thousands of partitions/broker) causing rebalance storms and file-handle exhaustion.
- Ignoring consumer lag until SLA breach.
- Manual schema changes bypassing the registry → incompatible deploy breaks all consumers.
- Treating the log as a queue and deleting on read, losing replayability.
- Blocking the consumer thread on a slow sink, amplifying lag.

## Code Examples

### Produce with a key (Python, kafka-python)

```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers="broker1:9092,broker2:9092",
    security_protocol="SASL_SSL",
    sasl_mechanism="SCRAM-SHA-256",
    sasl_plain_username="producer",
    sasl_plain_password="secret",
    value_serializer=lambda v: json.dumps(v).encode("utf-8"),
    key_serializer=lambda k: k.encode("utf-8"),
    acks="all",
    enable_idempotence=True,   # dedupes retries within a partition
    retries=10,
    compression_type="zstd",
)

event = {"order_id": "o-123", "user_id": "u-7", "amount": 42.0, "v": 3}
# key => same user's events go to one partition (ordered)
producer.send("orders", key=event["user_id"], value=event)
producer.flush()
```

### Consumer with idempotent upsert (exactly-once via dedup)

```python
from kafka import KafkaConsumer
import psycopg2

conn = psycopg2.connect("dbname=sink user=app password=secret")
cur = conn.cursor()

consumer = KafkaConsumer(
    "orders",
    bootstrap_servers="broker1:9092",
    group_id="orders-sink",
    enable_auto_commit=False,           # commit only after sink write
    auto_offset_reset="earliest",
    value_deserializer=lambda b: json.loads(b.decode("utf-8")),
    key_deserializer=lambda b: b.decode("utf-8"),
)

for msg in consumer:
    ev = msg.value
    # Idempotent upsert: dedup on event id, skip if already applied.
    cur.execute(
        """
        INSERT INTO orders (event_id, order_id, user_id, amount, version)
        VALUES (%s, %s, %s, %s, %s)
        ON CONFLICT (event_id) DO NOTHING
        """,
        (ev["event_id"], ev["order_id"], ev["user_id"], ev["amount"], ev["v"]),
    )
    # Apply latest version per order (idempotent state).
    cur.execute(
        """
        INSERT INTO orders_latest (order_id, user_id, amount, version)
        VALUES (%s, %s, %s, %s)
        ON CONFLICT (order_id) DO UPDATE
          SET amount = EXCLUDED.amount, version = EXCLUDED.version
          WHERE orders_latest.version < EXCLUDED.version
        """,
        (ev["order_id"], ev["user_id"], ev["amount"], ev["v"]),
    )
    conn.commit()
    consumer.commit()   # advance only after durable sink write
```

### Schema validation (Avro + Confluent Schema Registry)

```python
from confluent_kafka import avro, Producer
from confluent_kafka.avro import AvroProducer, CachedSchemaRegistryClient

schema_registry = CachedSchemaRegistryClient({"url": "https://sr:8081",
                                              "basic.auth.user.info": "user:secret"})
value_schema = avro.load("order_value.avs")

producer = AvroProducer({
    "bootstrap.servers": "broker1:9092",
    "schema.registry.url": "https://sr:8081",
    "security.protocol": "SASL_SSL",
    "sasl.mechanism": "SCRAM-SHA-256",
    "sasl.username": "producer",
    "sasl.password": "secret",
    "enable.idempotence": True,
}, default_value_schema=value_schema)

# Serialization fails here if the payload violates the registered schema,
# so bad data never reaches the topic.
producer.produce(topic="orders", key="u-7",
                 value={"order_id": "o-123", "amount": 42.0})
producer.flush()
```

### Dead-letter handling

```python
from kafka import KafkaConsumer, KafkaProducer
import json, traceback

dlq = KafkaProducer(bootstrap_servers="broker1:9092",
                    value_serializer=lambda v: json.dumps(v).encode("utf-8"))

consumer = KafkaConsumer("orders", group_id="orders-sink",
                         enable_auto_commit=False,
                         auto_offset_reset="earliest",
                         value_deserializer=lambda b: json.loads(b.decode("utf-8")))

for msg in consumer:
    try:
        process(msg.value)          # may raise on bad data or sink error
    except Exception as e:
        # Route original bytes + context to DLQ after bounded retries upstream.
        dlq.send("orders-dlq", value={
            "original_key": msg.key.decode("utf-8") if msg.key else None,
            "original_value": msg.value,
            "topic": msg.topic, "partition": msg.partition,
            "offset": msg.offset, "error": str(e),
            "trace": traceback.format_exc(),
        })
        dlq.flush()
    consumer.commit()
```

## References

- Apache Kafka Documentation: https://kafka.apache.org/documentation/
- Apache Flink Documentation: https://nightlies.apache.org/flink/flink-docs-stable/
- Spark Structured Streaming: https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html
- Confluent Schema Registry: https://docs.confluent.io/platform/current/schema-registry/index.html
- Debezium CDC: https://debezium.io/documentation/
- Kafka Protocol / Exactly-once Semantics: https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/

## Further Reading

- *Designing Data-Intensive Applications* (Martin Kleppmann) — chapters on streams and log-based integration.
- *Streaming Systems* (Akidau, Chernyak, Lax) — watermarks, windowing, exactly-once.
- Confluent Blog — patterns for CDC, exactly-once, and tiered storage.
- "The Log: What every software engineer should know about real-time data's unifying abstraction" (Jay Kreps).
- Related internal docs: [Notification Systems](./notification-systems.md), [Chat Systems](./chat-systems.md), [Security Prompts](../prompts/security.md).

## Navigation

⬅️ [Previous: Notification Systems](./notification-systems.md) | [Back to Top](../README.md#architecture)
