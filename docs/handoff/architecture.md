# Architecture, environments and process

_Last updated 2026-12-04. For how the lookup engine works internally, read `/CLAUDE.md` — it is
more detailed than this file and is kept current._

## Stack

- **Expo SDK 54**, **React Native 0.81.5**, **React 19.1**, new architecture enabled.
- Plain JavaScript. No TypeScript, no expo-router, no state library.
- `App.js` (~1,100 lines) holds the UI, the drive store, drive mode, Live Activity sync and the
  CarPlay template.
- `lookup/` holds all speed-limit logic as plain JS with no React Native imports, so it runs
  under Node's test runner. This is the part with real test coverage.
- `subscription/` is built but switched off and not shipping (see `decisions.md`).
- **Prebuild / EAS app** — there is no committed `ios/` or `android/` directory. Native config
  is produced by config plugins in `plugins/` at build time.

## Repository and branches

`github.com/cw0rley/Speed-Limit`

| Branch | State |
|---|---|
| `master` | **The default branch, and 46 commits behind.** Last real commit 2026-08-05. Effectively abandoned. |
| `feat/carplay-live-activity` | **The real trunk.** All v2 work lives here. Work from here. |
| `feat/carplay-live-activity-w9qa7a` | A mirror of the above, kept in sync commit-for-commit. An artifact of how sessions were set up; not a separate line of work. |
| `feat/carplay-grid-display` | PR #2, **closed unmerged 2026-12-04**. Superseded approach; its reusable parts are on the trunk. Branch kept for history. |
| `fix/android-auto-rejection` | PR #1, **closed unmerged 2026-12-04**. Its one unique fix was carried onto the trunk first. Branch kept for history. |

**There is no `main` branch.** If an instruction says "merge to main", it means `master` — and
read `open-items.md` first, because merging the trunk into `master` is an unresolved question.

## Environments and hosting

### The app
No servers. The app runs on the phone and talks to two things:

1. **Overpass API** (public OpenStreetMap query servers) — `overpass-api.de`, falling back to
   `overpass.kumi.systems`. Free, donated infrastructure, and **frequently returns 502/504**.
2. **The Cloudflare Worker** (below), only in builds that carry a test token.

### The Worker — `proxy/`
A Cloudflare Worker that is the only thing holding a TomTom API key. The app can never call
TomTom directly.

- Routes: `GET /limit`, `GET /usage`, `GET /snap` (diagnostic), `GET /here-route` → `410`.
- **Database: Cloudflare D1**, named `speed-limit-usage`. Holds the call counters and a short
  subscriber cache. Every paid call is *reserved* in a transaction before it is made, so the
  counters can never undercount. KV was rejected for this because its reads can be ~60 s stale.
- Config lives in `proxy/wrangler.toml`; secrets are set separately with `wrangler secret` and
  are **not** in the repo.
- Deployed with `npx wrangler deploy` from `proxy/`, from the owner's machine.

### Where the API keys live
Nowhere in this repository, and nowhere in these docs. TomTom's key, the test client token and
the RevenueCat secret key are Worker secrets. The RevenueCat *public* SDK key is in `app.json`
and is safe to ship by design.

## Build and deploy

Everything goes through **EAS** (Expo Application Services), configured in `eas.json`.

| Profile | Use |
|---|---|
| `development` | Dev client, internal |
| `preview` | Internal distribution |
| `production` | Store builds. `autoIncrement: true` |
| `testflight` | Extends `production` but uses the `preview` EAS environment, so it carries `EXPO_PUBLIC_TEST_CLIENT_TOKEN` and **can reach TomTom**. For the owner's own testing only. |

```bash
eas build -p ios     --profile testflight --auto-submit   # owner's test builds
eas build -p ios     --profile production                 # store
eas build -p android --profile production                 # store
```

`appVersionSource: "remote"` — EAS owns the build numbers. Never hand-bump them.

**Two traps recorded here because both have already cost time:**

- **Never submit a `testflight`-profile build for App Store review.** It carries the TomTom test
  token.
- `.easignore` has an allow-list for `assets/`, so any runtime-`require()`d image must live
  *outside* `assets/` or EAS silently drops it and the bundle step breaks. That is why
  `carplay-signs/` sits at the repo root.

### What a Claude session cannot do

A cloud session has **no Expo login, no Cloudflare, Apple or Google credentials**, and its
network policy blocks `api.expo.dev`, `dl.google.com` and the Overpass hosts. In practice that
means **every build, store submission, Worker deploy and coverage measurement has to be run by
the owner on their own machine** (`C:\Code\personal\speed-limit`, Windows/PowerShell).

A session can: edit code, run `npm test`, run `expo prebuild` to inspect generated native
config, and read GitHub through `gh api`.

## How work gets reviewed and merged

Be honest about this, because the repo looks more formal than it is:

- **There is no CI.** No `.github/workflows`. "Checks pass" means someone ran `npm test`
  (47 tests, Node's built-in runner, no dependencies) and it was green.
- **There is no second reviewer.** The owner is the only human on the project.
- In practice almost all work has been **committed straight to `feat/carplay-live-activity`**
  and pushed. Two PRs opened in August sat unreviewed for four months and were closed unmerged
  on 2026-12-04; **there are no open pull requests.**
- Pushes go to both `feat/carplay-live-activity` and `feat/carplay-live-activity-w9qa7a` to keep
  them identical.

### The rule that now applies

`CLAUDE.md` carries this rule as of this change:

> Every pull request must include an update to NOTES.md and docs/handoff/ covering what changed,
> what's left, and any decisions.

The `/save` slash command (`.claude/commands/save.md`) exists to do that at the end of a
session: it reads `NOTES.md` and `docs/handoff/`, adds whatever the session established that is
missing, opens a PR and merges it.
