# Social Media

Production-grade system design for social networks: feeds, followers, posts, timelines, and notifications. This document covers how large social platforms move a single user action (a post) to the timelines of millions of followers with low latency and high availability.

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

A social network is fundamentally a graph problem layered with a real-time content distribution problem. Users form edges (follow / friend / subscribe). When one user publishes content, that content must reach the feeds of everyone connected to them, ordered by recency or relevance, within hundreds of milliseconds.

The two hard parts are:

1. **The social graph** — billions of directed edges (who follows whom) that must be traversable quickly.
2. **The fan-out problem** — deciding when to compute each follower's timeline (at write time or at read time).

This document treats social media as a set of independent services with clear ownership boundaries, following the same decomposition used at Twitter/X, Instagram, and Facebook.

## Problem

Consider a user with 80 million followers posting a short video. Naively, you must insert that post into 80 million per-user timelines. If each insert is a single RTT to a database, that is 80 million writes. Meanwhile, a brand-new user with zero followers also posts and expects instant visibility in their own feed. The system must:

- Support asymmetric follow graphs (Twitter) and mutual friend graphs (Facebook).
- Deliver new posts to followers within ~1 second for the common case.
- Survive a celebrity posting to tens of millions of followers.
- Rank and filter content without making the read path expensive.
- Moderate content and throttle abusive actors.

The naive approach — store all posts in one table, query `SELECT * FROM posts WHERE author IN (followed_ids) ORDER BY created_at` on every feed open — collapses under load because the `IN` clause grows with the number of follows and the join scans grow with post volume.

## Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| FR1 | A user can follow/unfollow another user; the edge is directional. |
| FR2 | A user can create a post (text, image, video, link). |
| FR3 | A user can read their home timeline (aggregate of followed users) and profile timeline (their own posts). |
| FR4 | A user receives notifications for mentions, likes, comments, and new followers. |
| FR5 | Content can be ranked, deduplicated, and filtered by mute/block lists. |
| FR6 | Media (images, video) is uploaded, transcoded, and served efficiently. |
| FR7 | Users can delete or edit posts; deletions propagate to timelines. |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR1 | Home timeline p99 latency < 200 ms for typical users. |
| NFR2 | System available ≥ 99.95% (multi-AZ, graceful degradation). |
| NFR3 | Support 500M+ DAU with billions of writes/day. |
| NFR4 | Fan-out for a celebrity post completes in seconds, not minutes. |
| NFR5 | Strong consistency for the social graph (no phantom follows); timeline can be eventually consistent. |
| NFR6 | Media served at global edge latency via CDN. |

## Architecture

### Components

**User/Graph service** — Owns user profiles and the social graph (follow edges). Responsible for `follow`, `unfollow`, `getFollowers`, `getFollowing`. Stores edges in a graph-aware store. Emits graph-change events to a stream consumed by the timeline service.

**Post/Feed service** — Owns post creation, storage, and the immutable post record (author, body, media refs, created_at). Produces a `PostCreated` event. Does not know who the followers are.

**Timeline builder (push/pull/fan-out)** — Consumes `PostCreated` and `Follow`/`Unfollow` events. Maintains per-user timeline materialized views. This is where the fan-out strategy lives (see Scaling).

**Media service** — Handles uploads, transcoding (multiple resolutions), thumbnail generation, and durable storage in object storage. Issues CDN URLs.

**Notification service** — Consumes events (mention, like, comment, follow) and builds per-user notification timelines, with batching and push delivery (APNs/FCM/web sockets).

**Ranking/Recommendation** — Scores candidate posts for the read path (or pre-computes scores on the write path) using signals: recency, affinity, engagement, and trained models.

### Responsibilities and Data Flow

```
User -> Graph service (follow)
User -> Post service (create post) -> PostCreated event
PostCreated -> Timeline builder -> fan-out to follower timelines
PostCreated -> Media service (if media) -> object storage + CDN
Engagement events -> Notification service + Ranking
```

### Request Flow

- **Write path**: client → API gateway → Post service → event bus → Timeline builder fans out.
- **Read path**: client → API gateway → Timeline service → timeline cache → (miss) → storage → cache fill.

### Component Diagram

```mermaid
flowchart LR
    Client[Client / App]
    GW[API Gateway]
    Graph[User / Graph Service]
    Post[Post Service]
    TL[Timeline Builder]
    Media[Media Service]
    Notif[Notification Service]
    Rank[Ranking / Recommendation]
    Bus[Event Bus: Kafka]
    Cache[Timeline Cache: Redis]
    Store[(Databases)]

    Client --> GW
    GW --> Graph
    GW --> Post
    GW --> TL
    Post --> Bus
    Graph --> Bus
    Bus --> TL
    Bus --> Notif
    Bus --> Rank
    Post --> Media
    TL --> Cache
    TL --> Store
    Rank --> TL
    Notif --> Store
```

### Timeline Fan-out (Push Model) — Sequence

```mermaid
sequenceDiagram
    participant U as User
    participant P as Post Service
    participant K as Kafka
    participant T as Timeline Builder
    participant R as Redis (timeline)
    participant F as Follower

    U->>P: POST /posts (create)
    P->>P: store post record
    P->>K: publish PostCreated(postId, authorId)
    K->>T: deliver PostCreated
    T->>T: fetch follower ids (from graph cache)
    loop per follower batch
        T->>R: ZADD timeline:{followerId} score=postTs postId
    end
    F->>R: GET timeline:{me} (cursor + limit)
    R-->>F: recent postIds
    F->>P: hydrate posts by id
```

## Scaling

### Fan-out on Write vs Read

Two canonical strategies:

- **Fan-out on write (push)**: when a post is created, write it into every follower's timeline store. Reads are O(1) per user. Writes are O(followers). Best for users with few followers and for low read latency.
- **Fan-out on read (pull)**: store posts only on the author's timeline; at read time, fetch followed users' posts and merge. Writes are O(1); reads are O(follows × posts). Best for celebrities and for write efficiency.

Most systems use a **hybrid**: push to normal users, pull (or a celebrity-specific "celebrity timeline" merge) for high-degree nodes. Twitter/X historically used push for most and a separate celebrity path.

### Sharding the Social Graph

The graph is too large for one node. Shard by `user_id` (consistent hashing) so a user's outgoing edges live on one shard. Incoming edges (followers) are the expensive query — maintain a reverse-edge index, also sharded by the followed user id, and replicate hot follower sets to cache. For cross-shard fan-out, the timeline builder reads follower batches from the graph cache rather than the source store.

## Failure Scenarios

| Scenario | Cause | Mitigation |
|----------|-------|------------|
| Fan-out storm | A celebrity posts; millions of timeline writes spike. | Cap writes per post; use async queue with backpressure; switch celebrity to pull model; shed non-critical fan-out. |
| Hot celebrity user | One author's posts read by huge audience on read path. | Precompute celebrity timeline; cache aggressively; serve from a dedicated read replica pool. |
| Feed latency spike | Cache miss storm after deploy/eviction. | Warm caches on deploy; request coalescing; serve stale-while-revalidate timelines. |
| Event bus backlog | Consumer slower than producers. | Partition by author id; autoscale consumers; prioritize freshness by TTL. |
| Partial fan-out | Some follower writes fail. | Idempotent writes keyed by (followerId, postId); retry with dedup; reconciliation job. |

## High Availability

- Multi-AZ deployment with health-checked load balancers.
- Timelines served from Redis with replicas; if a shard fails, route to replica and degrade to pull-from-author.
- Event bus (Kafka) with replication factor ≥ 3 and min.insync.replicas to avoid data loss.
- Graceful degradation: if ranking is slow, serve chronological; if notifications are slow, queue and deliver later.
- Circuit breakers around graph and media calls; bulkheads to isolate the fan-out path from the read path.

## Trade-offs

| Dimension | Fan-out on Write | Fan-out on Read |
|-----------|------------------|-----------------|
| Read latency | Very low (precomputed) | Higher (merge at read) |
| Write cost | O(followers) | O(1) |
| Storage | High (duplicated) | Low |
| Celebrities | Expensive | Cheap |
| Consistency | Eventual across timelines | Always current |

| Dimension | Monolith | Microservices |
|-----------|----------|---------------|
| Operability | Simpler early | Higher overhead |
| Scaling | Scale everything | Scale feed independently |
| Blast radius | Whole app | Isolated services |
| Team autonomy | Low | High |

## Security

- **Auth**: OAuth2/OIDC bearer tokens; short-lived access tokens, refresh rotation; mTLS between services.
- **Abuse & spam**: per-user and per-IP rate limits, reputation scoring, honeypot accounts, ML spam classifiers on post/engagement streams.
- **Content moderation**: automated classifiers (text/image/video) + human review queue; shadowban and takedown workflows; audit log of moderator actions.
- **Graph abuse**: detect follow-bots via velocity and graph-structure analysis; rate-limit follow actions; CAPTCHA on suspicious flows.
- **Privacy**: block/mute lists enforced at fan-out and read time; per-user visibility scopes (public/ followers/ private). See [Security prompts](../prompts/security.md).

## Performance

Home timeline p99 target is ~200 ms including network. The read path is dominated by cache hits; the write path is dominated by fan-out batching. Optimize by:

- Batching ZADD operations per follower shard (pipeline).
- Pre-hydrating post metadata in the timeline entry to avoid N+1 lookups.
- Offloading ranking to a precomputed score so the read path is a sorted merge.
- Using cursor pagination (avoid `OFFSET`), which is O(limit) not O(offset).

## Caching

- **Timeline cache (Redis)**: per-user sorted sets of `(postTs, postId)`. TTL-based eviction; LRU for cold users.
- **Edge caches / CDN**: media and static post metadata served at the edge; cache-control with short TTL for dynamic, long for media.
- **Graph cache**: follower-id sets cached to avoid graph-store hits during fan-out.
- **Read-through + write-through**: writes update cache and store; reads fill on miss. Use stale-while-revalidate to bound tail latency.

## Databases

- **Graph store**: a graph database or sharded key-value for edges (e.g., adjacency lists). Twitter used a custom FlockDB-style edge store; others use Neo4j or sharded Redis/MySQL adjacency lists.
- **Wide-column for feeds**: Cassandra / ScyllaDB for per-user timeline columns (high write throughput, tunable consistency).
- **Relational**: PostgreSQL/MySQL for posts, users, and transactions requiring strong consistency (billing, moderation actions).
- **Object storage**: S3/GCS for media blobs (see Storage).

## Queues

- **Fan-out jobs**: Kafka topics partitioned by author id; consumers batch timeline writes. Decouples post creation from delivery and provides replay.
- **Async ranking**: a separate queue scores posts after creation so the read path stays cheap.
- **Notification batching**: a queue aggregates like/comment events before push to reduce device wakeups.

## Storage

- Media is the dominant cost. Upload → transcode to multiple resolutions → store in object storage (S3/GCS) → serve via CDN.
- Use lifecycle policies to tier cold media to cheaper storage classes.
- Dedup identical uploads by content hash to save space.
- Thumbnails and previews cached at the edge.

## Monitoring

- RED metrics per service: Rate, Errors, Duration.
- Fan-out lag: time from `PostCreated` to last follower write.
- Timeline p50/p99 read latency, cache hit ratio, Kafka consumer lag.
- Follower-set size distribution (detect celebrity spikes).
- Dashboards per service; SLOs with error budgets; alert on fan-out lag and cache hit ratio drops.

## Logging

- Structured JSON logs with trace_id for end-to-end correlation.
- Log post id, author id, follower-batch size, and latency on fan-out.
- Centralized aggregation (ELK / Loki); retain audit logs for moderation immutably.
- Never log auth tokens or PII; redact media URLs with embedded signed params.

## Deployment

- Containerized services on Kubernetes; horizontal autoscaling on CPU and Kafka lag.
- Blue/green or canary deploys; cache warming before cutover.
- Feature flags for fan-out strategy and ranking models.
- Schema migrations backward-compatible; dual-write during store transitions.

## Real Companies Using Similar Architectures

- **Twitter/X** — Early "Timeline Service" with Redis; FlockDB for the graph; Kafka for fan-out; later moved timelines to Manhattan (their distributed DB). Hybrid push/pull with a celebrity path.
- **Instagram** — Django/Postgres early; moved to sharded PostgreSQL + Redis for timelines; heavy use of async Celery for fan-out and ranking; S3 + CDN for media.
- **Facebook** — TAO graph cache in front of MySQL for the social graph; Leaf/Thrift services; ranked home feed with a dedicated ranking stack.
- **TikTok** — Recommendation-first feed; heavy ML ranking on the read path; object storage + global CDN; interest graph rather than pure follow graph.

## Comparisons

| Topic | Option A | Option B | When to use |
|-------|----------|----------|-------------|
| Fan-out | On write (push) | On read (pull) | Push for normal users, pull for celebrities |
| Edge delivery | CDN | App cache | CDN for static/media at global edge; cache for dynamic per-user |
| Storage | Object (S3) | Block (EBS) | Object for media blobs; block for attached DB volumes |
| Database | SQL | NoSQL | SQL for consistency/relations; NoSQL for high-write feeds |
| Streaming | Kafka | RabbitMQ | Kafka for high-throughput replayable log; RabbitMQ for simple task queues |

## Best Practices

- **Idempotent fan-out**: key timeline writes by `(followerId, postId)` so retries are safe.
- **Backpressure**: bound in-flight fan-out; shed load for non-critical paths during storms.
- **Moderation pipeline**: classify before fan-out where possible; support rapid takedown that removes from timelines.
- **Cursor pagination**: stable, O(limit) reads; never use `OFFSET` on large timelines.
- **Hybrid fan-out**: switch strategy per author degree to balance cost.
- **Precompute scores**: keep the read path a cheap sorted merge.

## Common Mistakes

- Fan-out on write for celebrities → write storms. Use pull/celebrity path.
- `OFFSET` pagination on feeds → O(offset) scans and inconsistent pages.
- Storing full post bodies in every follower timeline → storage blowup; store ids + minimal metadata.
- Synchronous fan-out in the request path → slow post creation. Use the event bus.
- No idempotency → duplicate posts after retries.
- Ignoring cache warming → miss storms after deploys.
- Tight coupling of graph and feed → one slow query cascades.

## Code Examples

### Push fan-out to followers

```python
import json
from redis import Redis
from kafka import KafkaConsumer

r = Redis(host="timeline-redis", decode_responses=True)
GRAPH_CACHE = Redis(host="graph-redis", decode_responses=True)

consumer = KafkaConsumer(
    "post-created",
    bootstrap_servers="kafka:9092",
    group_id="timeline-builder",
    value_deserializer=lambda m: json.loads(m.decode()),
)

BATCH = 500

def follower_ids(author_id):
    # cached adjacency list of follower ids
    return GRAPH_CACHE.smembers(f"followers:{author_id}")

def fan_out(post):
    author = post["author_id"]
    score = post["created_ts"]
    member = f"{post['post_id']}:{author}"
    fids = follower_ids(author)
    pipe = r.pipeline()
    count = 0
    for fid in fids:
        key = f"timeline:{fid}"
        pipe.zadd(key, {member: score})
        pipe.expire(key, 60 * 60 * 24 * 30)  # 30d TTL
        count += 1
        if count % BATCH == 0:
            pipe.execute()
            pipe = r.pipeline()
    if count % BATCH != 0:
        pipe.execute()

for msg in consumer:
    fan_out(msg.value)
```

### Timeline read with cursor pagination

```python
def read_timeline(user_id, cursor=None, limit=20):
    key = f"timeline:{user_id}"
    # cursor is the score (created_ts) to page from; exclusive
    max_score = cursor if cursor is not None else "+inf"
    # ZREVRANGEBYSCORE: newest first, exclusive upper bound
    entries = r.zrevrangebyscore(
        key, max_score, "-inf", start=0, num=limit + 1
    )
    has_more = len(entries) > limit
    page = entries[:limit]
    post_ids = [e.split(":")[0] for e in page]
    posts = hydrate_posts(post_ids)  # batch GET from post store
    next_cursor = page[-1].split(":")[1] if page and has_more else None
    return {"posts": posts, "next_cursor": next_cursor, "has_more": has_more}
```

### Rate-limited post

```python
import time

POST_LIMIT = 50        # per window
WINDOW = 3600          # seconds

def allowed_to_post(user_id, now=None):
    now = now or int(time.time())
    key = f"post_rate:{user_id}:{now // WINDOW}"
    n = r.incr(key)
    if n == 1:
        r.expire(key, WINDOW)
    return n <= POST_LIMIT

def create_post(user_id, body):
    if not allowed_to_post(user_id):
        raise RateLimitExceeded("post limit reached for this hour")
    post = store_post(user_id, body)
    kafka_produce("post-created", post)
    return post
```

## References

- Twitter Engineering — "The Infrastructure Behind Twitter: Scale" (2017)
- Twitter Blog — "Timelines at Scale" (Redis + Kafka fan-out)
- Instagram Engineering — "What Powers Instagram: Hundreds of Instances, Dozens of Technologies"
- Facebook Engineering — "TAO: The Power of the Graph" (USENIX ATC 2013)
- Facebook Engineering — "Scaling the Facebook Feed" (ranking infrastructure)

## Further Reading

- [Previous: Marketplaces](./marketplaces.md)
- [Next: Search Engines](./search-engines.md)
- [Notification Systems](./notification-systems.md)
- [Security prompts](../prompts/security.md)
- "Designing Data-Intensive Applications" — Martin Kleppmann (fan-out, log-based architecture)
- "Kafka: The Definitive Guide" — replication and consumer groups
- USENIX ATC 2013 — TAO: Facebook's distributed data store for the social graph

⬅️ [Previous: Marketplaces](./marketplaces.md) | ➡️ [Next: Search Engines](./search-engines.md)
