# Decisions

_Last updated 2026-12-04. Newest first. Each entry says what was decided, when, and why — the
why matters more than the what, because several of these look wrong without it._

---

## 2026-11-13 — The app stays **free**: no ads, no subscription
**Supersedes the subscription plan of 2026-09-17.**

Ads were considered and rejected on three grounds:

1. In an app you look at *while driving* there is nowhere safe to put one. Not the main screen
   (which is the entire product), not CarPlay, not the Live Activity. Apple reviews driver
   distraction closely.
2. The money does not work. A banner is worth roughly $0.50–0.80 per user per month at this
   scale, against ~$1.75 per user per month for TomTom at the measured call rate. Ads cannot
   fund the paid data source, so they would buy a worse product, not a better one.
3. Free deletes most of the blocking list: Paid Apps Agreement, subscription products,
   RevenueCat setup, App Review's subscription scrutiny, and the ugly problem of taking access
   away from existing free users.

What made it viable: the OSM coverage measurement of 2026-10-28 (below) showed OSM is far better
than the project had assumed.

**Consequence:** a store build is **OSM-only**. It never calls TomTom, because
`lookup/tomtom.js` refuses without a test token or subscriber id. TomTom licensing therefore
drops off the critical path.

**The subscription code stays in the tree, switched off.** It is built and tested, and a future
one-off "Pro unlock for TomTom coverage" — the only revenue shape that still makes sense —
would want most of it. Do not delete it; do not turn `mode` on without a decision to charge.

---

## 2026-10-28 — Measure OSM coverage before building more of it
The project had been running on "OSM coverage is poor in the US, ~11%", taken from a central-NJ
sample that was counted **by way, not by length**, in a different state. Measured properly
around Clayton NC: **73.3% of road length carries a maxspeed tag directly.**

That single number changed the strategy — it is what makes a free, OSM-only app plausible.
`tools/osm-coverage.mjs` exists so this is never assumed again.

**Lesson worth keeping:** three coverage levers were built before measuring. Two of them turned
out to be worth exactly 0% on these roads. Measure first.

---

## 2026-10-28 — Inherit a limit from the *nearest* tagged piece, not by unanimity
The old rule discarded a whole road if any two tagged pieces disagreed — which is precisely what
happens on a road long enough to step from 55 to 45. Those are the roads with the most driving
time on them, so the rule defeated itself. Now the nearest tagged piece within 800 m wins.

**Trade-off accepted:** where inheritance answers, no paid lookup is made, so a wrong guess can
show instead. In a free OSM-only build that beats a blank sign.

---

## 2026-10-28 — Statutory defaults: use them, but never guess the number
`maxspeed:type` / `zone:maxspeed` / `source:maxspeed` say "no sign here; the statutory default
applies" — a real legal limit. Resolved by `lookup/zoneLimits.js`, but only where the value can
be resolved **honestly**:

- a value stating a number (`US-NC:35`) is used as given;
- a named class needs an explicit table entry;
- bare `US:urban` / `US:rural` are **deliberately left unresolved**, because the US default
  varies by state.

Applied *after* the way's own tag and after inheritance, so the table's blast radius stays small.
Rationale: a surveyed sign is evidence; a statutory default is our own table, which might be
wrong. **A wrong number on a speed-limit sign is worse than a blank one.**

---

## 2026-10-28 — Lever C as spatial inference, not a hard-coded class table
The original idea was "all `residential` → 25 mph". Rejected: the app cannot know its
jurisdiction, and NC's unposted municipal default is 35, not 25. Instead `areaDefaultLimit`
reads the local legal context off *other roads of the same class nearby* that carry a zone tag.

Here the neighbours must **agree** — the opposite of the inheritance rule above, on purpose.
Inheriting along one road follows a limit that is expected to step. Inferring an area property
(inside municipal limits or not) is different: two different answers nearby means a boundary
runs through, and a speed limit at a boundary is the case most worth refusing to guess.

---

## 2026-09-21 — HERE is ruled out permanently
Even opening a conversation with HERE requires an account with a payment method, and their Base
plan has no provider-side hard stop — alert emails only. That fails the no-billing rule outright.
All HERE code and keys are gone; the Worker's `/here-route` returns `410` so old installs cannot
resume billing.

---

## 2026-09-17 — TomTom behind a Worker, with caps that cannot be argued with
Chosen over alternatives because the free plan returns `429` instead of charging, and because
the key can be kept server-side. The guard rails (free plan, no card, D1-reserved counters, per-IP
cap, kill switch, fail-closed on any DB error) are documented in `/CLAUDE.md` and
`proxy/README.md`. Drilled live on 2026-09-17 against TomTom's own dashboard and matched.

**Do not** raise the daily cap above the free allowance, add a payment method to TomTom, or put
a TomTom key in the app.

---

## 2026-09-17 — ~~Subscription only, $2.99/month or $24.99/year, 7-day trial~~
**Superseded 2026-11-13.** Recorded because the code, the Worker's subscriber gating and
`docs/STORE-SETUP.md` all still exist and only make sense against this decision.

Also from the same date, and still true if charging ever returns: **Google Play cannot convert a
free app to paid**, which is why it had to be an in-app subscription rather than a paid download.

---

## 2026-09-16 — CarPlay via Live Activity, after Apple refused the entitlement
Apple **refused** the CarPlay Navigation entitlement (Case-ID 21844634), which killed the
full-screen custom sign. The **Driving Task** entitlement was granted on 2026-08-25, but it is
template-only — no custom drawing.

A **Live Activity** needs no CarPlay entitlement at all and renders custom SwiftUI on the CarPlay
Dashboard on iOS 26+. That is the route taken. A widget was considered and rejected: too slow to
refresh for a live speed readout.

---

## 2026-09-16 — Evolve the existing app rather than start a v2
Same bundle id, same store listings, same reviews. The Expo SDK upgrade was deferred until after
launch to avoid stacking risk.

---

## 2026-08-25 — No shared server-side cache of provider answers
TomTom's terms (§11.4) forbid caching to serve multiple clients or users; HERE's say the same.
Only the app's own per-device cache is allowed. Also moot in practice: the Workers Cache API does
nothing on a `workers.dev` domain.
