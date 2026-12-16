# Audit: Books to Scrape (`books-to-scrape/`)

Pre-publication audit, run with an AI coding assistant (Claude) using the course audit
prompt. The audit was read-only: no project code was executed, and no secret values were
printed (key values were redacted in all output).

## What was checked
- Every file in the folder, plus `git status`, tracked files and the full commit history.
- A pattern scan of the history for secrets: Supabase secret, service-role and publishable
  keys, JWTs, API tokens, private keys, cloud credentials and email addresses.
- Whether `.env` was ever committed.
- Generated and duplicate files, `.gitignore` rules for Python projects.
- Dependencies, configuration examples, database setup, and README coverage.

## Round 1: 19 Nov 2026

| # | Finding | Type | Action needed? |
|---|---------|------|----------------|
| 1 | No secret key, service-role key or `.env` file in any file or commit. `supabase_books.py` reads the secret key from `.env` | n/a | No |
| 2 | `catalogue_supabase.html` contained the real Supabase project URL and **publishable** key, already pushed | Confirmed exposure (publishable keys are meant for client-side use, but the course asks for placeholder values; the risk depends on row level security) | Yes |
| 3 | No `requirements.txt` | Confirmed | Yes |
| 4 | No `.env.example` documenting the required variables | Confirmed | Yes |
| 5 | Database table not documented (no schema, no RLS policy) | Confirmed | Yes |
| 6 | `.gitignore` had no Python rules (`__pycache__/`, `*.pyc`, `.venv/`) | Confirmed | Yes |
| 7 | `books.csv` lacked the `image_url` column that `scraper.py` writes, and `supabase_books.py` did not upload `image_url` although the page reads it | Possible concern (inconsistency) | Yes |
| 8 | Generated or duplicate files tracked: `books_test.csv` (test output), "Books to Scrape Catalogue" `.html`/`.md` (exports of an AI-generated page), and two near-identical catalogue pages | Possible concern | Yes, decide what to keep |
| 9 | `README.md` was a one-word placeholder | Confirmed | Yes |

## Fixes made
- Removed `catalogue_supabase.html` and the two "Books to Scrape Catalogue" exports
  (commit `fd9a7f0`).
- Stopped tracking `books_test.csv` and added it plus Python rules to `.gitignore`
  (`fd9a7f0`). Kept `books.csv` deliberately as a sample dataset.
- Added `requirements.txt` (pinned versions), `.env.example` (empty placeholder values) and
  `schema.sql` (table, RLS enabled, and a read-only `SELECT` policy for the publishable key)
  (`fd9a7f0`).
- Fixed the inconsistency: `supabase_books.py` now uploads `image_url`, and `books.csv`
  was regenerated with that column (`fd9a7f0`).
- Pinned `supabase-js` to a fixed version, and added a retry for failed page downloads in
  the scraper (`fd9a7f0`).
- **Decision on finding 2:** `catalogue.html` now deliberately contains the project URL and
  **publishable** key (`578efe4`), so the public page can read the live database. This is
  how Supabase intends publishable keys to be used, and access is limited by row level
  security to read-only access to the `books` table. The **secret** key is never in any
  committed file.
- Wrote the README with all 7 sections, including setup and the security model (round 2).

## Round 2 (re-audit): 16 Dec 2026
- History scan repeated: no secret or service-role keys, JWTs, tokens or private keys. The
  only key in the repository is the publishable key in `catalogue.html` (deliberate, see
  above).
- `.env.example` contains variable names and comments only, with no values.
- `books.csv` header now includes `image_url` (1,000 rows).
- No `.env`, `__pycache__` or virtual environment folders are tracked.

## Remaining limitations
- **Row level security confirmed live (16 Dec 2026):** the `books` table has RLS enabled
  and exactly one policy, "Anyone can read books" (`SELECT`, role `anon`). The table holds
  1,000 rows, all with `image_url`. (The first attempt failed because the free-tier project
  had paused; it was checked again once the project was active.)
- Free-tier Supabase projects pause after inactivity. Testing found that this made the page
  show "Couldn't load books: TypeError: Failed to fetch". **Fixed:** `loadBooks()` in
  `catalogue.html` now stops waiting after 8 seconds and falls back to the built-in copy of
  the data with a notice. It was tested with the database unreachable (falls back, 1,000
  books shown), with the Supabase library unavailable (falls back), and with the database
  answering (live data shown).
- The publishable key is also present in older commits (`ee1f3c7`). Because it is a
  publishable key protected by RLS, history was not rewritten. If it ever needs removing,
  rotate it in Supabase.
- The scraper and upload scripts were not run during the audit.
- The secret scan matches common formats only. Finding no issues does not prove the project
  is safe.
