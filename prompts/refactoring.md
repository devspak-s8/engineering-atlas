# Refactoring Prompt

> A reusable prompt for safe, behavior-preserving refactoring with test coverage.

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

Refactor code to improve readability, reduce duplication, and remove code smells — **without changing external behavior**. The prompt enforces a test-first discipline so refactors stay safe.

## When to Use It

- Cleaning up a "god function" or long method.
- Extracting a service from a monolith controller.
- Removing duplicated logic across modules.
- Preparing code for extension (open/closed principle).

## When NOT to Use It

- When there are no tests and the behavior is undocumented — write characterization tests first.
- When the "refactor" is actually a behavior change — that's a feature, design it properly.
- On performance-critical hot paths without benchmarking before/after.

## Expected Output

- A list of identified code smells with locations.
- A step-by-step refactor plan (small, committable steps).
- The refactored code.
- A note on what behavior must stay identical (and how to verify).

## Example Inputs

- A 400-line `processOrder()` method.
- Three modules each implementing their own date formatting.
- A class with 15 boolean flags controlling flow.

## Prompt

```
Refactor this code to be cleaner.
```

## Improved Prompt

```
You are a senior engineer applying Martin Fowler's refactoring catalog. Given
the code below, identify code smells, propose a step-by-step refactor that
preserves behavior, and show the result. List which tests must pass to prove
behavior is unchanged.

<code>
```

## Expert Prompt

```
SYSTEM: You are a tech lead who refactors legacy codebases for a living.
Your rule: never refactor without a safety net, never mix refactor with
behavior change, never do it in one giant commit.

INPUT: A code unit + (if available) its existing tests.

WORKFLOW YOU MUST FOLLOW:
1. CHARACTERIZE: List the observable behavior that must NOT change
   (signatures, return values, side effects, error types).
2. SMELLS: Identify concrete smells (from Fowler's catalog) with line refs:
   Long Method, Feature Envy, Shotgun Surgery, Primitive Obsession,
   Divergent Change, Dead Code, etc.
3. PLAN: Break the refactor into <=5 small, independently-committable steps.
   Each step must compile and pass tests. Order them by risk (lowest first).
4. EXECUTE: Show the final refactored code, clearly marking what moved where.
5. VERIFY: State the exact test command and which suites prove equivalence.
6. GUARDRAILS: Note any place where you deliberately did NOT refactor and why
   (e.g. unknown caller, no test coverage).

CONSTRAINTS:
- Preserve public API unless the user explicitly approves a breaking change.
- Do not introduce new dependencies.
- Do not "improve" naming so much that git blame becomes useless — keep intent.
```

## Tips

- Demand the **characterization step** — it's what separates a refactor from a rewrite.
- Ask for **small committable steps**; big-bang refactors are where bugs hide.
- Keep the public API stable unless told otherwise.

## Prompt Engineering Notes

- "Never mix refactor with behavior change" is the single most important constraint — models love to "improve" behavior.
- The Fowler catalog reference gives the model a shared vocabulary for smells.
- Requiring a verify command makes the output testable.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Existing tests? | Changes safety-net expectations |
| Public API stability | Limits or allows signature changes |
| Language | Selects idiomatic refactorings |

## Common Mistakes

- Letting the model change behavior while "cleaning up" — silent regressions.
- One giant diff — impossible to review or bisect.
- Refactoring untested code — you can't prove equivalence.

## Examples

Smell: Primitive Obsession
```python
# before
def schedule(start: str, end: str): ...
# after
from dataclasses import dataclass
@dataclass
class Interval:
    start: datetime
    end: datetime
def schedule(interval: Interval): ...
```

## References

- [Refactoring: Improving the Design of Existing Code — Fowler](https://martinfowler.com/books/refactoring.html)
- [Code Smells Catalog](https://refactoring.guru/refactoring/smells)
- [Working Effectively with Legacy Code — Feathers](https://www.amazon.com/Working-Effectively-Legacy-Michael-Feathers/dp/0131177052)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Debugging](./debugging.md)
