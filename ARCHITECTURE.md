# How Tally Ledger is built

> *Novice:* "Where does the app live?"
> *Master:* "In one page, on your own phone."

This is a plain-language tour of how Tally Ledger is engineered and why. Chief of Staff
(`hourback/chief-of-staff`) is built the same way, so this tour covers both apps.
For the exact data shape and the current to-do list, see `HANDOFF.md`.

## The big picture

Think of the app as a **notebook you carry**, not a website you visit:

- The **notebook** is your phone's browser storage. All your behaviors and entries live there.
- The **printing press** is GitHub Pages. It hands your phone the app's pages once; after that the
  phone keeps its own copy and works with no signal.
- The **safe deposit box** is Supabase. Now and then the app drops a full copy of the notebook in
  there (cloud backup), but the phone stays the main copy.

```
   GitHub repo ──(merge to main)──▶ GitHub Pages ──▶ your phone (installed web app)
                                                       │  data: browser storage (localStorage)
                                                       └─▶ Supabase: backup snapshots (optional)
```

## What's in the repo

| File | What it does |
|---|---|
| `index.html` | The whole app: layout (HTML), look (CSS) and behavior (JavaScript), all in one file. |
| `sw.js` | The **service worker**: a small helper the browser runs in the background. It saves the app's files on the phone so the app opens offline. |
| `manifest.webmanifest` | Tells the phone the app's name, icon and colors, so it can be installed on the home screen like a regular app. |
| `icon.svg`, `icon-*.png` | App icons. |
| `HANDOFF.md` | Notes for whoever picks the project up next (people or AIs): current state, data shape, rules. |

There is **no build step, no framework and no npm**. What's in the repo is exactly what runs.
That keeps it easy to read, easy to hand to another AI, and free of dependency updates.

## The kind of app: a PWA

Tally Ledger is a **Progressive Web App (PWA)**: a web page that behaves like an installed app.

1. The first visit downloads `index.html` and friends from GitHub Pages.
2. The service worker saves them in a cache on the phone (the "app shell").
3. Later opens load from that cache first ("cache-first"), so the app starts instantly and works offline.
4. When a new version ships, the cache name in `sw.js` changes (for example `tally-v5` → `tally-v6`).
   The phone notices, downloads the new files and drops the old cache. **Forgetting to bump that
   name is the classic mistake**: phones would keep the old version.

## How the code inside `index.html` is organized

It's one long script, in sections, top to bottom:

1. **Storage:** load and save the data (see below).
2. **Derived data:** quick lookups built from the raw data, such as "did behavior X happen on day Y?".
3. **Scoring:** points per behavior per day, day totals, averages over logged days.
4. **Views:** one `render...()` function per screen (Log, Insights, Data). Each builds the screen's
   HTML from the current data in one go.
5. **Events:** one click listener for the whole page reads the button's `data-...` attribute
   (for example `data-toggle="<behavior id>"`), changes the data, saves, and redraws.

The pattern is simple on purpose: **data → render → user taps → change data → save → render again.**
Frameworks like React do the same thing with more machinery; at this size, plain JavaScript is enough.

## Where your data lives, and how it's protected

- **Browser storage (localStorage)** on the phone, under the key `tally-ledger-v1`, as one JSON text.
  It's private to that phone and that web address (`www.alijnabavi.info`).
- The app asks the browser to keep the storage **persistent**, so the phone is less likely to clear it.
- **Data versions:** the saved data carries a version number (`v`). When the app's data shape changes:
  1. The new code sees older data and **saves an untouched safety copy** first
     (for example `tally-ledger-v1-before-v4`).
  2. It runs small **migration** steps, one per version, to upgrade the data.
  3. If the data is from a *newer* app version than the code (an old cached copy, say), the app
     **refuses to save**, so it can never overwrite newer data.
- **Export / import:** JSON and CSV. Imports *merge*: they add, never delete.

## Cloud backup (Supabase)

- Supabase is a hosted database. The app talks to it with plain web requests (its REST API); there's no
  library to install.
- You sign in with email and password. A backup is a full JSON snapshot in a `backups` table.
  Automatic backups go out at most once an hour, and only after changes.
- **Row-level security (RLS)** on that table means each signed-in person can read and write only
  their own rows. That's why the "publishable" key in the code is safe to be public: on its own it
  can't read anyone's data. The powerful `service_role` key is **never** in the code or the repo.
- **Restore** pulls the newest snapshot and merges it in (adds, never deletes).
- Planned: real two-way sync behind a "sync adapter", so storage could be swapped (Supabase first;
  maybe a user's own Google Drive for a public version).

## How changes ship

1. Work happens on a branch, and a pull request (PR) shows the change.
2. Each PR is tested in a headless browser (Playwright) at phone size: the old data upgrades with a
   safety copy, the new feature works, and nothing scrolls sideways.
3. A preview link (raw.githack.com) lets you try the branch on a separate web address, so it can't
   touch your phone's data.
4. Merging to `main` publishes it through GitHub Pages within a minute or two. Your phone picks it up
   the next time it opens the app online.

## Tally Ledger and Chief of Staff

- **Same stack:** one `index.html`, `sw.js`, manifest, localStorage, versioned migrations.
- **Same web address** (`www.alijnabavi.info`, different folders), so both apps can read the same
  browser storage. That makes it possible for Chief of Staff to show your Tally Ledger points, and later
  to bring the behaviors module inside, without any server.
- Chief of Staff adds more screens (Today, Projects, People, Reminders, Life map) in the same style.

## Trade-offs, honestly

| Choice | Good | Cost |
|---|---|---|
| One file, no framework | Readable, no build, no dependencies, easy handoff | The file grows long; it will need splitting someday |
| Phone storage first | Offline, private, instant | One device is the main copy until sync exists |
| Supabase snapshots | Simple, safe backup | Not live sync between devices yet |
| GitHub Pages | Free, automatic deploys | Static files only, so anything server-side goes to Supabase |

When the apps outgrow this (several devices, many users, a public release), the likely next steps are:
splitting the script into modules, real sync, and possibly a light framework. The data versioning
is already in place to make those moves safely.
