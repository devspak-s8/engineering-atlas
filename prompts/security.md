# Security Prompt

> A reusable prompt for AI-assisted security auditing of application code, infrastructure, and configurations.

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

Use this prompt to have an LLM perform a first-pass security review of code, configuration, or infrastructure-as-code. It is a cheap, fast triage layer that surfaces obvious vulnerabilities (OWASP Top 10, secret leakage, insecure defaults) before human review.

## When to Use It

- Pre-commit or pre-PR static security triage.
- Reviewing third-party code or a dependency's usage.
- Teaching junior engineers what "secure by default" looks like.
- Auditing IaC (Terraform, CloudFormation, Kubernetes manifests).

## When NOT to Use It

- As a replacement for a professional penetration test or formal audit.
- For authorization decisions on regulatory compliance (PCI-DSS, HIPAA, SOC 2) — these require certified assessors.
- On code you cannot legally share with a third-party model (check your data-handling policy first).

## Expected Output

A prioritized list of findings with:
- Severity (Critical / High / Medium / Low / Info)
- CWE or OWASP category
- File:line references
- A concrete, minimal remediation
- A one-line "why it matters" explanation

## Example Inputs

- A Flask route handler that builds SQL with f-strings.
- A Terraform file that exposes an S3 bucket publicly.
- A JWT verification function that skips signature checks.

## Prompt

```
Review this code for security vulnerabilities.
```

## Improved Prompt

```
You are a senior application security engineer. Review the following code for
security vulnerabilities. Focus on the OWASP Top 10 (2021), secrets leakage,
insecure deserialization, and authorization flaws. For each finding, output:
severity, OWASP/CWE reference, file:line, a minimal fix, and why it matters.
If the code is secure, say so explicitly. Do not invent issues.

<code>
```

## Expert Prompt

```
SYSTEM: You are the security tech-lead for a fintech platform processing PCI
data. Your reviews are consumed by engineers who will act on them immediately.

TASK: Perform a threat-model-aware security review of the code below.

FRAMEWORK: Use OWASP Top 10 (2021) and the CWE taxonomy. Classify each finding
by exploitability and blast radius, not just theoretical severity.

FOR EACH FINDING, OUTPUT:
1. Title (imperative, e.g. "Stop verifying JWT without signature check")
2. Severity: Critical|High|Medium|Low|Info
3. OWASP/CWE: e.g. A02:2021 Cryptographic Failures / CWE-347
4. Location: file:line
5. Exploit scenario: concrete attacker action in 1-2 sentences
6. Remediation: minimal, copy-pasteable diff when possible
7. Verification: how the engineer confirms the fix works

CONSTRAINTS:
- Only report issues you can justify from the code. No speculation beyond a
  clearly-labeled "Worth investigating" note.
- Assume the code runs in a multi-tenant cloud environment.
- Prefer least-privilege and defense-in-depth fixes.
- If secure, state "No blocking issues found" and list 2-3 hardening suggestions.

CODE:
<code>

CONTEXT (optional, fills in <code> consumer):
- Language/runtime:
- Trust boundary:
- Data sensitivity:
```

## Tips

- Always include the trust boundary ("who is the attacker?") — it changes which findings matter.
- Pair the output with `grep`/`semgrep` to confirm the model didn't hallucinate line numbers.
- Run it on a *diff*, not the whole repo, to keep output actionable.

## Prompt Engineering Notes

- **Role anchoring** ("senior application security engineer") improves rigor.
- **Structured output** (numbered fields) makes results machine-parseable and stops the model from rambling.
- **Negative constraints** ("do not invent issues") reduce hallucination, the #1 failure mode here.

## Prompt Customization

| Variable | Effect |
| --- | --- |
| `Data sensitivity` | Raises the bar for encryption/auth findings |
| `Trust boundary` | Narrows the attacker model |
| `Language/runtime` | Enables language-specific CWE mapping |

## Common Mistakes

- Asking the model to "make the code secure" instead of *identifying* issues — it will rewrite working code and introduce regressions.
- Sharing production secrets in the prompt. Redact first.
- Treating a Medium as ignorable — Mediums compound.

## Examples

Input (vulnerable):
```python
@app.route("/user")
def get_user():
    uid = request.args.get("id")
    cur.execute(f"SELECT * FROM users WHERE id = {uid}")
```

Expert prompt output (abridged):
```
1. Parameterize the SQL query
   Severity: Critical
   OWASP/CWE: A03:2021 / CWE-89 (SQL Injection)
   Location: app.py:4
   Exploit: Attacker passes id=0; DROP TABLE users;-- to delete the table.
   Remediation:
     cur.execute("SELECT * FROM users WHERE id = %s", (uid,))
   Verification: sqlmap against the endpoint returns no injection.
```

## References

- [OWASP Top 10 (2021)](https://owasp.org/Top10/)
- [CWE List](https://cwe.mitre.org/)
- [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/)

---

⬅️ [Back to Prompts Index](../README.md#prompts) | ➡️ [Next: Code Review](./code-review.md)
