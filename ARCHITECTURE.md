# Architecture — Aplicator (Job Search & Apply Platform)

**Status:** Design proposal — 2026-12-01
**Author:** Bang + Z.ai
**Goal:** Transform `noormanyulizarp/aplicator` from a single-user, single-harness job-apply toolkit into a **multi-user, multi-harness, skill-based job search platform** with lightweight RAG and VPS relay sync.

---

## 1. Current State (as of 2026-12-01)

### What we have

| Layer | Stack | Status |
|---|---|---|
| **Code** | Python (97 scripts), JS (45), Shell (10) = **152 scripts** | Scattered, many one-off |
| **Dashboard** | Next.js 16 + Prisma + SQLite + shadcn/ui | Working, 6 tabs, hardcoded to one user |
| **MCP server** | FastMCP (Python), 8 tools | Working, deploys to Railway + Render |
| **Knowledge base** | `knowledge/` (markdown files) | ATS keywords, playbook, hacking_ways, bang_preferences |
| **User data** | `download/noormanyulizarp@gmail.com/` | Hardcoded email path everywhere |
| **Credentials** | `secrets.local/` (gitignored) | Per-portal vault, recreated on sandbox recycle |
| **Multi-platform apply** | Greenhouse, Lever, Workday, Breezy, Ashby | Each platform has its own script(s) |
| **Multi-deploy targets** | Railway, Render, Vercel, Cloudflare Pages, GitHub Pages | 5 deployment paths |
| **VPS** | Caddy reverse proxy (port 81 → 3000) | Barebones, only serves dashboard |
| **CI/CD** | GitHub Actions (sync static report, deploy public mirror) | Working |

### What's missing

1. **Generalization** — `noormanyulizarp@gmail.com` hardcoded in 50+ files
2. **Multi-harness sync** — z.ai sandbox, Gemini local, Claude Desktop don't share state
3. **Skills structure** — 152 scripts, no clear taxonomy, hard for any AI to discover
4. **RAG layer** — knowledge is markdown, no semantic search, no ontology
5. **Task queue** — no way to say "apply to X" and have it picked up by another harness
6. **Real-time state** — `pipeline_state.json` is per-harness, not synced
7. **Multi-user** — only works for Bang, can't onboard another user

---

## 2. Target Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          HARNESS LAYER                                   │
│  (any AI agent with tool-calling: z.ai, Gemini, Claude, Cursor, etc.)   │
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐│
│  │  z.ai sandbox│  │ Gemini local │  │ Claude Desktop│  │   Cursor    ││
│  │  (ephemeral) │  │  (laptop)    │  │  + MCP server │  │  + MCP      ││
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘│
│         │                  │                  │                  │      │
│         └──────────────────┴────────┬─────────┴──────────────────┘      │
│                                     │                                   │
└─────────────────────────────────────┼───────────────────────────────────┘
                                      │
                                      │  REST API + Git
                                      │
┌─────────────────────────────────────┼───────────────────────────────────┐
│                          SYNC LAYER                                    │
│                                     │                                   │
│              ┌──────────────────────▼──────────────────────┐           │
│              │           VPS RELAY (always-on)              │           │
│              │  ┌─────────────────────────────────────────┐│           │
│              │  │ FastAPI + SQLite                         ││           │
│              │  │  - /state      (current tracker)         ││           │
│              │  │  - /tasks      (job queue)               ││           │
│              │  │  - /sync       (push/pull changes)       ││           │
│              │  │  - /knowledge  (RAG search)              ││           │
│              │  │  - /users      (multi-user)              ││           │
│              │  └─────────────────────────────────────────┘│           │
│              │  + Caddy (TLS, reverse proxy)                │           │
│              │  + Systemd (auto-restart)                    │           │
│              │  + Cron (hourly sync, daily follow-up)       │           │
│              └──────────────────────┬──────────────────────┘           │
│                                     │                                   │
└─────────────────────────────────────┼───────────────────────────────────┘
                                      │
                                      │  Git push/pull
                                      │
┌─────────────────────────────────────┼───────────────────────────────────┐
│                          STORAGE LAYER                                  │
│                                     │                                   │
│              ┌──────────────────────▼──────────────────────┐           │
│              │           GitHub (source of truth)           │           │
│              │  ┌─────────────────────────────────────────┐│           │
│              │  │ noormanyulizarp/aplicator (private)      ││           │
│              │  │  - skills/         (skill modules)        ││           │
│              │  │  - knowledge/      (markdown KB)          ││           │
│              │  │  - scripts/        (legacy, being migrated)││          │
│              │  │  - mcp_server/     (MCP wrapper)          ││           │
│              │  │  - src/            (Next.js dashboard)    ││           │
│              │  │  - users/          (user configs)         ││           │
│              │  │  - docs/           (architecture)         ││           │
│              │  │  - secrets.local/  (gitignored)           ││           │
│              │  └─────────────────────────────────────────┘│           │
│              │                                              │           │
│              │  + Public mirror: aplicator-public (GitHub Pages)      │
│              └─────────────────────────────────────────────┘           │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### Three layers, three responsibilities

| Layer | Responsibility | Tech |
|---|---|---|
| **Harness** | Execute tasks (apply, generate, research) using skills + knowledge | Any AI with tool-calling |
| **Sync** | Coordinate state between harnesses, queue tasks, serve RAG | VPS (FastAPI + SQLite + Caddy) |
| **Storage** | Source of truth for code, knowledge, user data | GitHub (private) + public mirror |

---

## 3. Core Principles

### P1. Model-agnostic
Any AI harness (z.ai, Gemini, Claude, Cursor, Continue, etc.) can use the platform. No hard dependency on a specific model API.

### P2. Skill-based
Each capability (job-hunt, job-apply, cv-generator, interview-prep) is a self-contained skill with:
- `SKILL.md` — manifest + instructions
- `scripts/` — executable code
- `knowledge/` — domain knowledge
- `templates/` — reusable artifacts

### P3. User-scoped
All user data lives under `users/<email>/` (configs) and `download/<email>/` (artifacts). Multiple users can coexist.

### P4. Sync-first
State changes (new application, task status, knowledge update) flow through VPS relay. Git is for code; VPS is for live state.

### P5. Lightweight RAG
No heavy vector DB. SQLite FTS5 + simple YAML ontology + optional embeddings cache. Runs on VPS free tier.

### P6. Graceful degradation
If VPS is down, harnesses can still work locally (git pull/push). If a harness is offline, others continue. No single point of failure stops everything.

### P7. Secrets isolated
Credentials in `secrets.local/` (gitignored, per-user). VPS relay uses per-user API keys, never stores passwords.

---

## 4. Component Map (target state)

```
aplicator/
├── skills/                          # ← NEW: skill modules
│   ├── README.md                    # skills index
│   ├── job-hunt/
│   │   ├── SKILL.md
│   │   ├── scripts/
│   │   └── knowledge/
│   ├── job-apply/
│   │   ├── SKILL.md
│   │   ├── platforms/
│   │   │   ├── greenhouse/
│   │   │   ├── lever/
│   │   │   ├── workday/
│   │   │   ├── breezy/
│   │   │   └── ashby/
│   │   └── knowledge/
│   ├── cv-cl-generator/
│   │   ├── SKILL.md
│   │   ├── templates/
│   │   └── scripts/
│   ├── interview-prep/
│   │   ├── SKILL.md
│   │   ├── templates/
│   │   └── scripts/
│   └── sync/
│       ├── SKILL.md
│       └── relay-client/
│
├── knowledge/                       # ← KEEP: shared knowledge base
│   ├── apply_playbook.md
│   ├── ats_keywords.md
│   ├── bang_preferences.md          # → migrate to users/<email>/preferences.yaml
│   ├── companies_target.md
│   ├── hacking_ways/
│   ├── jds/
│   ├── recruiter_outreach_classification.md
│   └── ontology.yaml                # ← NEW: concept mapping for RAG
│
├── users/                           # ← NEW: user configs (multi-user)
│   ├── README.md
│   ├── noormanyulizarp@gmail.com/
│   │   ├── preferences.yaml         # relocation, comp, role targets
│   │   ├── profile.yaml             # PII (name, address, phone)
│   │   └── portals.yaml             # which portals they use
│   └── _template/                   # template for new users
│
├── download/                        # ← KEEP: user-scoped artifacts
│   └── <email>/
│       ├── applications/
│       ├── CV/
│       ├── CoverLetter/
│       ├── Summary/
│       ├── Profile/
│       └── general/
│
├── secrets.local/                   # ← KEEP: gitignored credentials
│   ├── <email>/
│   │   ├── credentials.json         # portal passwords
│   │   └── api_keys.json            # VPS relay API key, etc.
│   └── .gitkeep
│
├── mcp_server/                      # ← KEEP + EXTEND: MCP wrapper
│   ├── server.py                    # exposes skills as MCP tools
│   ├── README.md
│   └── config_examples/
│
├── src/                             # ← KEEP: Next.js dashboard
│   ├── app/
│   ├── components/
│   └── lib/
│
├── docs/                            # ← KEEP + ADD: architecture docs
│   ├── ARCHITECTURE.md              # this file
│   ├── MULTI_HARNESS_SYNC.md        # VPS relay design
│   ├── ROADMAP.md                   # phased plan
│   ├── SCRIPTS_INVENTORY.md         # 152 scripts categorized
│   ├── PIPELINE_STRATEGY.md         # existing
│   └── WORKDAY_APPLY.md             # existing
│
├── scripts/                         # ← LEGACY: being migrated to skills/
│   ├── apply_*.py / .js             # → skills/job-apply/
│   ├── fetch_*.py                   # → skills/job-hunt/
│   ├── generate_*.py                # → skills/cv-cl-generator/
│   ├── cred.py                      # → skills/sync/relay-client/
│   └── ...
│
├── prisma/                          # ← EXTEND: add real models
│   └── schema.prisma                # User, Application, Task, SyncLog, Knowledge
│
├── relay/                           # ← NEW: VPS relay server
│   ├── server.py                    # FastAPI app
│   ├── db.py                        # SQLite + Prisma
│   ├── routes/
│   │   ├── state.py
│   │   ├── tasks.py
│   │   ├── sync.py
│   │   └── knowledge.py
│   ├── rag/
│   │   ├── indexer.py               # FTS5 indexer for knowledge/
│   │   ├── searcher.py
│   │   └── ontology.yaml
│   ├── Dockerfile
│   └── railway.json
│
├── Caddyfile                        # ← UPDATE: add relay domain
├── railway.json                     # ← UPDATE: deploy relay
├── package.json
└── README.md
```

---

## 5. Data Flow Examples

### Example 1: Apply to a job (z.ai sandbox)

```
1. User (Bang) tells z.ai: "Apply to https://jobs.lever.co/veeva/..."
2. z.ai loads skill: skills/job-apply/SKILL.md
3. z.ai calls VPS relay: GET /state?user=noormanyulizarp@gmail.com
   → returns: current tracker, active tasks, last sync timestamp
4. z.ai fetches JD (skills/job-apply/scripts/fetch_jd.py)
5. z.ai generates dossier (skills/job-apply/scripts/build_dossier.py)
   → uses knowledge/ for company research, ATS keywords
   → uses users/<email>/preferences.yaml for comp anchor, relocation
6. z.ai fills Lever form (skills/job-apply/platforms/lever/fill.py)
7. z.ai encounters hCaptcha → STOPS, returns checkpoint to user
8. User solves captcha manually, clicks Submit
9. z.ai calls VPS relay: POST /tasks (status=applied, company=veeva, ...)
10. z.ai calls VPS relay: POST /sync (push pipeline_state.json)
11. VPS relay broadcasts to other harnesses (webhook or polling)
12. Gemini local polls VPS: GET /sync/since/<timestamp>
    → sees new application, updates local tracker
13. Claude Desktop (MCP) also syncs, dashboard reflects new state
```

### Example 2: Generate CV (Gemini local)

```
1. User tells Gemini: "Generate CV for Kredivo SEIT role"
2. Gemini loads skill: skills/cv-cl-generator/SKILL.md
3. Gemini calls VPS relay: GET /knowledge?q=kredivo+fintech+data+pipeline
   → VPS RAG returns: knowledge/hacking_ways/lever_tips.md,
     knowledge/companies_target.md (Kredivo entry),
     previous Kredivo dossier (if exists)
4. Gemini reads users/<email>/profile.yaml
5. Gemini reads existing CV templates (download/<email>/CV/SDET/)
6. Gemini generates new CV using templates + JD + knowledge
7. Gemini saves to download/<email>/CV/SDET/CV_Noorman_SDET_Kredivo_v2.pdf
8. Gemini git push (if code changes) + VPS sync (artifact metadata)
9. Other harnesses see new CV via VPS sync
```

### Example 3: Interview prep (Claude Desktop via MCP)

```
1. User tells Claude: "Prep for Veeva interview"
2. Claude calls MCP tool: search_knowledge("veeva interview mobile qa")
3. MCP server calls VPS relay: GET /knowledge?q=veeva+interview+mobile+qa
4. VPS RAG searches FTS5 index + ontology expansion
   → returns: skills/interview-prep/templates/,
     previous Veeva dossier, glassdoor data
5. Claude generates interview_questions.md
6. Claude saves to download/<email>/applications/veeva/materials/
7. Claude VPS sync: other harnesses see new prep doc
```

---

## 6. Technology Choices

| Concern | Choice | Why |
|---|---|---|
| **Relay server** | FastAPI (Python) | Same language as scripts, async, lightweight |
| **Relay DB** | SQLite (WAL mode) | Simple, file-based, no separate DB server |
| **RAG** | SQLite FTS5 + YAML ontology | No vector DB needed at this scale |
| **Sync protocol** | REST + polling (with optional webhooks) | Simple, works through firewalls |
| **Auth** | Per-user API key (Bearer token) | Simple, revocable, no OAuth complexity |
| **Dashboard** | Next.js 16 (existing) | Already built, just extend |
| **MCP** | FastMCP (existing) | Already built, just add tools |
| **Deployment** | Railway (relay) + Vercel (dashboard) + GitHub Pages (public) | Existing setup, extend |
| **CI/CD** | GitHub Actions (existing) | Already syncs static reports |

### What we explicitly DON'T use

- ❌ Vector DB (Pinecone, Weaviate, Chroma) — overkill for <1000 docs
- ❌ Message queue (RabbitMQ, Redis) — polling is fine at this scale
- ❌ Kubernetes — single VPS is enough
- ❌ GraphQL — REST is simpler, sufficient
- ❌ Microservices — monolithic FastAPI is fine

---

## 7. Migration Strategy

We **don't** rewrite everything from scratch. We **incrementally** migrate:

1. **Phase 1** (Week 1-2): Add `users/` system, generalize scripts to read `--user` flag
2. **Phase 2** (Week 3-4): Build VPS relay MVP, sync tracker state
3. **Phase 3** (Week 5-6): Migrate scripts into `skills/` (keep `scripts/` as symlink)
4. **Phase 4** (Week 7-8): Add RAG layer (FTS5 + ontology)
5. **Phase 5** (Week 9-10): Update dashboard for multi-user + sync status

**At every phase, the existing functionality keeps working.** No big-bang rewrite.

---

## 8. Open Questions

These need user decision before Phase 1:

1. **VPS specs** — what VPS does Bang have? (CPU, RAM, location)
2. **Domain** — does Bang have a domain for the relay? (e.g., `relay.aplicator.dev`)
3. **Multi-user priority** — is multi-user needed now, or future? (affects Phase 1 scope)
4. **Gemini local setup** — is Gemini running on Bang's laptop? Or a separate server?
5. **Public/private split** — should skills/ be public (open source) or private?

See `docs/MULTI_HARNESS_SYNC.md` for detailed sync design.
See `docs/ROADMAP.md` for phased plan.
See `docs/SCRIPTS_INVENTORY.md` for current scripts categorization.
