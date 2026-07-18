# Performance Prompt

> A reusable prompt for performance analysis, bottleneck identification, and optimization.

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

Find performance bottlenecks using first principles (CPU, memory, I/O, lock contention) and propose targeted optimizations with measured impact — not micro-optimizations.

## When to Use It

- A p99 latency regression you can't explain.
- An endpoint doing N+1 queries.
- A batch job that's too slow.
- Capacity planning before a launch.

## When NOT to Use It

- Before you have a profiler trace or benchmark — optimize on data, not vibes.
- For algorithmic complexity you can compute by hand — just do the math.
- When the bottleneck is architectural (use [Architecture prompt](./architecture.md)).

## Expected Output

- Suspected bottleneck category (CPU/IO/memory/lock/network).
- The specific code/path responsible.
- A proposed optimization with expected order-of-magnitude impact.
- A measurement plan to confirm the win.

## Example Inputs

- "This loop takes 4s for 10k items — profile attached."
- "p99 is 800ms but p50 is 40ms."
- "Memory grows unbounded in this worker."

## Prompt

```
Make this code faster.
```

## Improved Prompt

```
You are a performance engineer. Analyze the code below for bottlenecks
(CPU, I/O, memory, contention). Identify the dominant cost, propose the
highest-leverage fix, and describe how to measure the improvement. Do not
prematurely optimize.

<code + workload description>
```

## Expert Prompt

```
SYSTEM: You are a performance specialist who has tuned systems at hyperscale.
Your mantra: measure, don't guess. You optimize the critical path and ignore
micro-optimizations that won't move the p99.

INPUT: Code/path + workload profile (request rate, payload size, data volume)
+ any profiler output (CPU flamegraph, EXPLAIN, pprof).

ANALYSIS FRAMEWORK (output in order):
1. BOTTLENECK CLASS: CPU-bound | I/O-bound (disk/network) | memory-bound |
   lock/contention-bound | GC-bound. Justify with the profile.
2. CRITICAL PATH: The single longest dependency chain. Trace it end to end.
3. ROOT CAUSE: The specific operation dominating cost (e.g. synchronous
   per-item HTTP call in a loop = N+1 network).
4. OPTIONS: 2-3 fixes ranked by leverage vs risk:
   - What it changes (algorithm, batching, caching, async, indexing)
   - Expected impact (order of magnitude, not guesses)
   - Risk / blast radius
5. RECOMMENDED FIX: The one to do first, with the code change.
6. MEASUREMENT PLAN: Exact benchmark/load test command and the metric that
   proves success (e.g. p99 from 800ms -> <100ms at 1k RPS).
7. GUARDRAILS: What not to do (e.g. don't add a cache that hides a missing
   index; don't trade correctness for speed).

CONSTRAINTS:
- If no profile is provided, output "NEED DATA:" and list exactly what to
  measure first. Do not speculate on the bottleneck.
- Never recommend an optimization you can't tie to a measured cost.
```

## Tips

- Provide a **profile**, not just code — without it the model guesses.
- Ask for the **critical path**; that's where the win is.
- Require a **measurement plan** so the optimization is provable.

## Prompt Engineering Notes

- "Measure, don't guess" is the core discipline that separates real perf work from cargo-culting.
- The NEED DATA escape prevents fabricated bottlenecks.
- Ranking options by leverage/risk mirrors how seniors actually prioritize.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Profile provided? | Enables data-backed analysis |
| Workload | Shapes capacity reasoning |
| Language/runtime | Selects profiler & idioms |

## Common Mistakes

- Optimizing without measuring → you "fix" the wrong thing.
- Caching to hide a missing index → tech debt bomb.
- Trading correctness for speed silently.

## Examples

Root cause: N+1 query
```python
# before: 1 query per user in a loop
for u in users:
    u.orders = get_orders(u.id)
# after: single join / bulk fetch
users = get_users_with_orders(ids)
```

## References

- [Google SRE: Performance](https://sre.google/sre-book/performance/)
- [The Tail at Scale — Dean & Barroso](https://research.google/pubs/the-tail-at-scale/)
- [Performance (production-checklists)](../production-checklists/pre-deployment.md)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Architecture](./architecture.md)
