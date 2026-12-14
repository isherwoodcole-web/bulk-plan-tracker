# Bulk Plan Tracker — installable PWA

Your 20-week bulk plan (Dec 14, 2026 – May 1, 2027) as a phone app: log every
exercise, weight and rep; see last time's numbers while you lift; track the
20-week calendar, per-lift progress and body weight against the plan targets.
It works fully offline after the first load — no account, no server, no
external fonts or scripts.

## First: it has to be hosted (free, ~2 minutes)

A PWA only installs and runs its service worker when it is served over
**HTTPS** (or from `localhost`). Double-clicking `index.html` will open the
page, but it will **not** install to your home screen and will **not** work
offline. Pick one of these — all free, all give you HTTPS automatically.
The files in this zip are already at the top level (`index.html` is not
inside a subfolder), which is what every host wants.

### Option 1 — Netlify Drop (easiest)

Docs: https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/

1. Unzip this package so you have a folder containing `index.html`.
2. Sign in to Netlify (free account), then open **Netlify Drop** — or scroll
   to the drop zone at the bottom of your team dashboard.
3. Drag the unzipped folder (or the zip itself) onto the drop zone.
4. Netlify gives you a live `…netlify.app` address in seconds. That is your
   app's URL — open it on your phone.
5. Optional: in the project's settings, rename the site to something you
   will remember. Do this *before* installing on your phone, because the
   installed app and its saved data are tied to the address.

To update later, drag the new folder onto the deploy drop zone on the
project's Deploys page.

### Option 2 — Cloudflare Pages (direct upload)

Docs: https://developers.cloudflare.com/pages/get-started/direct-upload/

1. Sign in to the Cloudflare dashboard and go to **Workers & Pages**.
2. Choose **Create application → Get started → Drag and drop your files**.
3. Enter a project name (it becomes your `<project-name>.pages.dev`
   address), then drag in this zip or the unzipped folder.
4. Choose **Deploy site**, then open the `pages.dev` address on your phone.

Note: a Direct Upload project cannot be switched to Git integration later —
fine for this app; you would just create a new project if you ever wanted that.

### Option 3 — GitHub Pages

Docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site?apiVersion=2022-11-28

1. Create a new **public** repository (GitHub Pages on the free plan needs a
   public repo; the app contains no personal data — your logs never leave
   your phone).
2. Unzip this package and upload/commit all the files to the **root** of the
   repository, so `index.html` sits at the top level.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a
   branch**, pick your branch (usually `main`) and folder **/ (root)**, then
   **Save**.
5. Wait a minute, refresh the Pages settings, and open the published address
   on your phone.

## Then: install it on your phone

Open your hosted HTTPS address **on the phone** first and let it load once
(that first load caches everything for offline use).

**iPhone (Safari)**

1. Open the address in **Safari** (not an in-app browser).
2. Tap the **Share** button.
3. Scroll down and tap **Add to Home Screen**, then **Add**.
4. Launch it from the new Bulk Plan icon — full screen, offline, with the
   dumbbell icon.

**Android (Chrome)**

1. Open the address in **Chrome**.
2. Tap **Install app** if Chrome (or the app's Plan tab) offers it; otherwise
   open the **⋮ menu** and choose **Install app** / **Add to Home screen**.
3. Confirm, then launch it from the home-screen icon.

Keep using the installed icon rather than browser tabs, and keep the same
hosted address: your logged data is stored per-address, on that phone.

## What's inside

- **Today** — the session suggested by weekday (Mon chest + triceps, Tue back
  + biceps + posture, Thu legs + core, Fri shoulders + chest + arms, Sun
  optional top-up, Wed/Sat hotel circuit or off), with target sets × reps,
  form cues and the plan's backup swaps if a station is taken. Per-set weight
  (lb), reps and a big ✓; add/remove sets; notes. Last session's numbers sit
  beside each lift, and topping the rep range on every set flags
  **+2.5–5 lb next time**. The draft saves as you type, so closing the app
  mid-workout loses nothing.
- **History** — 20-week calendar, session count and week streak, every
  logged workout.
- **Lifts** — best, latest, change and a trend line per exercise.
- **Weight** — morning weigh-ins charted against the plan targets (170 lb
  start; 173–175 Jan 14; 177–179 Feb 14; 180–183 Mar 14; 184–187 Apr 14;
  185–189 May 1, 2027), with 7-day average and lb/week vs the ~0.75 lb/week
  target, plus the plan's ±200 kcal adjustment rules.
- **Plan** — nutrition (~3,100 kcal, 150–170 g protein), back-safety and
  lifting-alone notes, and your data controls.

Phone-first throughout: bottom tab bar, 48px+ tap targets, numeric keyboards
for weight/reps, inputs sized so iOS doesn't zoom, safe-area aware, no
sideways scrolling.

## Your data — read this bit

- Everything is stored **only on your phone** (browser `localStorage`). No
  account, no sync, nothing uploaded to the host.
- **This data is separate from the Muse Bulk Plan Tracker's data.** The two
  do not sync; log in one place (this one, once installed) to avoid split
  history. This app starts empty — no sample logs.
- **Back up now and then:** Plan tab → **Export backup (JSON)**, and keep the
  file somewhere safe. **Import backup** restores it (it replaces what's on
  the phone, after asking). Do an export before clearing browser/site data,
  deleting the app, changing the hosted address, or switching phones —
  iOS in particular can clear website data for apps you haven't opened in a
  long while.
- **Clear all data** (Plan tab) wipes sessions and weigh-ins after two
  confirmations.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app — CSS and JS inline, no external dependencies |
| `manifest.webmanifest` | Name, icons, standalone display, theme colors |
| `sw.js` | Service worker: caches the app shell for offline use |
| `icon-192.png`, `icon-512.png` | App icons |
| `icon-maskable-512.png` | Maskable icon (Android adaptive shapes) |
| `apple-touch-icon.png` | 180×180 iPhone home-screen icon |
| `README.md` | This file (harmless to deploy alongside) |

## Updating the app later

Edit `index.html`, **bump the `CACHE` version at the top of `sw.js`**
(e.g. `bulk-plan-v2`), and redeploy the folder. Next time the app opens
online it will offer the new version; logged data is untouched. To test
locally, serve the folder over localhost, e.g. `python3 -m http.server`,
and open the localhost address — service workers work there too.

This plan is general fitness information, not medical advice. Talk to a
doctor or physical therapist about your back before starting.
