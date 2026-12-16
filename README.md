# ai-projects

Three projects for the Applied Programming and AI Fundamentals course at Nova SBE.
Each folder has its own README (what it does, how to run it, what I learned) and an
AUDIT.md (the pre-publication security and hygiene audit).

| # | Project | What it is |
|---|---------|-----------|
| 1 | [Momentum Dash replica](chrome-extension/) | A Chrome extension that replaces the new tab page with a clock, a greeting, a daily focus and a background photo. |
| 2 | [Books to Scrape](books-to-scrape/) | A Python scraper that collects all 1,000 books from books.toscrape.com, stores them in a Supabase database and shows them in a searchable web catalogue. |
| 3 | [TVmaze API](tvmaze-api/) | "Episodely", a single-page web app that searches the TVmaze API for shows and actors, shows episodes and cast, and keeps a watchlist. |

## Repository layout

```
ai-projects/
├── chrome-extension/   Project 1
├── books-to-scrape/    Project 2
├── tvmaze-api/         Project 3
└── .gitignore          Shared ignore rules (secrets, caches, editor and OS files)
```

No secrets are committed. Project 2 needs your own Supabase project; see
`books-to-scrape/.env.example` and `books-to-scrape/schema.sql`.
