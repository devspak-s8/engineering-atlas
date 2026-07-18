# API Design Prompt

> A reusable prompt for designing and critiquing HTTP/gRPC APIs with production-grade conventions.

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

Design RESTful or gRPC APIs that are consistent, versioned, evolvable, and secure. Use it to draft endpoints, define resource models, or review an existing API for consistency.

## When to Use It

- Starting a new service and defining its public surface.
- Reviewing an existing API for naming/versioning inconsistencies.
- Generating OpenAPI specs from a prose description.
- Deciding REST vs gRPC for a new capability.

## When NOT to Use It

- For internal-only, performance-critical hot paths where you've already chosen gRPC — design by benchmark instead.
- When the API contract is fixed by an external standard (e.g., OAuth, SCIM) — follow the spec.

## Expected Output

- Resource model and URL structure
- Endpoint table (method, path, request, response, status codes)
- Versioning strategy
- Error envelope schema
- Authn/authz approach
- Pagination/cursor strategy
- OpenAPI snippet

## Example Inputs

- "Design a REST API for a todo app with sharing."
- "Critique our /users endpoint for consistency."
- "Define a gRPC service for order fulfillment."

## Prompt

```
Design a REST API for a blog.
```

## Improved Prompt

```
You are a principal API architect. Design a REST API for <domain>. Include:
resource naming, URL structure, HTTP methods, status codes, a consistent error
envelope, pagination, and versioning. Output an endpoint table and an OpenAPI
snippet for the two most important endpoints. Follow REST best practices.

<requirements>
```

## Expert Prompt

```
SYSTEM: You are the API platform lead at a company with 200+ internal services
and a public API used by thousands of developers. Consistency and
backward-compatibility are non-negotiable.

TASK: Design (or review) the API described below.

DESIGN PRINCIPLES TO ENFORCE:
- Resource-oriented URLs: /collections/{id}/subcollections/{id}
- Use nouns, not verbs; actions via sub-resources (e.g. POST /payments/{id}/refund)
- Stateless; no server-side sessions for the API surface
- Consistent error envelope:
  { "error": { "code": "string", "message": "string", "request_id": "string" } }
- Pagination: cursor-based for lists >100 items; include next_cursor
- Versioning: /v1 prefix; never break a version; add /v2 for breaking changes
- Idempotency: require Idempotency-Key header for all non-GET writes
- Security: authn via Bearer token; authz checked per-resource; no secrets in URLs

OUTPUT:
1. Resource model (entities + relationships)
2. Endpoint table: Method | Path | 2xx | 4xx/5xx | Authz
3. Error envelope + 3 example errors
4. OpenAPI 3.1 snippet for the create + list endpoints
5. Evolution plan: how to add a field without breaking clients
6. Anti-patterns you deliberately avoided and why

CONSTRAINTS: Do not invent fields the requirements don't imply. Flag
ambiguities instead of guessing.
```

## Tips

- Always specify the **versioning strategy** up front — it's the hardest thing to change later.
- Ask for a **cursor-based pagination** design even if lists are small today; it future-proofs you.
- Require an **idempotency key** on writes; it's the difference between a retry and a double-charge.

## Prompt Engineering Notes

- "Consistency is non-negotiable" sets the priority that prevents the model from offering 5 inconsistent styles.
- Requesting an "evolution plan" forces forward-thinking about breaking changes.
- Listing anti-patterns makes the design decisions explicit and reviewable.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Public vs internal | Public raises versioning/compat bar |
| Transport (REST/gRPC) | Changes output format |
| Domain | Shapes resource model |

## Common Mistakes

- Designing RPC-style verbs (`/getUser`) — breaks REST evolvability.
- Forgetting error envelopes — clients can't programmatically handle failures.
- No pagination — lists grow and the endpoint becomes a DoS vector.

## Examples

Endpoint table (abridged):
| Method | Path | Success | Errors |
| --- | --- | --- | --- |
| POST | /v1/orders | 201 | 400, 401, 422 |
| GET | /v1/orders?cursor=… | 200 | 401, 429 |

## References

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [REST vs gRPC (architecture/ai-systems context)](../architecture/ai-systems.md)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Database Design](./database-design.md)
