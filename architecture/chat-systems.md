# Chat Systems

Production-focused system design for real-time chat and messaging: 1:1, group chat, presence, and media delivery.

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

---

## Overview

A chat system moves messages from a sender to one or more recipients with low latency while preserving ordering, delivery guarantees, presence, and history. The same primitives apply to 1:1 messaging, group chat, customer support, and in-app messaging.

The core challenge is not storage — it is *real-time fanout to connected clients* at scale, where connection state lives on ephemeral edge nodes and messages must reach the right socket whether the recipient is online, offline, or on a flaky mobile network.

A modern chat backend is a stateful edge (long-lived connections) in front of a stateless fanout and storage layer. The edge is intentionally "dumb": it holds sockets, not logic. All business rules live behind it so the connection tier can scale horizontally and recover without data loss.

Related designs: [Payments](./payments.md) for exactly-once-style dedupe patterns, [Streaming](./streaming.md) for push delivery, and [Security prompts](../prompts/security.md) for auth and key management.

---

## Problem

Building a chat system exposes three hard problems:

1. **Bidirectional transport at scale.** Millions of idle-but-open TCP/WebSocket connections, each holding memory and a file descriptor. You cannot put this behind a stateless HTTP LB the way you do REST.
2. **Fanout.** A single group message may need to reach tens of thousands of members. Naive per-recipient writes and per-socket sends do not scale.
3. **Delivery correctness on unreliable networks.** Mobile clients drop connections, retry, and receive duplicates or out-of-order frames. The system must dedupe, reorder, and acknowledge without losing messages.

Secondary problems include presence (who is online), typing indicators, push for offline users, media upload/download, end-to-end encryption, and full-text search over history.

---

## Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-1 | Send/receive 1:1 and group messages in real time |
| FR-2 | Persist message history with pagination |
| FR-3 | Track presence (online/offline/last-seen) |
| FR-4 | Deliver push notifications to offline clients |
| FR-5 | Support media (image, video, file) upload/download |
| FR-6 | Typing indicators and read receipts |
| FR-7 | Message edit, delete, and soft-delete |
| FR-8 | Multi-device sync (same user on phone + desktop) |
| FR-9 | Search message history |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR-1 | p95 delivery latency < 200 ms for online recipients |
| NFR-2 | Support 10M+ concurrent connections |
| NFR-3 | At-least-once delivery with client-side dedupe |
| NFR-4 | 99.95%+ availability for the connection tier |
| NFR-5 | Horizontal scale with no single point of failure |
| NFR-6 | Backpressure under fanout storms |
| NFR-7 | End-to-end encryption optional, transport encryption mandatory |

---

## Architecture

### Components

- **WebSocket Gateway (edge):** Terminates TCP/WebSocket connections, authenticates on upgrade, multiplexes messages to/from the connected client. Stateless except for the socket. Often behind a `SO_REUSEPORT` load balancer.
- **Presence Service:** Tracks which gateway holds which user's connection(s). Backed by a fast KV store (Redis) with heartbeats. Answers "is user X online?" and "which node is X connected to?"
- **Message Store:** Append-only, time-ordered per conversation. Stores message ID, conversation ID, sender, timestamp, sequence number, payload (or media reference), and delivery state.
- **Fanout / Pub-Sub:** Fan a single inbound message out to all recipient gateways. Uses Redis pub/sub, NATS, Kafka, or a custom fanout tier. One publish, N subscribes.
- **Push Notification Service:** For offline recipients, sends APNs / FCM / Web Push to wake the device and prompt a reconnect/fetch.
- **Media Service:** Handles upload, thumbnail generation, virus scanning, and signed-URL delivery via object storage + CDN.

### Responsibilities

- Gateway: connection lifecycle, framing, per-socket send buffers, ack handling, local presence heartbeat.
- Presence: connection registry, TTL-based liveness, cross-node lookup.
- Message Store: durable write, read-replica reads, pagination cursor.
- Fanout: route a message to the gateway(s) currently holding each recipient.
- Push: offline delivery path with retry/backoff.
- Media: object lifecycle, transcoding, access control.

### Data Flow

1. Client opens WebSocket; gateway authenticates and registers presence (user → node mapping).
2. Sender publishes message to gateway.
3. Gateway assigns a server sequence number and writes to the Message Store.
4. Fanout publishes the message to the per-conversation channel.
5. Each recipient's gateway receives it and writes to the client socket.
6. Offline recipients get a push; on reconnect they fetch missed messages by cursor.

### Request Flow (sending a message)

```mermaid
flowchart LR
    A[Sender Client] -->|WS send| B[WS Gateway]
    B -->|write| C[Message Store]
    B -->|publish conversation:X| D[Fanout / Pub-Sub]
    D -->|sub| E[Gateway holding Recipient 1]
    D -->|sub| F[Gateway holding Recipient 2]
    D -->|sub| G[Push Service for offline]
    E -->|WS send| H[Recipient 1]
    F -->|WS send| I[Recipient 2]
    G -->|APNs/FCM| J[Recipient 3 offline]
```

### Sequence Diagram: send with fanout

```mermaid
sequenceDiagram
    participant S as Sender
    participant GW1 as Gateway A
    participant MS as Message Store
    participant F as Fanout (Pub/Sub)
    participant GW2 as Gateway B
    participant R as Recipient
    participant P as Push Svc

    S->>GW1: WS: send msg {conv, body, client_msg_id}
    GW1->>MS: append (assign seq_no, ts)
    MS-->>GW1: ack (msg_id, seq_no)
    GW1->>F: publish conv:X {msg_id, seq_no, payload}
    F->>GW2: deliver to subscribers
    GW2->>R: WS: message frame
    R-->>GW2: ack seq_no
    F->>P: recipient offline -> enqueue push
    P->>R: APNs/FCM on reconnect
    GW1-->>S: WS: ack {client_msg_id, msg_id, seq_no}
```

---

## Scaling

### Sharding by conversation

Shard the Message Store and fanout channels by `conversation_id` (hash or ranged). A conversation's messages and its pub/sub channel live on one shard. This keeps group fanout local to a shard and avoids global broadcasts.

- Hot group chats (100k members) become hot shards. Mitigate with read replicas and per-recipient fanout workers so one publish spawns bounded parallel sends.
- User-to-node presence can be sharded by `user_id`.

### Connection scaling

- Each gateway holds N connections (tens of thousands per process, capped by FDs and memory). Run many small gateway instances rather than a few huge ones for fast failover.
- Use `SO_REUSEPORT` so the kernel spreads accepted connections across processes.
- Separate the *accept* path from the *send* path; batch outbound frames per event loop tick to reduce syscalls.
- Offload TLS to a terminated layer (envoy/HAProxy) or use `SSL` session resumption to cut handshake cost on reconnect storms.
- Mobile reconnect storms after a cell-tower switch are a real load event; gate reconnection with jitter and capped concurrency.

---

## Failure Scenarios

| Scenario | Symptom | Handling |
|----------|---------|----------|
| Lost connection | Client socket closes mid-send | Client retries with same `client_msg_id`; server dedupes on write |
| Out-of-order messages | Frames arrive 2 before 1 | Client buffers and reorders by `seq_no`; gap detection triggers re-fetch |
| Duplicate delivery | Ack lost, server resends | `client_msg_id` / `msg_id` idempotency set on client and server |
| Gateway crash | Connections drop | Presence TTL expires; clients reconnect with exponential backoff; no messages lost (store is durable) |
| Fanout backlog | Slow consumer | Per-connection send buffer + backpressure; drop typing indicators, never drop messages |

---

## High Availability

- Gateways are stateless and horizontally redundant; lost instance = lost sockets only, not data.
- Message Store runs with replicas (primary + N read replicas; synchronous write to quorum where durability matters).
- Fanout tier runs as a cluster (Redis Cluster, NATS supercluster, Kafka with RF≥3).
- Presence uses Redis with replication; a missed heartbeat expires the entry rather than declaring a false online.
- Multi-AZ deployment; health checks drain traffic before termination.
- Client reconnect logic is part of the availability story — graceful degradation to push + fetch.

---

## Trade-offs

| Dimension | Polling | WebSockets | SSE |
|-----------|---------|------------|-----|
| Direction | Client → Server only | Bidirectional | Server → Client only |
| Latency | High (interval bound) | Low | Low |
| Overhead/req | High (headers) | Low after handshake | Low (text stream) |
| Proxy/firewall | Easy | Sometimes blocked | Usually OK |
| Use case | Legacy, simple | Chat, games | One-way feeds |

| Dimension | Monolith | Microservices |
|-----------|----------|---------------|
| Operability | Simple deploy | Many moving parts |
| Scaling | Scale whole app | Scale gateway/fanout independently |
| Blast radius | Large | Bounded per service |
| Best for | MVP, small team | 10M+ connections, many teams |

Chat systems almost always need the *connection tier* separated from the rest, even if the rest stays a monolith. The gateway is the one component that must scale on its own axis (connections), so it is the first thing to split out.

---

## Security

- **Transport security:** TLS 1.2+ on the WebSocket upgrade (`wss://`). Terminate at the edge; mTLS between internal services.
- **Auth on upgrade:** Validate the session token during the HTTP upgrade handshake. Reject anonymous upgrades. Refresh tokens over the open socket with strict expiry.
- **E2E encryption:** For true privacy, encrypt the payload client-side (Signal Protocol / double-ratchet). The server stores ciphertext only and cannot read content. This complicates server-side search and moderation — a deliberate trade-off.
- **Rate limiting:** Per-user and per-connection send limits at the gateway (token bucket). Separate limits for broadcast/group to stop spam storms.
- **Media safety:** Scan uploads, generate signed URLs with short TTLs, never serve media from a public bucket without authorization.
- **Authorization:** Verify the sender is a member of the conversation before appending/fanout.

See [Security prompts](../prompts/security.md) for threat modeling and key handling.

---

## Performance

- Keep the hot path allocation-free: reuse buffers, batch frames, avoid per-message GC churn.
- `p95` delivery is dominated by (a) store write latency and (b) fanout hop count. Make the store write local and the fanout a single publish.
- Use sendfile / zero-copy for media; keep text frames small.
- Coalesce typing indicators and presence pings; they are high-frequency, low-value.
- Measure from *socket write* not *publish* — the last hop is where latency hides.

---

## Caching

- **Recent messages:** LRU cache (Redis / in-memory) of the last N messages per conversation to serve the common "open chat" read without hitting the store.
- **Presence:** Redis with TTL heartbeats; cheap `GET` to answer "online?".
- **Conversation metadata:** Cache participant lists and settings; invalidate on membership change.
- **CDN cache** for media thumbnails (immutable, content-hashed keys).

---

## Databases

- **Message store:** Append-only, time-partitioned (by day/conv). Ordered by `(conversation_id, seq_no)`. Optimized for insert and range scan, not random update. Consider Cassandra / ScyllaDB / TimescaleDB for time-series semantics at scale.
- **Read replicas:** Serve history pagination and search off the primary to protect write throughput.
- **Secondary index:** `(user_id, ts)` for "all my conversations" and catch-up queries.
- **Soft delete / edit:** Store edit as a new row referencing the original; clients resolve the latest.

---

## Queues

- **Fanout queue:** Pub/sub channel per conversation. One publish fans out to all subscriber gateways.
- **Offline delivery queue:** When a recipient is offline, enqueue `(user_id, msg_id)`; the push service drains it with retry/backoff.
- **Dead-letter queue:** For messages that exhaust push retries; surface for ops review rather than drop silently.
- Choose broker by need: Redis pub/sub for low-latency in-memory fanout; Kafka/NATS for durable, replayable fanout at extreme scale.

---

## Storage

- **Media:** Object storage (S3/GCS/Blob) with lifecycle policies. Originals + transcoded variants + thumbnails.
- **Access:** Signed URLs (server mints a short-TTL URL; client downloads directly). Never expose bucket publicly.
- **Encryption:** Server-side encryption at rest; client-side encryption for E2E payloads.
- **Retention:** Tier old media to cold storage; expire thumbnails.

---

## Monitoring

| Signal | Why |
|--------|-----|
| Concurrent connections per gateway | Capacity planning |
| p95/p99 send-to-socket latency | User-visible performance |
| Fanout publish/consume lag | Detect backlog |
| Presence accuracy | False online/offline bugs |
| Message store write latency | Hot path health |
| Reconnect rate | Network/storm signal |
| Duplicate/dropped message counters | Correctness SLO |

Use RED (Rate, Errors, Duration) plus connection-specific metrics. Alert on fanout lag and gateway FD saturation first.

---

## Logging

- Log at the gateway: connect/disconnect (with reason), auth failures, rate-limit hits.
- Log at fanout: publish counts, slow consumers, dropped non-message frames.
- **Never log message payloads** in plaintext when E2E is enabled; log `msg_id`, `conv_id`, `seq_no`, latency.
- Correlation ID per message flows through gateway → store → fanout → recipient.
- Structured JSON logs; sample high-volume frames to control cost.

---

## Deployment

- Gateway as a horizontally scaled Deployment/ReplicaSet behind a `SO_REUSEPORT` LB.
- Sticky *nothing* — any gateway can serve any user after reconnect; presence lookup resolves the current node.
- Blue/green or rolling deploys with connection draining (wait for idle or force client reconnect with backoff).
- Separate namespaces/clusters for gateway vs stateful store vs fanout to scale and patch independently.
- Autoscale gateways on connection count; autoscale fanout workers on publish rate.

---

## Real Companies Using Similar Architectures

- **WhatsApp:** Erlang + FreeBSD, custom XMPP-like protocol, connection tier on Erlang VMs, heavy reliance on long-lived connections and efficient fanout; media via object storage.
- **Slack:** Initially monolithic (PHP), moved to a microservice edge with a WebSocket gateway (Flannel/Slack's "SLB"), Redis-backed presence, and a fanout service ("piranha"/"echobot" lineage) for channel messages.
- **Discord:** Elixir/Erlang gateway, massive fanout via a custom "Gateway" + "Rust" services, presence at scale, and a sharded guild model.
- **Telegram:** Distributed MTProto, end-to-end "Secret Chats" plus server-encrypted cloud chats, CDN for media, heavily cached history.

---

## Comparisons

### Polling vs WebSockets vs SSE
Covered in [Trade-offs](#trade-offs). Summary: WebSockets win for bidirectional chat; SSE for one-way; polling only for legacy.

### CDN vs Cache
- **CDN:** Geographically distributed, for immutable media/thumbnails at the edge. Best for large objects served to many users.
- **Cache (Redis/in-memory):** For hot, frequently read, small data (recent messages, presence). Lives close to compute, not the user.

### Object Storage vs Block Storage for media
- **Object storage:** Immutable blobs, HTTP access, lifecycle/versioning, infinite scale. Correct choice for chat media.
- **Block storage:** Mounted volumes, mutable blocks, for databases/stateful services — wrong tool for media distribution.

---

## Best Practices

- **Idempotent message IDs:** Client generates `client_msg_id`; server dedupes on it so retries never double-write.
- **Acknowledgements:** Client acks `seq_no`; server resends unacked messages on reconnect within a window.
- **Ordering via sequence numbers:** Monotonic per-conversation `seq_no` assigned by the store; client reorders and detects gaps.
- **Backpressure:** Per-connection send buffer with high/low watermarks; shed typing indicators before messages; apply `TCP_NOTSENT_LOWAT`.
- **Catch-up cursor:** Store last-seen `seq_no` per user; on reconnect, fetch `(last_seen, now]` efficiently.
- **Separate control vs data frames:** typing, presence, and messages on distinct frame types so you can drop low-value traffic under load.

---

## Common Mistakes

- Storing messages in a relational table with random updates instead of an append-only log (kills write throughput).
- Putting business logic in the gateway (makes it stateful and hard to scale/fail over).
- No idempotency → duplicate messages on retry.
- Relying on TCP order across reconnects (ordering is per-conversation logical, not per-socket).
- Broadcasting to all gateways instead of publishing to a per-conversation channel (O(nodes) instead of O(recipients)).
- Logging message contents (privacy/ compliance violation).
- No backpressure → OOM when one slow client blocks the event loop.
- Forgetting offline users → messages "lost" because there was no push + catch-up path.

---

## Code Examples

### WebSocket gateway connection handling

```go
package gateway

import (
	"net/http"
	"sync"

	"github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
	ReadBufferSize:  4096,
	WriteBufferSize: 4096,
	CheckOrigin:     func(r *http.Request) bool { return true },
}

type Client struct {
	conn *websocket.Conn
	userID string
	send  chan []byte
	mu    sync.Mutex
}

func (c *Client) readLoop(presence *Presence, fanout *Fanout) {
	defer c.conn.Close()
	for {
		_, data, err := c.conn.ReadMessage()
		if err != nil {
			presence.Offline(c.userID)
			return
		}
		// auth already validated on upgrade; verify membership here
		if err := fanout.Publish(c.userID, data); err != nil {
			// handle publish failure: nack to client
		}
	}
}

func (c *Client) writeLoop() {
	for msg := range c.send {
		if err := c.conn.WriteMessage(websocket.TextMessage, msg); err != nil {
			return
		}
	}
}

func Upgrade(w http.ResponseWriter, r *http.Request, presence *Presence) {
	token := r.URL.Query().Get("token")
	userID, ok := validateToken(token) // auth on upgrade
	if !ok {
		http.Error(w, "unauthorized", http.StatusUnauthorized)
		return
	}
	conn, err := upgrader.Upgrade(w, r, nil)
	if err != nil {
		return
	}
	client := &Client{conn: conn, userID: userID, send: make(chan []byte, 256)}
	presence.Online(userID, client)
	go client.readLoop(presence, fanout)
	go client.writeLoop()
}
```

### Message fanout with a pub/sub (Redis)

```go
package fanout

import (
	"context"
	"encoding/json"
	"fmt"

	"github.com/redis/go-redis/v9"
)

type Fanout struct {
	rdb *redis.Client
}

// Publish sends a message to all gateways subscribed to the conversation channel.
func (f *Fanout) Publish(ctx context.Context, convID string, msg []byte) error {
	channel := fmt.Sprintf("conv:%s", convID)
	return f.rdb.Publish(ctx, channel, msg).Err()
}

// Subscribe registers a gateway to receive messages for a conversation.
func (f *Fanout) Subscribe(ctx context.Context, convID string, deliver func([]byte)) error {
	channel := fmt.Sprintf("conv:%s", convID)
	sub := f.rdb.Subscribe(ctx, channel)
	ch := sub.Channel()
	go func() {
		for m := range ch {
			deliver([]byte(m.Payload))
		}
	}()
	return nil
}

type Frame struct {
	MsgID   string `json:"msg_id"`
	ConvID  string `json:"conv_id"`
	SeqNo   int64  `json:"seq_no"`
	Payload []byte `json:"payload"`
}

func encode(f Frame) ([]byte, error) { return json.Marshal(f) }
```

### Idempotent message dedupe

```go
package dedupe

import (
	"context"
	"time"

	"github.com/redis/go-redis/v9"
)

// Deduper ensures a client_msg_id is processed exactly once within the window.
type Deduper struct {
	rdb    *redis.Client
	window time.Duration
}

func (d *Deduper) Seen(ctx context.Context, clientMsgID string) (bool, error) {
	key := "dedupe:" + clientMsgID
	// SET NX EX: set only if absent; short TTL bounds memory.
	ok, err := d.rdb.SetNX(ctx, key, 1, d.window).Result()
	if err != nil {
		return false, err
	}
	// ok == true  -> first time (not seen before)
	// ok == false -> duplicate
	return !ok, nil
}

// Usage in the write path:
// if dup, _ := dedup.Seen(ctx, frame.ClientMsgID); dup {
//     return ErrDuplicate // ack already-delivered msg_id to client
// }
// write to store, assign seq_no, fanout
```

---

## References

- [RFC 6455 — The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [XMPP — Extensible Messaging and Presence Protocol (RFC 6120)](https://datatracker.ietf.org/doc/html/rfc6120)
- [Matrix Specification](https://spec.matrix.org/)
- [Signal Protocol / Double Ratchet](https://signal.org/docs/)
- [Server-Sent Events (HTML Living Standard)](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [Redis Pub/Sub](https://redis.io/docs/manual/pubsub/)
- [NATS](https://nats.io/)
- [APNs / FCM / Web Push documentation](https://developer.mozilla.org/en-US/docs/Web/API/Push_API)

---

## Further Reading

- [Payments](./payments.md) — dedupe and idempotency patterns reused here
- [Streaming](./streaming.md) — push delivery and backpressure
- [Security prompts](../prompts/security.md) — auth, key management, threat modeling
- "Designing Data-Intensive Applications" (Kleppmann) — log-structured storage, replication
- Discord engineering blog — Elixir gateway and large fanout
- Slack engineering blog — real-time messaging infrastructure

---

⬅️ [Previous: Payments](./payments.md) | ➡️ [Next: AI Systems](./ai-systems.md)
