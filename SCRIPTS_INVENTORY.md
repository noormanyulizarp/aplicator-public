# Scripts Inventory — 152 Scripts Categorized

**Generated:** 2026-12-01
**Purpose:** Map every script to its future home in `skills/`, with a keep/merge/archive/delete verdict. This feeds Phase 3 (Skills Refactor) in `ROADMAP.md`.

**Counts:** 97 Python + 45 JS + 10 Shell = 152 scripts (+ fonts/, jobdata/, greenhouse_jobs/, research/ data dirs — not scripts).

---

## Legend

- **KEEP** → migrate as-is (maybe light cleanup) into the target skill
- **MERGE** → fold into a platform-generic script (delete the per-company copy after)
- **ARCHIVE** → move to `scripts/_archive/` (historical value, no longer runnable)
- **DELETE** → one-off, superseded, or dead — remove
- **CORE** → becomes a shared library/util imported by many skills

---

## 1. Credentials & User System (→ `skills/sync/`)

| Script | Verdict | Notes |
|---|---|---|
| `cred.py` | **CORE** | Per-portal vault loader (workday:host isolation). Extend: multi-user `--user`, non-workday portals |
| `workday_apply.py` | **KEEP** | Unified Workday CLI (apply/signin/list-portals/add-portal). Target: `skills/job-apply/platforms/workday/` |

## 2. Job Discovery / Hunting (→ `skills/job-hunt/`)

| Script | Verdict | Notes |
|---|---|---|
| `fetch_jobs.py` | **KEEP** | Generic job fetcher |
| `fetch_all_open.py` | **KEEP** | Broad fetch across portals |
| `fetch_greenhouse_broad.py` | **MERGE** → `fetch_jobs.py --platform greenhouse` | |
| `fetch_gh_round2.py` | **MERGE** → same | Round-2 greenhouse fetch |
| `fetch_ashby.py` / `fetch_ashby_broad.py` | **MERGE** → `--platform ashby` | |
| `fetch_final_candidates.py` | **MERGE** → triage pipeline | |
| `fetch_qa_with_content.py` | **MERGE** → `fetch_jobs.py --role qa --with-content` | |
| `scan_jobs.py` | **KEEP** | Portal scanner |
| `job_apis.py` | **CORE** | Shared job-board API client |
| `job_verifier.py` | **KEEP** | Verify job still open |
| `job_matcher.py` | **KEEP** | JD ↔ profile matching |
| `test_job_matcher.py` | **KEEP** | Unit test (move with matcher) |
| `challenge_finder.py` | **KEEP** | Find challenge/verification requirements |
| `filter_qa_jobs.py` / `filter_eu_qa.py` / `filter_applyable.py` | **MERGE** → `filter_jobs.py --role qa --region eu --applyable` | |
| `reclassify.py` | **MERGE** → triage | |
| `triage_shortlist.py` | **KEEP** | Shortlist scoring |
| `parse_jobsearch.py` | **KEEP** | Parse search dumps |
| `run_searches.py` / `run_searches2.py` / `run_searches_serial.py` / `jobsearch_parallel.sh` | **MERGE** → `run_searches.py --mode parallel\|serial` | |
| `li_scan_jobs.py` | **KEEP** | LinkedIn scanner |
| `li_job_detail.py` | **KEEP** | LinkedIn JD detail |
| `li_easy_apply.py` | **KEEP** | LinkedIn Easy Apply flow |
| `li_pipeline.py` | **KEEP** | LinkedIn leads pipeline |
| `stealth_browser.py` | **CORE** | Stealth browser factory (used by li_* + applies) |
| `test_stealth_browser.py` | **KEEP** | Test for above |

## 3. Job Apply — Platform Engines (→ `skills/job-apply/platforms/<name>/`)

### Greenhouse
| Script | Verdict |
|---|---|
| `auto_fill_greenhouse.py` | **KEEP** (engine) |
| `inspect_greenhouse_batch.py` | **KEEP** (read-only form inspector) |
| `inspect_greenhouse_submit.py` | **KEEP** |
| `greenhouse_mcp_server.py` | **MERGE** → `mcp_server/` (single server) |
| `probe_more_gh.py` | **MERGE** → inspector |

### Lever
| Script | Verdict |
|---|---|
| `lever_apply.py` | **KEEP** (engine — used for Veeva) |
| `auto_fill_lever.py` | **MERGE** → `lever_apply.py` |
| `fetch_lever_form.py` | **KEEP** (form recon) |
| `lever_submit_final.py` | **MERGE** → `lever_apply.py --submit` |
| `lever_submit_network.py` | **ARCHIVE** (was captcha debugging) |
| `debug_lever_submit.py` | **ARCHIVE** |

### Workday
| Script | Verdict |
|---|---|
| `workday_apply.py` | **KEEP** (unified engine) |
| `workday_apply_step1_modal.py` | **ARCHIVE** (superseded by unified) |
| `workday_apply_step2_create_account.py` | **ARCHIVE** |
| `workday_apply_step2_signin.py` | **ARCHIVE** |
| `workday_apply_step3_signin_with_new.py` | **ARCHIVE** |
| `workday_apply_step4_fill_myinfo.py` | **ARCHIVE** |
| `workday_apply_resume_step1.py` | **ARCHIVE** |
| `open_workday_apply.py` | **ARCHIVE** (first recon script) |
| `fetch_workday_jd.py` | **KEEP** (JD fetch — SPA-safe) |
| `debug_radio.py` | **ARCHIVE** |

### Breezy
| Script | Verdict |
|---|---|
| `breezy_apply.py` | **KEEP** (engine — used for Kredivo) |
| `fetch_breezy_form.py` | **KEEP** (form recon + captcha check) |
| `fetch_breezy_jd.py` | **KEEP** (JD fetch) |

### Ashby
| Script | Verdict |
|---|---|
| `ashby_test.js` / `ashby_test2.js` / `ashby_test3.js` | **MERGE** → one `ashby_apply.js` engine |

### Form recon (generic)
| Script | Verdict |
|---|---|
| `inspect_form.js` | **KEEP** |
| `inspect_react_select.js` / `2` / `3` | **MERGE** → one util |
| `inspect_okta_dom.js` / `inspect_mariadb_dropdowns.py` | **MERGE** → `inspect_form.js` |

## 4. Job Apply — Per-Company One-Offs (→ all MERGE into platform engines, then DELETE)

All of these are "apply to company X posting Y" scripts that encode data which now lives in dossiers. Each becomes: `python skills/job-apply/apply.py --dossier <path>`.

| Script | Platform | Verdict |
|---|---|---|
| `apply_bvnk_4608564101.js` (+ `enumerate_bvnk.js`, `run_bvnk_preview.js`) | Greenhouse | **MERGE** + DELETE |
| `apply_bybit_5026957101.js` | Greenhouse | **MERGE** + DELETE |
| `apply_capco_8241885.js` | Greenhouse | **MERGE** + DELETE |
| `apply_dotmatics_4753907005.js` / `4753940005` / `4757201005` | Greenhouse | **MERGE** + DELETE (×3) |
| `apply_figma_6253961004.js` | Greenhouse | **MERGE** + DELETE |
| `apply_fxpro_5015908101.js` (+ `fxpro_apply_automation.js`, `run_fxpro_preview.js`) | Greenhouse | **MERGE** + DELETE |
| `apply_helsing_4989531101.js` / `5026473101` (+ `helsing_diag.js`) | Greenhouse | **MERGE** + DELETE |
| `apply_kredivo_seit_data_team.js` | Breezy | **MERGE** + DELETE (breezy_apply.py already superseded it) |
| `apply_mariadbplc_4962480101.js` (+ `submit_mariadb.py`, `test_mariadb_submit.py`) | Greenhouse | **MERGE** + DELETE |
| `apply_okta_8301847.js` (+ `run_okta_preview.js`, `inspect_okta_dom.js`) | Greenhouse | **MERGE** + DELETE |
| `apply_pleased_4882325101.js` | Greenhouse | **MERGE** + DELETE |
| `apply_prolific_4933724101.js` | Greenhouse | **MERGE** + DELETE |
| `apply_xebiacee_5836999004.js` / `6229329004` | Greenhouse | **MERGE** + DELETE (×2) |
| `apply_pipeline.py` | **KEEP** as orchestrator (task queue client later) |
| `*_data.json` (7 files) | **MERGE** → dossier `form_answers.json` |

## 5. Dossier / CV / CL / Summary Generation (→ `skills/cv-cl-generator/` + `skills/interview-prep/`)

| Script | Verdict | Notes |
|---|---|---|
| `jd_parser.py` | **CORE** | JD → structured insights (MCP tool already wraps) |
| `tailor_cv.py` | **CORE** | Tailoring planner (MCP tool wraps) |
| `build_application_dossier.py` | **KEEP** | Generic dossier builder |
| `build_rakuten_viki_dossier.py` | **MERGE** → generic builder (per-company → data-driven) |
| `build_50jobs_deliverable.py` | **ARCHIVE** | One-off deliverable |
| `build_final.py` / `build_final_v2.py` | **ARCHIVE** | One-off |
| `generate_cv.py` / `generate_cvs.py` / `generate_cv_html.py` | **MERGE** → `generate_cv.py --template html\|docx` | |
| `generate_cl_html.py` | **MERGE** → CL generator | |
| `generate_cover_letters_summaries.py` | **MERGE** | |
| `generate_*_application.py` (beed, bonapolia, bvnk, dnainc, fxpro, hitachi, kredivo, launchist, lokki, teksystems) — 10 scripts | **MERGE** → one `generate_application.py --dossier <path>` | Per-company data → dossier JSON |
| `gen_cv_*.js` (bvnk, fxpro, helsing, okta) + `gen_cv_cl_dotmatics.js` + `gen_cv_apply_batch.js` | **MERGE** → JS CV gen lib | |
| `gen_cl_*.js` (bvnk, fxpro, helsing, okta) + `gen_cl_apply_batch.js` | **MERGE** → JS CL gen lib | |
| `gen_apply_formdata.py` | **MERGE** → form answer generator | |
| `generate_beed_interview_prep.js` / `generate_beed_interview_prep_id.js` | **KEEP** → `skills/interview-prep/` (generic template) | |
| `gen_followup_package.py` | **KEEP** → interview-prep | Follow-up email packs |
| `extract_cv_typography.py` | **KEEP** | Font-matching utility (Aileron) |
| `patch_cl_upload.py` | **ARCHIVE** | |
| `generate_ajaib_reply.py` / `generate_glenn_reply.py` / `generate_shine_answer.py` / `generate_shine_motivation_final.py` | **MERGE** → `skills/interview-prep/generate_reply.py` | Recruiter reply templates |

## 6. Tracker & Reporting (→ `skills/sync/` + `generate_reports.py`)

| Script | Verdict |
|---|---|
| `apply_tracker.py` | **CORE** (MCP wraps it) — add relay push/pull |
| `update_tracker_apply11.py` | **MERGE** → tracker |
| `commit_apply_per_job.sh` | **KEEP** |
| `generate_reports.py` / `generate_markdown_report.py` | **KEEP** |
| `generate_static_site.py` / `generate_static_report.py` | **KEEP** (public mirror pipeline) |
| `patch_readme_deployments.py` | **KEEP** |
| `verify_outputs.py` / `verify_apply_batch.js` / `inspect_apply_batch.py` | **MERGE** → `verify_outputs.py` |

## 7. Infra / Deploy / Repo (→ `scripts/` root or `relay/`)

| Script | Verdict |
|---|---|
| `vps_setup.sh` | **KEEP** (update for relay) |
| `init_repo.sh` | **KEEP** |
| `push_to_github.sh` / `push_changes.sh` | **KEEP** |
| `sync_static_report.sh` / `sync_public_cv.sh` | **KEEP** (CI pipeline) |
| `start_mcp_http.sh` | **KEEP** |
| `inspect_smoke_test_local.sh` | **KEEP** (CI smoke test) |

---

## Summary Table

| Category | Count | Keep | Merge | Archive | Delete |
|---|---|---|---|---|---|
| Credentials/user | 2 | 2 | 0 | 0 | 0 |
| Job hunt | 27 | 14 | 11 | 0 | 2 |
| Apply engines (platform) | 24 | 11 | 6 | 7 | 0 |
| Apply one-offs (per-company) | ~30 | 0 | 30 | 0 | 30 (after merge) |
| Dossier/CV/CL gen | ~35 | 8 | 24 | 3 | 0 |
| Interview prep | 8 | 3 | 5 | 0 | 0 |
| Tracker/reporting | 9 | 6 | 3 | 0 | 0 |
| Infra/deploy | 8 | 8 | 0 | 0 | 0 |
| Debug/inspect | ~9 | 3 | 4 | 2 | 0 |
| **Total** | **152** | **55** | **83** | **12** | **32** |

**Net effect after Phase 3:** 152 scripts → **~55 scripts organized into 5 skills**, + data-driven dossiers (per-company knowledge moves from code into JSON/markdown data).

---

## Data directories (not scripts — keep as-is)

| Dir | Purpose |
|---|---|
| `scripts/jobdata/` | Fetched job dumps (16 JSON) → move to `download/<email>/leads/` or `data/` |
| `scripts/greenhouse_jobs/` | 23 per-job JSON → move into dossiers |
| `scripts/research/` | 3 company research JSON → move into dossiers |
| `scripts/fonts/` | Aileron font (CV typography) → `assets/fonts/` |
