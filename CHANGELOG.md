# CHANGELOG

All notable changes to TephraWatch are documented here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-18

- Hotfix for the smart contract trigger logic that was double-firing payouts on certain grain size threshold crossings — caught this one fast, only affected two test accounts (#1337)
- Bumped USGS feed polling interval back to 30s after the 15s experiment caused rate-limit headaches with their API
- Minor fixes

---

## [2.4.0] - 2026-03-03

- Rewrote the ash deposition accumulation model to account for multi-layer density inversions; the old approach was underestimating by something like 12–18% in high-humidity conditions which was making some vineyard zone clients nervous (#892)
- Added support for configuring custom contractual threshold bands per insured zone type — airports and solar farms now get separate default profiles out of the box
- Optical particle counter ingestion pipeline now handles intermittent node dropout more gracefully instead of just stalling the whole feed
- Performance improvements

---

## [2.3.2] - 2025-11-19

- Fixed a gnarly edge case where grain size classification was returning null for ultra-fine ash plumes (sub-2µm), which was quietly breaking the deposition rate calculations downstream (#441)
- Tweaked the spatial interpolation weights for sparse sensor grids — results look much more reasonable over the Cascades test region now
- Minor fixes

---

## [2.3.0] - 2025-09-04

- Initial rollout of the smart contract payout interface; carriers can now wire in their own contract addresses and the threshold-to-trigger pipeline handles the rest with no manual claims step
- Overhauled the zone ingestion config format — the old YAML structure was getting unwieldy once you had more than a handful of insured sites, switched to a cleaner schema that's actually versionable (#774)
- Added a basic audit log for all threshold breach events so there's a paper trail if anyone wants to dispute a payout trigger
- Real-time dashboard latency is noticeably better after some indexing work on the time-series store