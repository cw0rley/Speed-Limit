# History

_Last updated 2026-12-28. Dates come from commits, pull requests and vendor email._

## 2026-06 — before the trouble

- **06-23** Becky Cunningham sends road-test videos of the app in use.

The app is live on both stores. HERE Technologies supplies speed limits.

## 2026-07 — CarPlay attempts

- **07-13** CarPlay HUD work: reattach root view controller, window bounds fix.
- **07-14** Version bumped to 1.1.2 for TestFlight.

## 2026-08 — the bill, and the Play rejection

- **08-05** `1953370` **Cut HERE cost** — OSM-first with a KV cache; the blocked CarPlay HUD is
  reverted. This is the last commit that ever reached `master` as real work.
- **08-20** **Google Play rejects the update** under "Auto App Quality Guidelines: App crashes"
  and rolls the listing back to the previous version. Cause: the CarPlay library's Android
  manifest declares an Android Auto navigation service the app never drives, so Play tested it
  on a head unit and found nothing loading.
- **08-20** `2c9255e` "Commit outstanding work before push" — the final commit on `master`.
- **08-25** Apple **grants the CarPlay Driving Task entitlement**.
- **08-25** **PR #1** opened: strip the phantom CarAppService. Author verifies the real Gradle
  merge and submits versionCode 10 to Play production. *Still open.*
- **08-25** `3fbd362` Speed-limit sign graphic in CarPlay via Grid template; version → 1.1.4.
- **08-25** **PR #2** opened for the Grid-template CarPlay display. Closed unmerged 2026-12-04.
- **08-26** `e4e4bab` Switch CarPlay to MapTemplate for a full-screen custom sign.

Around this period the HERE bill lands: **~$1,000**, 420,787 transactions between 2 June and
31 August. Calls without `departureTime` were billed as paid Time Aware Routing, and an old
"40 m OR 15 s" throttle fired ~2,400 times an hour at highway speed.

## 2026-09 — rebuild the data layer

- **09-16** Apple **refuses the CarPlay Navigation entitlement** (Case-ID 21844634). The
  full-screen sign is dead; the MapTemplate branch with it.
- **09-16** `ce8c026` **CarPlay Live Activity prototype** with background drive mode — the route
  around the refusal. EAS build 26 to TestFlight.
- **09-16** `1f35bbb` HERE billing root cause documented; HERE kill switch added.
- **09-17** A heavy day: `ba2506b` replaces HERE with the capped TomTom proxy; `87e07e1` adds
  the area-based OSM lookup engine, drive-mode idle stop and lookup stats; `156d0c8` adds the
  RevenueCat subscription; `aedb842` rewrites the privacy policy; `a5805fe` and `204acc5` run
  the **cap drill** live and confirm it against TomTom's own dashboard.
- **09-17** Decisions recorded: subscription only, $2.99/month or $24.99/year, 7-day trial,
  existing free users do not keep free access.
- **09-18** `c55e53e` Fix the CarPlay limit freezing while the phone is locked — the bug that
  established the "no timers on the drive path" rule.
- **09-21** `8dae382` **HERE ruled out permanently.** TomTom case CS0014609 opened.
- **09-22** First real drive with TomTom: **116 calls in one day** against a 200 cap. Projected
  ~3,500/user/month ≈ $1.75/user/month if paid — too close to the subscription price.
- **09-14** A user in Italy, Ottavio Chesini, writes asking for Italian App Store availability
  and how HERE and OSM are used.
- **09-26** `117a9ac` Cut paid lookups: inherit within a road, reuse OSM areas on device.
  `8fc67ef` Snap to Roads for highways, after Reverse Geocode returned a side street's 25 mph on
  the NJ Turnpike. `78b5847` Worker gains subscriber-only mode.
- **09-28** **TomTom closes case CS0014609** having answered about the HERE Platform — the case
  was opened with HERE's text by mistake and the correction was ignored. Referred to sales. A
  sales-form inquiry goes out the same day; no reply has ever come.

## 2026-10 — make it actually work

- **10-02** Roadmap rewritten; Apple agreements, tax and bank details progressed; RevenueCat
  public SDK key added with the subscription still off.
- **10-20** `0c2ab6c` Lookup tuning: TomTom spacing 30 s → 8 s, new roads wait only 3 s, misses
  retried after 20 min, Worker falls back to Snap when Reverse Geocode finds nothing.
  TestFlight build 31.
- **10-23** Settings sheet tidied — the stats collapse behind one row, because Reset had been
  pushed off the bottom.
- **10-26** **A drive on build 31.** 48% of moving time blank, and no limit at all on the whole
  trip home.
- **10-27** The stats screenshot cracks it. First hypothesis (the app was suspended) is **wrong**
  — driving time had grown, so GPS was flowing. The real tells: 81 "maps reused" in 29 minutes
  and 90 of 91 TomTom calls answered. Two bugs fixed: the **areaStore margin wedge** and the
  **box-transition gap**. Drive mode also learns to resume itself. Android Auto manifest entry
  and `RECORD_AUDIO` stripped the same day.
- **10-28** Third bug found and fixed: **per-point TomTom answers never reached the screen** —
  filed under a cell already left behind, and keyed so the confirmation rule could never accept
  them. Then the three OSM coverage levers, built in a morning.
- **10-28** `tools/osm-coverage.mjs` run on real data for the first time. **73.3% of road length
  around Clayton already carries a maxspeed tag** — not the ~11% the project had assumed from a
  mis-counted NJ sample. Levers B and C measure **0%** here; lever A, 1.6%. The 31-point gap
  between what the map offered (73%) and what the drive showed (42%) was the engine bugs.
- **10-27** Apple **Paid Applications Agreement accepted**.

## 2026-11 — free

- **11-04** Google Play emails: **trader status must be declared by 2027-02-01** or apps are
  removed globally.
- **11-05** **A drive on build 32.** Still goes blank for a long stretch. No stats screenshot
  has been supplied, so this is still undiagnosed.
- **11-06** A different app, Matchday 23, is transferred out of the same Play developer account.
  Speed & Limit is unaffected.
- **11-13** **Decision: the app stays free — no ads, no subscription.** Ads were rejected
  because a driving app has nowhere safe to put one and the revenue could not fund the paid data
  source anyway. The subscription code is parked rather than deleted. `341cde5`.
- **11-13** Play Console shows "changes that may fix some of these violations — send for
  review". An Android production build is started on the owner's machine. **Outcome unknown.**

## 2026-12

- **12-04** This handoff written.
- **12-04** PR #2 **closed** without merging. The Grid-template CarPlay approach died when
  Apple refused the Navigation entitlement in September; every file it touched already exists on
  the trunk, and its reusable parts — the 27 sign PNGs, `generate-signs.js` and `signAssets.js`
  — are byte-identical there. **No pull requests remain open.**
- **12-04** PR #1 **closed** without merging, four months after it was opened. The trunk already
  solves the Android Auto rejection its own way. Its one unique contribution, the `eas.json`
  Play service-account path, was carried onto the trunk first — still unverified, because the
  key file only exists on the owner's machine.
- **12-28** Handoff for a move to a new Claude account. No code changes; `NOTES.md` now carries
  what's done, what's left, who is being waited on, and how to start in the new account.
