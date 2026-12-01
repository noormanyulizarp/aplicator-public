# Roadmap — Aplicator Platform Development

**Status:** Proposal — 2026-12-01
**Duration:** 10 weeks (5 phases × 2 weeks), adjustable
**Principle:** Every phase ships working software. No big-bang rewrite. Existing functionality never breaks.

---

## Phase Overview

```
Phase 1          Phase 2          Phase 3          Phase 4          Phase 5
Foundation  ──▶  Sync MVP   ──▶  Skills      ──▶  RAG Layer   ──▶  Dashboard
(Week 1-2)       (Week 3-4)       Refactor         + Ontology       + Polish
                                  (Week 5-6)       (Week 7-8)       (Week 9-10)

Users system     VPS relay       scripts/ →       FTS5 index       Multi-user UI
Generalize CLI   Task queue      skills/          Ontology YAML    Sync status UI
Script docs      Sync client     MCP v2 tools     RAG API          Task board
```

---

## Phase 1 — Foundation: Generalize + Document (Week 1-2)

**Goal:** Any harness can use the repo with any user, and can find its way around.

### Deliverables

1. **`users/` system**
   - `users/_template/` (preferences.yaml, profile.yaml, portals.yaml)
   - `users/noormanyulizarp@gmail.com/` (migrated from `knowledge/bang_preferences.md` + `secrets.local/profile.json`)
   - Loader: `skills/sync/relay-client/user_loader.py` (or keep `scripts/cred.py` extended)

2. **Generalize hardcoded paths**
   - Audit: `rg "noormanyulizarp@gmail.com" scripts/ src/ mcp_server/` → 50+ hits
   - Replace with: `USER_EMAIL` env var / `--user` flag → resolve to `users/<email>/` + `download/<email>/`
   - Scripts still default to Bang (backward compat)

3. **Script categorization → `docs/SCRIPTS_INVENTORY.md`** (see that file)
   - All 152 scripts categorized: keep / merge / archive / delete

4. **Every kept script gets a header docstring** (usage, inputs, outputs, platform)

5. **`skills/README.md` + skeleton** (structure only, no code yet)

### Exit criteria
- [ ] `python scripts/apply_tracker.py add --user <email> ...` works for a new user
- [ ] Zero hardcoded `noormanyulizarp@gmail.com` outside `users/` and `download/`
- [ ] SCRIPTS_INVENTORY.md merged, every script tagged

---

## Phase 2 — Sync MVP: VPS Relay (Week 3-4)

**Goal:** Two harnesses see the same state, tasks don't collide.

### Deliverables

1. **Relay server** (`relay/`)
   - FastAPI + SQLite (WAL) + auth (API keys)
   - Endpoints: `/health`, `/state`, `/tasks` (CRUD + claim/heartbeat), `/sync/push`, `/sync/pull`, `/sync/full`
   - Stale-claim auto-revert cron (1 min)
   - Deploy: Railway first (`railway.json` already exists), VPS mirror (systemd + Caddy route `relay.<domain>`)

2. **Client library** (`skills/sync/relay-client/relay.py`)
   - `RelayClient.for_user(email)` — reads API key from `secrets.local/<email>/api_keys.json`
   - `claim_next_task()`, `heartbeat()`, `complete_task()`, `push_changes()`, `pull_since()`, `full_snapshot()`
   - Works from any Python-capable harness; thin enough to curl from MCP/JS

3. **Tracker sync**
   - `apply_tracker.py` emits change events → relay
   - Any harness pulls → tracker CSV reconciled

4. **MCP v1.5**
   - New tools: `claim_task`, `push_state`, `pull_state`, `list_tasks`

### Exit criteria
- [ ] z.ai sandbox creates task "apply to X" → Gemini local claims + completes it → z.ai sees done
- [ ] Kill a harness mid-task → task auto-reverts to open in ≤6 min
- [ ] Second claim attempt on claimed task → 409 Conflict

---

## Phase 3 — Skills Refactor (Week 5-6)

**Goal:** 152 scattered scripts → 5 discoverable skills. Any harness reads SKILL.md and knows what to do.

### Deliverables

1. **Migrate scripts into skill modules** (per SCRIPTS_INVENTORY.md mapping):

   ```
   skills/
   ├── job-hunt/         ← fetch_*.py, scan_jobs, filter_*, li_*, leads pipeline
   ├── job-apply/        ← apply_*, workday_*, lever_*, breezy_apply, greenhouse fills
   │   └── platforms/{greenhouse,lever,workday,breezy,ashby}/
   ├── cv-cl-generator/  ← generate_cv*, gen_cl_*, tailor_cv, build_*_dossier
   ├── interview-prep/   ← interview_questions templates, generate_beed_interview_prep
   └── sync/             ← cred.py, relay-client/
   ```

2. **Each SKILL.md** (manifest): purpose, triggers ("when user says X"), scripts, inputs/outputs, platform-specific notes, checkpoint policy (human-in-the-loop for captcha/submit)

3. **Legacy bridge:** `scripts/` keeps thin wrappers (or symlinks) for 4 weeks, then archived to `scripts/_archive/`

4. **MCP v2:** tools re-exposed from skills (parse_jd, tailor_cv, fetch_jd, apply_to_job, claim_task, …)

### Exit criteria
- [ ] A fresh harness (no context) reads `skills/job-apply/SKILL.md` and successfully fills a Lever form
- [ ] `scripts/` contains only wrappers + archive
- [ ] MCP server passes tool tests

---

## Phase 4 — RAG Layer + Ontology (Week 7-8)

**Goal:** Harnesses can *search* knowledge semantically, not just read files.

### Deliverables

1. **Indexer** (`relay/rag/indexer.py`)
   - Walks `knowledge/` + `skills/*/knowledge/` + `download/<email>/applications/*/materials/*.md`
   - SQLite FTS5 index (title, body, tags, source_path, updated_at)
   - Re-index on `POST /knowledge` or webhook on git push

2. **Ontology** (`knowledge/ontology.yaml`)
   ```yaml
   concepts:
     qa_engineer: [sdet, "software engineer in test", "test automation engineer", qa]
     fintech: [payments, lending, bnpl, wallet, "go pay", gopay]
     data_pipeline: [etl, elt, bigquery, redshift, airflow, dataflow]
     ...
   ```
   - Query expansion: "sdet" also matches "software engineer in test"

3. **Search API:** `GET /knowledge?q=...&tags=...&limit=5` → ranked snippets + source paths

4. **MCP tool:** `search_knowledge(query)` (replaces the current grep-based one)

5. **Optional (stretch):** embeddings cache (single table, local model or API) — only if FTS5 recall proves insufficient

### Exit criteria
- [ ] `search_knowledge("fintech data pipeline QA")` returns Kredivo dossier + GoPay CV bullets
- [ ] Index rebuild < 10s for full corpus

---

## Phase 5 — Dashboard + Polish (Week 9-10)

**Goal:** Visualize multi-user, tasks, sync. Keep + improve Next.js, static site, pipelines.

### Deliverables

1. **Prisma schema v2:** `User, Application, Task, SyncEvent, KnowledgeDoc` (replaces boilerplate User/Post)
2. **Dashboard tabs:** Overview (+sync health), Tasks (kanban: open/claimed/done), Applications (from relay), Knowledge (RAG search UI), CVs, History
3. **Static site pipeline:** keep `generate_static_site.py` → GitHub Pages public mirror (already works — extend with task stats)
4. **Rails note:** no Rails app exists — the "rails" Bang remembers is the Next.js dashboard; keep and improve that
5. **Docs pass:** README rewrite pointing at skills/ + relay; ARCHITECTURE/SYNC/ROADMAP updated to "as-built"
6. **Onboarding guide:** `users/README.md` → new-user quickstart (works for a second user end-to-end)

### Exit criteria
- [ ] Dashboard shows live task board fed by relay
- [ ] Public mirror auto-updates on push (regression-checked)
- [ ] A second test user can be onboarded in < 10 min

---

## Continuous tracks (all phases)

| Track | Cadence |
|---|---|
| **Commits** | Every working session ends with commit (+push when auth available) |
| **Screenshots as audit** | Every apply checkpoint screenshot → `download/<email>/applications/<co>/screenshots/` |
| **Secrets discipline** | Nothing sensitive ever enters git; `secrets.local/` recreated-on-recycle runbook |
| **Public/private split** | Public mirror gets reports only; state/secrets stay private |

---

## Phase 0 backlog (quick wins, can slot in anytime)

1. `git push` auth for z.ai sandbox (fresh scoped PAT, used once, then revoke) — unblocks the push failures we keep hitting
2. `secrets.local/` backup blob (encrypted, kept by Bang) to speed sandbox-recycle recovery
3. Fix `04_salary_anchor.md` in kredivo dossier (currently contains FxPro content — copy-paste error)
4. Delete dead one-off scripts flagged "delete" in SCRIPTS_INVENTORY.md
