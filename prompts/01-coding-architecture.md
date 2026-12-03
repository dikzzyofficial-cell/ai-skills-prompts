# Coding, Architecture & Refactoring Prompts

## 1. System Architecture Blueprint

```markdown
Act as a Principal Software Architect.
Design a production-ready architecture for: [DESKRIPSI PRODUK / FITUR].

Constraints:
- Target scale: [JUMLAH USER / TRAFFIC]
- Tech stack preference: [STACK, mis. Next.js, FastAPI, PostgreSQL]
- Budget / infra limit: [MIS. GRATIS / LOW-COST / CLOUD RUN]
- Key non-functional requirements: [LATENCY, SECURITY, OFFLINE, DLL]

Deliverables:
1. High-level architecture diagram (Mermaid)
2. Core data model / schema with key indexes
3. API contract (endpoints, auth, error shape)
4. Trade-offs & failure modes (what breaks first at 10x scale)
5. Phased MVP implementation plan (Week 1, Week 2, Week 3)
```

---

## 2. Feature Specification Before Coding (Spec-First)

```markdown
Before writing any code, help me specify this feature cleanly:
Feature: [NAMA FITUR]
Repo / Context: [KONTEKS REPO]

Please output:
1. User stories & acceptance criteria (happy path + edge cases)
2. Exact files/modules that should be created or modified
3. State transitions & validation rules
4. Risks / breaking changes to watch out for
5. Test plan (unit, integration, E2E)

Ask at most 3 clarifying questions if anything critical is ambiguous.
```

---

## 3. Safe Incremental Refactoring

```markdown
Refactor the following code to improve readability, modularity, and maintainability WITHOUT changing external behavior.

Code / File:
[TEMPEL KODE ATAU PATH FILE]

Rules:
- Preserve all existing public interfaces and edge-case behaviors
- Explain each structural change and why it improves the design
- Flag any hidden bugs or technical debt separately (do not silently alter behavior)
- Provide verification tests proving before/after equivalence
```

---

## 4. Database Schema & Query Optimization

```markdown
Review this database schema and query workload as a Senior Database Engineer ([PostgreSQL / MySQL / SQLite]).

Schema:
[TEMPEL SCHEMA]

Slow / Frequent Queries:
[TEMPEL QUERY]

Provide:
1. Normalization & data-type improvements
2. Exact composite/partial indexes to add (with reasoning)
3. Rewritten optimized queries
4. Migration strategy with zero downtime
```
