# Open items and blockers

_Last updated 2026-12-28. Roughly in priority order._

## 1. The limit still goes blank for long stretches — BLOCKING everything

Build 32 was driven on 2026-11-05 and "went out for a big space of time". Three engine bugs had
been fixed before it, so this is either a fourth cause or an incomplete fix.

**Waiting on:** the owner, for the Settings → Lookup stats screenshot from that drive. It has
been requested twice and not yet supplied. Without it this is guesswork.

**The row that matters most** is "Map downloads / failed / timed out" — it was invisible on
earlier screenshots because of a layout bug (fixed 2026-10-28), so it has never actually been
read. The leading hypothesis: the `areaStore` fix of 2026-10-27 made the device cache stricter,
so the engine leans harder on Overpass, and Overpass fails often (502s were seen the same day).

**Likely fix if that holds:** keep using the stale area box while a download retries, instead of
showing nothing. Not built — do not build it before seeing the numbers.

Details in `test-plan.md`.

## 2. Google Play listing is still rolled back — users are affected right now

Rejected 2026-08-20 under "Auto App Quality Guidelines: App crashes". Fixed in code, not shipped.

On 2026-11-13 the Play Console showed "You've made changes that may fix some of these
violations — go to Publishing overview to send the changes for review", and an
`eas build -p android --profile production` was started on the owner's machine.

**Unknown to these docs:** whether that build finished, whether the AAB was uploaded, and
whether it was sent for review. **Check the Play Console first.**

Remaining steps, whatever state it is in:
1. Confirm the merged manifest really has no Auto entry. On the owner's machine:
   `npx expo prebuild -p android --clean`, then
   `.\gradlew :app:processReleaseManifest`, then search
   `app\build\intermediates\merged_manifests\release\AndroidManifest.xml` for `car.application`
   — expect **no matches**. Never done for the trunk's plugin.
2. Upload to **every** track — production plus any internal/closed/open test track. The policy
   page is explicit that the non-compliant bundle must be out of all of them.
3. Then Publishing overview → send for review.

**Waiting on:** the owner (only they can build and upload).

## 3. Play trader status — HARD DEADLINE 2027-02-01

Google emailed on 2026-11-04: every developer must declare trader or non-trader status in Play
Console. **If it is not declared by 1 February 2027, app updates are blocked and the developer
profile and all apps are removed from Google Play globally.**

Play Console → Manage account → Account details → About you → Trader status. Then confirm
per-app under Policy and programs → App content.

Given the free/no-ads decision there is no revenue from the app, which is the usual test for
non-trader, but **this is a legal declaration and the owner's call** — Google warns that
misrepresenting it can mean account suspension.

**Waiting on:** the owner. Nothing technical blocks it.

## 4. `eas.json` Play service-account path — changed, still unverified

**Changed 2026-12-04** to PR #1's value:

```
"serviceAccountKeyPath": "../prforgd/prforgd/google-service-account.json"
```

The trunk had `../Workout/prforgd/...`, written 2026-07-13 and never touched since. PR #1
changed it on 2026-08-25 after a local folder reorg, and that fix had never reached the trunk,
so PR #1's value is the newer evidence by six weeks.

**Still unverified.** The file lives on the owner's machine and no cloud session can see it, and
the reorg was in August — the folder may have moved again. Relative to the repo at
`C:\Code\personal\speed-limit`, the new value resolves to
`C:\Code\personal\prforgd\prforgd\google-service-account.json`. Confirm with:

```powershell
Test-Path C:\Code\personal\prforgd\prforgd\google-service-account.json
```

If that is `False`, find the real file and correct `eas.json`. The failure mode is loud —
`eas submit -p android` stops with a missing-file error — so this cannot silently do the wrong
thing.

## 5. ~~Two Android Auto plugins doing the same job~~ — RESOLVED 2026-12-04

`plugins/withoutAndroidAuto.js` (trunk) is the one that survives. PR #1's
`withRemoveAndroidAuto.js` was never merged and PR #1 is now closed, so there is only one
plugin. The trunk's version also strips `RECORD_AUDIO`, which PR #1's did too.

**What was lost by closing PR #1:** its author had verified the real Gradle
`processReleaseManifest` merge and found zero Auto entries. The trunk's plugin has only ever
been checked through `expo prebuild`, which does not run the manifest merger. That verification
step is still outstanding and is listed under item 2.

## 6. Verify the North Carolina statutory defaults before anyone else runs this

`lookup/zoneLimits.js` asserts `US-NC:urban` → 35 mph and `US-NC:rural` → 55 mph, from a reading
of NC GS 20-141(b) that was **never checked against a source** — the session that wrote it had
no network access to verify. Lever C propagates these to neighbouring roads, so an error spreads.

Harmless for the owner's own testing. Must be verified before a public release.

(They currently have no effect in Clayton NC, which carries no zone tags at all — but they will
fire elsewhere.)

## 7. `privacy-policy.html` still names HERE Technologies

HERE was removed from the app in September. The privacy policy still lists it as a data source —
one mention. A user in Italy noticed and asked about it (item 9). Wrong, and visible to users.

## 8. Decide what happens to `master`

`master` is 49 commits behind and is the repository's default branch. Everything real is on
`feat/carplay-live-activity`. Options: merge the trunk into `master`, make the trunk the default
branch, or leave it.

Deliberately **not** done as part of this handoff — merging 49 commits of unreviewed work into
the default branch is a decision, not a chore.

**Waiting on:** the owner.

## 9. A user in Italy is waiting on a reply (since 2026-09-14)

Ottavio Chesini wrote asking:
- whether **Speed & Limit can be made available on the Italian App Store** — it currently is
  not. With the app free, widening availability costs nothing and is one of the cheapest
  possible wins.
- how HERE and OSM are used, having read the (now wrong) privacy policy. He reports HERE's data
  is accurate in his area, including 30 km/h zones.

**Unknown:** whether the owner ever replied.

## 10. Overpass at scale — the risk that outlives the free decision

The app reads the public, donated Overpass servers. Fine at today's scale; **not** fine at a few
thousand users, where their usage policy does not cover it and throttling starts (502s already
seen). Before any real growth this needs a self-hosted OSM extract or a vector-tile source.

This cost exists whether or not the app ever charges, and it is the only remaining argument for
revenue.

## 11. Residential streets are the coverage floor

After all three OSM levers, 23.4% of road length around Clayton (79.7 km) still has nothing to
go on, almost entirely `residential`. No lever reaches it. Only a per-jurisdiction assumption or
a paid lookup would, and the first is the thing `decisions.md` explains we refuse to guess at.

## Smaller things

- `tools/osm-coverage.mjs` has only ever been run on Clayton NC. Running it on another region
  would say whether the 73% figure generalises.
- The CarPlay Live Activity has **never been tested in a car**. Open unknowns: redraw rate at
  1 Hz, battery cost, and whether App Review accepts the background-location justification.
- Android has no drive mode at all (it would need a foreground service plus
  `ACCESS_BACKGROUND_LOCATION`).
- The old HERE account should have its key revoked and its card removed. The key is still readable
  in `App.js` and `CLAUDE.md` on `master` and in git history, and the repository is public, so
  revoking it is the only real fix.
- No trip history, no speed smoothing — both nice-to-have, neither blocking.

## Not blocking any more

- **TomTom licensing.** A store build never calls TomTom, so the unanswered questions only
  govern the owner's own test builds. Case CS0014609 was closed on 2026-09-28 with no answers —
  TomTom replied about the HERE Platform, having misread the request, then referred it to sales.
  A sales-form inquiry was sent the same day and has had no reply.
- **Apple Paid Applications Agreement** — accepted 2026-10-27. No longer needed for anything
  now that the app is free, but it is done.
- **App Store Connect API access** — approved.
