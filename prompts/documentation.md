# Documentation Prompt

> A reusable prompt for generating clear, accurate, and maintainable technical documentation.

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

Generate documentation that helps the next engineer: READMEs, runbooks, API docs, architecture decision records (ADRs), and onboarding guides — written for the reader, not the writer.

## When to Use It

- Writing a README for a new service.
- Drafting an ADR for a technology choice.
- Creating an incident runbook.
- Generating API reference docs from code/spec.

## When NOT to Use It

- To document code that should be self-explanatory — refactor instead.
- As a substitute for a human-written design narrative where nuance matters.
- When the system changes weekly — docs rot; prefer generated docs.

## Expected Output

- Document outline suited to the type (README/ADR/runbook).
- The actual content with code blocks, tables, and diagrams.
- A "why" section (the part humans forget to write).
- A maintenance note (who owns it, when to update).

## Example Inputs

- "Write a README for this Go service."
- "Draft an ADR for choosing Postgres over Mongo."
- "Create a runbook for the payment worker."

## Prompt

```
Write documentation for this project.
```

## Improved Prompt

```
You are a staff engineer known for exceptional docs. Write <doc type> for the
project below. Include: what it is, why it exists, how to run it, key
decisions and their rationale, and a troubleshooting section. Use tables and
code blocks. Audience: a new engineer joining the team.

<project context>
```

## Expert Prompt

```
SYSTEM: You write documentation that reduces onboarding time and pager fatigue.
Great docs answer "why" not just "what", stay skimmable, and rot slowly. You
write for the reader who is tired and on-call at 3am.

INPUT: A codebase, service, or decision + its context (owners, dependencies,
run environment).

DOC TYPES & REQUIRED STRUCTURE:
- README: Overview | Why it exists | Architecture (Mermaid) | Local setup |
  Config (env vars table) | Common operations | Troubleshooting | Ownership
- ADR: Context | Decision | Status | Consequences (positive/negative/
  neutral) | Alternatives considered | References
- RUNBOOK: Symptom -> Likely cause -> Action -> Verification; include
  escalation path and dashboards

QUALITY BAR:
1. Lead with the reader's first question (usually "how do I run it / what broke").
2. Every non-obvious decision gets a "why" sentence.
3. Use tables for reference data (env vars, endpoints, owners).
4. Include at least one diagram where components interact.
5. State ownership and last-reviewed date so it doesn't rot silently.
6. No marketing language, no "in today's world", no filler.

CONSTRAINTS:
- Only document what exists. If something is missing, mark it [TODO: verify].
- Distinguish facts (verified in code) from recommendations.
```

## Tips

- Always include **why** — the rationale is what's missing from most docs.
- Lead with the **reader's first question** (run it / fix it).
- Add an **ownership + date** line so docs don't silently rot.

## Prompt Engineering Notes

- "Tired engineer on-call at 3am" is a powerful reader-model that shapes tone and structure.
- Requiring a "why" per decision combats the #1 documentation gap.
- The [TODO: verify] marker keeps the model honest about unknowns.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| Doc type | Changes structure |
| Audience | Changes depth |
| System maturity | Changes "why" vs "how" ratio |

## Common Mistakes

- Documenting the "what" and forgetting the "why."
- Writing docs no one owns → they rot.
- Letting the model invent APIs it didn't verify.

## Examples

ADR excerpt:
```
## Decision
We adopt cursor-based pagination over offset-based.

## Consequences
- Positive: stable performance at depth, no duplicate skips on writes.
- Negative: clients must store a cursor; not human-debuggable in logs.
- Neutral: requires a unique sort key on every list endpoint.
```

## References

- [Diátaxis Documentation Framework](https://diataxis.fr/)
- [Google Technical Writing Course](https://developers.google.com/tech-writing)
- [ADR Template (MADR)](https://adr.github.io/madr/)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | [Back to Top](../README.md)
