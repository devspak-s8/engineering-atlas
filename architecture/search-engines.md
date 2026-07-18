# Search Engines

A deep-dive system design for building production search systems: inverted indexes, indexing pipelines, ranking, and autocomplete.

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

A search engine is a purpose-built system for sub-second retrieval of documents from a large corpus using keyword and structured queries. It is optimized for reads over writes: data is indexed once (or near-real-time) and queried millions of times.

The core data structure is the **inverted index**: a term-to-document posting list that lets the engine resolve "which documents contain word X" without scanning every document. On top of the index sit an ingestion pipeline (tokenize, normalize, enrich), a query API, a ranking layer (BM25, vector, or learning-to-rank), and an autocomplete service.

Search engines are not a replacement for databases. They are a read-optimized, eventually-consistent projection of source data. Systems like Elasticsearch, OpenSearch, Apache Solr, Algolia, and Meilisearch are all built on Apache Lucene's inverted-index primitives.

Related system designs: [Social Media](./social-media.md), [Marketplaces](./marketplaces.md), and shared concerns in [Security](../prompts/security.md).

## Problem

Consider a catalog of 50 million products. A user types "wireless headphones under $50". Naively answering this with a relational database `LIKE '%wireless headphones%'` requires a full table scan per query. At 5,000 QPS that is 250 billion row scans per second — infeasible on any reasonable hardware.

A search engine solves this by precomputing term→document mappings. "wireless" maps to a posting list `{doc3, doc7, doc12, ...}`; "headphones" maps to another; the intersection is computed in milliseconds. Structured filters (price < 50) prune the candidate set before or during scoring. Ranking then orders results by relevance rather than insertion order.

The hard parts are not the happy path. They are: keeping the index fresh as source data changes, surviving query spikes, staying correct when index segments corrupt, and tuning relevance so users actually find what they want.

## Requirements

### Functional Requirements

- Ingest documents (create/update/delete) from one or more source systems.
- Support full-text search across configured fields with tokenization and normalization.
- Support structured filters (range, term, geo, boolean) combined with text queries.
- Return ranked results with relevance scores and highlighting.
- Provide autocomplete / type-ahead suggestions with typo tolerance.
- Support pagination, sorting, and faceting (aggregations).
- Expose index management: create, rebuild, alias swap, delete.

### Non-Functional Requirements

- Query latency p99 < 100ms for typical queries over the corpus.
- Indexing latency (new doc searchable) < 1s for near-real-time systems.
- Availability ≥ 99.9% for the query path; ingestion can tolerate brief lag.
- Horizontal scalability to billions of documents.
- Strong consistency is NOT required; eventual consistency (seconds) is acceptable.
- Multi-tenant isolation where the engine serves several customers.

## Architecture

### Components

**Crawler / Ingest**: Pulls or receives documents from source systems (DB change streams, APIs, file uploads). Normalizes to a canonical schema. Emits indexing events to a queue.

**Indexer**: Consumes events, runs documents through analysis (tokenizer, filters, stemming, language detection), and writes segments to the inverted index store. Handles updates as delete+reinsert due to immutability of segments.

**Inverted Index store**: The persistence layer (Lucene segments on disk). Maintains term dictionaries, posting lists, stored fields, and doc values for sorting/aggregations.

**Query API**: Accepts queries (DSL or REST), parses, rewrites (synonyms, spell correction), and dispatches to shards. Merges shard responses.

**Ranking / Relevance**: Scores candidates with BM25, optional vector similarity, and boosting rules. May call a learning-to-rank model for top-N reranking.

**Autocomplete / Suggest**: A separate lightweight index (prefix/trie or n-gram) serving type-ahead with typo tolerance and popularity weighting.

**Analytics**: Logs queries, clicks, and latency for relevance tuning and dashboards.

### Data Flow

Source → Ingest → Queue → Indexer → Inverted Index. Queries flow: Client → Query API → Shards → Ranking → Merge → Client. Autocomplete reads its own suggest index.

```mermaid
flowchart LR
    S[Source Systems] --> I[Crawler / Ingest]
    I --> Q[(Queue: Kafka)]
    Q --> IDX[Indexer]
    IDX --> II[(Inverted Index Store)]
    IDX --> SI[(Suggest Index)]
    C[Client] --> API[Query API]
    API --> SH[Shards]
    SH --> II
    SH --> RK[Ranking / Relevance]
    RK --> API
    C --> AC[Autocomplete]
    AC --> SI
    API --> AN[Analytics]
```

### Request Flow (retrieve + rank)

```mermaid
sequenceDiagram
    participant U as User
    participant A as Query API
    participant S as Shard 1..N
    participant R as Ranking
    participant M as Merge
    U->>A: Search query + filters
    A->>A: Parse, rewrite (synonyms, spellfix)
    A->>S: Scatter query to relevant shards
    S->>S: Lookup posting lists, collect top-K candidates
    S-->>A: Local top-K + scores
    A->>R: Send merged candidate set
    R->>R: Rescore (boosts, LTR)
    R-->>M: Ranked list
    M-->>U: Final results + facets
```

## Scaling

**Sharding the index**: Split the document space by a routing key (e.g., `tenant_id` or hash of `doc_id`) into N shards. Each shard is an independent Lucene index. Queries scatter to all shards and results are merged. Shard count is fixed at index creation in Lucene-based systems; choose based on target data size (aim 10–50 GB/shard).

**Replicas**: Each shard can have R replicas for read throughput and failover. Replicas serve queries; the primary handles writes. More replicas linearly increase QPS capacity.

**Near-real-time indexing**: Lucene commits are expensive, so engines use a refresh interval (default 1s) that makes newly indexed docs visible via in-memory segments without a full disk commit. A translog buffers writes so a crash can replay. Periodic `fsync` of segments provides durability.

**Capacity planning**: Separate index nodes (CPU/IO heavy, write path) from query nodes where possible; co-locate replicas to avoid cross-AZ bandwidth.

## Failure Scenarios

| Scenario | Cause | Symptom | Mitigation |
|----------|-------|---------|------------|
| Index corruption | Disk failure, bad segment | Searches return errors or wrong counts | Rebuild shard from replica or source; keep translog + snapshots |
| Stale results | Refresh delayed, ingest backlog | Users see deleted/outdated docs | Monitor ingest lag; alert on queue depth; expose `refresh` |
| Query spikes | Viral event, scraping | Latency climbs, thread pool rejects | Replicas + result cache + rate limiting + circuit breaker |
| Split-brain | Network partition | Duplicate primaries, data divergence | Quorum-based election; minimum master nodes |

## High Availability

- Run an odd number of master/coordinator nodes (3 or 5) with a quorum to avoid split-brain.
- Replicate every shard (≥1 replica). A node loss should never lose the only copy.
- Use index aliases so a rebuild can happen on a shadow index and swapped atomically (`alias → new index`) with zero downtime.
- Deploy across multiple availability zones; balance replicas so no shard loses all copies in one AZ failure.
- Snapshot the index to object storage on a schedule; restores are the recovery path of last resort.

## Trade-offs

| Dimension | Inverted Index | Full Scan (`LIKE`) |
|-----------|----------------|--------------------|
| Query latency (large corpus) | O(terms + postings) | O(N) per query |
| Write cost | Higher (analysis + segments) | Lower (append) |
| Freshness | Eventual (seconds) | Immediate |
| Use case | Search, faceting, rank | Small tables, ad-hoc |

| Dimension | Monolith Search (single cluster) | Microservices Search |
|-----------|----------------------------------|----------------------|
| Ops complexity | Low | High |
| Isolation | Weak (noisy neighbor) | Strong per-domain |
| Cross-domain queries | Trivial | Require federation |
| Best for | Single product/catalog | Multi-tenant platform |

## Security

- **Query injection**: DSL endpoints that accept raw JSON are safe from SQL injection but vulnerable to expensive queries (deep pagination, wildcard `*` spans, script fields). Enforce `max_result_window`, reject scripts from users, and cap query complexity.
- **Data exposure**: Multi-tenant clusters must route by `tenant_id` and enforce field-level security; a missing filter leaks other tenants' data. Use doc-level security where supported.
- **Auth**: Terminate auth at the API gateway. Search nodes should not be publicly reachable. Use mTLS between nodes, RBAC for index access, and API keys scoped per app.
- **SSRF / field disclosure**: Avoid exposing `_source` of unintended fields; use source filtering. See shared guidance in [Security](../prompts/security.md).

## Performance

- Target p50 < 20ms, p99 < 100ms for cached-or-filtered queries over the corpus.
- Bounding the candidate set is the single biggest lever: apply cheapest filters first (term/range) to shrink postings before scoring.
- Avoid deep pagination (`from: 10000`); use search-after or scroll/point-in-time for export.
- `track_total_hits` is expensive at scale; disable it when you only need top results.
- Warm the filesystem page cache; pin hot shards to nodes with enough RAM for OS cache of hot segments.

## Caching

| Cache | What it stores | Invalidated when |
|-------|----------------|------------------|
| Query result cache | Full responses for identical queries | Index refresh (segment change) |
| Filter cache | Bitsets for frequently used filters | Segment changes |
| Request cache (shard) | Aggregation/query results per shard | Refresh |

Result caches give the biggest wins for repeated queries (e.g., homepage search). Because search indexes change frequently, caches must be segment-aware: a refresh must invalidate affected entries. Cache by normalized query string + routing to avoid key explosion.

## Databases

A relational/NoSQL database is the system of record; the search engine is a derived, read-optimized view. Use the DB for transactions, joins, and strong consistency. Use search for full-text, fuzzy matching, faceting, and relevance ranking.

**Inverted index internals**: A Lucene index is split into segments (immutable). Each segment has:
- A **term dictionary** (sorted terms) with a terms index for binary search / FST lookup.
- **Posting lists**: doc IDs + term frequencies + positions, compressed (e.g., FOR/PForDelta).
- **Stored fields**: the original `_source` for retrieval.
- **Doc values**: columnar storage for sorting and aggregations.

Updates are implemented as delete (a .del bitset) + append of a new segment; segments are merged in the background (merge policy) to keep search efficient.

## Queues

Indexing is asynchronous. Source change events (CDC from the DB, uploads) are published to a durable queue (Kafka) and consumed by indexers. This decouples ingest rate from search write rate and provides backpressure and replay.

- Use partitioning by `doc_id`/`tenant_id` to preserve per-document ordering (an update must not be applied before its create).
- Idempotency keys (document version) prevent duplicate or out-of-order applies.

## Storage

Indexes live as immutable Lucene segments on local NVMe or attached block storage. Object storage (S3) is used for snapshots and, in cloud-native engines, for segment offloading. Storage must be low-latency for random reads (posting list seeks). Plan for ~1.1–1.5x the raw document size after analysis and stored fields; enable compression (e.g., `best_compression`) for stored fields.

## Monitoring

- **Query metrics**: QPS, latency (p50/p95/p99), error rate, rejected executions.
- **Indexing metrics**: ingest rate, refresh time, merge time, translog size, queue depth.
- **Resource**: JVM heap, GC pause, CPU, disk I/O, page cache hit ratio.
- **Health**: unassigned shards, yellow/red cluster status, replica lag.
- Alert on p99 regression, unassigned shards, and ingest lag > threshold.

## Logging

- Log every query (sampled) with latency, shard count, and cache hit/miss for relevance debugging.
- Log indexing failures with document ID and error for replay.
- Redact PII in query logs; aggregate clickstream for tuning.
- Ship logs to a central store; correlate with trace IDs across ingest and query paths.

## Deployment

- Containerize nodes; use stateful sets with persistent volumes for data nodes.
- Separate roles: master/coordinator, data/index, ingest, and query nodes where the engine supports it.
- Blue/green index rebuilds via aliases; never in-place schema migrations on a live index (Lucene schemas are mostly immutable — reindex instead).
- Autoscale replicas on QPS; scale shards by reindexing (not live) for data growth.

## Real Companies Using Similar Architectures

- **Google**: Web-scale inverted index with sharding by term and document, PageRank + neural ranking, massive distributed crawl and index pipelines.
- **Elasticsearch / OpenSearch**: Lucene-based distributed search; used by Netflix (observability), eBay (catalog), and countless SaaS for log and product search.
- **Algolia**: Hosted, in-memory prefix-index search with sub-50ms latency and typo tolerance; powers real-time UI search.
- **Meilisearch**: Open-source, Rust-based with typo tolerance and instant search, designed for simplicity and developer experience.

## Comparisons

**SQL `LIKE` vs dedicated search**: `LIKE '%term%'` is a scan, no ranking, no typo tolerance, poor at scale. Dedicated search offers inverted lookup, relevance scoring, faceting, and fuzzy matching. Use `LIKE` only for tiny tables or exact-prefix on indexed columns.

**Elasticsearch vs Solr vs Algolia**:

| Engine | Model | Strength | Trade-off |
|--------|-------|----------|-----------|
| Elasticsearch/OpenSearch | Self-hosted, Lucene | Flexible, huge ecosystem | Ops burden |
| Apache Solr | Self-hosted, Lucene | Mature, powerful | Heavier ops |
| Algolia | Managed SaaS | Speed, DX, zero-ops | Cost, less control |

**CDN vs Cache**: A CDN caches static assets at the edge; a search result cache lives in-cluster and is invalidated on index refresh. CDNs don't help dynamic, personalized search; internal caches do.

**Kafka vs RabbitMQ for indexing events**: Kafka offers durable, replayable, partitioned, ordered logs — ideal for CDC-driven indexing with backpressure and replay. RabbitMQ is simpler for task queues but weaker at replay and high-throughput log retention.

## Best Practices

- **Schema design**: Define explicit mappings; avoid dynamic mapping in production (type conflicts break indexing). Disable `_source` only if you store elsewhere.
- **Analyzers/tokenizers**: Match analyzer at index and query time. Use language-specific analyzers, edge-ngrams for autocomplete, and synonym filters for recall.
- **Relevance tuning**: Start with BM25, then add field boosts, recency, and popularity signals; measure with click-through rate and NDCG, not gut feel.
- **Idempotent indexing**: Include a version field; use upserts keyed by stable `doc_id`; make consumers idempotent so replays are safe.
- Use point-in-time / search-after for deep reads; cap `track_total_hits`.

## Common Mistakes

- Relying on search as the system of record (no source of truth to rebuild from).
- Dynamic mapping surprises: a `"123"` then `"abc"` in the same field fails the mapping.
- Deep pagination via `from/size` causing O(from × shards) memory blowups.
- Ignoring ingest lag and promising "real-time" search the pipeline can't deliver.
- One giant shared index for multi-tenant data without `tenant_id` routing (noisy neighbor + leak risk).
- Over-caching without segment-aware invalidation, serving stale or wrong results.
- Not planning shard count up front; re-sharding requires a full reindex.

## Code Examples

### Indexing a document (Elasticsearch / OpenSearch DSL)

```json
PUT /products/_doc/42
{
  "title": "Wireless Headphones",
  "category": "audio",
  "price": 49.99,
  "tags": ["wireless", "bluetooth"],
  "updated_at": "2026-07-18T08:00:00Z"
}
```

### Search query with filters and ranking (Python client)

```python
from elasticsearch import Elasticsearch

es = Elasticsearch(["https://localhost:9200"], basic_auth=("app", "token"))

resp = es.search(
    index="products",
    query={
        "bool": {
            "must": [
                {"match": {"title": {"query": "wireless headphones", "fuzziness": "AUTO"}}}
            ],
            "filter": [
                {"range": {"price": {"lte": 50}}},
                {"term": {"category": "audio"}}
            ]
        }
    },
    sort=[{"_score": "desc"}, {"updated_at": "desc"}],
    size=20,
    track_total_hits=False,
)

for hit in resp["hits"]["hits"]:
    print(hit["_score"], hit["_source"]["title"])
```

### Autocomplete (edge-ngram + completion suggester)

```json
PUT /products
{
  "settings": {
    "analysis": {
      "analyzer": {
        "autocomplete": {
          "tokenizer": "autocomplete_tokenizer",
          "filter": ["lowercase"]
        }
      },
      "tokenizer": {
        "autocomplete_tokenizer": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 20,
          "token_chars": ["letter", "digit"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "analyzer": "autocomplete",
        "search_analyzer": "standard"
      }
    }
  }
}
```

```python
suggest = es.search(
    index="products",
    query={"match_phrase_prefix": {"title": "wirel"}},
    _source=["title"],
    size=5,
)
```

## References

- Elasticsearch Reference: https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html
- OpenSearch Documentation: https://opensearch.org/docs/
- Apache Lucene: https://lucene.apache.org/
- Apache Solr: https://solr.apache.org/guide/
- Algolia Documentation: https://www.algolia.com/doc/
- Meilisearch: https://www.meilisearch.com/docs

## Further Reading

- "Information Retrieval: Implementing and Evaluating Search Engines" (Croft, Metzler, Strohman)
- "Relevant Search" (Doug Turnbull, John Berryman) — practical relevance tuning with Elasticsearch.
- Elasticsearch: The Definitive Guide (Clinton Gormley, Zachary Tong).
- Lucene FST and posting list compression internals (blogs by Mike McCandless).
- Learning-to-Rank surveys for production ranking.

⬅️ [Previous: Social Media](./social-media.md) | ➡️ [Next: File Storage](./file-storage.md)
