# TODOS

## Wire Buttondown + custom domain when the first stranger asks to subscribe
- **What:** Add Buttondown email subscription and a custom domain to the starsteps site.
- **Why:** Deferred during eng review (T6) — the funnel serves strangers, and the launch audience is known contacts reached by direct email. Site + RSS already cover public distribution.
- **Pros:** ~30 min of work when triggered; converts inbound interest the moment it exists.
- **Cons:** None material; purely a re-entry reminder.
- **Context:** Premise 5 was right-sized in the 2026-07-05 eng review. Trigger condition: any stranger asks how to subscribe, or RSS subscriber count shows organic pickup.
- **Depends on / blocked by:** Public site live (Weekend 3).

## Expand daily detection scope from watchlist to full active GEO catalog
- **What:** Grow the daily pipeline from ~100-150 watchlist+neighbor objects to all ~1000 active GEO objects.
- **Why:** Full coverage is where unknown actors get *discovered* rather than tracked; strengthens the "public SSA authority" growth path.
- **Pros:** Catches behavior on objects nobody thought to watchlist; richer backtests.
- **Cons:** ~10x rate-limit exposure, baseline compute, and triage burden — exactly what the T4 scope pin trimmed to keep the project alive.
- **Context:** Eng review 2026-07-05 pinned live scope watchlist-first. Full-GEO remains backtest-only until the daily triage burden is proven near zero.
- **Depends on / blocked by:** 3+ months of stable watchlist operation; regime classifier (5A) demonstrably suppressing drifter noise.

## Cross-validate detector against Orbital Radar's public maneuver tracker
- **What:** Periodic (monthly) manual comparison of starsteps detections vs orbitalradar.com/satellite-maneuver-tracker for the watchlist objects.
- **Why:** Independent sanity reference for an independent detector; every disagreement is either a threshold bug found or a publishable story ("why the trackers disagree").
- **Pros:** Free external QA; content generator.
- **Cons:** Manual unless scraped (scraping has its own ToU question); avoid anchoring thresholds to their output — they are the check, never the dependency (T1 decision).
- **Context:** Eng review 2026-07-05 kept the detector independent (T1); this uses the commodity product as QA only.
- **Depends on / blocked by:** Detector live (Weekend 3+).
