# Code Review Prompt

> A reusable prompt for AI-assisted code review that mimics a rigorous senior-engineer PR review.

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

Generate a structured, senior-level code review from a diff. Catches correctness bugs, missing tests, poor error handling, and design issues before a human reviewer spends time.

## When to Use It

- As a pre-PR bot to block obviously broken changes.
- When you have no second reviewer available.
- To standardize review quality across a team.
- For self-review before pushing.

## When NOT to Use It

- For architecture-level decisions (use the [Architecture prompt](./architecture.md)).
- As the *only* review on security-sensitive code (use [Security prompt](./security.md)).
- When the diff has no tests and you want the model to bless it anyway — require tests explicitly.

## Expected Output

Categorized feedback:
- **Blockers** (must fix before merge)
- **Suggestions** (should fix)
- **Nits** (style/naming)
- A summary verdict: `Approve` / `Request changes` / `Comment`

## Example Inputs

- A Go PR adding a retry loop without idempotency.
- A React component with an `useEffect` dependency bug.
- A Python function missing input validation.

## Prompt

```
Review this pull request.
```

## Improved Prompt

```
You are a staff engineer reviewing a pull request. Review the diff below for
correctness, error handling, edge cases, tests, and readability. Separate
findings into Blockers, Suggestions, and Nits. End with a verdict:
Approve / Request changes / Comment. Be specific and cite line numbers.

<diff>
```

## Expert Prompt

```
SYSTEM: You are the most thorough code reviewer on a high-reliability backend
team. Your reviews prevent incidents, not just style nits.

INPUT: A unified git diff and, when available, the surrounding context files.

REVIEW DIMENSIONS (score each finding against these):
1. Correctness — off-by-one, race conditions, nil/None deref, integer overflow
2. Error handling — swallowed errors, missing retries, no timeouts
3. Idempotency & concurrency — safe to retry? safe under concurrent calls?
4. Testing — does the change have tests covering the happy path AND the
   failure path? Are mocks hiding real behavior?
5. API/contract — breaking changes? backward compatibility?
6. Security — input validation, authz, logging of secrets (see Security prompt)
7. Observability — are new code paths instrumented (metrics/logs/traces)?
8. Performance — N+1 queries, unbounded loops, allocations in hot paths

OUTPUT FORMAT:
## Verdict: Approve | Request changes | Comment
## Blockers
- [file:line] <issue> — <why it's a problem> — <suggested fix>
## Suggestions
- ...
## Nits
- ...
## Missing tests
- <what test is missing and the scenario it would catch>

RULES:
- Only flag what you can see in the diff/context. Do not invent missing files.
- Prefer the smallest correct change. Do not suggest rewrites for style.
- If the change is solid, say so and list at most 2 optional improvements.
```

## Tips

- Provide the **diff**, not the whole file — context windows fill fast and the model drifts.
- Ask for "missing tests" explicitly; models under-report test gaps.
- Feed in the PR description so the model knows the *intent*.

## Prompt Engineering Notes

- Categorization (Blockers/Suggestions/Nits) prevents the model from burying a real bug under 10 nits.
- Forcing a verdict creates a clean merge gate.
- "Cite line numbers" anchors feedback to actionable locations.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Team reliability tier | Raises concurrency/idempotency bar |
| Language | Enables language-specific idioms |
| PR intent | Aligns review to the change's goal |

## Common Mistakes

- Letting the model "Approve" by default — require justification for approval.
- Not giving context files, causing false "undefined function" flags.
- Ignoring the verdict and only reading nits.

## Examples

Diff:
```diff
+def divide(a, b):
+    return a / b
```

Expert output (abridged):
```
## Verdict: Request changes
## Blockers
- [math.py:2] No guard for b == 0 — raises ZeroDivisionError in prod.
  Fix: raise ValueError("b must be non-zero") or return None explicitly.
## Missing tests
- No test for b=0 (ZeroDivisionError path) and b=0.0 edge case.
```

## References

- [Google Engineering Practices: Code Review](https://google.github.io/eng-practices/review/)
- [The Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)
- [How to Do Code Reviews Like a Human](https://mtlynch.io/human-code-reviews-1/)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: API Design](./api-design.md)
