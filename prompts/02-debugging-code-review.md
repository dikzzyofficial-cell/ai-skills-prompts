# Debugging, Testing & Code Review Prompts

## 1. Systematic Root-Cause Debugging

```markdown
Help me diagnose this bug systematically — do NOT guess or apply band-aid fixes.

Symptom / Error:
[TEMPEL ERROR / STACK TRACE]

Expected behavior:
[PERILAKU YANG DIHARAPKAN]

Relevant code & recent changes:
[TEMPEL KODE / DIFF]

Steps to follow:
1. List the top 3 concrete hypotheses ranked by likelihood
2. For each hypothesis, identify the exact evidence or minimal check that confirms/refutes it
3. Once root cause is isolated, propose the minimal clean fix
4. Write a regression test that fails before the fix and passes after
```

---

## 2. Production Code Review & Security Audit

```markdown
Perform a strict senior-level code review on this diff/code:
[TEMPEL DIFF / KODE]

Evaluate across 5 dimensions (skip dimensions with no findings):
1. Correctness & Edge Cases (race conditions, null handling, off-by-one, retries)
2. Security (authz/authn, injection, XSS, SSRF, secret exposure, input validation)
3. Performance & Resource Leaks (N+1 queries, unbounded memory, blocking I/O)
4. Maintainability & API Ergonomics
5. Missing Tests

Format each finding as:
- [SEVERITY: Critical/High/Medium/Low] `file:line` — Issue -> Concrete fix
```

---

## 3. Comprehensive Test Suite Generator

```markdown
Write a high-signal test suite for [NAMA MODULE / FUNGSI] using [JEST / VITEST / PYTEST / PLAYWRIGHT].

Focus on:
- Happy paths with realistic inputs
- Boundary values (empty, 0, max, unicode, malformed)
- Error handling & failure modes (timeouts, invalid auth, partial failures)
- Idempotency & concurrency where applicable

Avoid brittle mocks of internal implementation details; test observable behavior.
```
