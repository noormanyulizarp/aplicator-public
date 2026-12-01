# Workflow Guide — Harness Playbook

**Audience:** Any AI harness (z.ai, Gemini, Claude, Cursor, or a human with a terminal) picking up this repo with **zero conversation context**.
**Rule #0:** Read this file top-to-bottom before doing anything. It tells you what exists, when to reuse vs. update vs. create, and where every kind of data lives.
**Rule #1:** Never delete data under `download/<email>/` — everything there is documented output. Moving/adding is OK (with an index note), deleting is not.

---

## 0. Quick Start (60 seconds)

```bash
# Where am I?
cat README.md                      # dashboard overview + links
cat docs/WORKFLOW_GUIDE.md         # THIS file — how to work
cat docs/DATA_STORAGE.md           # where data lives (CV/CL/dossier)
cat docs/SCRIPTS_INVENTORY.md     # what each script does + verdicts

# What's my state?
python3 scripts/apply_tracker.py list                    # all applications
cat download/<email>/applications/*/pipeline_state.json # per-job state

# I want to apply to a job:
#   → Jump to section 2 (Apply Workflow) below
```

**The 5 generic engines (reuse these, don't write new ones):**

| Portal | Engine script | Example |
|---|---|---|
| Greenhouse | `scripts/auto_fill_greenhouse.py` | `--url "https://boards.greenhouse.io/<co>/jobs/<id>"` |
| Lever | `scripts/lever_apply.py` | `--url "https://jobs.lever.co/<co>/<id>/apply"` |
| Workday | `scripts/workday_apply.py` | `apply --url <jd-url> --host <co>.wd1.myworkdayjobs.com` |
| Breezy | `scripts/breezy_apply.py` | `--url "https://<co>.breezy.hr/p/<id>/apply"` |
| LinkedIn | `scripts/li_easy_apply.py` | LinkedIn Easy Apply flow |

---

## 1. The End-to-End Pipeline

```
 DISCOVER          DOSSIER            GENERATE           APPLY              TRACK & FOLLOW UP
┌──────────┐      ┌─────────────┐     ┌──────────────┐   ┌─────────────┐    ┌──────────────────┐
│ job URL /│─────▶│ fetch JD    │────▶│ pick CV      │──▶│ fill form    │───▶│ tracker + relay   │
│ scan     │      │ research co │     │ gen CL       │   │ checkpoint   │    │ follow-up @ 7d    │
│ shortlist│      │ fit score   │     │ form answers │   │ submit       │    │ interview prep    │
└──────────┘      │ salary      │     └──────────────┘   │ (user or --   │    └──────────────────┘
                  │ interview Qs│                        │   submit)    │
                  └─────────────┘                        └─────────────┘
 scripts:          scripts:            scripts:           scripts:          scripts:
 fetch_jobs.py     build_application_  generate_cv.py     <platform        apply_tracker.py
 li_scan_jobs.py   dossier.py          generate_cl.py    _apply.py>       gen_followup_
 filter_jobs.py    jd_parser.py        gen_apply_        + cred.py        package.py
 job_matcher.py    tailor_cv.py        formdata.py                        interview prep
                                                                       templates
 OUTPUT:           OUTPUT:             OUTPUT:             OUTPUT:            OUTPUT:
 leads/*.json      applications/<co>/  CV/<Role>/          screenshots/       tracker row +
                   materials/*.md      CoverLetter/        pipeline_state     follow-up pack
```

---

## 2. Apply Workflow (step by step)

When the user says **"apply to <URL>"**:

### Step 1 — Detect the portal (from URL pattern)

| URL pattern | Portal | Engine |
|---|---|---|
| `boards.greenhouse.io` / `job-boards.greenhouse.io` | Greenhouse | `auto_fill_greenhouse.py` |
| `jobs.lever.co` | Lever | `lever_apply.py` |
| `<co>.wd1.myworkdayjobs.com` / `wd2,wd3` | Workday | `workday_apply.py` (tenant = hostname!) |
| `<co>.breezy.hr` | Breezy | `breezy_apply.py` |
| `jobs.ashbyhq.com` | Ashby | `ashby_apply.js` |
| LinkedIn job id | LinkedIn | `li_easy_apply.py` |
| anything else | Custom | `inspect_form.js` first (read-only recon) → then extend an engine |

### Step 2 — Fetch the JD

```bash
python3 scripts/fetch_workday_jd.py --url "<url>" --out /tmp/jd.md      # Workday (SPA)
python3 scripts/fetch_breezy_jd.py --url "<url>" --out /tmp/jd.md       # Breezy (SPA)
# Greenhouse/Lever: JD is in initial HTML — WebFetch or requests is fine
```

### Step 3 — Build the dossier (research + fit + salary + interview Qs)

```bash
python3 scripts/build_application_dossier.py --jd /tmp/jd.md --company <co> --role <role>
# → download/<email>/applications/<co>/{JD.md, company_research.md, fit_analysis.md,
#    interview_questions.md, salary_anchor.md, apply_guide.md}
```

Reuse beats regenerate: **if a dossier folder already exists for that company, READ it first** — maybe 90% of the work is done (see section 4, "Reuse rules").

### Step 4 — Pick the CV + generate CL

- **Default: CV General** → `download/<email>/Profile/CV_General.pdf` (see DATA_STORAGE.md)
- **Role-tailored if available** → `download/<email>/CV/<Role>/CV_Noorman_<Role>_<Company>.pdf`
- CL generation → `scripts/generate_cl_html.py` (or reuse existing CL from `CoverLetter/<Role>/`)

### Step 5 — Fill the form (checkpoint discipline!)

```bash
# ALWAYS run fill WITHOUT --submit first:
python3 scripts/lever_apply.py --url "<apply-url>" --resume <cv-path> \
  --screenshots-dir download/<email>/applications/<co>/screenshots \
  --log /tmp/apply.log --answer "residency=None of the above"
# → fills, screenshots, STOPS before submit
```

**Hard checkpoints (never skip):**
1. Fill → screenshot → **STOP**. List all field+values to the user as text.
2. Captcha detected (hCaptcha/reCAPTCHA/Turnstile)? → **STOP, hand off to user.** Never bypass. (Lever = hCaptcha; Breezy = none; Workday = beecatcher honeypot only.)
3. Submit only after explicit user approval (`--submit` flag or user says "submit").
4. After submit: screenshot confirmation, update tracker, commit + push.

### Step 6 — Record it

```bash
python3 scripts/apply_tracker.py add --company <co> --role <role> --platform <portal> --link <url> --status applied
git add -A && git commit -m "apply(<co>): <role> submitted" && git push  # if auth available
```

---

## 3. Reusable Component Map (what to REUSE)

**If a capability exists below, do NOT write a new script. Extend the existing one.**

| Capability | Canonical file | Reuse it for |
|---|---|---|
| JD parsing | `scripts/jd_parser.py` | Any JD text → role/years/skills/gaps |
| CV tailoring plan | `scripts/tailor_cv.py` | Match CV to JD |
| Dossier build | `scripts/build_application_dossier.py` | Per-company prep pack |
| CV generation | `scripts/generate_cv.py` / `generate_cv_html.py` | docx/pdf + typography |
| CL generation | `scripts/generate_cl_html.py` | Cover letters |
| Form answers | `scripts/gen_apply_formdata.py` | Custom question answers |
| Tracker | `scripts/apply_tracker.py` | Application CRUD (CSV) |
| Credentials | `scripts/cred.py` | Per-portal vault (gitignored `secrets.local/`) |
| Stealth browser | `scripts/stealth_browser.py` | Anti-bot browser context |
| Form recon | `scripts/inspect_form.js` / `inspect_greenhouse_batch.py` | Read-only form discovery |
| Greenhouse fill | `scripts/auto_fill_greenhouse.py` | All Greenhouse jobs |
| Lever fill | `scripts/lever_apply.py` | All Lever jobs (Veeva pattern) |
| Workday fill | `scripts/workday_apply.py` | All Workday tenants (Rakuten pattern) |
| Breezy fill | `scripts/breezy_apply.py` | All Breezy jobs (Kredivo pattern) |
| Static site | `scripts/generate_static_site.py` | Public mirror regeneration |
| Follow-up gen | `scripts/gen_followup_package.py` | 7-day nudges |
| MCP wrapper | `mcp_server/server.py` | Expose all above as MCP tools |

**Company-specific one-offs (`apply_okta_*.js`, `apply_figma_*.js`, …)** are *executed history*, not engines. Their data lives in dossiers; don't copy their code for new jobs — use the generic engines.

---

## 4. Reuse vs. Update vs. Create — decision rules

```
User asks for something related to a job/company
│
├─ Dossier exists for company? (download/<email>/applications/<co>/)
│   ├─ YES → READ it. Reuse materials as-is.
│   │        New posting, same company? → copy dossier, update JD.md + fit only.
│   └─ NO  → build with build_application_dossier.py
│
├─ Need to fill a form?
│   ├─ Portal engine exists (§3)? → REUSE engine + --answer flags for specifics
│   ├─ Same portal, new quirk (field type we've never seen)?
│   │      → UPDATE the engine (add selector strategy), keep old strategies,
│   │        document the quirk in the engine's docstring + skills/<x>/SKILL.md
│   └─ New portal entirely?
│          → 1) recon with inspect_form.js  2) check captcha (network monitor)
│            3) write platforms/<new>/fill.py following engine conventions
│            4) log it in SCRIPTS_INVENTORY.md
│
├─ Need a CV/CL?
│   ├─ Exists for <Company><Role>? → REUSE (regenerating wastes effort)
│   ├─ JD changed materially? → regenerate tailored variant (v2 suffix)
│   └─ User asked "use my general CV"? → Profile/CV_General.pdf, no generation
│
└─ Need a new capability not in §3?
    → CREATE it ONCE as a generic engine (parameterized by --user/--url/--dossier),
      never as a per-company copy. Add to §3 + SCRIPTS_INVENTORY.md.
```

**Update discipline (so scripts stay reusable):**
- Every engine keeps a **fallback chain** of selector strategies (we already do this: force-click → overlay → JS → keyboard). Append new strategies; don't remove old ones.
- Every engine reads user data from `users/` + `secrets.local/` — never hardcode names/emails.
- Every engine writes screenshots to the per-application `screenshots/` dir.
- Quirks discovered live in the engine docstring + `knowledge/hacking_ways/<portal>_tips.md`.

---

## 5. Data storage rules (short version — full spec in DATA_STORAGE.md)

| What | Where |
|---|---|
| CV **General** (the user's master CV) | `download/<email>/Profile/CV_General.pdf` |
| CV **tailored** (per company) | `download/<email>/CV/<Role>/CV_Noorman_<Role>_<Company>.pdf` |
| Cover letter | `download/<email>/CoverLetter/<Role>/CL_<Company>_<Role>.pdf` |
| LinkedIn summary | `download/<email>/Summary/<Role>/LinkedIn_Summary_<Role>.md` |
| Dossier (JD, research, fit, salary, interview Qs) | `download/<email>/applications/<company>/materials/` |
| Apply screenshots (audit trail) | `download/<email>/applications/<company>/screenshots/` |
| Form answers per job | `download/<email>/applications/<company>/materials/form_answers.json` |
| Credentials (gitignored!) | `secrets.local/<email>/credentials.json` |
| Tracker | `knowledge/apply_tracker.csv` (+ relay when Phase 2 lands) |

---

## 6. Session hygiene (every harness, every session)

1. **Start:** read this guide + `git pull` (if auth) + `apply_tracker.py list`
2. **During:** checkpoint discipline (§2 step 5); screenshot everything; never log secrets
3. **End:** update tracker → `git add -A && git commit` (+ push if auth) → summary to user

## 7. When things go wrong

| Symptom | Fix |
|---|---|
| Sandbox recycled, `secrets.local/` gone | Re-create from `users/README.md` §template + user re-pastes password (Phase 4 adds encrypted relay backup) |
| `git push` fails (no auth) | Commit locally; tell user to push, or ask for fresh scoped PAT (use once, then user revokes) |
| Lever submit doesn't fire | hCaptcha — hand off to user (see MULTI_HARNESS_SYNC.md constraints) |
| Breezy says "already applied" | Duplicate detection — check tracker, maybe user applied before; don't re-submit |
| Workday radio not clicking | Workday uses value=true/false not label text — see `workday_apply.py` click_radio |
| New captcha on a portal | Add to portal's engine notes + `hacking_ways/<portal>_tips.md` |
