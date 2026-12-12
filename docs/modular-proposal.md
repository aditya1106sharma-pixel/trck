# Modular structure proposal

For review by Aditya. Nothing here is built yet. Reuse of openGym code is decided. Not legal advice.

## Goal
Every feature is a module. You can switch one off, delete it, or rewrite it without touching the others. The core stays small.

## Shape

```
src/
  core/          registry, store, events, storage, day rules (todayKey), theme
  modules/
    protein/     module.ts, logic/, screen/, tests/
    training/
    muscles/
    supplements/
    habits/
    water/
    score/       reads other modules, owns nothing
    coach/       optional, needs a provider
    sync/        optional (Supabase)
    photo/       optional (meal-photo)
  app/           shell: tabs, routing, loads enabled modules
```

### How a module plugs in
Each module exports one `module.ts` with this contract:

```ts
export default defineModule({
  id: 'water',
  version: 1,
  requires: [],                 // other module ids it needs
  data: { key: 'water', norm }, // its slice of trck:v1 and how to default it
  score: { max: 10, compute },  // optional, adds points to the day score
  tab: { label, icon, Screen }, // optional, adds a tab
  cards: [HomeCard],            // optional, adds cards to Home
  coachContext: (day) => ...,   // optional, what the coach may read
  settings: Panel,              // optional
})
```

- `app/modules.config.ts` is the only list of enabled modules. Switching one off is one line. Deleting one is removing its folder and that line.
- Modules never import each other. They talk through `core`: a typed event bus (`day.changed`, `set.logged`) and read-only selectors on the store.
- Each module reads and writes only its own slice. Unknown slices from a removed module stay in storage untouched, so switching a module back on restores its data. Nothing is deleted.
- Score is the sum of the enabled modules' `score.max`. Today it is 100 (protein 30, training 20, supplements 20, habits 20, water 10). If a module is off, the score is shown out of what remains, and the 60 point streak rule becomes 60 percent. That rule and its test change together.
- A lint rule (import boundaries) fails the build if one module imports another.

### Rules that stay in core, not in any module
Day rolls over at 5 am (`todayKey`). Stored field names never change. Data goes through `normDay`. Export and import. No server of our own, free only.

## Mapping from trck today

| Today in `src/lib/` | Becomes |
| --- | --- |
| `score` | `modules/score` |
| `muscles`, `plan` | `modules/training`, `modules/muscles` |
| `fuel`, `catalog` | `modules/protein` |
| `photo` | `modules/photo` |
| `coach`, `context`, `prompt` | `modules/coach` |
| `store`, `dates`, `stats` | `core` |

## openGym: reuse or rewrite

openGym is AGPL-3.0-or-later. Copying or adapting any of its code makes your combined app a derivative work. If you give the app to anyone, or run it for others over a network, you must offer them the complete source under the AGPL, and keep copyright notices. For a single-user private app this costs little, but it ties every reused file, and anything that cannot be separated from it, to the AGPL for good. Its exercise media is licensed separately and must not be reused beyond what NOTICE.md allows. Check NOTICE.md and the licence text yourself before relying on any of this.

**Decision (2026-12-12): reuse openGym code.** Aditya chose this. What follows from it:

- The whole app is released under AGPL-3.0-or-later. Add a `LICENSE` file with the AGPL text, keep openGym's copyright and licence notices on every file taken from it, and say which files were changed.
- Anyone who gets the app, or uses it over a network, must be able to get the full source. A public repo satisfies this. Do not keep a private fork running as a service for others.
- Do not mix in anything that cannot be released under the AGPL. Your own existing trck code is yours to relicense.
- openGym's exercise media is not AGPL. Do not copy it, see `NOTICE.md`.
- Check `LICENSE` and `NOTICE.md` in openGym yourself before the first copy.

**Decision (2026-12-12): no server.** Aditya chose to keep trck's rule "no server of our own". Reuse openGym's frontend and pure logic only. Data stays on the device, and the app deploys as a static build on GitHub Pages. openGym's `api/` is not used, so its sync, passkeys, push and server coach are out.

Suggested mapping, by what each piece is worth:

| openGym piece | Module | Suggestion |
| --- | --- | --- |
| `lib/progression.js`, `onerm.js`, `finish-workout.js` | training | Reuse, with its tests |
| `lib/recovery.js` | muscles | Reuse as a base, then change to trck's 48 hour and soreness rule |
| `lib/sync-merge.js`, `api/sync-stamps.js` | sync | Reuse the merge logic. Needs a server to matter, ask first |
| `api/` (node, passkeys, push) | none | Not wanted. Breaks "no server of our own" |
| `api/coach/core` (providers, pipeline) | coach | Reuse the pipeline and prompts. Keep the Gemini Edge Function as the provider |
| Capacitor shells, watch apps | none yet | Later, as a wrapper around the same web build |
| `catalogue/` exercises | training | Do not reuse media. Text and data need a separate licence check |
| `mcp/` | none | Optional later module |

## Suggested order
1. Add `core` and the module contract. No behaviour change, tests green.
2. Move one small module first (water), then the rest one per commit.
3. Add the import boundary check.
4. Make score read module `score.max`, with tests.
5. Copy openGym pieces one module at a time, with notices, and add the LICENSE.

## Decisions and open items
- Decided: no phone wrapper for now. The app is a web link added to the phone home screen (PWA). Revisit later.
- Decided: repo is named `trck-modular`, public. Aditya must create it (this session cannot). Nothing is pushed there yet.
