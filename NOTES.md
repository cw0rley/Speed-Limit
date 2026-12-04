# Speed & Limit — notes

_Last updated 2026-12-04._

A phone app (iOS + Android, React Native + Expo) that shows your current GPS speed next to the
posted speed limit for the road you're on. On iPhone it also shows the same thing on the CarPlay
Dashboard and Lock Screen as a Live Activity. **Free: no ads, no subscription.**

## The five things to know

1. **Work on `feat/carplay-live-activity`.** It is the real trunk. `master` is the default
   branch but is 46 commits behind and abandoned since August. There is no `main`.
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
