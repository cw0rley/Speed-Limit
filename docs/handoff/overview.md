# Overview

_Last updated 2026-12-04._

## What this is

**Speed & Limit** — a phone app that shows the driver's current GPS speed next to the posted
speed limit for the road they are on. Big, glanceable, no navigation, no destination to set.
iOS and Android, from one React Native + Expo codebase.

On iPhone it also puts the same speed and sign on the **CarPlay Dashboard** and the Lock Screen
as a Live Activity.

- Repository: `github.com/cw0rley/Speed-Limit` (public)
- Store name: **Speed & Limit**. Repo and bundle name: `speed-limit` /
  `com.claytonrugby.speedlimit`
- Currently live on both stores at **v1.1.4** — but see `status.md`: the Play listing has been
  rolled back since 2026-08-20, and none of the last four months of work has shipped.

## Goals

1. **Show the limit, reliably.** This is the whole product. The current blocker is that it still
   goes blank for long stretches (`test-plan.md`).
2. **Never be billed by a data provider again.** A previous provider (HERE) ran up ~$1,000
   unexpectedly. Everything about the data layer is built around hard, provable caps. This is
   the owner's firm constraint, not a preference — see `decisions.md`.
3. **Stay free.** No ads, no subscription (decided 2026-11-13).
4. **Get the CarPlay tile working**, since Apple refused the entitlement that would have allowed
   a full-screen custom view.

## Who's involved

| Who | Role |
|---|---|
| **Patrick Cunningham** | Owner and sole developer. Makes every product and spend decision, and runs **all** builds, store submissions and deploys — see `architecture.md` for why none of that can happen from a Claude session. |
| **Claude (Claude Code)** | Writes the code, the tests and these docs. Works in a cloud container with no Expo, Cloudflare, Apple or Google credentials. |
| **Becky Cunningham** | Sent road-test videos of the app in use (2026-06-23). Informal tester, not a contributor. |
| **Ottavio Chesini** | A user in Italy who wrote in on 2026-09-14 (see `open-items.md`). The only unsolicited user contact on record. |

### Accounts and which address owns them

The owner uses several addresses; this matters when looking for history.

- `prcunningham@gmail.com` — Apple Developer, Google Play Console, TomTom, RevenueCat. Nearly
  all vendor mail goes here.
- `pat@claytonrugby.com` — the Gmail account these docs were researched from.
- `pat@matchday23.com` — appears on some Play Console mail.

A separate app, **Matchday 23**, was transferred out of the same Play developer account to
"Matchday LLC" on 2026-11-06. **Speed & Limit was not part of that transfer** and remains in
developer account `5226680355838584216`.

## Where to start reading

1. `status.md` — what exists and what state it is in. Read this before touching anything.
2. `open-items.md` — what is actually blocking.
3. `test-plan.md` — the open bug, which is the most important thing in the project right now.
4. `/CLAUDE.md` in the repo root is the detailed engineering reference and stays the source of
   truth for how the code works. These handoff files cover the things CLAUDE.md does not: who,
   why, when, and what is left.
