# Audit: TVmaze API (`tvmaze-api/`)

Pre-publication audit, run with an AI coding assistant (Claude) using the course audit
prompt. The audit was read-only: no project code was executed, and no secret values were
printed.

## What was checked
- Every file in the folder, plus `git status`, tracked files and the full commit history.
- A pattern scan of the history for secrets: API keys, tokens, private keys and email
  addresses.
- Use of external services (TVmaze API, Google Fonts) and what is stored in the browser.
- Duplicate or old versions, and README coverage.

## Round 1: 19 Nov 2026

| # | Finding | Type | Action needed? |
|---|---------|------|----------------|
| 1 | No secrets found. The TVmaze API needs no key | n/a | No |
| 2 | `README.md` was a one-line placeholder | Confirmed | Yes |
| 3 | Two versions tracked (`interface.html` and `interfacev2.html`), so it was unclear which one is final | Possible concern (organisation) | Yes |
| 4 | TVmaze data is licensed CC BY-SA and needs attribution; the API has a rate limit | Possible concern (to document) | Yes, document it in the README |
| 5 | The watchlist is stored in `localStorage` | Disclosure | Document it in the README |

## Fixes made
- Renamed `interfacev2.html` to `index.html` (history kept) and removed the old
  `interface.html` (commit `eed2cd8`).
- Hardening found while reviewing the code: added `safeUrl()` and `imgTag()` so only
  `http(s)` links from the API are used for images and links, and added `rel="noopener"` to
  every link that opens in a new tab (`eed2cd8`).
- Wrote the README with all 7 sections, including the endpoints used, TVmaze attribution
  (CC BY-SA), the rate limit and the watchlist storage (round 2).

## Round 2 (re-audit): 16 Dec 2026
- History scan repeated: no secrets found.
- Only one version (`index.html`) is tracked.
- No files that should be excluded are present.
- README covers all required topics.

## Remaining limitations
- The app was not run during the audit. Testing it in a browser is a manual step.
- The old `interface.html` is still in the Git history. That is intentional, as it shows
  the development process.
- The secret scan matches common formats only. Finding no issues does not prove the project
  is safe.
