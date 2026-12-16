# My Momentum: a Momentum Dash replica

![Screenshot of the new tab page](screenshot.png)
<!-- TODO: add screenshot.png to this folder (a screenshot of a new tab with the extension loaded) -->

## Purpose
A Chrome extension (Manifest V3) that replaces Chrome's new tab page with a calm start
page, inspired by Momentum Dash. It has three features:

1. **Clock and greeting**: the current time (HH:MM), updated every second, with
   "Good morning / afternoon / evening" based on the hour.
2. **Daily focus**: asks "What is your main focus for today?", remembers the answer for
   the rest of the day, and lets you change it.
3. **Background photo**: a random landscape photo, faded in once it has loaded.

## Data collection
- **Time**: read from the computer's clock with JavaScript's `Date` object. Nothing is
  downloaded.
- **Daily focus**: typed in by the user.
- **Photos**: loaded from [picsum.photos](https://picsum.photos) using one of eight fixed
  "seed" words (`harbor`, `forest`, ...), so each word always gives the same photo.
- **Fonts**: the Bricolage Grotesque font is loaded from Google Fonts.

These two external services see a normal web request (your IP address) each time a new tab
opens. No other data leaves the browser.

## Data persistence
The daily focus is stored in the browser's `localStorage` under two keys:

| Key | Value | Why |
|-----|-------|-----|
| `focus` | the text you typed | so it survives closing the tab or Chrome |
| `focusDate` | today's date, e.g. `Wed Dec 16 2026` | so the focus resets automatically the next day |

Nothing is stored on a server. Clearing the browser's site data removes it.

## User interaction
- Open a new tab and the page appears instead of Chrome's default.
- Type your focus and press **Enter** to save it.
- Click **Change focus** to delete it and type a new one.
- Every new tab shows a new random photo.

## Setup
No installation or dependencies are needed; it is plain HTML, CSS and JavaScript.

1. Download or clone this repository.
2. In Chrome, go to `chrome://extensions`.
3. Turn on **Developer mode** (top right).
4. Click **Load unpacked** and choose the `chrome-extension` folder.
5. Open a new tab.

**Configuration:** the greeting uses the placeholder name `friend`. Change `const NAME` at
the top of `script.js` to your own name, then click the reload icon on the extension in
`chrome://extensions`.

| File | Role |
|------|------|
| `manifest.json` | tells Chrome this is an extension and that it overrides the new tab page |
| `index.html` | page structure: background, clock, greeting, focus box |
| `style.css` | layout, typography and the photo fade-in |
| `script.js` | the three features |
| `icons/` | extension icons (16, 48, 128 px) |

## Learning
**What I learned**
- A Chrome extension is a normal web page plus a `manifest.json`. The single line
  `"chrome_url_overrides": {"newtab": "index.html"}` is what makes Chrome show my page
  instead of its own new tab.
- How JavaScript finds elements (`getElementById`), changes them (`textContent`, `hidden`)
  and reacts to the user (`addEventListener` on `keydown` and `click`).
- `setInterval` re-runs a function on a timer. I call `updateClock()` once straight away,
  otherwise the page is blank for the first second.
- `localStorage` keeps data after the tab or Chrome is closed, but it only stores text.

**Challenge: making the focus reset every day**
Saving the focus in `localStorage` alone would keep it forever, which isn't how a *daily*
focus should work. I solved it by also saving the date (`focusDate`, from
`new Date().toDateString()`). When the page opens, it only shows the saved focus if that
date is today; otherwise it asks again.

**A smaller one:** setting the photo URL directly makes it pop in half-loaded. I load it into an
`Image()` object in the background and only set it as the background (with a CSS fade)
in its `onload` handler.

## Limitations and assistance
**Limitations**
- The photo list is fixed (8 photos), and the photos need an internet connection. Offline,
  the background stays plain.
- The name is set in code, not through a settings screen.
- No to-do list, weather or quotes, unlike the real Momentum Dash.
- Tested only in Chrome.

**Assistance**
- **Claude (Anthropic)** helped me plan the three features, explained the JavaScript
  concepts, and helped write and comment the code. I used it as a tutor: the comments in
  `script.js` explain each step so that I understand what every line does. Claude also ran
  the publication audit (see `AUDIT.md`), helped with Git and GitHub setup, and drafted
  this README.
- Photos: [Lorem Picsum](https://picsum.photos). Font: Google Fonts.
- The icons are simple placeholders generated for the release.
