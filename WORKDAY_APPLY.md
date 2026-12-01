# Workday Apply Workflow

Reusable automation for applying to jobs hosted on Workday (rakuten.wd1.myworkdayjobs.com, etc.).

## ⚠️ Security notes (READ FIRST)

- **Credentials are stored locally only** in `secrets.local/credentials.json` (gitignored, never committed).
- **Personal profile (PII)** is in `secrets.local/profile.json` (also gitignored).
- The git repo (`aplicator`) only contains scripts — no passwords, no PII.
- If you ever accidentally commit secrets, run:
  ```bash
  git rm --cached secrets.local/credentials.json secrets.local/profile.json
  # then ROTATE the password (it's compromised once in git history)
  ```

## 📁 File structure

```
/home/z/my-project/
├── secrets.local/                    # gitignored, local only
│   ├── credentials.json              # per-portal credentials (email + password)
│   └── profile.json                  # personal info (name, address, phone)
├── scripts/
│   ├── workday_apply.py              # ★ MAIN CLI (reusable across companies)
│   ├── cred.py                       # credentials vault helper
│   ├── fetch_workday_jd.py           # fetch JD from Workday SPA
│   └── workday_apply_step*.py        # legacy step-by-step scripts (history)
└── download/noormanyulizarp@gmail.com/applications/
    └── <company>/                    # per-company application folder
        ├── materials/                # dossier (JD, research, CV, CL)
        └── screenshots/              # apply progress screenshots
```

## 🚀 Quick start

### First time setup

1. **Create `secrets.local/credentials.json`**:
```json
{
  "portals": {
    "workday:rakuten.wd1.myworkdayjobs.com": {
      "email": "your@email.com",
      "password": "YourPassword123",
      "created_on": "2026-11-30",
      "notes": "Rakuten Workday tenant",
      "verified": false
    }
  },
  "global_prefs": {
    "default_email": "your@email.com",
    "full_legal_name": "Your Name"
  }
}
```

2. **Create `secrets.local/profile.json`**:
```json
{
  "legal_name_given": "Your",
  "legal_name_family": "Name",
  "address_line_1": "Your City",
  "city": "Your City",
  "postal_code": "",
  "country": "Indonesia",
  "phone_country_code": "Indonesia (+62)",
  "phone_number": "89634112503",
  "phone_device_type": "Mobile",
  "linkedin": "https://www.linkedin.com/in/yourname",
  "previously_worked_at_company": false,
  "how_did_you_hear": "Linkedin"
}
```

3. **Lock permissions**:
```bash
chmod 600 secrets.local/credentials.json secrets.local/profile.json
chmod 700 secrets.local/
```

### Applying to a job

```bash
# Sign in first (saves browser state to /tmp/workday_state.json)
python scripts/workday_apply.py signin --host rakuten.wd1.myworkdayjobs.com

# Then apply
python scripts/workday_apply.py apply \
  --url "https://rakuten.wd1.myworkdayjobs.com/RakutenVikiSingapore/job/Singapore/Senior-Engineer--QA_1039864-1?source=LinkedIn" \
  --host "rakuten.wd1.myworkdayjobs.com"
```

The script will:
1. Sign in (if not already)
2. Navigate to apply URL
3. Fill Step 1 (My Information) from profile.json
4. **STOP** before "Save and Continue" — screenshot saved
5. Wait for user to review screenshot + say "next"

### Adding a new company's Workday portal

```bash
# Interactive
python scripts/workday_apply.py add-portal --host <company>.wd1.myworkdayjobs.com

# Or edit secrets.local/credentials.json directly, add under "portals":
"workday:<company>.wd1.myworkdayjobs.com": {
  "email": "...",
  "password": "...",
  ...
}
```

## 🔑 Workday tenant isolation

Each Workday company has its own tenant hostname:
- `rakuten.wd1.myworkdayjobs.com` — Rakuten (Viki, Rakuten Group, etc.)
- `<other-company>.wd1.myworkdayjobs.com` — separate company, separate account

**Email may be the same** across portals, but **password should be different per portal** for security.

The `cred.py` helper does fuzzy match on company prefix only (e.g., `rakuten.wd1` matches `rakuten.wd2`), but does NOT cross-match between different companies.

## 🛑 Checkpoints & safety

- Script does NOT auto-submit. The final "Submit" button is always clicked by the user manually (in their own browser, after reviewing the form).
- Script stops before each "Save and Continue" — user reviews screenshot, then proceeds.
- PII fields like NRIC/NRP (Singapore EEO questions) are filled by user manually, not by script.

## 📝 Workday password requirements

Workday requires passwords with:
- Minimum 8 characters
- At least 1 lowercase letter
- At least 1 uppercase letter
- At least 1 alphabetic character

Example: `@Urgentonly123` (has @, uppercase U, lowercase, digits, 14 chars).

## 🔄 Phone number format

Workday form expects phone number **without** country code (country code is selected separately in a dropdown).

Format: digits only, no spaces, no leading 0.
- ✅ `89634112503`
- ❌ `089634112503` (leading 0)
- ❌ `896 3411 2503` (spaces)
- ❌ `+6289634112503` (country code included)

Country code dropdown: select `Indonesia (+62)` (or appropriate country).

## 📋 Steps in a typical Workday apply flow

1. **Create Account / Sign In** (Step 1 of 5-7)
2. **My Information** (Step 2) — name, address, phone
3. **My Experience** (Step 3) — work history, CV upload
4. **Application Questions** (Step 4) — company-specific questions
5. **Voluntary Disclosures** (Step 5) — EEO, demographic (optional)
6. **Review** (Step 6) — final review before submit
7. **Submit** — user clicks manually

## 🐛 Troubleshooting

### Sign-in fails with "wrong email or password"
- Check credentials in `secrets.local/credentials.json`
- Account may need email verification — check inbox
- Try with `--fresh` flag to start a new browser session

### Form fields not filling
- Workday SPAs can be slow to render. Script waits 8s after page load.
- Check that you're signed in (URL should contain `/apply`, not `/login`)
- Radio buttons use `value="true"`/`"false"`, not text — script handles this

### Radio button click fails
- Workday radios are `input[type="radio"]` with `value="true"`/`"false"`
- Script's `click_radio()` handles this mapping
- For forms with multiple Yes/No questions, pass `question_text` to disambiguate

### Sandbox recycle loses state
- `/tmp/workday_state.json` is lost when sandbox recycles
- The script will re-sign-in automatically (account is on Workday's servers, not local)
- `secrets.local/` is also lost (gitignored) — recreate from backup if needed

## 📜 Legacy scripts

`workday_apply_step1_modal.py`, `workday_apply_step2_*.py`, etc. are the original step-by-step scripts used during development of the Rakuten Viki apply flow. They're kept for reference but **`workday_apply.py` is the main CLI going forward**.

## 🔗 Related files

- [cred.py](cred.py) — credentials vault helper
- [fetch_workday_jd.py](fetch_workday_jd.py) — fetch JD from Workday SPA
- [../download/noormanyulizarp@gmail.com/applications/rakutenviki/](../download/noormanyulizarp@gmail.com/applications/rakutenviki/) — Rakuten Viki application dossier
