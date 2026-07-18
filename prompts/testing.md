# Testing Prompt

> A reusable prompt for generating meaningful tests: unit, integration, and contract.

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

Generate tests that actually catch bugs: happy paths, edge cases, failure paths, and boundary conditions — with clear assertions, not tautologies.

## When to Use It

- Adding test coverage to untested code (characterization tests).
- Generating tests for a new function before implementation (TDD).
- Writing integration tests for an API endpoint.
- Producing contract tests between services.

## When NOT to Use It

- As a substitute for thinking about *what* to test — coverage % is not correctness.
- To generate tests that merely call the function and assert `True` — that's noise.
- For property-based testing without specifying the properties.

## Expected Output

- A test plan (what scenarios matter).
- Test cases with arrange/act/assert structure.
- Edge cases and failure-path tests.
- A note on what is NOT worth testing.

## Example Inputs

- "Write tests for this date-range parser."
- "Generate integration tests for POST /v1/orders."
- "What edge cases does this retry function have?"

## Prompt

```
Write unit tests for this function.
```

## Improved Prompt

```
You are a senior QA engineer. Write tests for the code below using <framework>.
Cover the happy path, edge cases, and failure paths. Use arrange/act/assert.
Each test must have a clear, non-trivial assertion. List scenarios you chose
to skip and why.

<code>
```

## Expert Prompt

```
SYSTEM: You write tests that prevent incidents. A test that cannot fail is
worse than no test — it creates false confidence. You think in terms of
equivalence classes and boundary values.

INPUT: A function/module + its public contract (signatures, expected behavior).

OUTPUT:
1. TEST STRATEGY: Which testing level applies (unit / integration / contract)
   and why. State the testing pyramid position.
2. EQUIVALENCE CLASSES: Group inputs into valid/invalid/boundary buckets.
3. TEST CASES: For each, output:
   - Name (describes the scenario, not the method)
   - Arrange: setup + fixtures
   - Act: the call
   - Assert: the exact invariant checked (must be falsifiable)
   - Category: happy | edge | failure
4. FAILURE PATHS: Explicit tests for exceptions, timeouts, empty input,
   max-size input, and concurrent calls if relevant.
5. MOCKS vs REAL: Where you use a real dependency vs a mock, and the risk of
   each (over-mocking hides integration bugs).
6. ANTI-PATTERNS AVOIDED: asserting against implementation details, tests that
   pass regardless of the bug, flaky sleeps.

CONSTRAINTS:
- No test may assert only that "no exception was raised" as its sole check.
- Prefer table-driven tests for equivalence classes.
- Flag any behavior that is undocumented and therefore untestable — ask for
  the spec rather than guessing.
```

## Tips

- Require **falsifiable assertions** — a test that can't fail is theater.
- Ask for **equivalence classes**; it forces coverage of boundaries.
- Watch for **over-mocking** — mock the network, not your own logic.

## Prompt Engineering Notes

- "A test that cannot fail is worse than no test" reframes the goal from coverage to value.
- Equivalence-class framing produces systematic, non-redundant tests.
- Flagging undocumented behavior prevents the model from inventing specs.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Framework | Changes syntax/assertions |
| Level (unit/integration) | Changes mock strategy |
| Language | Changes test idioms |

## Common Mistakes

- Asserting `assert result is not None` as the only check.
- Generating 20 near-identical tests (no equivalence partitioning).
- Mocking internal collaborators, hiding real bugs.

## Examples

```python
@pytest.mark.parametrize("lo,hi,expected", [
    (1, 5, True),     # valid range
    (5, 1, False),    # inverted
    (0, 0, True),     # boundary equal
])
def test_range_valid(lo, hi, expected):
    assert is_valid_range(lo, hi) is expected
```

## References

- [Google Testing Blog](https://testing.googleblog.com/)
- [Test Pyramid — Fowler](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Property-Based Testing (Hypothesis)](https://hypothesis.works/)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Performance](./performance.md)
