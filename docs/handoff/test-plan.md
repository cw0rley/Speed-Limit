# Testing and known bugs

_Last updated 2026-12-04._

## What is tested automatically

`npm test` → `node --test` over `lookup/__tests__/*.test.mjs` and
`subscription/__tests__/*.test.mjs`. **47 tests, all passing.** No dependencies beyond Node, so
it runs anywhere in a second.

Covered:

- **Lookup engine** — road matching, area download and reuse, the 2-fix confirmation rule, the
  stale-blank rule, inheritance, statutory defaults, nearby-zone defaults, TomTom spacing and
  back-off, and the watchdogs.
- **Regression tests for every bug fixed in October**, each one checked by reverting the fix and
  confirming the test goes red. That check matters: a regression test that passes against the
  broken code is worthless.
- **Worker logic** — the pure parts: entitlement rules, app-user-id validation, snap-vs-geocode
  road-class choice, point validation, TomTom unit parsing.
- **Subscription copy** — trial length, savings, legal text.

## What is not tested

Everything that needs a device or a network:

- No UI tests. `App.js` has no coverage at all.
- No native tests — the Swift Live Activity and the Expo module are only exercised by building.
- No integration test against real Overpass or the real Worker.
- No CI, so nothing runs automatically. `npm test` is manual.

## How a change actually gets verified

1. `npm test` in the repo.
2. For an engine change, add a regression test **and prove it fails without the fix.**
3. For native or config changes, `npx expo prebuild` and read the generated files.
4. For anything user-visible: a TestFlight build and a real drive. This is the only way to learn
   whether the lookup is actually working, and it is the step that keeps finding the bugs.

## Open bug — the limit goes blank for long stretches

**The most important open thing in the project.**

| Drive | Build | Result |
|---|---|---|
| 2026-10-26 | 31 | 48% of moving time blank; nothing at all on the whole trip home |
| 2026-11-05 | 32 | "went out for a big space of time" — still bad |

Build 32 contained fixes for three separate causes found in the 2026-10-26 stats:

1. **The device map store wedged the refresh.** `areaStore.get` tested coverage with margin 0
   while the engine refetches within 250 m of the box edge, so the store kept handing back the
   box the engine was trying to replace. Driving *back* along a road put you near each stored
   box's trailing edge, so no new box was ever downloaded. (81 "maps reused" in 29 minutes was
   the tell.)
2. **Leaving a box with its replacement in flight asked nothing at all** — not OSM, not TomTom.
3. **Per-point TomTom answers never reached the screen.** They were filed under a ~10 m cell the
   car had already left, and keyed so the 2-fix confirmation could never accept them. Once the
   60 s stale rule blanked the display, nothing on that path could un-blank it. (90 of 91 calls
   answered, 8% of display time, was the tell.)

All three have regression tests verified against the unfixed code. Something is still wrong.

### Diagnosing it — do this first

**Get the Settings → Lookup stats screenshot from a drive on build 32 or later.** Reset stats
before setting off, or the numbers blend with an earlier drive and say nothing.

Read in this order:

| Row | What it tells you |
|---|---|
| **Map downloads, failed / timed out** | The prime suspect. Never actually been read — a layout bug hid the value until 2026-10-28. The `areaStore` fix made the engine lean harder on Overpass, and Overpass fails often. |
| **Driving time** | Did it grow by the length of the drive? If not, the app was not receiving GPS at all and the data layer is innocent. This is what disproved the first hypothesis on 2026-10-26. |
| **No limit shown** | The headline. 48% on build 31. |
| **Limit from OpenStreetMap** | Compare against 73.3%, which is what the map data actually offers around Clayton. A large gap means the engine, not the data. |
| **inherited / implied / assumed** | The three OSM levers, counted separately on purpose so each can be judged alone. |
| **TomTom calls, found / none** | Flat calls with a rising TomTom share means the display fix worked. |

### Leading hypothesis

Overpass failures. The fix would be to keep using the stale area box while a download retries,
rather than showing nothing. **Do not build it before reading the numbers** — the last two
hypotheses in this project were both wrong, and both were settled by the stats in one minute.

## Known-good reference numbers

From `tools/osm-coverage.mjs` on an 8 km box around Clayton NC, 2026-10-28 (1,108 ways,
340.8 km):

| | Share of road length |
|---|---|
| maxspeed on the way itself | 73.3% |
| + inherited from nearest piece | +1.6% |
| + statutory default from its tags | 0% (no zone tags in this area) |
| + default nearby roads agree on | 0% (same reason) |
| **nothing to go on** | **25.2%**, almost all `residential` |

Caveat: length under-weights residential streets, since you spend more time per kilometre on
them. The blank share felt on a drive will run higher than 25% unless the route is mostly
arterial.

## Things that have never been tested at all

- **The CarPlay Live Activity in a car.** Redraw rate at 1 Hz updates, battery cost, and whether
  App Review accepts the background-location justification are all unknown.
- **The Gradle merged manifest on the trunk's Android Auto plugin.** Verified only through
  `expo prebuild`, which does not run the manifest merger. PR #1 did verify its own version.
- **Android drive mode** — does not exist.
- **Any device other than the owner's iPhone.**
