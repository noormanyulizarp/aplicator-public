# Data Storage Convention — Where Everything Lives

**Rule:** Everything under `download/<email>/` is **documented output** — add and move (with an index note) freely, but **never delete**.
**Canonical user:** `noormanyulizarp@gmail.com` (generalize with `--user` / `USER_EMAIL` per `users/README.md`).

---

## 1. Full tree (as-is today, 2026-12-01)

```
download/noormanyulizarp@gmail.com/
│
├── Profile/                          ← IDENTITY (source of truth for "who am I")
│   ├── CV_General.pdf                ← ★ THE GENERAL CV (canonical, added 2026-12-01)
│   ├── Master_CV.docx / .pdf         ← editable master (older generated variant)
│   └── research/                     ← per-company ad-hoc research notes
│
├── CV/                               ← TAILORED CVs, by role
│   ├── QA/            CV_Noorman_QA.pdf, CV_Noorman_MobileQA_TEKsystems.pdf, ...
│   ├── SDET/          CV_Noorman_SDET.pdf, CV_Noorman_SDET_<Company>.pdf, ...
│   ├── BackendEngineer/ CV_Noorman_BackendEngineer.pdf
│   └── AiEngineer/    CV_Noorman_AiEngineer.pdf
│
├── CoverLetter/                      ← COVER LETTERS, by role
│   ├── QA/            CL_<Company>_<Role>.pdf/.docx, Email_*.docx, FormAnswers_*
│   ├── SDET/          CL_<Company>_*.pdf, Email_*, FormAnswers_*
│   ├── BackendEngineer/
│   └── AiEngineer/
│
├── Summary/                          ← LINKEDIN SUMMARIES, by role
│   ├── QA/ BackendEngineer/ SDET/ AiEngineer/   LinkedIn_Summary_<Role>.md
│
├── applications/                     ← PER-COMPANY APPLICATION HOMES
│   ├── <company>/                    (slug: rakutenviki, veeva, kredivo-group, ...)
│   │   ├── materials/                ← dossier: JD.md, company_research.md,
│   │   │                                fit_analysis.md, interview_questions.md,
│   │   │                                salary_anchor.md, apply_guide.md,
│   │   │                                CV_*.pdf, CL_*.md/.pdf, form_answers.json
│   │   ├── screenshots/              ← audit trail: every fill/submit screenshot
│   │   ├── pipeline_state.json       ← live state (phase, status)
│   │   └── status.md / metadata.json ← (older dossiers: kredivo, launchist style)
│   ├── rakuten/1039864-1/            ← (workday engine layout: <company>/<jobid>/)
│   └── ...
│
├── leads/                            ← JOB DISCOVERY OUTPUT
│   ├── li_scan_*.csv/.json           ← LinkedIn scans
│   ├── li_enriched_*.csv/.json       ← enriched leads
│   ├── pipeline_results_*.json       ← pipeline runs
│   └── jd/*.md                       ← raw JDs by LinkedIn job id
│
├── general/                          ← CROSS-CUTTING GENERATED DOCS
│   ├── emails/        FollowUp_*.pdf/.docx, Email_*.pdf/.docx
│   ├── motivation/   shine_motivation_final.*, general_motivation.md
│   └── reports/      applications_full.md, weekly_summary.md,
│                     cv_inventory_full.md, pipeline_status.md
│
├── apply_preview/                    ← pre-submit preview screenshots (older applies)
│
├── APPLY_WORKFLOW.md                 ← legacy workflow doc (superseded by
│                                         docs/WORKFLOW_GUIDE.md — kept for history)
├── <Company>_Application_README.md   ← per-company apply readmes (legacy, kept)
├── Job_Search_Triage_Report_*.md     ← triage snapshots
├── LinkedIn_Cooperation_Brief.md
└── qa_shortlist_20roles.tsv          ← shortlist dumps
```

---

## 2. Naming conventions

| Artifact | Pattern | Example |
|---|---|---|
| Tailored CV | `CV_<Name>_<Role>_<Company>.pdf` (+ `.docx`) | `CV_Noorman_SDET_Kredivo.pdf` |
| CV variant | same + `_v2`, `_v3` | `CV_Noorman_SDET_FxPro_v2.pdf` |
| Cover letter | `CL_<Company>_<Role>.pdf` | `CL_Kredivo_SEIT_DataTeam.pdf` |
| Recruiter email | `Email_<Company>_<Purpose>.pdf` | `Email_Glenn_RecruiterReply.pdf` |
| Follow-up | `FollowUp_<Person/Company>_<Channel>.pdf` | `FollowUp_Glenn_LinkedIn.pdf` |
| Form answers | `FormAnswers_<Company>_<Role>.md` | `FormAnswers_BVNK_*.md` |
| Dossier company slug | lowercase, hyphenated | `kredivo-group`, `rakutenviki` |
| Screenshots | `<step>_<n>_<desc>.png` | `step1_before_fill.png`, `lever_after_submit.png` |

---

## 3. The CV hierarchy (which CV when?)

```
1. CV_General.pdf            ← user's own general CV (canonical general)
      └─ use when: user says "pakai CV general", quick applies, Easy Apply,
         portals with no tailoring value
2. Master_CV.docx            ← editable master for GENERATING tailored variants
      └─ use when: generating a new tailored CV (edit this → export)
3. CV/<Role>/<Company>.pdf   ← tailored per role+company
      └─ use when: high-value applications (dossier built, fit ≥ 80)
```

**Version history of the general CV (for provenance):**

| File | md5 | Size | Date | Note |
|---|---|---|---|---|
| `upload/noormanyulizarp@gmail.com .pdf` | `4c6669…` | 114,768 | Nov 23 | ← source of `Profile/CV_General.pdf` |
| `upload/noormanyulizarp@gmail.com.pdf` | `ea857a…` | 114,972 | Nov 11 | older variant |
| `upload/noormanyulizarp@gmail.com (1).pdf` | `ea857a…` | 114,972 | Nov 24 | duplicate of Nov 11 |
| `upload/BE - noormanyulizarp@gmail.com.pdf` | `118081…` | 114,972 | Nov 9 | BE-labeled variant |
| `Profile/Master_CV.pdf` | `76f8d8…` | 65,574 | Nov 10 | generated master (older layout) |

When the user uploads a new general CV → overwrite `Profile/CV_General.pdf` (keep `upload/` originals untouched as history) and add a row above.

---

## 4. Storage rules recap

1. **Add freely** — new dossiers, screenshots, CVs, CLs follow the tree in §1.
2. **Move only with an index note** — if something must move (e.g. the two dossier layouts in §5), leave a pointer file at the old path.
3. **Never delete** — all of `download/` is documented output (user's explicit rule).
4. **Secrets NEVER go in `download/` or git** — only `secrets.local/<email>/` (gitignored).
5. **Screenshots are the audit trail** — every fill and submit produces one; they prove what was submitted and what the form looked like.
6. `upload/` is **read-only input** (user's uploads; root-owned) — copy out of it, never edit in place.

---

## 5. Known layout drift (to reconcile in Phase 3 — do NOT break references now)

Two dossier layouts coexist:

| Layout | Example | Used by |
|---|---|---|
| `applications/<co>/{materials,screenshots}/` + `pipeline_state.json` | rakutenviki, veeva, fxpro, bybit | newer flow (dossier builder) |
| `applications/<co>/{01..05_*.md, status.md, metadata.json}` | kredivo-group, launchist | older flow |

Both stay readable. Phase 3 normalizes new dossiers to the first layout and leaves pointer `README.md` in the old ones. Workday engine also uses `applications/<co>/<jobid>/` — fine (per-job subfolders under the company slug).

Root-level legacy files (`*_Application_README.md`, `APPLY_WORKFLOW.md`) remain where they are; `docs/WORKFLOW_GUIDE.md` supersedes them conceptually, and each legacy file now says so (pointer added during Phase 3).

---

## 6. What syncs where (with relay — Phase 2)

| Data | Git | Relay |
|---|---|---|
| Code / scripts / skills | ✅ | ❌ |
| knowledge/ (content) | ✅ | ✅ (RAG index) |
| download/ (artifacts) | ✅ | ✅ (metadata: path + hash only) |
| pipeline_state.json / tracker rows | ✅ | ✅ (live state) |
| secrets.local/ | ❌ NEVER | ❌ NEVER |
