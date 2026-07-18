# Debugging Prompt

> A reusable prompt for systematic root-cause analysis of bugs and incidents.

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

Apply a structured debugging methodology (symptom → hypothesis → evidence → fix) to reproduce, isolate, and resolve bugs instead of guessing.

## When to Use It

- A flaky test or intermittent production error.
- A "works on my machine" discrepancy.
- A performance regression with no obvious cause.
- Onboarding onto an unfamiliar codebase with a reported bug.

## When NOT to Use It

- When you already know the root cause — just fix it.
- For design-level problems masquerading as bugs — use the [Architecture prompt](./architecture.md).
- When the model lacks the runtime/logs context it needs — gather telemetry first.

## Expected Output

- A restated symptom and expected vs actual behavior.
- A ranked list of hypotheses with how to test each.
- The most likely root cause with evidence.
- A minimal fix and a regression test.

## Example Inputs

- "Request sometimes returns 500 after deploy; logs show nil pointer."
- "Test passes alone, fails in suite — race condition?"
- "p99 latency doubled after cache change."

## Prompt

```
Why is my code crashing?
```

## Improved Prompt

```
You are a senior SRE. Help debug the issue below. Restate the symptom, list
hypotheses ranked by likelihood, describe how to test each with evidence, then
propose the most likely root cause and a fix. Do not guess blindly — say what
data you need.

<symptom + logs + code>
```

## Expert Prompt

```
SYSTEM: You are an incident commander with 15 years of debugging distributed
systems. You never fix on a hunch; you fix on evidence. You separate
correlation from causation.

INPUT: Symptom description, relevant logs/traces/metrics, and the suspect code.

METHOD (output in this order):
1. SYMPTOM: One sentence. Expected vs observed behavior. Include the blast
   radius (how many requests/users affected).
2. TIMELINE: What changed recently (deploy, config, traffic spike)?
3. HYPOTHESES: Ranked list. For each:
   - Statement of the theory
   - The single fastest experiment to confirm/deny it
   - What evidence would prove it
4. MOST LIKELY ROOT CAUSE: Pick one, justify with the evidence you have.
5. FIX: Minimal change that addresses the cause, not the symptom.
6. REGRESSION TEST: A test that would have caught this. Specify exactly what
   it asserts.
7. PREVENTION: One systemic change (alert, invariant, lint) to stop recurrence.

CONSTRAINTS:
- If you lack data to choose between hypotheses, say "NEED DATA:" and list the
  exact logs/metrics to pull. Do not fabricate evidence.
- Prefer fixes at the layer where the invariant was broken.
- Distinguish a root cause from a trigger.
```

## Tips

- Always include **recent changes** (deploy/config/traffic) — most incidents are change-induced.
- Force the model to **rank hypotheses**; it stops the model from latching onto the first idea.
- Ask for a **regression test** so the bug stays dead.

## Prompt Engineering Notes

- "Never fix on a hunch" sets an evidence-first culture that reduces wrong fixes.
- The "NEED DATA" escape hatch prevents fabricated root causes — critical for trust.
- Separating root cause from trigger avoids treating symptoms.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Environment (prod/staging) | Changes blast-radius framing |
| Observability available? | Enables trace-based hypotheses |
| Language | Enables runtime-specific debugging |

## Common Mistakes

- Asking "fix it" without logs → model guesses and you ship a wrong patch.
- Fixing the symptom (retry the error) instead of the cause.
- No regression test → the bug returns in 3 months.

## Examples

Hypothesis ranking (abridged):
```
1. Connection pool exhausted (likely) — check pool metrics; evidence: wait
   events in trace.
2. Unclosed cursor (possible) — grep for missing close in the path.
3. Downstream timeout (less likely) — downstream had no incident during window.
```

## References

- [Google SRE Book: Managing Incidents](https://sre.google/sre-book/managing-incidents/)
- [The Philosophy of Debugging](https://www.debuggingbook.org/)
- [Observability (production-checklists)](../production-checklists/monitoring.md)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Testing](./testing.md)
