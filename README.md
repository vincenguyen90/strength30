# 30-Day Strength Block

A weekday kettlebell tracker with hip mobility and lower-back work. Installs to your phone home screen and runs offline.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app — plan, 23 movement diagrams, tracker. No build step, no dependencies. |
| `manifest.webmanifest` | Tells the phone the name, icon, and colors when you install it. |
| `sw.js` | Service worker. Caches the app so it runs with no signal in the garage. |
| `icon-*.png` | Home screen icons. |
| `.nojekyll` | Stops GitHub Pages from running Jekyll on the files. Leave it. |

Progress is stored in `localStorage` on the device. It does not sync between phone and laptop, and clearing browser data wipes it.

## Getting this into Cursor

Unzip the folder, then in Cursor: **File → Open Folder** and pick `strength30`. That's the repo — nothing to install, no `npm install`, no build step.

## Publishing

### 1. Make the repo

In Cursor, open this folder and use the Source Control panel (or the terminal):

```bash
git init
git add .
git commit -m "30-day strength block"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/strength30.git
git push -u origin main
```

Create `strength30` on GitHub first, or let Cursor's "Publish to GitHub" do it for you.

**The repo has to be public.** GitHub Pages on a free account will not serve from a private repo. There's nothing personal in these files — no labs, no weight, no name — so keep it that way and it's fine. If you'd rather keep it private, use Netlify or Cloudflare Pages instead; both serve from private repos on their free tier and connect to GitHub the same way.

### 2. Turn on Pages

Repo → **Settings** → **Pages** → under "Build and deployment," set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.

Give it a minute. Your URL will be:

```
https://YOUR-USERNAME.github.io/strength30/
```

### 3. Install it on your phone

**iPhone:** open the URL in **Safari** (not Chrome — only Safari can install to the home screen). Tap Share → Add to Home Screen.

**Android:** open in Chrome. Tap the menu → Install app, or accept the prompt.

It opens fullscreen with no browser chrome. Looks and behaves like a native app.

## Changing the plan

Edit `index.html` in Cursor, commit, push. Pages redeploys in under a minute.

**One catch:** the service worker caches aggressively, so your phone may keep serving the old version. After any change, bump the version in `sw.js`:

```js
const CACHE = "strength30-v2";  // was v1
```

That forces every installed copy to pull the new files.

### Where things live in `index.html`

- `WORKOUTS` — exercises, reps, and form cues for A, B, C, and Z
- `PREP` — the 5-minute hip prep that opens every strength day
- `COOL` — the 3-minute cooldown
- `HIPFLOW` — the 10-minute hip routine on Zone 2 days
- `PATTERN` — the weekday cycle, currently `["A","Z","B","Z","C"]`
- `ROUNDS` — rounds and rest by week
- `POSE` — joint coordinates for the movement diagrams

Everything is plain JavaScript objects. Adding an exercise means adding one line to a `WORKOUTS` array.

## Testing before you push

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Service workers need HTTPS or localhost, so opening `index.html` by double-clicking won't exercise the offline path.


## The program at a glance

| Day | Session | Runtime |
|---|---|---|
| Mon | Hip prep + Workout A (hinge & push) + cooldown | ~28 min |
| Tue | Zone 2 cardio + 10-min hip flow | ~30 min |
| Wed | Hip prep + Workout B (deadlift & press) + cooldown | ~28 min |
| Thu | Zone 2 cardio + 10-min hip flow | ~30 min |
| Fri | Hip prep + Workout C (full body) + cooldown | ~28 min |
| Sat/Sun | Off | — |

Six weeks of weekdays = the 30 sessions in the grid.

If a day runs long, cut a round from the circuit — never the hip prep.
