# Context for a fresh session

Read this first, then CLAUDE.md. Last updated 2026-12-12.

## What the app is
TRCK: Aditya's personal recomposition tracker. Single user, free, local first. 60 day goal: 140 g protein, 3 to 4 full body sessions a week, fewer cigarettes and cups of tea or coffee. Vite + React 18 + TypeScript + Vitest. Data in localStorage `trck:v1`. Optional Supabase sync and two Gemini Edge Functions (`meal-photo`, `coach`).

## Where things are
- Rules and logic: `src/lib/` (pure, tested). Screens: `src/screens/`. Design: `docs/design-brief.md`. Next work: `docs/roadmap.md`.
- Deploy: `.github/workflows/pages.yml` builds and publishes to GitHub Pages on every push to `main`. Do not push to `main` without Aditya's say so, it replaces the live site. Work on the `claude/...` branch.
- Check before done: `npm test && npm run build`.

## Your data
Plan tab, Your data: "Download backup" saves all data as one plain JSON file, "Restore or import" loads it back (keeps the last five copies on the device first). Code: `exportJson`, `parseImport` in `src/lib/store.ts`. Download a backup before any big change and keep it outside the browser.

## Decisions so far
- Free only, no server of our own, no required API key. The trainer only adds to the log after Aditya agrees, and never deletes.
- Stored field names never change. New fields are optional and defaulted in `normDay`.
- Modular structure is proposed in `docs/modular-proposal.md`. Not built. Waiting on: Aditya creating the public GitHub repo `trck-modular` (empty, no README or licence). Decided: no server of our own, so only openGym's frontend and pure logic are reused, data on the device, static build on GitHub Pages.
- Decision 2026-12-12: Aditya chose to reuse openGym code, so the new app is AGPL-3.0-or-later (see modular-proposal.md). openGym (AGPL-3.0) was cloned, at `../opengym` in the old session. It is not part of this repo yet. Its summary is in its own `NOTES.md`, which is not saved anywhere permanent. Its exercise media must not be reused.
- Running openGym needs its own api server, so a free phone link for it is not settled. Needs Aditya to create a repo (and enable Pages) before it can be tried.
- Decided: web link on the phone home screen for now, no phone wrapper.
