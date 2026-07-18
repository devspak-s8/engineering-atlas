# Architecture Prompt

> A reusable prompt for system-design reviews, trade-off analysis, and diagram generation.

## Table of Contents
- [Purpose](#purpose)
- [When to Use It](#when-to-use-it)
- [When NOT to Use It](#when-not-to-use-it)
- [Expected Output](#expected-output)
- [Example Inputs](#example-inputs)
- [Prompt](#prompt)
- [Improved Prompt](#improved-prompt)
- [Expert Prompt](#expert-prompt)
- [Tips](#tips)
- [Prompt Engineering Notes](#prompt-engineering-notes)
- [Prompt Customization](#prompt-customization)
- [Common Mistakes](#common-mistakes)
- [Examples](#examples)
- [References](#references)

## Purpose

Design or review a system architecture with explicit requirements, components, data flow, failure modes, and trade-offs. Produces Mermaid diagrams and honest comparisons (e.g., REST vs gRPC, Kafka vs RabbitMQ).

## When to Use It

- Designing a new service or subsystem.
- Pre-mortem / architecture review for an existing system.
- Comparing two technologies for a decision record (ADR).
- Interview preparation for system-design rounds.

## When NOT to Use It

- For a tiny internal script — over-engineering.
- When constraints are unknown — gather requirements first.
- As a substitute for a real ADR with stakeholders — use it to *draft*, then discuss.

## Expected Output

- Functional & non-functional requirements.
- Component diagram (Mermaid).
- Data flow & request flow.
- Scaling & failure scenarios.
- Trade-off table for key decisions.
- Open questions / risks.

## Example Inputs

- "Design a URL shortener that handles 100M redirects/day."
- "Review our microservices split for cohesion."
- "Kafka or RabbitMQ for order events?"

## Prompt

```
Design a chat app architecture.
```

## Improved Prompt

```
You are a principal architect. Design a system for <problem> with these
requirements: <NFRs>. Include components, data flow, a Mermaid diagram, scaling
approach, and a trade-off table for the 3 biggest decisions. Note failure modes.

<requirements>
```

## Expert Prompt

```
SYSTEM: You are a principal architect who has designed systems handling
billions of requests/day. You optimize for operability and clear ownership.
You state trade-offs explicitly and never claim a design is "best" without
context.

INPUT: A problem statement + explicit constraints (scale, latency budget,
consistency needs, team size, compliance).

DELIVERABLES:
1. REQUIREMENTS
   - Functional: what the system must do
   - Non-functional: throughput, p99 latency, availability target (e.g. 99.95%),
     consistency model, compliance
2. COMPONENTS: Each with one-line responsibility. Draw a Mermaid component
   diagram showing boundaries and sync/async links.
3. DATA FLOW: A Mermaid sequence diagram for the primary write and primary read.
4. STATE & STORAGE: Where state lives, why that store, replication strategy.
5. SCALING: The bottleneck at 10x and how the design absorbs it (sharding,
   partitioning, caching tiers).
6. FAILURE MODES: Top 3 failure scenarios, their blast radius, and the
   mitigation (timeout, retry, circuit breaker, bulkhead).
7. TRADE-OFF TABLE: For each major decision, the option chosen, the rejected
   alternative, and the cost accepted.
   Example rows: REST vs gRPC, SQL vs NoSQL, sync vs async, monolith vs
   microservice.
8. RISKS & OPEN QUESTIONS: What you'd validate with a spike before committing.

CONSTRAINTS:
- Every component must have a clear owner and a failure mode.
- No technology without a justified reason tied to a requirement.
- If a requirement is missing, list it as an open question — don't assume.
```

## Tips

- Always state the **availability target** — it drives every redundancy decision.
- Require a **trade-off table**; architecture is the art of accepted costs.
- Ask for **failure modes** — happy-path designs fail in production.

## Prompt Engineering Notes

- "Never claim best without context" kills the model's tendency to crown a winner.
- Forcing ownership + failure mode per component produces operable designs.
- Open-questions output prevents silent wrong assumptions.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Scale | Triggers sharding/caching tiers |
| Consistency need | Drives SQL vs NoSQL, sync vs async |
| Team size | Influences monolith vs microservice |

## Common Mistakes

- Designing without NFRs → under/over-built.
- Skipping failure modes → fragile systems.
- Choosing tech by hype, not requirement.

## Examples

Trade-off row:
| Decision | Chosen | Rejected | Cost accepted |
| --- | --- | --- | --- |
| Transport | gRPC | REST | Less browser-native, needs gateway |

## References

- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [ByteByteGo System Design](https://bytebytego.com/)
- [Building Microservices — Sam Newman](https://samnewman.io/books/building-microservices/)
- [Architecture deep-dives](../architecture/README.md)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Documentation](./documentation.md)
