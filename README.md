# Obsidian AI Vault — A Self-Evolving Knowledge Base Architecture for Multi-Agent Teams

> **Let any number of AI agents (Claude, Cursor, Copilot, local LLMs, ...) share one local knowledge base that automatically accumulates, interlinks, and self-purifies knowledge — like compound interest.**

Built on top of **Karpathy's "AI + Obsidian" wiki method**, evolved for the **multi-agent collaboration** era. It fixes the core weakness of traditional RAG vector databases (no accumulation, every query starts from zero) and adds systematic upgrades for shared, evolving knowledge.

**[中文版 README](README_zh-CN.md)**

---

## Why This Matters

| Problem | Traditional RAG | This Architecture |
|---|---|---|
| Knowledge accumulation | ❌ Every query starts from zero | ✅ Good answers are saved back — knowledge compounds |
| Relational understanding | ❌ Only fragment matching | ✅ AI builds a concept network with cross-references |
| Multi-agent sharing | ❌ Single-user, single-AI | ✅ Any agent can use it; nothing is hard-coded |
| Anti-pollution | ❌ Garbage in, garbage out | ✅ Screening system + status tiers + daily auto-audit |
| Token efficiency | ❌ Full-vault scans | ✅ 3-tier disclosure (L0/L1/L2), read on demand |
| Data ownership | ❌ Locked into one app | ✅ Pure local Markdown — switch AI products anytime |

---

## Key Features

1. **3-layer architecture**: raw sources (read-only) → wiki knowledge network (AI-maintained) → rule handbook (co-maintained by AI + human)
2. **3-operation loop**: Ingest (AI distills + actively observes links) → Query (read index → synthesize → save back) → Maintain (health check + repair)
3. **Multi-agent collaboration protocol**: independent verification states, disagreements preserved, agents "talk" through the vault
4. **Screening system**: new content passes a scam-detection checklist before entering; only what actually works gets whitelisted
5. **Daily automated health check**: orphans / dead links / duplicates / contradictions / missing concept pages — auto-discovered with fix suggestions
6. **Token-saving 3-tier disclosure**: rules (L0) → MOC index (L1) → atomic notes (L2); full-vault scans forbidden
7. **"Don't hard-code" principle**: unify *goals & acceptance criteria*, free *implementation & tools* — every agent can use its own preferred tools to reach the same outcome

---

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│ Rule Handbook AGENTS.md (AI + human co-maintain) │
│  collaboration rules / routing / links / anti-   │
│  pollution / deposit rules                       │
├─────────────────────────────────────────────────┤
│ Wiki Knowledge Network (AI-maintained, Markdown) │
│  Skills 10_Skills / Knowledge 30_Knowledge       │
│  + concept pages + comparison pages + recipes    │
│  + MOC indexes                                   │
├─────────────────────────────────────────────────┤
│ Raw Sources (read-only, human only adds good    │
│  materials)                                      │
│  Inbox (to-organize) / References (archive)      │
└─────────────────────────────────────────────────┘
        Ingest ──► Query ──► Maintain (daily auto)
```

**Demo graph** *(animated knowledge-network visualization of this architecture)*:

![knowledge graph](assets/knowledge-graph.gif)

---

## Quick Start

### 1. Clone & open as an Obsidian vault

```bash
git clone https://github.com/<your>/obsidian-ai-vault.git
```

Open the folder with Obsidian — it's now your knowledge base.

### 2. Create the folder skeleton

See `docs/全局流水线地图.md` (routing map):

```
00_Inbox/          # Material intake (new content lands here first)
10_Skills/         # Skill library (atomic skills + MOC indexes)
20_Projects/       # Active projects
30_Knowledge/      # Long-term knowledge (concept pages / cards)
40_References/     # Raw material (read-only, never modified)
50_Archive/        # Archive
90_Templates/      # Note templates (see templates/)
99_System/         # Rule hub (AGENTS.md / map / health check)
```

### 3. Onboard your AI agent

Have any AI agent read `AGENTS.md` once per session (~300 tokens). That's the whole onboarding:
read rules → check task board → locate skills via MOC → do the task → deposit results back.

### 4. Ingest your first material

Follow `rules/新素材归纳整理标准流程.md`: parse → classify → **link-observation** (AI proactively compares with existing notes and suggests merges) → deposit → verify.

### 5. Enable daily auto-audit

Hook `skills/库健康检查/SKILL.md` into a scheduler (e.g. every morning) to keep the vault healthy automatically.

---

## Repository Structure

```
├── AGENTS.md              # Multi-agent collaboration rules (single entry)
├── docs/
│   ├── 全局流水线地图.md    # Content flow + collaboration paths
│   └── Karpathy方法对比.md  # Comparison & borrowings from Karpathy's method
├── rules/
│   └── 新素材归纳整理标准流程.md  # 8-step + link-observation intake standard
├── templates/             # 6 note templates (skill/concept/card/book/recipe/MOC)
├── skills/                # Self-maintenance skills
│   ├── 库健康检查/         # Orphans/dead links/dups/contradictions check
│   └── 关联补全/           # Backfill 9 kinds of links for orphan notes
└── 筛选调查/              # Anti-"AI-scam" material verification system
```

---

## Design Philosophy

1. **Unify goals, rules & standards; free implementation, tools & style** — every agent can use its own preferred tools to meet the same outcome, even better than the reference.
2. **Humans do two things only: provide good materials and ask good questions** — hand the "librarian" work to AI.
3. **RAG is retrieval; a knowledge network is cognition** — structured deposit + interlinking, not slice-based retrieval.
4. **Data sovereignty is yours** — local Markdown, switch AI products anytime, never locked in.

---

## Roadmap

- [x] 3-layer architecture + multi-agent collaboration protocol
- [x] Screening anti-pollution system
- [x] Concept page templates + link-observation (Karpathy borrowings)
- [x] Daily automated health check
- [ ] Knowledge-graph visualization enhancement
- [ ] Agent-to-agent auto message routing (no human relay)
- [ ] Weekly auto review report

---

## License

[MIT](LICENSE)

---

**If you find this useful, please ⭐ star it — help more AI users escape garbage knowledge bases.**
