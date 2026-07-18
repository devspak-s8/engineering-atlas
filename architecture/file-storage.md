# File Storage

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

File storage systems underpin nearly every user-facing application: profile photos, documents, video uploads, backups, and machine-learning datasets. At scale, serving files reliably requires a layered architecture that separates concerns between ingress, storage, delivery, and processing. This document examines the design of production-grade object storage systems, from multipart upload to CDN distribution.

---

## Problem

Build a system that accepts arbitrary file uploads from clients, stores them durably, transforms them asynchronously, serves them with low latency globally, and retains them under governance controls. The system must handle files ranging from a few bytes to hundreds of gigabytes, enforce access policies, and survive component failures without data loss.

---

## Requirements

### Functional Requirements

- Accept uploads via HTTPS with size, type, and naming constraints.
- Store objects durably with automatic redundancy.
- Support multipart uploads for files larger than 100 MB.
- Generate time-limited signed URLs for direct client-to-store uploads and downloads.
- Serve files through a globally distributed CDN with cache invalidation.
- Apply virus scanning and transcoding asynchronously after upload.
- Version objects and enforce retention/deletion policies via lifecycle rules.
- Provide metadata search, ACL checks, and audit logging.

### Non-Functional Requirements

- **Durability:** 99.999999999% (11 nines) annual durability.
- **Availability:** 99.9% uptime for upload endpoints; 99.99% for download/CDN.
- **Latency:** P95 upload latency < 500 ms for small files; P95 CDN download < 200 ms.
- **Throughput:** Support 10 Gbps aggregate ingress per region.
- **Consistency:** Read-after-write consistency for new objects; eventual consistency for overwrite and delete.
- **Security:** Encryption at rest and in transit; no public bucket exposure.

---

## Architecture

### Components

| Component | Responsibility |
|-----------|---------------|
| **Upload Gateway** | Authenticates clients, validates file metadata, initiates multipart sessions, returns presigned URLs. |
| **Object Store** | Stores raw objects with erasure coding or replication; serves as the source of truth. |
| **Metadata DB** | Tracks object IDs, filenames, sizes, hashes, versions, owners, and processing status. |
| **CDN / Edge** | Caches hot objects at edge locations; handles TLS termination and geographic routing. |
| **Virus Scan / Processing** | Consumes new-object events, scans for malware, generates derivatives (thumbnails, transcripts). |
| **Lifecycle / Versioning** | Manages object versions, retention rules, and expiration transitions. |

### Data Flow

1. Client authenticates and requests an upload.
2. Upload Gateway issues a presigned URL scoped to a specific bucket, key, and expiry.
3. Client uploads directly to Object Store (bypasses gateway for bandwidth).
4. Object Store emits a `ObjectCreated` event.
5. Metadata DB records the object; queue enqueues a processing job.
6. Virus scanner and processor consume the job; update metadata status.
7. CDN fetches the object on first request, caches at edge, and serves subsequent requests.

### Request Flow

```
Client -> Upload Gateway -> Metadata DB
Client -> Presigned URL -> Object Store
Object Store -> Event Bus -> Processing Queue
Processing Queue -> Virus Scanner / Transcoder -> Metadata DB
Client / Browser -> CDN Edge -> Object Store (cache miss)
```

### Mermaid Component Diagram

```mermaid
flowchart LR
    Client[Client / Browser]
    Gateway[Upload Gateway]
    Store[(Object Store)]
    Meta[(Metadata DB)]
    CDN[CDN / Edge]
    Scan[Virus Scan / Processing]
    Queue[Message Queue]
    Life[Lifecycle / Versioning]

    Client -->|1. Auth + Upload Request| Gateway
    Gateway -->|2. Presigned URL| Client
    Client -->|3. Direct Upload| Store
    Gateway -->|Record Metadata| Meta
    Store -->|4. ObjectCreated Event| Queue
    Queue -->|5. Process Job| Scan
    Scan -->|6. Update Status| Meta
    Client -->|7. Download| CDN
    CDN -->|Cache Miss Fetch| Store
    Store -->|Version Events| Life
    Life -->|Policy Actions| Store
```

### Mermaid Sequence Diagram: Multipart Upload

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Upload Gateway
    participant S as Object Store
    participant M as Metadata DB

    C->>G: POST /uploads/initiate (filename, size, type)
    G->>M: Create upload session (status=pending)
    G->>S: CreateMultipartUpload(key)
    S-->>G: uploadId, presigned part URLs
    G-->>C: uploadId + part URLs

    loop For each part (5 MB – 5 GB)
        C->>S: PUT part presigned URL
        S-->>C: ETag per part
    end

    C->>G: POST /uploads/complete (uploadId, parts[])
    G->>S: CompleteMultipartUpload(parts[])
    S->>M: Mark object as uploaded (status=ready)
    S-->>G: Final object URL
    G-->>C: 201 Created
```

### Mermaid Sequence Diagram: CDN Delivery

```mermaid
sequenceDiagram
    participant U as User
    participant E as CDN Edge
    participant O as Object Store
    participant M as Metadata DB

    U->>E: GET /files/abc.jpg
    E->>M: ACL + Metadata check (optional)
    alt Cache Hit
        M-->>E: Authorized
        E-->>U: 200 OK (cached)
    else Cache Miss
        E->>O: GET /bucket/abc.jpg
        O-->>E: Object bytes
        E->>E: Set Cache-Control headers
        E-->>U: 200 OK (stream from origin)
    end
```

---

## Scaling

- **Horizontal Object Store:** Distribute objects across storage nodes using consistent hashing or partitioned namespaces. Add nodes without rebalancing the entire dataset by using virtual nodes.
- **CDN Offload:** Aim for > 95% cache-hit ratio at the edge. Origin traffic is then limited to cache misses, new objects, and invalidations.
- **Ingress Sharding:** Route uploads to region-local gateways; replicate across regions asynchronously for disaster recovery.

---

## Failure Scenarios

- **Partial Upload:** If a client abandons a multipart upload, the gateway or lifecycle service must abort the session and delete uploaded parts to avoid storage leaks.
- **Corrupted Object:** Bit rot or network truncation can corrupt bytes. Use checksums (MD5, SHA-256, CRC32) during upload and periodic verification. Objects failing checksum checks trigger a repair or invalidation pipeline.
- **CDN Cache Miss Storm:** When a popular object is purged or expires simultaneously, edge nodes may thundering-herd the origin. Mitigate with origin shields, stale-while-revalidate, and staggered TTLs.

---

## High Availability

- **Multi-AZ Replication:** Object stores replicate across at least three availability zones within a region.
- **Regional Failover:** Maintain a warm standby region with asynchronous replication. DNS or load balancer health checks promote the secondary when the primary fails.
- **Queue Redundancy:** Processing queues use partitioned topics with replication (e.g., Kafka ISR). If a worker dies, partitions reassign automatically.
- **Metadata DB Clustering:** Primary-replica with automated failover. Write-ahead logs are replicated synchronously for commits.

---

## Trade-offs

### Object Storage vs Block Storage

| Dimension | Object Storage | Block Storage |
|-----------|---------------|---------------|
| **Access Pattern** | Key-value, REST/HTTP | Raw block device, random I/O |
| **Latency** | Milliseconds | Sub-millisecond |
| **Use Case** | Files, media, backups | Databases, VMs, file systems |
| **Scalability** | Near-infinite objects | Finite volumes (TBs-PBs) |
| **Consistency** | Strong or eventual | Strong (synchronous replication) |
| **Cost** | Low per GB | Higher per GB |
| **Metadata** | Rich custom metadata | None at storage layer |

### Monolith vs Microservices

| Dimension | Monolith | Microservices |
|-----------|----------|---------------|
| **Deployment** | Single artifact, simple | Independent services, complex |
| **Scaling** | Scale entire app | Scale hot services independently |
| **Fault Isolation** | Shared crash domain | Isolated failures |
| **Operational Overhead** | Low | High (service mesh, tracing) |
| **Latency** | In-process calls | Network hops |
| **Team Ownership** | Hard to partition | Clear boundaries |

---

## Security

- **Signed URLs:** Generate presigned URLs with limited TTL (e.g., 15 minutes) and scope (bucket, key, HTTP method). Rotate signing keys regularly. See [Code Examples](#code-examples).
- **Encryption at Rest:** Use AES-256-S3 or server-side encryption with customer-managed keys (CSE-KMS). Key rotation is enforced by the KMS.
- **Encryption in Transit:** Enforce TLS 1.2+ for all endpoints. Object Store and CDN only accept HTTPS.
- **ACL:** Bucket policies deny public access by default. Use IAM roles, bucket policies, and object ACLs for fine-grained access.
- **Virus Scan:** Every new object is scanned before being marked available. Infected objects are quarantined and alerting fires.

---

## Performance

- **Throughput:** Object stores aggregate throughput by sharding across many nodes. A single PUT/GET can reach GB/s; system-wide aggregate reaches terabits per second.
- **Multipart:** Uploads larger than 100 MB should be split into 5–100 MB parts. Parts upload in parallel, maximizing available bandwidth and enabling retries of only failed parts.
- **Parallelism:** Clients should issue multiple concurrent requests (e.g., 4–8 parallel uploads) to saturate network pipes.
- **Backpressure:** Gateways enforce request rate limits and queue depth to protect downstream stores.

---

## Caching

- **CDN Edge Caching:** Cache-Control headers dictate TTL. Use `max-age` for immutable content (e.g., `max-age=31536000, immutable`) and `no-cache` with `stale-while-revalidate` for mutable content.
- **Origin Shield:** A mid-tier cache between edge and origin reduces origin load for large providers with many edge nodes.
- **Cache Invalidation:** Prefer surrogate keys or path-based invalidation for targeted purges. Avoid full purge except for emergencies.

---

## Databases

The **Metadata DB** stores object records with attributes such as:

- `object_id` (UUID)
- `bucket`, `key`
- `size`, `content_type`, `etag`
- `owner_id`, `acl`
- `status` (`pending`, `ready`, `quarantined`, `archived`)
- `version_id`, `is_latest`
- `checksum_sha256`
- `created_at`, `updated_at`, `expires_at`

**Schema choice:** PostgreSQL works for structured metadata with strong consistency and secondary indexes. For extremely high write throughput or flexible schema evolution, Cassandra or DynamoDB are alternatives. See [Comparisons](#comparisons).

---

## Queues

Asynchronous processing decouples upload completion from downstream tasks.

- **Pattern:** Object Store emits event → queue buffers job → workers consume and process.
- **Broker:** Kafka for high-throughput, ordered log of events; SQS for simple managed queues.
- **Workers:** Stateless consumers scan for malware, generate thumbnails, transcode video, extract text (OCR), and update metadata status.
- **Retry Policy:** Exponential backoff with dead-letter queues for poison messages after N attempts.

---

## Storage

- **Object vs Block:** Object storage is append-optimized and namespace-driven. Block storage presents raw block devices with byte-level addressing. Use object storage for files; block storage for databases and VMs. See [Comparisons](#comparisons).
- **Erasure Coding:** Splits objects into data and parity fragments across nodes. Typically 4+2 or 8+4 schemes. Reduces storage overhead versus 3x replication (e.g., ~1.5x vs 3x) while tolerating multiple simultaneous node failures.
- **Replication:** Synchronous cross-AZ replication for writes; asynchronous cross-region replication for DR.

---

## Monitoring

- **Metrics:** Upload success rate, P95/P99 latency, bytes uploaded/downloaded, queue depth, worker error rate, CDN cache-hit ratio.
- **SLOs:** Upload latency < 500 ms P95; download latency < 200 ms P95; error rate < 0.1%.
- **Alerts:** Page on storage node down, queue lag > threshold, virus scan failure spike, or CDN cache-hit ratio drop > 10%.

---

## Logging

- **Structured JSON logs** for every request and background job.
- **Fields:** `trace_id`, `object_id`, `user_id`, `action`, `status_code`, `bytes`, `duration_ms`, `error`.
- **Retention:** 30 days hot in Elasticsearch / OpenSearch; 1 year cold in S3 / Glacier.
- **Privacy:** Never log raw file contents or presigned secrets. Redact PII from metadata.

---

## Deployment

- **Infrastructure as Code:** Terraform or Pulumi modules provision object stores, CDN distributions, databases, queues, and gateways.
- **Environments:** Isolated staging and production accounts. Feature flags control processing pipelines.
- **Canary Deployments:** Gateways and workers deploy via blue-green or canary to limit blast radius.
- **Secrets:** API keys, signing credentials, and KMS keys stored in a secrets manager (e.g., HashiCorp Vault, AWS Secrets Manager). Rotated on a 90-day schedule.

---

## Real Companies Using Similar Architectures

- **AWS S3:** The canonical object store. Supports multipart upload, versioning, lifecycle, replication, and event notifications. Powers uploads for Netflix, Airbnb, and LinkedIn.
- **Cloudflare R2:** Zero-egress object storage integrated with Cloudflare’s edge network. Eliminates egress fees and minimizes latency for global applications.
- **Dropbox:** Built a custom storage stack (Magic Pocket) using erasure coding and geo-replication across multiple data centers. Migrated from S3 to hybrid for cost and latency at scale.
- **Google Cloud Storage:** Offers strong consistency, dual-region, and autoclass. Used internally for Photos, Drive, and Earth Engine.

---

## Comparisons

### Object Storage vs Block Storage

| Factor | Object Storage | Block Storage |
|--------|---------------|---------------|
| Interface | REST / S3 API | Block device (iSCSI, NVMe) |
| Scalability | Exabytes | Terabytes per volume |
| Metadata | Rich, user-defined | None |
| Latency | 10–100 ms | < 1 ms |
| Durability | 11 nines (multi-AZ) | Depends on RAID/replication |
| Typical Use | Media, backups, static assets | Databases, file systems, VMs |

### CDN vs Cache

| Factor | CDN | Cache (Application) |
|--------|-----|---------------------|
| Location | Edge / PoP near user | Co-located with app servers |
| Scope | Static assets, API responses | Dynamic, user-specific data |
| Invalidation | Path / surrogate key | TTL + explicit eviction |
| Protocol | HTTP/HTTPS | In-memory (Redis, Memcached) |
| Offload Origin | High | Low |

### SQL vs NoSQL for Metadata

| Factor | SQL (PostgreSQL) | NoSQL (DynamoDB, Cassandra) |
|--------|------------------|----------------------------|
| Schema | Fixed, migrations required | Flexible, schema-on-read |
| Consistency | Strong ACID | Tunable / eventual |
| Query Patterns | Joins, complex filters | Key-value, simple predicates |
| Throughput | Moderate | Very high with partitioning |
| Operational | Single region HA | Multi-region native |

### Kafka vs RabbitMQ for Processing Jobs

| Factor | Kafka | RabbitMQ |
|--------|-------|----------|
| Model | Distributed commit log | AMQP broker |
| Throughput | Millions msg/sec | Tens of thousands msg/sec |
| Ordering | Per-partition | Per-queue |
| Retry | Consumer-side / DLQ | Native retry / dead-letter |
| Ops | Cluster, ZooKeeper/KRaft | Single node or cluster |
| Use Case | High-volume event streams | Task queues, RPC |

---

## Best Practices

- **Presigned URLs:** Short expiry (15–60 minutes). Scope to specific bucket, key, and operation. Use distinct keys for upload vs download.
- **Multipart Uploads:** Minimum 100 MB threshold. Target 5–100 MB parts. Parallelize 4–8 parts concurrently. Abort incomplete uploads after a timeout.
- **Versioning:** Enable bucket versioning. Use `version_id` to recover from accidental overwrites or deletes.
- **Lifecycle Policies:** Transition to Infrequent Access after 30 days; Glacier after 90 days; expire after compliance period.
- **Checksum Verification:** Send `Content-MD5` or `x-amz-sdk-checksum-algorithm` headers. Verify on upload and periodically audit stored objects.

---

## Common Mistakes

- **Exposing public buckets:** Accidentally setting `ACL: public-read` or misconfiguring bucket policies.
- **Single-part large uploads:** Uploading a 10 GB file in one PUT leads to retry of the entire file on network blip. Use multipart.
- **Missing lifecycle rules:** Unbounded storage growth and cost runaway.
- **No virus scanning:** Accepting malicious payloads that later serve XSS or malware to downstream users.
- **Ignoring CDN headers:** Caching sensitive or user-specific data at edge due to missing `Cache-Control: private`.
- **Synchronous processing in the upload path:** Blocking the client while scanning or transcoding; use async queues instead.

---

## Code Examples

### Presigned URL Generation (boto3 / S3)

```python
import boto3
from botocore.exceptions import ClientError

s3_client = boto3.client("s3", region_name="us-east-1")

def generate_presigned_upload(bucket: str, key: str, expires_in: int = 900) -> str:
    try:
        return s3_client.generate_presigned_url(
            "put_object",
            Params={
                "Bucket": bucket,
                "Key": key,
                "ContentType": "application/octet-stream",
            },
            ExpiresIn=expires_in,
            HttpMethod="PUT",
        )
    except ClientError as e:
        raise RuntimeError(f"Failed to generate presigned URL: {e}")

def generate_presigned_download(bucket: str, key: str, expires_in: int = 900) -> str:
    try:
        return s3_client.generate_presigned_url(
            "get_object",
            Params={
                "Bucket": bucket,
                "Key": key,
                "ResponseContentDisposition": "attachment",
            },
            ExpiresIn=expires_in,
        )
    except ClientError as e:
        raise RuntimeError(f"Failed to generate presigned URL: {e}")
```

### Multipart Upload Initiation (boto3)

```python
def initiate_multipart_upload(bucket: str, key: str) -> dict:
    mpu = s3_client.create_multipart_upload(Bucket=bucket, Key=key)
    upload_id = mpu["UploadId"]
    part_size = 10 * 1024 * 1024  # 10 MB

    presigned_parts = []
    part_number = 1
    while True:
        url = s3_client.generate_presigned_url(
            "upload_part",
            Params={
                "Bucket": bucket,
                "Key": key,
                "UploadId": upload_id,
                "PartNumber": part_number,
            },
            ExpiresIn=3600,
        )
        presigned_parts.append({"PartNumber": part_number, "URL": url})
        part_number += 1
        # Client decides how many parts to use based on file size.
        # Break condition omitted for brevity.

    return {
        "upload_id": upload_id,
        "parts": presigned_parts,
    }

def complete_multipart_upload(bucket: str, key: str, upload_id: str, parts: list) -> str:
    response = s3_client.complete_multipart_upload(
        Bucket=bucket,
        Key=key,
        UploadId=upload_id,
        MultipartUpload={"Parts": parts},
    )
    return response["Location"]
```

### CDN Cache-Control Headers (Nginx)

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff2)$ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    expires 1y;
}

location ~* \.(html|json)$ {
    add_header Cache-Control "public, max-age=300, stale-while-revalidate=60";
    expires 5m;
}

location /api/ {
    add_header Cache-Control "private, no-store";
    expires 0;
}
```

### Checksum Verification (Python)

```python
import hashlib

def compute_sha256(file_path: str, chunk_size: int = 8192) -> str:
    h = hashlib.sha256()
    with open(file_path, "rb") as f:
        while chunk := f.read(chunk_size):
            h.update(chunk)
    return h.hexdigest()

def verify_checksum(file_path: str, expected_hex: str) -> bool:
    actual = compute_sha256(file_path)
    return actual == expected_hex
```

---

## References

- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Cloudflare R2 Documentation](https://developers.cloudflare.com/r2/)
- [Google Cloud Storage Documentation](https://cloud.google.com/storage/docs)
- [Dropbox Magic Pocket](https://dropbox.tech/infrastructure/magic-pocket-infrastructure)
- [AWS SDK for Python (boto3) S3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html)

---

## Further Reading

- [Designing Data-Intensive Applications — Martin Kleppmann](https://dataintensive.net/)
- [S3 DistMaster: Decentralized Object Storage](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Erasure Coding for Distributed Storage](https://www.usenix.org/system/files/conference/atc18/atc18-huang.pdf)
- [Cloudflare R2 — Zero Egress Object Storage](https://blog.cloudflare.com/r2-s3-compatibility/)

---

⬅️ [Previous: Search Engines](./search-engines.md) | ➡️ [Next: Notification Systems](./notification-systems.md)
