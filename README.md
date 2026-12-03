# AI Skills & Prompts Hub

Koleksi lengkap **1.244 AI Agent Skills** dan **Curated Reusable Prompts** yang terorganisir untuk coding, arsitektur software, keamanan, DevOps, data engineering, desain UI/UX, riset, marketing/SEO, otomasi workflow, dan perancangan AI agent.

---

## Struktur Repositori

```text
ai-skills-prompts/
├── README.md        # Panduan utama & ringkasan repositori
├── CATALOG.md       # Indeks lengkap 1.244 skill berdasarkan kategori
├── prompts/         # Koleksi template prompt siap pakai (terkurasi)
│   ├── README.md
│   ├── 01-coding-architecture.md
│   ├── 02-debugging-code-review.md
│   ├── 03-agent-system-prompts.md
│   ├── 04-research-analysis.md
│   └── 05-writing-productivity.md
└── skills/          # 1.244 folder skill berformat Agent Skills (SKILL.md)
    └── <skill-name>/
        └── SKILL.md
```

---

## Ringkasan Kategori Skill

Lihat daftar lengkap dengan tautan langsung ke setiap skill di **[CATALOG.md](CATALOG.md)**.

| Kategori | Jumlah Skill |
| :--- | ---: |
| AI, Agents & LLMs | 392 |
| Backend, APIs & Programming Languages | 207 |
| Frontend, UI/UX & Design | 201 |
| Testing, Debugging & Code Quality | 123 |
| Security, Audit & Pentesting | 109 |
| Cloud, DevOps & Infrastructure | 71 |
| Marketing, SEO, Writing & Business | 49 |
| Other & General | 44 |
| Database, Data Engineering & Science | 22 |
| Game Dev, Health & Specialized | 20 |
| Automation & SaaS Integrations | 6 |
| **Total** | **1.244** |

---

## Cara Menggunakan

### 1. Menggunakan Prompt Template
Buka folder [`prompts/`](prompts/README.md), pilih template sesuai kebutuhan (misalnya arsitektur, debugging, code review, atau riset), lalu ganti placeholder `[KURUNG SIKU]` dengan konteks proyekmu.

### 2. Menggunakan Agent Skills (`SKILL.md`)
Setiap folder di dalam `skills/` mengikuti standar **Agent Skills** dengan berkas utama `SKILL.md` (berisi metadata YAML frontmatter + instruksi kerja, serta folder opsional seperti `scripts/`, `references/`, dan `resources/`).

Kamu bisa menyalin folder skill tertentu (atau seluruh folder `skills/`) ke direktori konfigurasi agent AI favoritmu (Antigravity, Claude Code, Codex, OpenCode, Cursor, dsb.):

```bash
# Contoh menyalin satu skill tertentu
cp -r skills/systematic-debugging ~/.gemini/config/skills/
```

---

## Catatan Kebersihan & Keamanan

Sebelum dipublikasikan, repositori ini telah melalui proses:
- Pembersihan nested `.git`, `node_modules`, `.venv`, `__pycache__`, dan aset media demo berukuran besar agar cepat di-clone.
- Pemindaian file sensitif (`.env`, private key, API key, token, dan path lokal) agar aman untuk repositori publik.
