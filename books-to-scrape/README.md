# Books to Scrape

![Screenshot of the catalogue page](screenshot.png)
<!-- TODO: add screenshot.png to this folder (a screenshot of catalogue.html in the browser) -->

## Purpose
A small data pipeline in three steps:

1. **Scrape**: `scraper.py` collects all 1,000 books from
   [books.toscrape.com](https://books.toscrape.com) (title, price, star rating,
   availability, link, cover image).
2. **Store**: `supabase_books.py` uploads them to a `books` table in a Supabase
   (PostgreSQL) database.
3. **Present**: `catalogue.html` is a web page that reads the table and shows the books as
   a searchable, filterable, sortable library.

## Data collection
- **Source:** books.toscrape.com, a practice website built for learning web scraping.
- **How:** `scraper.py` downloads each catalogue page (`page-1.html`, `page-2.html`, ...)
  with `requests` and parses the HTML with `BeautifulSoup`. Every book sits in an
  `<article class="product_pod">`. The star rating is read from a CSS class (`star-rating
  Three`) and converted to a number. The scraper follows the "next" button until the last
  page (50 pages), waits 0.5 s between pages to be polite, and retries a failed page up to
  3 times.
- **Cover images:** `add_covers.py` reuses the scraper to collect cover image paths and
  writes them into `catalogue.html`, so the page also works offline from Supabase.

## Data persistence

| What | Where | Why |
|------|-------|-----|
| All 1,000 books | `books.csv` (committed as a sample dataset) | an inspectable copy of the scraped data, and the input for the upload step |
| All 1,000 books | Supabase table `books` (schema in `schema.sql`) | a real database the web page can query live |
| A built-in copy of the books and cover paths | inside `catalogue.html` | the page still works when no Supabase project is configured |

The upload uses **upsert on `url`** (the `url` column is unique), so running it twice
updates rows instead of creating duplicates.

**Security model:** Row level security is on. The public page uses the **publishable**
key, which can only `SELECT` (see the policy in `schema.sql`). Writing uses the **secret**
key, which stays in a local `.env` file that is never committed.

## User interaction
Open `catalogue.html` in a browser:
- **Search** titles as you type.
- **Filter** by minimum star rating and maximum price (slider).
- **Sort** by ID, title, price or rating.
- **Click a book** to open a detail panel with the cover and a link to the original page.

Command line:

```
python3 scraper.py 5               # test run: 5 books → books_test.csv
python3 scraper.py                 # full run: 1,000 books → books.csv
python3 supabase_books.py write    # upload books.csv to Supabase (write 10 to test: "write 10")
python3 supabase_books.py read     # print the table in the terminal
python3 add_covers.py              # put cover image paths into catalogue.html
```

## Setup
Requires Python 3.10+ and a free [Supabase](https://supabase.com) project.

```
cd books-to-scrape
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env               # then fill in SUPABASE_URL and SUPABASE_SECRET_KEY
```

1. In the Supabase **SQL editor**, run `schema.sql` to create the table and its read-only
   policy.
2. Run `python3 scraper.py`, then `python3 supabase_books.py write`.
3. In `catalogue.html`, set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` to your own
   project's values. Use the **publishable** key, never the secret key. Leave them empty to
   use the built-in copy of the data.
4. Open `catalogue.html` in your browser.

Dependencies (`requirements.txt`): `requests`, `beautifulsoup4`, `supabase`,
`python-dotenv`. The page loads `supabase-js` (pinned to 2.119.2) and Google Fonts from a
CDN.

## Learning
**What I learned**
- How web scraping works: download the HTML with `requests`, then search it with
  BeautifulSoup for the right tags and classes. You first inspect the page in the browser
  to see where the data sits.
- Pagination: instead of hard-coding 50 pages, the scraper follows the "next" button and
  stops when it no longer exists.
- Data that isn't plain text needs converting. The star rating is a CSS class word
  (`"Three"`), turned into a number with a dictionary.
- Databases: the difference between insert and **upsert**. With a unique `url` column,
  re-running the upload updates rows instead of duplicating them.
- Security: a Supabase **secret** key bypasses all protection and must stay in `.env`,
  while the **publishable** key is meant for web pages, and **row level security** decides
  what it can do.

**Challenge: keeping the database key safe on a public page**
My first catalogue page had my Supabase details pasted straight into the HTML, and I
wasn't sure which key was safe to publish. During the audit I learned that only the
publishable key may ever be in a web page, and only if row level security limits it. So
I wrote `schema.sql`, which turns RLS on and allows read-only access. I kept the secret key
only in `.env` (ignored by Git), added `.env.example` with empty values, and removed the
old duplicate page.

**A smaller one:** the cover image addresses contain a random-looking part that can't be
worked out from the title. I solved it by scraping the real image links with
`add_covers.py`, which stores them in the page. A related bug was that prices came out as
`Â£51.77` because of a character-encoding problem. Setting `response.encoding = "utf-8"`
fixed it.

## Limitations and assistance
**Limitations**
- The data is a snapshot. Prices and stock change only when you re-run the scraper and the
  upload.
- Only the catalogue listing is scraped (no descriptions, categories or UPC codes from the
  individual book pages).
- With live Supabase data, the page loads all 1,000 rows at once. That is fine for 1,000
  books but would not scale to much larger tables.
- Free Supabase projects pause after a period of inactivity. If the database doesn't answer
  within about 8 seconds, the page automatically falls back to the built-in copy of the
  1,000 books and shows a notice, so the page still works, but it isn't showing *live*
  data. Resuming the project in the Supabase dashboard brings the live data back.

**Assistance**
- **Claude (Anthropic)** helped me write and comment the Python scripts, designed and
  built the `catalogue.html` page, explained Supabase keys and row level security, ran the
  publication audit (see `AUDIT.md`), and drafted this README. Commits it helped with are
  marked `Co-Authored-By: Claude`. Earlier versions of the catalogue were made as Claude
  artifacts and were removed during the audit.
- Libraries: `requests`, `beautifulsoup4`, `supabase` (Python) and `supabase-js`.
- Data: [books.toscrape.com](https://books.toscrape.com), a sandbox site provided for
  scraping practice.
