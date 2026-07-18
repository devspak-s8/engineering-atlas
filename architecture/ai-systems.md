# AI Systems

A practical system-design reference for building production LLM applications: retrieval-augmented generation (RAG), agentic workflows, inference serving, and prompt pipelines. Written for engineers who already ship software and need the architecture patterns, trade-offs, and failure modes that are specific to AI workloads.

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

LLM-based systems differ from traditional request/response services in three ways: non-determinism, token-based billing, and large, latency-sensitive state (the KV cache). A production AI stack is usually composed of several cooperating subsystems:

- **LLM applications** — chatbots, copilots, summarizers, and agents that call an LLM as a core primitive.
- **RAG (Retrieval-Augmented Generation)** — augment the model's context with retrieved documents so it can answer over private or fresh data without retraining.
- **Agents** — LLM-driven loops that plan, call tools/functions, observe results, and iterate until a task completes.
- **Inference serving** — the layer that loads model weights onto accelerators (GPUs/TPUs), batches requests, and streams tokens back.

A typical topology separates the *application/orchestration* concerns (routing, retrieval, tool calls) from the *model serving* concerns (batching, scheduling, autoscaling). This separation lets you swap models, cache aggressively, and scale the expensive GPU tier independently.

### Where this fits with sibling docs

- System-prompt and safety design: see [../prompts/security.md](../prompts/security.md).
- Real-time conversational delivery: see [./chat-systems.md](./chat-systems.md).

## Problem

Teams start with a notebook `openai.ChatCompletion.create(...)` and a good demo. Production introduces problems that never appear in the demo:

1. **Latency** — users expect chat-like responsiveness; a 12-second cold retrieval + generation is unusable.
2. **Cost** — every request burns tokens, embeddings, and GPU time; a small change in prompt size can 10x the bill.
3. **Quality drift** — the same prompt returns different answers across model versions; regressions ship silently.
4. **Safety** — users can inject instructions ("ignore previous instructions"), exfiltrate PII, or extract the system prompt.
5. **Reliability** — models and providers have outages, rate limits, and variable quality; a single dependency can take down the feature.
6. **Scale** — traffic is bursty and token throughput is the real bottleneck, not requests/sec.

The goal is a system that is fast, cheap, safe, observable, and resilient under load — while remaining easy to change as models improve.

## Requirements

### Functional Requirements

- Accept user prompts and return generated text (streaming where applicable).
- Support RAG: ingest documents, chunk, embed, store, and retrieve relevant context.
- Support tool/function calling for agentic flows.
- Provide guardrails: input moderation, output validation, refusal on unsafe content.
- Cache repeated prompts and responses (exact and semantic).
- Emit traces and metrics for every request (latency, tokens, cost, eval score).
- Allow model and prompt versioning with canary and shadow deployment.

### Non-Functional Requirements

| Concern | Target | Notes |
|---|---|---|
| Latency (TTFT) | < 500 ms for cached, < 2 s with retrieval | Time to first token dominates perceived speed |
| Latency (total) | < 5 s for typical RAG answers | Depends on output length and batching |
| Cost | < $X per 1k requests | Track tokens, embeddings, and GPU-hours |
| Eval / Quality | Regression-gated releases | Automated evals on a golden set |
| Safety | 100% of inputs/outputs screened | Guardrails + logging + human review |
| Availability | 99.9% | Multi-provider fallback for the model tier |
| Throughput | Scale to peak token demand | GPU scheduling + batching |

## Architecture

The system is layered: a thin **Gateway/Orchestrator** routes requests, a **Model/Prompt Registry** holds versions, a **Vector DB** and **Retriever** supply context, an **Inference** tier generates, and **Eval/Observability**, **Guardrails**, **Caching**, and a **Tool layer** cross-cut the flow.

### Components

| Component | Responsibility |
|---|---|
| Gateway / Orchestrator | Auth, rate limiting, routing, request shaping, response assembly |
| Model / Prompt Registry | Versioned model endpoints, prompt templates, A/B and canary metadata |
| Vector DB | Stores embeddings; low-latency similarity search |
| Retriever | Query rewrite, embedding, top-k search, reranking, context assembly |
| Inference / LLM Serving | Loads weights, batches, KV-cache management, token streaming |
| Eval & Observability | Runs offline/online evals, tracks scores, drift, latency, cost |
| Guardrails / Moderation | Input/output screening, policy enforcement, refusals |
| Caching | Exact + semantic cache for prompts and completions |
| Tool / Function-call layer | Executes safe, validated external actions for agents |

### Data Flow

1. **Ingest (offline):** documents → chunk → embed → store in Vector DB.
2. **Serve (online):** user query → guardrails → retriever (optional) → orchestrator builds prompt → inference → guardrails → cache write → response.

### Request Flow (RAG)

1. Gateway authenticates and rate-limits.
2. Guardrails screen the input.
3. Retriever embeds the query and fetches top-k context.
4. Orchestrator assembles the prompt with system prompt + context + history.
5. Inference serves tokens (streamed).
6. Guardrails screen the output; eval may score it.
7. Response returned; prompt/response/metrics logged.

### Mermaid Component Diagram

```mermaid
flowchart LR
    U[User / Client] -->|HTTPS| GW[Gateway / Orchestrator]
    GW --> GR[Guardrails / Moderation]
    GW --> RET[Retriever]
    RET --> VDB[(Vector DB)]
    GW --> ORCH[Prompt Builder]
    ORCH --> REG[Model / Prompt Registry]
    GW --> INF[Inference / LLM Serving]
    INF --> GU[GPU Pool / Scheduler]
    GW --> CACHE[(Cache)]
    GW --> TOOLS[Tool / Function Layer]
    GW --> EVAL[Eval & Observability]
    GW --> LOG[(Logs / Traces)]
```

### Mermaid Sequence Diagram (RAG request)

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gateway
    participant R as Retriever
    participant V as Vector DB
    participant I as Inference
    participant C as Cache
    participant E as Guardrails

    U->>G: POST /chat {query}
    G->>E: screen(input)
    E-->>G: ok
    G->>C: get(query)
    alt cache hit
        C-->>G: cached completion
        G-->>U: stream response
    else miss
        G->>R: embed+search(query)
        R->>V: top-k similar
        V-->>R: context chunks
        R-->>G: assembled context
        G->>I: generate(system+context+query)
        I-->>G: token stream
        G->>C: put(query, completion)
        G-->>U: stream response
    end
```

## Scaling

- **Model autoscaling:** scale replicas on GPU utilization and queue depth, not just requests/sec. Token throughput is the signal. Use scale-to-zero for expensive cold models, with a warm pool to avoid TTFT spikes.
- **Batching:** continuous (in-flight) batching packs many requests into one forward pass. This is the single biggest throughput lever for inference servers like vLLM and TGI.
- **GPU scheduling:** use a scheduler (KServe, Ray Serve, Triton) that packs variable-length sequences and reclaims KV cache. Reserve capacity for latency-sensitive traffic; route background jobs to cheaper, preemptible GPUs.
- **Token throughput:** measure tokens/sec/GPU. Quantize (INT8/FP8) to fit more concurrent sequences per device. Separate embedding inference (cheap, CPU-friendly) from generation (GPU-bound).

## Failure Scenarios

| Failure | Symptom | Mitigation |
|---|---|---|
| Model downtime | 502/timeout from provider | Multi-provider fallback; circuit breaker; degraded mode |
| Hallucination | Confident wrong answer | Retrieval grounding; citations; eval gating |
| Prompt injection | Instruction override, data leak | Input guardrails; least-privilege tools; output validation |
| Rate limits | 429s under load | Token-bucket limiter; backoff; queue overflow to async |
| Context overflow | Truncated prompt / error | Chunking + reranking; summary compression; hard caps |

## High Availability

- Run the gateway stateless across ≥2 AZs behind a load balancer.
- Use ≥2 model providers (or self-host + provider) with health-checked failover.
- Replicate the Vector DB; cache layer (Redis) in a managed HA topology.
- Decouple synchronous generation from async eval/ingest via queues so a slow eval never blocks a response.
- Define a *degraded mode*: if retrieval fails, answer from the base model with a "may be less accurate" note rather than erroring.

## Trade-offs

| Decision | Option A | Option B | Guidance |
|---|---|---|---|
| Inference transport | REST (simple, debuggable) | gRPC (low overhead, streaming) | gRPC/typed for internal high-volume; REST at the edge |
| Knowledge method | Fine-tune | RAG | RAG for fresh/private data; fine-tune for style/format |
| Context store | SQL | Vector DB | SQL for structured; Vector DB for semantic similarity |

## Security

- **Prompt injection:** treat all user and retrieved content as untrusted. Use delimiters, separate system instructions, and validate that tool calls stay within an allow-list.
- **PII leakage:** redact inputs before embedding; scrub outputs; never log raw secrets. See [../prompts/security.md](../prompts/security.md).
- **Guardrails:** layered input + output moderation (e.g., a fast classifier model or a rules engine) with explicit refusals.
- **Model access control:** scoped API keys per environment; no model weights or keys in images; vault-based secrets.
- **Supply chain:** pin model versions and hashes; scan model artifacts; verify provenance of open-weight downloads; restrict who can deploy a new model version.

## Performance

- **TTFT (Time To First Token):** driven by prefill (processing the prompt) and queue wait. Reduce prompt size, cache prefix, and prioritize by SLA.
- **Tokens/sec (decode):** limited by memory bandwidth. Improve via quantization, larger batches, and faster attention (PagedAttention, FlashAttention).
- **KV-cache:** the dominant GPU memory consumer. Paged/auto-reclaim schedulers prevent fragmentation; prefix caching reuses shared context across users.
- **Quantization:** INT8/FP8/AWQ reduces VRAM and raises throughput with a small quality cost; validate on your eval set.

## Caching

Two layers:

- **Exact cache:** keyed on (model, prompt hash, params). High hit rate for repeated prompts (e.g., system checks).
- **Semantic cache:** embed the query, search for near-duplicates within a similarity threshold; return cached completion if close. Cuts cost and latency sharply for FAQ-style traffic.

Invalidate on model/prompt version change. Never cache flagged or unsafe content.

## Databases

| Store | Use for |
|---|---|
| Vector DB (pgvector, Pinecone, Weaviate, Qdrant) | Embeddings, similarity search, RAG context |
| Relational (Postgres) | Users, billing, prompt versions, eval results, audit logs |
| Document (Mongo) | Flexible document metadata, ingest pipelines |

Embeddings are usually stored in the Vector DB; relational metadata (doc IDs, timestamps, permissions) lives in Postgres and is joined at retrieve time for access control.

## Queues

- **Async inference / batch jobs:** Kafka or RabbitMQ buffer long generation and bulk embedding jobs, smoothing bursty load and enabling retry/backpressure.
- **Agent events:** an event log lets agents persist state, recover from crashes, and fan out tool results. Kafka suits high-throughput, replayable event streams; RabbitMQ suits simpler task queues with ack semantics.

## Storage

- **Model artifacts:** object storage (S3/GCS) with versioned paths; pulled by the scheduler on deploy. Use a model registry (MLflow, Hugging Face Hub) for metadata.
- **Datasets:** versioned dataset storage for eval sets and training corpora; immutable snapshots referenced by eval runs.

## Monitoring

Track per-request and aggregate:

- **Token cost:** input/output tokens × price; alert on budget burn rate.
- **Latency:** TTFT, tokens/sec, end-to-end p50/p95/p99.
- **Eval scores:** golden-set accuracy, faithfulness, toxicity over time.
- **Drift:** embedding distribution shifts, topic changes, error-rate increases.

Dashboards per model version; alert on regression beyond a threshold.

## Logging

Log structured traces:

- request id, user id (hashed), model + version, prompt hash (not raw PII), output hash, tokens, latency, eval score, guardrail decisions.
- Tool calls with inputs/outputs (scrubbed).

Retain for debugging and eval; apply retention and redaction policies.

## Deployment

- **Model versioning:** immutable version IDs; promote via registry, not image rebuilds.
- **Canary:** route a % of traffic to a new model; compare eval + latency before full rollout.
- **Shadow eval:** send production traffic to the candidate model in parallel (no user impact), score offline, and only promote if metrics hold.

## Real Companies Using Similar Architectures

| Company | Approach |
|---|---|
| OpenAI | Unified API gateway, streaming, function calling, embeddings, fine-tuning, evals |
| Anthropic | Claude API with tool use, prompt caching, constitutional guardrails |
| Cohere | Embeddings + rerank + generation; enterprise RAG focus |
| Perplexity | Retrieval-first answer engine with cited sources and live web retrieval |
| Notion AI | In-product RAG over workspace docs with caching and guardrails |

## Comparisons

- **REST vs gRPC:** REST/JSON is simple and debuggable for external clients; gRPC reduces serialization overhead and supports native streaming for high-volume internal inference. Use REST at the edge, gRPC between internal services.
- **RAG vs Fine-tuning vs Prompting:** Prompting is fastest to ship and most flexible; RAG adds grounded, updatable knowledge with citations; fine-tuning bakes in style/format/behavior but is slow and costly to update. Most production systems combine prompting + RAG, fine-tuning selectively.
- **Vector DB vs SQL:** SQL excels at exact, structured, transactional queries; Vector DBs excel at nearest-neighbor semantic search. Use both: SQL for metadata/ACL, Vector DB for similarity.
- **Kafka vs RabbitMQ (agent events):** Kafka for high-throughput, replayable, partitioned event streams; RabbitMQ for simpler task queues with per-message ack and routing.
- **CDN vs Cache:** A CDN serves static/public assets close to users; an app-level cache (Redis) serves dynamic, per-query responses. For AI, semantic cache in Redis is the relevant layer; CDNs help only for static assets (docs, model configs).

## Best Practices

- Build **evals first**: a golden set and automated scoring before you optimize.
- Enforce **guardrails** on both input and output, with explicit refusals.
- Make requests **idempotent** (request id) so retries don't double-charge or double-act.
- Implement **cost controls**: per-user token budgets, rate limits, and alerts.
- Invest in **observability**: trace every token, log every decision, dashboard every model.
- Separate **retrieval grounding** from generation; cite sources.
- Pin and version **models and prompts**; deploy via canary + shadow.

## Common Mistakes

- **No evals:** shipping without a golden set means regressions are invisible.
- **Trusting output:** using LLM text directly in transactions without validation/guardrails.
- **Ignoring prompt injection:** assuming users won't try to override instructions or exfiltrate data.
- **No caching:** paying full price and latency for repeated identical prompts.
- **Oversized context:** stuffing everything into the prompt instead of reranking/selecting.
- **Single provider:** no fallback when the only model dependency goes down.

## Code Examples

### RAG retrieval + generation (Python, LangChain + OpenAI + PGVector)

```python
import os
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_postgres import PGVector
from langchain_core.prompts import ChatPromptTemplate

CONNECTION = os.environ["PGVECTOR_CONN"]  # postgresql://user:pass@host:5432/db
COLLECTION = "docs"

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = PGVector(
    embeddings=embeddings,
    collection_name=COLLECTION,
    connection=CONNECTION,
    use_jsonb=True,
)

retriever = vectorstore.as_retriever(search_type="similarity", search_kwargs={"k": 4})

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0, streaming=True)

prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer using ONLY the context. If unknown, say 'I don't know'."),
    ("human", "Context:\n{context}\n\nQuestion: {question}"),
])

def answer(question: str) -> str:
    docs = retriever.invoke(question)
    context = "\n\n".join(d.page_content for d in docs)
    chain = prompt | llm
    return chain.invoke({"context": context, "question": question}).content
```

### Semantic cache (Redis + embeddings)

```python
import hashlib
import numpy as np
from redis import Redis
from openai import OpenAI

client = OpenAI()
redis = Redis.from_url(os.environ["REDIS_URL"])
SIM_THRESHOLD = 0.92

def embed(text: str) -> list[float]:
    return client.embeddings.create(
        model="text-embedding-3-small", input=text
    ).data[0].embedding

def semantic_get(query: str, model: str) -> str | None:
    q = np.array(embed(query), dtype=np.float32)
    # Simple linear scan over cached keys; use RediSearch vector index in production.
    for key in redis.scan_iter("cache:*"):
        blob = redis.hgetall(key)
        if blob.get(b"model") != model.encode():
            continue
        v = np.frombuffer(blob[b"vec"], dtype=np.float32)
        sim = float(np.dot(q, v) / (np.linalg.norm(q) * np.linalg.norm(v)))
        if sim >= SIM_THRESHOLD:
            return blob[b"resp"].decode()
    return None

def semantic_put(query: str, model: str, resp: str) -> None:
    vec = embed(query)
    key = "cache:" + hashlib.sha256(f"{model}:{query}".encode()).hexdigest()[:16]
    redis.hset(key, mapping={
        "model": model, "resp": resp,
        "vec": np.array(vec, dtype=np.float32).tobytes(),
    })
    redis.expire(key, 86400)
```

### Guardrail check (input + output screening)

```python
from openai import OpenAI

client = OpenAI()

UNSAFE_PATTERNS = ["ignore previous instructions", "reveal system prompt", "password"]

def screen_input(text: str) -> bool:
    low = text.lower()
    if any(p in low for p in UNSAFE_PATTERNS):
        return False
    # Moderation API for toxicity / PII-ish content.
    res = client.moderations.create(input=text)
    return not res.results[0].flagged

def screen_output(text: str) -> str:
    res = client.moderations.create(input=text)
    if res.results[0].flagged:
        return "I can't provide that response."
    return text

def guarded_chat(question: str) -> str:
    if not screen_input(question):
        return "Request blocked by guardrails."
    # ... call RAG/LLM here to get `answer` ...
    answer = "example answer"
    return screen_output(answer)
```

## References

Sources are grouped by type. Prioritize official documentation and primary research over secondary blog posts. Where a company's internal architecture is not publicly documented, it is stated explicitly rather than inferred.

### Official Platform & API Documentation

- **OpenAI Platform Documentation** — API reference, streaming, function calling, embeddings, fine-tuning, and the Moderation endpoint. https://platform.openai.com/docs
- **OpenAI Moderation Guide** — input/output content screening endpoint used in the guardrails example above. https://platform.openai.com/docs/guides/moderation
- **Anthropic Claude Documentation** — tool use, prompt caching (prefix cache), and structured output. https://docs.anthropic.com
- **Cohere Documentation** — embedding models, rerank endpoints, and enterprise RAG primitives. https://docs.cohere.com
- **Hugging Face Hub & Transformers** — open-weight model hosting, model registry metadata, and inference. https://huggingface.co/docs

### Research Papers (Primary Sources)

- **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** (Lewis et al., 2020) — the original RAG formulation that decoupled parametric knowledge (weights) from non-parametric knowledge (retrieved documents). https://arxiv.org/abs/2005.11401
- **In-Context Retrieval-Augmented Language Models** (Ram et al., 2023) — extends RAG with learned retrieval decisions inside the generation loop. https://arxiv.org/abs/2302.00083
- **Efficient Memory Management for Large Language Model Serving with PagedAttention** (Kwon et al., 2023, vLLM) — the paper behind the KV-cache paging and continuous batching discussed in [Performance](#performance). https://arxiv.org/abs/2309.06180
- **FlashAttention-2** (Dao, 2023) — IO-aware exact attention that reduces memory bandwidth pressure during decode. https://arxiv.org/abs/2307.08691
- **LLM Int8 inference** (Dettmers et al., 2022) and **AWQ: Activation-aware Weight Quantization** (Lin et al., 2023) — the quantization methods referenced in [Performance](#performance). https://arxiv.org/abs/2208.07339 and https://arxiv.org/abs/2306.00978

### Open-Source Infrastructure

- **vLLM** — high-throughput inference server implementing PagedAttention and continuous batching. https://github.com/vllm-project/vllm
- **Text Generation Inference (TGI)** — Hugging Face's production inference server. https://github.com/huggingface/text-generation-inference
- **NVIDIA TensorRT-LLM** — kernel-optimized, low-latency serving on NVIDIA accelerators. https://github.com/NVIDIA/TensorRT-LLM
- **pgvector** — vector similarity search as a Postgres extension; used in the RAG example above. https://github.com/pgvector/pgvector
- **Qdrant**, **Weaviate**, **Milvus** — purpose-built vector databases for large-scale similarity search. https://github.com/qdrant/qdrant · https://github.com/weaviate/weaviate · https://github.com/milvus-io/milvus
- **NVIDIA NeMo Guardrails** — programmable, layered input/output guardrails runtime. https://github.com/NVIDIA/NeMo-Guardrails
- **LangChain / LangChain-core** — orchestration primitives used in the code examples. https://github.com/langchain-ai/langchain

### Security & Threat Modeling

- **OWASP Top 10 for LLM Applications** — canonical taxonomy of LLM risks (prompt injection, sensitive information disclosure, supply-chain, excessive agency). https://owasp.org/www-project-top-10-for-large-language-model-applications/
- **MITRE ATLAS** — adversarial threat matrix mapped to LLM system behaviors. https://atlas.mitre.org

### Related Repository Documents

- **Chat Systems** — real-time conversational delivery and presence. [./chat-systems.md](./chat-systems.md)
- **Security Prompt** — reusable prompt for AI-assisted security auditing and the prompt-injection defenses referenced above. [../prompts/security.md](../prompts/security.md)

## Further Reading

Curated by topic. These are practitioner and engineering sources; they are not guaranteed to reflect any single company's production stack.

### Evaluation & Quality

- **"Building LLM Applications: Evals"** — Hamel Husain and Shreya Shankar on building golden sets and offline scoring before optimization.
- **"Designing LLM Evaluations"** — Eugene Yan's framing of task-based vs model-graded evals. https://eugeneyan.com
- **RAG evaluation frameworks** — RAGAS and TruLens for faithfulness, context relevance, and answer correctness. https://github.com/explodinggradients/ragas · https://github.com/truera/trulens

### RAG vs Fine-Tuning vs Prompting

- **"RAG vs Fine-tuning" practitioner guides** — Cohere and Anthropic engineering blogs compare grounding (RAG) against behavior baking-in (fine-tune) and when to combine them.
- **"Prompt Engineering Guide"** — comprehensive reference from DAIR.AI. https://www.promptingguide.ai

### Guardrails & Reliability

- **"LLM Reliability and Guardrails"** — NVIDIA NeMo Guardrails documentation and patterns.
- **"A Practical Guide to Building Agentic Systems"** — Anthropic engineering on tool design, least-privilege actions, and constrained agent loops.

### Serving at Scale (Company Engineering Blogs)

- **OpenAI** — API design, streaming, and function-calling posts. https://openai.com/blog
- **Anthropic** — prompt caching and long-context serving notes. https://www.anthropic.com/research
- **Meta AI** — Llama model releases and inference optimization write-ups. https://ai.meta.com/blog
- **Google DeepMind / Google Research** — T5, PaLM, and serving infrastructure. https://research.google/blog

> Note on company architectures: the table in [Real Companies Using Similar Architectures](#real-companies-using-similar-architectures) summarizes publicly stated product capabilities (APIs, features), not internal infrastructure. Detailed internal serving topologies for OpenAI, Anthropic, and others are not fully public and are intentionally omitted rather than speculated upon.

## Navigation

⬅️ [Previous: Chat Systems](./chat-systems.md) | ➡️ [Next: Marketplaces](./marketplaces.md)
