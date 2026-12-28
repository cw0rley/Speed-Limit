# Speed & Limit — notes

_Last updated 2026-12-28 (move to a new Claude account)._

A phone app (iOS + Android, React Native + Expo) that shows your current GPS speed next to the
posted speed limit for the road you're on. On iPhone it also shows the same thing on the CarPlay
Dashboard and Lock Screen as a Live Activity. **Free: no ads, no subscription.**

## The five things to know

1. **Work on `feat/carplay-live-activity`.** It is the real trunk. `master` is the default
   branch but is 49 commits behind and abandoned since August. There is no `main`.
2. **Nothing from the last four months has shipped.** The App Store has v1.1.4 (old), and the
   Play listing has been **rolled back since 2026-08-20** over an Android Auto policy rejection
   that is fixed in code but not released.
3. **The open bug is the whole job right now:** the speed limit still goes blank for long
   stretches on a real drive. Three separate causes were found and fixed in October; something
   is still wrong. It needs a Lookup stats screenshot from a drive before anyone writes code.
4. **Never risk a provider bill.** A previous provider ran up ~$1,000 unexpectedly. The data
   layer is built around hard caps and a kill switch. Don't raise a cap, don't add a payment
   method, don't put an API key in the app.
5. **A Claude session cannot build, submit or deploy anything.** No Expo, Apple, Google or
   Cloudflare credentials, and the network blocks the hosts. The owner runs all of that from
   their own machine.

## Where things stand (2026-12-28)

No code has changed since 2026-12-04. Store, Play Console and inbox state below is as recorded
then; it was **not** rechecked on 2026-12-28. Detail is in `docs/handoff/open-items.md`.

**Done** (on the trunk, not shipped to users)
- The OpenStreetMap lookup engine, CarPlay Live Activity, Android Auto policy fix, and the
  coverage tool. 47 of 47 tests pass (rerun 2026-12-28).
- Decision made: free, no ads, no subscription. The subscription code is parked, switched off.
- No open pull requests or GitHub issues.

**Left**
1. Find and fix the limit going blank on long stretches. Blocks the release.
2. Get the Google Play listing un-rolled-back.
3. Ship the free release to both stores.
4. Before the public release: check the NC default limits against the statute, and take HERE out
   of `privacy-policy.html`.
5. Decide what happens to `master`.

**Waiting on someone**

| Who | What |
|---|---|
| Owner | Lookup stats screenshot from a drive on build 32. Nothing on item 1 can start without it. |
| Owner | Check Play Console: did the 2026-11-13 Android build finish, get uploaded, get sent for review? |
| Owner | Declare Play trader status by **2027-02-01**. |
| Owner | Revoke the old HERE key and remove the card. The key is readable on `master`, and this repository is public. |
| Owner | Confirm the Play service-account path in `eas.json` exists on their machine. |
| Owner | Reply to the user in Italy (since 2026-09-14), if not already done. |
| TomTom | Sales inquiry sent 2026-09-28, no reply recorded. Not blocking: store builds never call TomTom. |

**Scheduled tasks:** no Claude scheduled task or GitHub Action runs for this project, so there is
nothing to recreate. The one scheduled job is the Cloudflare Worker's own daily cron, 03:17 UTC
(`proxy/wrangler.toml`). It runs in Cloudflare, so the account move does not affect it. Whether
the deployed Worker matches this config was not checked.

## Starting in a new Claude account

- **`NOTES.md` is not on `master`**, and a new session starts on the default branch. Check out
  `feat/carplay-live-activity` first. If this section is missing there, the handoff branch
  `claude/fervent-cerf-rjba6m` has not been merged yet; use that.
- Connect GitHub and give the Claude GitHub App access to `cw0rley/Speed-Limit`.
- The old cloud environment (`speed-limit`) had nothing to copy: default network access, no
  variables, no saved secrets, no setup script. There were no saved Claude memory notes either.
- Expo, Apple, Google Play and Cloudflare logins are on the owner's machine, so the move does
  not touch them. Work that exists only on that machine is not covered by this note.

## Hard deadline

**2027-02-01** — Google Play trader status must be declared in Play Console, or app updates are
blocked and every app is removed from Play globally. See `docs/handoff/open-items.md`.

## The handoff docs

| File | What's in it |
|---|---|
| [`docs/handoff/overview.md`](docs/handoff/overview.md) | What the project is, who's involved, the goals |
| [`docs/handoff/architecture.md`](docs/handoff/architecture.md) | Stack, branches, Worker and database, builds, how work gets merged |
| [`docs/handoff/decisions.md`](docs/handoff/decisions.md) | Every significant decision and why, dated |
| [`docs/handoff/status.md`](docs/handoff/status.md) | What's built, what's shipped, open PRs |
| [`docs/handoff/open-items.md`](docs/handoff/open-items.md) | Everything left, blockers, who it waits on |
| [`docs/handoff/test-plan.md`](docs/handoff/test-plan.md) | Test coverage and the open bug in detail |
| [`docs/handoff/history.md`](docs/handoff/history.md) | Timeline by date |

[`CLAUDE.md`](CLAUDE.md) is the engineering reference — how the lookup engine, the Worker and
the CarPlay pieces actually work. It is detailed and current. These handoff files cover what it
doesn't: who, why, when, and what's left.

## Keeping this current

Every pull request must update `NOTES.md` and `docs/handoff/`. Running `/save` at the end of a
session does it: it reads what's here, adds what the session established, opens a PR and merges
it.

```bash
npm test     # 47 tests, no dependencies, the only check that exists
```
