# Audit: Momentum Dash replica (`chrome-extension/`)

Pre-publication audit, run with an AI coding assistant (Claude) using the course audit
prompt. The audit was read-only: no project code was executed, and no secret values were
printed.

## What was checked
- Every file in the folder, plus `git status`, tracked files and the full commit history
  of the repository.
- A pattern scan of the whole history for secrets: API keys, tokens, private keys, cloud
  credentials and email addresses.
- Files that should be excluded (OS files, caches, packaged extensions, signing keys).
- Root `.gitignore` rules.
- Setup instructions and README coverage of the 7 required topics.

## Round 1: 19 Nov 2026

| # | Finding | Type | Action needed? |
|---|---------|------|----------------|
| 1 | No secrets, credentials or keys found in the files or history | n/a | No |
| 2 | `README.md` was a one-line placeholder; none of the 7 topics covered, no screenshot | Confirmed | Yes |
| 3 | The owner's first name was hard-coded in `script.js` (`const NAME`) | Possible concern (low-risk personal data) | Yes, replace with a placeholder |
| 4 | `.DS_Store` files exist locally | Checked | No, already ignored by `.gitignore` |
| 5 | `.gitignore` had no rules for packaged extensions (`.crx`, `.zip`), signing keys (`.pem`) or editor folders | Confirmed (missing rules) | Yes |
| 6 | `manifest.json` had no icons | Recommendation | Yes, for a cleaner extension |
| 7 | A stray placeholder file `deleteme.txt` was tracked in the repository root | Confirmed | Yes |
| 8 | The page makes requests to Google Fonts and picsum.photos | Disclosure | Document it in the README |

## Fixes made
- Replaced the hard-coded name with the placeholder `"friend"` and explained in the README
  how to change it (commit `a5740a0`).
- Extended `.gitignore` with `node_modules/`, `*.zip`, `*.crx`, `*.pem`, `.vscode/` and
  `.idea/` (`a5740a0`).
- Added icons (16, 48 and 128 px) to `manifest.json` and bumped the version to `1.0.0`
  (`a5740a0`).
- Removed `deleteme.txt` (`a5740a0`).
- Wrote the README with all 7 sections, including the external requests (round 2).

## Round 2 (re-audit): 16 Dec 2026
- Secret scan of the full history repeated: no matches.
- `script.js` no longer contains a personal name.
- No untracked or ignored files are at risk of being committed. `.DS_Store` is ignored.
- README now covers purpose, data collection, persistence, user interaction, setup,
  learning, and limitations and assistance.

## Remaining limitations
- The first name is still visible in older commits (before `a5740a0`). This was judged
  acceptable, because it is a first name only and also appears in the GitHub username, so
  history was not rewritten.
- The extension was not loaded or run during the audit. Testing it is a manual step.
- The secret scan matches common formats. A secret in an unusual format could be missed.
  Finding no issues does not prove the project is safe.
