# Database Design Prompt

> A reusable prompt for schema design, indexing strategy, and query optimization.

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

Design relational or NoSQL schemas, choose primary/foreign keys, define indexes, and spot query-performance problems (N+1, missing indexes, hot rows).

## When to Use It

- Greenfield schema design from a domain description.
- Reviewing a slow query or missing index.
- Choosing SQL vs NoSQL for a workload.
- Planning a migration from a monolith schema to service-owned tables.

## When NOT to Use It

- When you need a physical DBA tuning expert for a specific engine version — validate with `EXPLAIN`.
- For analytical/warehouse modeling (use dimensional modeling prompts instead).

## Expected Output

- Entity-relationship description
- Table/collection definitions (columns, types, constraints, keys)
- Index recommendations with rationale
- Query patterns mapped to indexes
- Normalization vs denormalization rationale
- Migration notes

## Example Inputs

- "Design a schema for a multi-tenant SaaS billing system."
- "Why is this JOIN slow?" with the query + `EXPLAIN`.
- "Should this be a document store or relational?"

## Prompt

```
Design a database for a shop.
```

## Improved Prompt

```
You are a staff database engineer. Design a PostgreSQL schema for <domain>.
Include tables, columns with types, primary/foreign keys, indexes for the
listed query patterns, and a note on normalization. Output CREATE TABLE
statements.

<requirements + query patterns>
```

## Expert Prompt

```
SYSTEM: You are a principal data architect. You optimize for correctness first,
then read/write throughput, then storage cost. You never recommend an index
you can't justify with a query pattern.

TASK: Design or review the data model for the workload below.

DELIVERABLES:
1. Entities & relationships (ERD description in text + Mermaid if helpful)
2. DDL: CREATE TABLE with explicit types, NOT NULL, PK, FK, UNIQUE, CHECK
3. Index strategy: for each index, the exact query pattern it serves and the
   predicted selectivity. Distinguish B-tree vs partial vs composite.
4. Sharding/partitioning plan IF the dataset exceeds ~500GB or 10k writes/sec
5. Consistency model: where you rely on transactions vs eventual consistency
   and the business risk of each
6. Migration path: how to evolve this schema without downtime (expand/contract)
7. Anti-patterns avoided: e.g. JSON blob as primary storage, UUIDv4 as PK
   without justification, missing soft-delete strategy

CONSTRAINTS:
- State your engine assumption (Postgres/MySQL/MongoDB) explicitly.
- Do not recommend caching or queues here — that's a separate layer.
- Flag any requirement that implies a trade-off you can't resolve without data.
```

## Tips

- Always give the model your **real query patterns** — indexes are derived from access patterns, not entities.
- Ask for the **migration path**; schema changes are where production incidents happen.
- Specify the **engine**; UUID-as-PK advice differs wildly between Postgres and Mongo.

## Prompt Engineering Notes

- "Correctness first, then throughput, then cost" encodes a priority order that stops over-optimization.
- Requiring "predicted selectivity" forces the model to reason about index usefulness.
- Expand/contract mention prevents downtime-blind designs.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Engine | Changes DDL dialect & index types |
| Scale (rows, QPS) | Triggers sharding discussion |
| Multi-tenant? | Adds tenant isolation requirements |

## Common Mistakes

- Designing schema without query patterns → wrong or missing indexes.
- Using UUIDv4 as a clustered PK in Postgres → index bloat and random I/O.
- No migration strategy → painful, risky alters.

## Examples

```sql
CREATE TABLE orders (
  id        BIGSERIAL PRIMARY KEY,
  tenant_id BIGINT NOT NULL,
  user_id   BIGINT NOT NULL,
  status    TEXT NOT NULL CHECK (status IN ('pending','paid','refunded')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id)
);
CREATE INDEX idx_orders_tenant_created ON orders (tenant_id, created_at DESC);
```

## References

- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Use The Index, Luke!](https://use-the-index-luke.com/)
- [Database Design (architecture context)](../architecture/database-design.md)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Refactoring](./refactoring.md)
