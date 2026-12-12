# Modular structure proposal

For review by Aditya. Nothing here is built yet. Not legal advice.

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

Two clean choices:

1. **Rewrite, borrow ideas only.** Ideas, data shapes you design yourself and architecture are not copyright. Keep trck's own licence. Do not read code while writing the equivalent. Safest if you may ever want to close the source.
2. **Adopt AGPL for the whole app.** Reuse openGym code directly, put the project under AGPL-3.0-or-later, publish source. Fastest.

Mixing is the trap: copying a few files and keeping the rest private is not allowed once it is distributed or served.

Suggested mapping, by what each piece is worth:

| openGym piece | Module | Suggestion |
| --- | --- | --- |
| `lib/progression.js`, `onerm.js`, `finish-workout.js` | training | Rewrite (small, and the rules are yours) or reuse under option 2 |
| `lib/recovery.js` | muscles | Rewrite. trck's 48 hour and soreness rule differs |
| `lib/sync-merge.js`, `api/sync-stamps.js` | sync | Rewrite on Supabase, or skip. Needs a server, ask first |
| `api/` (node, passkeys, push) | none | Not wanted. Breaks "no server of our own" |
| `api/coach/core` (providers, pipeline) | coach | Ideas only. trck's coach is Gemini through an Edge Function |
| Capacitor shells, watch apps | none yet | Later, as a wrapper around the same web build |
| `catalogue/` exercises | training | Do not reuse media. Text and data need a separate licence check |
| `mcp/` | none | Optional later module |

## Suggested order
1. Add `core` and the module contract. No behaviour change, tests green.
2. Move one small module first (water), then the rest one per commit.
3. Add the import boundary check.
4. Make score read module `score.max`, with tests.
5. Decide reuse or rewrite for openGym pieces, then proceed.

## Questions for Aditya
1. Rewrite (keep your licence) or adopt AGPL and reuse openGym code?
2. Do you want the web app only, or also a phone wrapper later?
3. Name for the new GitHub repo, and public or private? I have not created one.
