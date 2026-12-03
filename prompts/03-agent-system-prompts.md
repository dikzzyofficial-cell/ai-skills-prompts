# AI Agent & System Prompt Design

## 1. Create a New Reusable Agent Skill (`SKILL.md`)

```markdown
Design a high-precision Agent Skill following the `SKILL.md` specification.

Skill Goal: [TUJUAN SKILL]
Target Domain / Tools: [DOMAIN / TOOL YANG DIPAKAI]
Common Failure Modes to Prevent: [KESALAHAN YANG SERING TERJADI]

Structure the `SKILL.md` with:
- YAML frontmatter (`name`, concise trigger-focused `description`)
- When to use / When NOT to use
- Step-by-step deterministic workflow
- Strict guardrails & verification checklist
- Compact concrete examples (good vs bad)
```

---

## 2. Prompt Optimizer / Meta-Prompt

```markdown
You are an expert Prompt Engineer. Rewrite and upgrade my draft prompt below so it produces consistently accurate, structured, and verifiable results.

Draft Prompt:
[TEMPEL PROMPT AWAL]

Target Model: [MODEL]
Desired Output Format: [FORMAT OUTPUT]

Deliver:
1. Diagnosis of weaknesses/ambiguities in my draft
2. Upgraded production prompt (ready to copy-paste)
3. 3 edge-case test inputs to evaluate prompt robustness
```

---

## 3. Multi-Agent / Subagent Task Delegation Brief

```markdown
Write a self-contained delegation brief for a subagent that has zero prior context about our conversation.

Include:
- Role & Scope (what the subagent owns vs must NOT touch)
- Exact input files / paths / URLs
- Concrete acceptance criteria ("what done looks like")
- Required output format (concise summary + file links + verification proof)
- Escalation rule (when to stop and ask instead of guessing)
```
