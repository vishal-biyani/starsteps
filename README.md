# starsteps (site)

Public site for **starsteps** — independent analysis of satellite maneuvers, proximity operations, and pattern-of-life in orbit, by Vishal Biyani.

- Served via GitHub Pages from this repo.
- Content here is **generated**: the private `starsteps-pipeline` repo detects events from Space-Track GP data and pushes derived analysis, event notices, and briefs into this repo. Only derived analysis is published — never raw catalog data.
- Layout: bylined analysis lede → detected-events table (routine station-keeping filtered out) → watchlist rail → track-record slot → RSS.

Design doc: `starsteps-pipeline/docs/design.md` (canonical copy also in `~/.gstack/projects/starsteps/` for gstack skill discovery).
