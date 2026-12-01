# Multi-Harness Sync — VPS Relay Design

**Status:** Design proposal — 2026-12-01
**Critical question this answers:** *How do 2-3+ AI harnesses (z.ai sandbox, Gemini local, Claude Desktop, Cursor, etc.) stay in sync without interfering with each other?*

---

## 1. The Problem

Bang works across multiple AI harnesses:

| Harness | Environment | Lifetime | Strengths |
|---|---|---|---|
| **z.ai sandbox** | Ephemeral Linux VM | Recycled between messages | Has Playwright, Python, browsers, Gmail/Drive plugins |
| **Gemini local** | Bang's laptop | Persistent | Local files, real browser, real IP, no captcha issues |
| **Claude Desktop / Cursor** | Bang's laptop via MCP | Persistent | Deep reasoning, code editing, MCP tools |
| **(future)** Any other harness | — | — | Model-agnostic by design |

Without sync, each harness has its own idea of state:
- z.ai applies to Veeva → Gemini doesn't know
- Gemini updates tracker CSV → z.ai's copy is stale
- Claude preps interview for Kredivo → z.ai regenerates the same prep
- Two harnesses apply to the same job → duplicate application, looks desperate/spammy

**Goal:** All harnesses see the same source of truth, tasks don't collide, work isn't duplicated.

---

## 2. Design Options Considered

### Option A: Pure Git sync (what we have now)

```
z.ai sandbox ──push──▶ GitHub ◀──pull── Gemini local
```

**Pros:** Versioned, free, already set up.
**Cons:**
- Slow (minutes, not seconds)
- No task queue — can't say "harness 2, please apply to X"
- Merge conflicts when two harnesses push simultaneously
- z.ai sandbox loses uncommitted state on recycle (`secrets.local/` gets wiped)
- No real-time conflict detection

**Verdict:** Good for code, insufficient for live state.

### Option B: Full peer-to-peer (each harness runs a server)

```
z.ai ──▶ Gemini local ◀──▶ Claude
   └───────▶ Claude
```

**Pros:** No single point of failure.
**Cons:**
- z.ai sandbox can't accept inbound connections (ephemeral, behind NAT)
- Gemini local may be behind home firewall
- Complex mesh routing, auth, discovery

**Verdict:** Technically infeasible — harnesses can't all listen.

### Option C: Central relay on always-on server (VPS/Railway) ← **CHOSEN**

```
z.ai sandbox ──┐                              ┌── Gemini local
               │   ┌──────────────────┐       │
               ├──▶│  VPS RELAY       │◀──────┤
               │   │  (FastAPI+SQLite)│       │
Claude/MCP ────┼──▶│  always-on       │◀──────┼─── (future harnesses)
               │   └──────────────────┘       │
               │          │                   │
               │          ▼                   │
               │      GitHub (git)            │
               │   (code + knowledge)         │
               └──────────────────────────────┘
```

**Pros:**
- One place that's always reachable (public URL)
- SQLite = single source of truth for live state
- Task queue built-in (harness A creates task, harness B picks it up)
- Git still handles code (relay doesn't store code, just state)
- Bang already has VPS + Railway account

**Cons:**
- Single point of failure → mitigated by graceful degradation (P6 in ARCHITECTURE.md)
- One more thing to maintain → mitigated by systemd auto-restart + Railway free tier

**Verdict:** Best fit. Simple, feasible, works through firewalls/NAT.

---

## 3. Relay API Design

### 3.1 Base URL & Auth

```
https://relay.<your-domain>/v1          (VPS, Caddy TLS)
or https://aplicator-relay.up.railway.app/v1   (Railway fallback)
```

**Auth:** Bearer token per user.
- Generated on first `POST /users/register`
- Stored in `secrets.local/<email>/api_keys.json` (gitignored)
- Revocable via `POST /users/<email>/rotate-key`

```
Authorization: Bearer <api-key>
```

### 3.2 Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/state` | Full current state: tracker, active tasks, last sync |
| `POST` | `/tasks` | Create a task (e.g., "apply to <url>") |
| `GET` | `/tasks?status=open` | List tasks (filterable) |
| `PATCH` | `/tasks/:id` | Update task status (claimed/in_progress/done/failed) |
| `POST` | `/sync/push` | Push local state changes (tracker rows, pipeline_state) |
| `GET` | `/sync/pull?since=<iso-ts>` | Pull changes since timestamp |
| `POST` | `/sync/full` | Full state snapshot (recovery after sandbox recycle) |
| `GET` | `/knowledge?q=<query>` | RAG search over knowledge base |
| `POST` | `/knowledge` | Add/update knowledge doc (triggers re-index) |
| `GET` | `/users/me` | Verify API key, get user profile |
| `GET` | `/health` | Liveness probe (for uptime monitoring) |

### 3.3 Task Lifecycle (conflict prevention)

This is the **core anti-interference mechanism**:

```
                    ┌─────────┐
                    │  open   │  ← created by any harness or by Bang
                    └────┬────┘
                         │ PATCH /tasks/:id {status: claimed, claimed_by: harness_id}
                         ▼
                    ┌──────────┐
        heartbeat ─▶│ claimed  │──(no heartbeat 5 min? → auto-revert to open)
                    └────┬─────┘
                         │ PATCH {status: in_progress}
                         ▼
                    ┌─────────────┐
                    │ in_progress │──(heartbeat every 60s)
                    └────┬────────┘
              ┌─────────┴─────────┐
              ▼                   ▼
        ┌──────────┐        ┌─────────┐
        │   done   │        │  failed │──(optional: revert to open with retry count)
        └──────────┘        └─────────┘
```

**Rules:**
1. Only the harness that `claimed` a task can move it to `in_progress`/`done` (enforced by `claimed_by` field)
2. Heartbeat every 60s while `claimed`/`in_progress` — stale claim (5 min no heartbeat) auto-reverts to `open` so another harness can pick it up
3. `POST /tasks` with same `dedupe_key` (e.g., `apply:veeva:1d0dc58c`) returns 409 Conflict → prevents two harnesses applying to the same job
4. All state mutations are append-only events in `sync_log` table → any harness can reconstruct history

### 3.4 Sync Protocol (push/pull)

**Push (harness → relay):**
```json
POST /v1/sync/push
{
  "harness_id": "zai-sandbox-01",
  "changes": [
    {"type": "application", "op": "upsert", "data": {"company": "veeva", "role": "...", "status": "applied"}},
    {"type": "artifact", "op": "add", "data": {"path": "download/<email>/applications/veeva/materials/JD.md", "sha256": "..."}}
  ]
}
```

**Pull (relay → harness):**
```json
GET /v1/sync/pull?since=2026-12-01T04:00:00Z
{
  "changes": [...],
  "server_time": "2026-12-01T04:30:00Z"
}
```

**Conflict resolution:** Last-write-wins per entity (tracker row, task). For files (CV, dossier), the file lives in git — relay only stores metadata (path + sha256). If two harnesses edit the same markdown file, git merge handles it (or last-push-wins with a warning in `sync_log`).

### 3.5 Heartbeat & Stale Recovery

```
relay (cron, every minute):
  UPDATE tasks SET status='open', claimed_by=NULL
  WHERE status IN ('claimed','in_progress')
    AND updated_at < now() - interval '5 minutes';
```

This means:
- z.ai sandbox recycled mid-task → task auto-reverts → Gemini can pick it up
- Laptop offline mid-task → same
- No task is ever permanently stuck

---

## 4. What Syncs vs What Doesn't

| Data | Synced via relay? | Synced via git? | Notes |
|---|---|---|---|
| **Task queue** (apply to X, generate CV) | ✅ core purpose | ❌ | Live state only |
| **Tracker** (applications list) | ✅ `/sync/push` | ⚠️ CSV backup in repo | Relay is source of truth |
| **pipeline_state.json** per job | ✅ `/sync/push` | ✅ committed | Both |
| **Code (scripts, skills)** | ❌ | ✅ | Git is source of truth |
| **Knowledge base (markdown)** | ✅ metadata + RAG index | ✅ content | Git for content, relay for search |
| **CV/CL/dossier files** | ❌ (metadata only: path + hash) | ✅ (in `download/<email>/`) | Git stores files |
| **Credentials (passwords, API keys)** | ❌ NEVER | ❌ NEVER (gitignored) | `secrets.local/` only, per-harness |
| **Screenshots** | ❌ | ✅ | Git (they're evidence/audit) |

**Credential recovery on sandbox recycle:** This is the pain point we hit repeatedly (`secrets.local/` wiped). Solutions, in order of preference:

1. **VPS relay stores encrypted credentials** (encrypted at rest with a master key that Bang keeps in a password manager — relay can decrypt only when given the master key per-session). *(Phase 4+ — adds complexity)*
2. **Re-entry on recycle** (current, manual): Bang pastes credentials again. *(Zero effort but annoying)*
3. **Git-crypted secret** (git-crypt or SOPS on a private repo): works but risk of leak if repo ever goes public. *(Not recommended)*

Recommendation: **Option 2 now, Option 1 in Phase 4.**

---

## 5. Relay Deployment Options

| Option | Cost | Uptime | Setup effort |
|---|---|---|---|
| **Bang's VPS** (existing) | ~$5/mo (already paid) | Depends on VPS | Medium (systemd + Caddy) |
| **Railway** | Free tier (500h/mo, sleeps after 30min) | ~99%, 5s cold start | Low (one-click from repo) |
| **Render** | Free tier (similar) | ~99% | Low |
| **VPS + Railway fallback** | $5/mo + free | VPS primary, Railway failover | Medium |

**Recommendation:** Deploy to **Railway first** (lowest effort, already have railway.json + account), then mirror to **Bang's VPS** as primary once verified working. DNS: `relay.<domain>` → VPS, with Railway as automatic fallback (or vice versa).

---

## 6. Client Library (used by all harnesses)

Single Python module, `skills/sync/relay-client/relay.py`, usable by any harness:

```python
from relay import RelayClient

# Init (reads API key from secrets.local/<email>/api_keys.json)
client = RelayClient.for_user("noormanyulizarp@gmail.com")

# Claim and run a task
task = client.claim_next_task()          # atomic claim via PATCH
if task:
    client.heartbeat(task.id)            # background thread, every 60s
    result = do_apply(task.payload["url"], task.payload["cv_path"])
    client.complete_task(task.id, result=result)

# Push state
client.push_changes([{"type": "application", "op": "upsert", "data": {...}}])

# Pull state (e.g., after sandbox recycle)
state = client.full_snapshot()           # reconstructs tracker + tasks

# RAG search
docs = client.search_knowledge("veeva interview mobile qa")
```

**Model-agnostic:** any harness that can run Python (or hit REST via curl/HTTP tool) can use it. MCP server also wraps these as MCP tools (`claim_task`, `push_state`, `pull_state`, `search_knowledge`) so Claude/Cursor get them natively.

---

## 7. Non-Interference Guarantees (the "jangan saling ganggu" requirement)

| Scenario | What happens |
|---|---|
| Two harnesses try to claim the same task | Atomic claim (DB row lock) — exactly one wins, other sees 409 |
| Two harnesses apply to the same job | Dedupe key `apply:<company>:<job_id>` → second POST /tasks returns 409 |
| Harness dies mid-task (sandbox recycle) | Heartbeat stops → 5 min later task auto-reverts to `open` |
| Two harnesses edit the same tracker row | Last-write-wins (per-row), both events logged in `sync_log` |
| Two harnesses edit the same markdown file | Git merge (content) + relay metadata notes conflict |
| Relay is down | Harnesses work locally, queue changes, retry push when relay returns |
| Git push conflict (two harnesses pushed) | Standard git rebase; sync_log shows which harness pushed what |
| Bang applies manually (no harness) | `POST /tasks` from phone/CLI marks it done, all harnesses see it |

**Net effect:** the dynamic process never stops, and harnesses never duplicate or clobber each other's work.

---

## 8. Security

1. **No credentials on the relay** (Phase 1-3): relay stores zero passwords. All auth is per-user API keys.
2. **TLS everywhere** (Caddy auto-HTTPS on VPS, Railway provides TLS).
3. **API keys revocable** per user.
4. **Private repo stays private** — public mirror (`aplicator-public`) only gets curated static reports, never state or secrets.
5. **Relay DB is SQLite file on VPS** — back up via cron `sqlite3 .backup` to a private location.

---

## 9. Open Questions for Bang

1. **VPS specs + domain?** — need CPU/RAM/location + a domain (or subdomain) for the relay. If no domain: Railway URL works fine.
2. **Which harness is primary for live apply?** — Recommendation: Gemini local (real browser, real IP, no captcha) for submits; z.ai sandbox for research/dossier/generation; both claim tasks from relay.
3. **Multi-user now or later?** — If only Bang for now, Phase 1 is simpler (single hardcoded user, still generalized structure).
