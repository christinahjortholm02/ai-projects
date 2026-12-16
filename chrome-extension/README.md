# My Momentum: a Momentum Dash replica

![Screenshot of the new tab page](screenshot.png)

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
This was the first thing I ever put on GitHub, so a lot of what I learned was about Git as
much as JavaScript.

On the code side, the part that clicked for me was how little a Chrome extension really
is. It's a normal HTML page, and one line in `manifest.json`
(`"chrome_url_overrides": {"newtab": "index.html"}`) tells Chrome to show it instead of
the normal new tab. I also got comfortable with the basic loop of finding an element
(`getElementById`), changing it (`textContent`, `hidden`) and reacting to the user
(`addEventListener`). One small thing I didn't expect: if you only use `setInterval`, the
clock stays empty for the first second, so `updateClock()` has to be called once straight
away as well.

The daily focus took the most thinking. Saving it in `localStorage` was easy, but then it
just stayed there forever, and a "focus for today" shouldn't still be there tomorrow. The
fix was to save the date next to it (`focusDate`) and only show the saved focus if that
date is today.

**A challenge: getting it onto GitHub.** I sign in to GitHub with Google, so when Git asked
for a username and password on the first push, I didn't have a password to give it. I
ended up installing the GitHub CLI and running `gh auth login`, which signs in through the
browser instead. Along the way I understood the difference between a commit (saved on my
laptop) and a push (sent to GitHub), because for a while I had commits that existed
locally but not online.

**What the audit taught me.** My first version had my own first name hard-coded in
`script.js` for the greeting. It's not a secret, but the audit pointed out that it's
personal data in a public repo, and it's a setting people should change anyway. So the
code now says `"friend"`, and the README explains how to put your own name in. I also had
a test file called `deleteme.txt` that I'd committed while learning Git and forgotten
about. Small things, but I wouldn't have noticed them without going through every tracked
file.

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
