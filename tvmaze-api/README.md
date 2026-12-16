# Episodely: TVmaze API

![Screenshot of Episodely](screenshot.png)

## Purpose
Episodely is a single-page web app (`index.html`) that uses the free
[TVmaze API](https://www.tvmaze.com/api) to explore TV shows. It can:

1. **Search a show by name** and open its best match.
2. **Look up a show by IMDb ID** (paste `tt0903747` or a full IMDb link).
3. **Show full show details**: summary, seasons and episodes, cast, crew, images and the
   next episode.
4. **Search for actors** and list the shows and characters they have played.
5. **Pick a random episode** of a show.
6. **Keep a watchlist** of shows.

## Data collection
All data comes live from the public TVmaze REST API (`https://api.tvmaze.com`), with the
browser's `fetch()`. No API key or account is needed. Endpoints used:

| Feature | Endpoint |
|---------|----------|
| Show search | `/singlesearch/shows?q=` |
| IMDb lookup | `/lookup/shows?imdb=` |
| Show details | `/shows/:id?embed[]=episodes&embed[]=cast&embed[]=nextepisode`, `/shows/:id/crew`, `/shows/:id/seasons`, `/shows/:id/images` (the four are requested at the same time with `Promise.all`) |
| Guest cast | `/episodes/:id/guestcast` |
| Actor search | `/search/people?q=`, `/people/:id`, `/people/:id/castcredits?embed[]=show&embed[]=character` |

Error handling: a `404` is shown as "not found", and a `429` (rate limit) asks the user to
wait a few seconds.

## Data persistence
Only the **watchlist** is stored, in the browser's `localStorage` under the key
`episodely-watchlist` (as JSON text, because localStorage only stores strings). That keeps
it between visits without any server or account. Show data itself is not stored; it is
fetched fresh each time.

## User interaction
1. Choose a search mode: **Shows**, **Actors** or **IMDb ID**.
2. Type a query and press Enter.
3. Click a result to open its page. **Back** returns to the previous page.
4. Use the watchlist button to save or remove shows, and the random-episode button for a
   suggestion.

## Setup
No installation, build step or dependencies are needed.

1. Download or clone this repository.
2. Open `tvmaze-api/index.html` in a modern browser (Chrome, Firefox, Safari, Edge).

An internet connection is needed for the API and for Google Fonts. Configuration: not
applicable, because the TVmaze API is public and needs no key.

## Learning
This was my first time using an API directly instead of scraping a page, and it felt much
cleaner. You ask a URL a question and get JSON back.

The basics I learned: every feature maps to an endpoint (search, look up by IMDb ID, show
details, people), and you read the TVmaze docs to find the right one. `fetch()` with
`async`/`await` lets the page wait for the answer without freezing. And you have to check
`response.status` before trusting the data. A 404 just means "not found", which should be
a friendly message, not a crash. A 429 means too many requests (TVmaze allows about 20 every 10 seconds),
which is easy to hit if you click around fast, so the page tells you to wait a few seconds.

**A challenge: one show page needs six kinds of data.** The details, episodes, cast, crew,
seasons and images all come from different endpoints. Requesting them one after another
would be slow, and the page would fill in bit by bit. Two things solve that. TVmaze lets you `embed[]`
episodes, cast and the next episode into the main show request, and the remaining requests
can go out at the same time with `Promise.all`. Then the page waits once and draws
everything together.

**What the audit changed.** I had kept two files, `interface.html` and `interfacev2.html`,
because I built the second version next to the first instead of over it. For someone opening the repo,
though, it wasn't clear which one was the real one. I renamed v2 to `index.html` and
removed the old file. It's still in the Git history, so nothing is really lost. Reviewing
the code also made me realise I was putting text and links from the API straight into my
page. TVmaze is trustworthy, but it's a bad habit, so text now goes through `esc()`, and
links and images go through `safeUrl()`, which only allows normal `http(s)` addresses.
Links that open in a new tab also got `rel="noopener"`.

## Limitations and assistance
**Limitations**
- Depends on TVmaze being available, and is subject to its rate limit (roughly 20 calls
  per 10 seconds).
- The watchlist only exists in one browser on one device. It is not synced.
- Show search uses `singlesearch`, which returns only the single best match.
- `interface.html` was an earlier version. It was replaced by this one, which is still in
  the Git history.

**Assistance**
- **Claude (Anthropic)** helped me design the app, write and comment the code (each
  feature is labelled with the endpoint it uses), review it for security during the
  publication audit (see `AUDIT.md`), and draft this README.
- Data: [TVmaze](https://www.tvmaze.com) API, licensed CC BY-SA. Show and person data comes
  from TVmaze.
