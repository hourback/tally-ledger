# HANDOFF: Tally Ledger

For a plain-language tour of how the app is built, read `ARCHITECTURE.md`.
Read this first if you are an AI assistant (or a person) picking up this repo cold.
Keep it current: every PR that changes behavior, data shape, or plans updates this file.

## What the app is
A tiny offline-first habit tally. The owner adds "behaviors" (positive or negative) and
taps to log each time one happens. The point is to make small wins visible. One user today;
it should stay easy to make multi-user/public later.

## Stack
- Static PWA: `index.html` (all HTML, CSS, JS inline), `sw.js` (cache-first service worker),
  `manifest.webmanifest`, icons. No build step, no framework, no npm.
- Hosted on GitHub Pages: https://www.alijnabavi.info/tally-ledger/ (served from `main`).
  The custom domain belongs to the owner's user-site repo; do not touch DNS or that repo.
- Optional cloud backup: Supabase (project ref `kdgxfsgadgygvlhzvfvm`), table `public.backups`,
  email + password auth via REST. The publishable key in `index.html` is public by design;
  row-level security limits each user to their own rows; a trigger keeps the newest 60 backups.

## Run and deploy
- Local: `python3 -m http.server 8000`, open http://localhost:8000/
- Deploy: merge to `main`; Pages publishes in about a minute.
- **Bump `CACHE` in `sw.js`** (currently `tally-v3`) whenever a cached file changes,
  or installed phones keep the old version.
- No CI. Test by hand or with Playwright (mock `**/*.supabase.co/**`).

## Data (handle with care: the owner's phone holds real data)
- localStorage key `tally-ledger-v1` (key name stays; the version lives inside):
  `{v:3, example, behaviors:[{id,name,polarity,created,archived,kind?,w?}], entries:[{id,b,d,t,n?}]}`
  (`b` = behavior id, `d` = date, `t` = time). `example:true` marks sample data.
  `kind:"count"` = Count behavior (absent = Yes/No); a count entry holds the day total in `n`
  (absent = 1). One entry per behavior per day.
  `w` = points history `[{from:"YYYY-MM-DD", pts}]` (field and function names say "weight" for
  history reasons; on screen it is always "Points"): points per done (or per slip for negatives,
  per count for Count behaviors), effective from `from`; default 1. Changing points appends a new
  entry from today, so past days keep their old points (`ptsOn`, `setWeight`, `dayPoints`).
- `focuses` (data v4) = `[{id, start, end|null, behaviors:[ids]}]`: on days inside a focus
  (`focusOn(d)`), only its behaviors count toward points, logged days, averages, charts and tiles
  (`counts(b,d)`). Others can still be logged. `end` = last focus day; ending today sets yesterday
  (a focus started today is just removed). Focus days keep their scores after the focus ends.
- Versioning lives in `DATA_V` + `MIGRATE` in `index.html`. Any change to this shape: bump
  `DATA_V`, add a `MIGRATE` step. Old data is copied to `tally-ledger-v1-before-vN` first; data
  from a newer version is never overwritten (app shows "not saving"); imports of newer backups are refused.
- Cloud backups are append-only snapshots; restore merges (adds, never deletes).

## Current state (2026-12-24)
- Live and in daily use on one phone. Cloud backup working (manual + hourly auto).
- Restore on a fresh device replaces sample data; empty devices never auto-back-up.
- Count behaviors (− / + buttons, day totals) shipped with data v2. Behaviors can switch
  Yes/No <-> Count in the Data tab without losing counts.
- Points per behavior (data v3): set in the Data tab, day points on the Log,
  Points/day tile and Points-by-week chart in Insights. Averages skip days with nothing logged.
- Focus (data v4): pick behaviors in the Data tab; Log shows a focus bar, focus behaviors first,
  the rest under "Outside the focus". To change the set: end and start a new focus.
  Words: "Points" = per-behavior value and day score; "Weight" is reserved for a future
  percentage view (see GLOSSARY.md in hourback/chief-of-staff).

## Next 3 steps
1. Data safety hardening: keep a rescue copy if stored JSON fails to parse; when signed in
   and storage is empty, offer Restore instead of loading sample data.
2. About page showing app version and contact info.
3. "Points if not done" for keystone behaviors via an explicit "didn't do" tap (never assumed),
   then an Insights redesign (owner finds current stats not very helpful). Later: Chief of Staff
   suite (new repo, this one kept for history).

## Rules for whoever works here
- Never commit secrets (Supabase `service_role` key, passwords). The repo is public:
  no personal, health, or benefits info either.
- Preserve user data through every change. Prefer small PRs.
- The owner merges, or asks for a merge explicitly.
- Update this file in the same PR.
