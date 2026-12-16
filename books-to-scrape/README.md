# Books to Scrape

![Screenshot of the catalogue page](screenshot.png)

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
Before this project I'd never scraped a website or used a real database, so most of it was
new.

Scraping turned out to be less magic than I thought. You open the page in the browser,
inspect where the data sits (every book is inside an `<article class="product_pod">`), and
then tell BeautifulSoup to find exactly those tags. A few things needed converting. The
rating is a word in a CSS class (`star-rating Three`), so I mapped the words to numbers
with a dictionary. Prices first came out as `Â£51.77`, which was an encoding problem and
was fixed by setting `response.encoding = "utf-8"`. Instead of hard-coding 50 pages, the
scraper follows the "next" button until it disappears.

On the database side I learned the difference between insert and upsert. Because `url` is
unique, I can run the upload twice without getting 2,000 books.

**A challenge: which key goes where.** My first live version of the catalogue had my
Supabase project URL and key pasted straight into the HTML, and I pushed it before really
understanding what that meant. The audit flagged it. That's when I learned that Supabase
has two kinds of keys. The *secret* key ignores all protection and must only ever live in
`.env`. The *publishable* key is meant to be in a web page, but only if row level security
decides what it's allowed to do. So I wrote `schema.sql`, which turns RLS on with a
read-only policy, added `.env.example` with empty values, and deleted the duplicate page.
The publishable key is still in `catalogue.html` on purpose, and I checked in the database
that it can only read.

**A second one: "Failed to fetch".** A few days before the deadline I opened the catalogue
and it just said `Couldn't load books: TypeError: Failed to fetch`. Nothing in my code had
changed. It turned out that free Supabase projects go to sleep when nobody uses them, and
mine had been idle for weeks, so the browser got no answer at all. That's what "Failed to
fetch" means: not an error from the server, but no response. Waking the project up fixed
it for me. But whoever grades this will probably open it on a sleeping project too, so I
wrapped the database call in `try`/`catch` with an 8-second timeout. Now the page falls
back to the copy of the 1,000 books that's built into the file and shows a short notice.

The audit also caught that `books.csv` didn't have the `image_url` column that my newer
scraper writes, so the CSV, the upload script and the page didn't match. I regenerated the
CSV and made the upload include the images.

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
