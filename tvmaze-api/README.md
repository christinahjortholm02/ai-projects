# Episodely: TVmaze API

![Screenshot of Episodely](screenshot.png)
<!-- TODO: add screenshot.png to this folder (e.g. a show page with seasons and episodes) -->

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
**What I learned**
- How a REST API works: each URL (endpoint) returns one kind of data as JSON, and you read
  the documentation to find which endpoint gives what.
- `fetch()` with `async`/`await` to wait for an answer without freezing the page, and
  checking `response.status` before using the data (404 means not found, 429 means too
  many requests).
- `embed[]` parameters let one request return a show *with* its episodes and cast, and
  `Promise.all` sends several requests at the same time instead of one after another.

**Challenge: one show needs data from several endpoints**
A show page needs details, episodes, cast, crew, seasons and images. Loading them one after
another would be slow, and the page would change as each part arrived. I combined what I could with
`embed[]` and sent the remaining requests in parallel with `Promise.all`, so the page waits
once and then draws everything together.

**A second one: trusting API data.** Summaries from TVmaze contain HTML, and I was putting
API text straight into my page. In the audit I learned this can be risky, so text is now
escaped with `esc()`, summaries are turned into plain text with `DOMParser`, and links and
images go through `safeUrl()`, which only allows `http(s)` addresses.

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
