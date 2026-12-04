# Status

_Last updated 2026-12-04._

## The one-paragraph version

Four months of work — the whole OSM lookup engine, the CarPlay Live Activity, the subscription
system, the Android Auto policy fix, the coverage levers — sits **unmerged on
`feat/carplay-live-activity`**. `master` is 46 commits behind and has not moved since
2026-08-05. Nothing from that work has reached either store. The iOS side is on TestFlight and
still has an open bug; the Play listing has been rolled back since 2026-08-20.

## Shipped to users

| Store | State |
|---|---|
| App Store | **v1.1.4 live.** Predates everything below. |
| Google Play | **Rolled back since 2026-08-20.** Google rejected the update under "Auto App Quality Guidelines: App crashes" and reverted the listing to the previous version. Still unresolved — see `open-items.md`. |

## Built and on the trunk (`feat/carplay-live-activity`), not shipped

**Speed-limit lookup (`lookup/`)** — the bulk of the work.
- Area-based OSM download (~1.6 km box shifted ahead), on-device road matching by distance,
  heading agreement and one-way direction.
- On-device area store, 14-day reuse, so a repeated route needs no download.
- Inheritance from the nearest tagged piece of the same road.
- Statutory-default tags (`maxspeed:type` and friends) via `lookup/zoneLimits.js`.
- Nearby-zone defaults for roads with nothing of their own.
- TomTom fallback through the Worker, per road and per point, with spacing and back-off.
- Stats counters, persisted and shown in Settings, split by source.
- Watchdogs on every GPS fix rather than timers, because JS timers may not fire while the phone
  is locked.

**CarPlay (iOS)**
- Live Activity (SwiftUI) for the CarPlay Dashboard, Lock Screen and Dynamic Island.
- Local Expo module `modules/speed-limit-activity` bridging JS to ActivityKit.
- Drive mode: background location + Live Activity, with a 10-minute idle stop and (since
  2026-10-27) automatic resume when the car moves again.
- Driving Task CarPlay template showing the limit.
- **Never tested in an actual car.**

**Android policy fix** — `plugins/withoutAndroidAuto.js` strips the Android Auto manifest entry
and `RECORD_AUDIO`. Verified against real `expo prebuild` output; **not** verified against
Gradle's merged manifest from this branch.

**Subscription (`subscription/`)** — complete and unit-tested: paywall, notice banner, Settings
section, Worker-side entitlement gating. **Switched off and not shipping** (`decisions.md`).

**Tooling** — `tools/osm-coverage.mjs` measures OSM-only coverage for a real area, length-
weighted, with retries across both Overpass endpoints.

**Docs** — `/CLAUDE.md` is thorough and current. `docs/ROADMAP.md` was rewritten 2026-11-13 for
the free decision. `docs/STORE-SETUP.md` describes the subscription setup and is now parked.

## In progress

**Nothing is mid-edit.** The working tree is clean. The project is waiting on a diagnosis, not
on unfinished code — see `test-plan.md`.

The last thing attempted was `eas build -p android --profile production` on the owner's machine
on 2026-11-13. **Its outcome is unknown to these docs** — see `open-items.md`.

## Pull requests

**None are open.** Both August PRs were closed unmerged on 2026-12-04 after checking what each
one held that the trunk did not.

### PR #3 — handoff notes → `feat/carplay-live-activity` (2026-12-04) — **MERGED**
Added `NOTES.md` and `docs/handoff/`, the rule that every PR updates them, and `/save`.

### PR #1 — `fix/android-auto-rejection` → `master` — **CLOSED 2026-12-04, not merged**
"Fix Android Auto rejection: strip phantom CarAppService from APK"

Closed because the trunk already solves the same problem. Its one piece of unique value — the
`eas.json` service-account path — was carried across first (`open-items.md` item 4). For the
record, what it contained:
- the plugin is named **`withRemoveAndroidAuto.js`**, so merging it would leave two plugins
  doing one job;
- its author **verified the real Gradle `processReleaseManifest` merge** and reported zero Auto
  entries, which the trunk's version has never had done to it;
- it says build **versionCode 10** was produced and submitted to Play production — yet the
  listing is still rolled back, so either that submission failed or it was never rolled out;
- it also fixed `eas.json`'s stale Play `serviceAccountKeyPath` — **now carried onto the trunk**
  (2026-12-04).

### PR #2 — `feat/carplay-grid-display` → `master` — **CLOSED 2026-12-04, not merged**
"CarPlay: show speed-limit sign tile via Grid template"

The Grid-template approach, superseded by the Live Activity after Apple refused the Navigation
entitlement. Closed after checking that **every file it touched already exists on the trunk**,
and that its reusable parts — the 27 `carplay-signs/` PNGs, `generate-signs.js` and
`signAssets.js` — are byte-identical there. Nothing was lost. The branch is kept for history.

## Test and build state

- **47 automated tests, all passing** (`npm test`). Covers the lookup engine, the Worker's pure
  logic and the subscription copy helpers. No UI or native tests.
- Latest TestFlight build: **32** (iOS, `testflight` profile), built 2026-11-05 from the trunk.
- No CI exists.
