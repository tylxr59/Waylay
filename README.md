<p align="center">
  <img src="waylay/logo.svg" alt="Waylay logo" width="96" height="96">
</p>

<h1 align="center">Waylay</h1>

<p align="center">
  Daily price tracker and rep planner for the cheapest Merchant's Favor and Commerce Authority grind in WoW Forever.
</p>

<p align="center">
  <a href="https://tylxr59.github.io/Waylay/">Live report</a> ·
  <a href="LICENSE">MIT License</a>
</p>

---

The Commerce Authority / Durotar Supply and Logistics grind juggles three moving pieces: **Waylaid Crates** (which pay Merchant's Favor for any of several materials), daily **Craftsman's Writs**, and **Forged Delivery Receipts** (Friendly+). Which mix is cheapest depends on today's auction house.

**[tylxr59.github.io/Waylay](https://tylxr59.github.io/Waylay/)** prices every crate fill, writ, and receipt every day from TradeSkillMaster's public data, broken down by region, ruleset, and faction. Nothing to install.

## What's on the site

- **Favor and writ tables.** Sortable tables for all 30 crate fills and 150 writs with cost per Favor/1,000 rep, coin pouch rebates, hand-in NPCs, and hover Wowhead tooltips.
- **Volume-aware rep planner.** Enter your current standing, target standing, Legacy bonus, and spare Favor to get a shopping list capped by TSM's daily sales volume so it doesn't assume unrealistic market supply.
- **Price history.** Daily snapshots chart the cheapest Favor and rep costs over time.

Game data is verified against Wowhead for WoW Forever 1.60.1 (nine writs still have unknown hand-in locations; elite crates aren't covered). Rows showing `–` have no current TSM price and are excluded from the planner; if the planner warns about sales volume, raise **Days** or untick **Stay within normal sales volume**.

## Correcting game data

All game data lives in JSON files under `data/` (`crates.json`, `writs.json`, `sources.json`, `faction.json`). Fix a number in a PR and the next daily build picks it up.

## Acknowledgements and license

MIT. See [LICENSE](LICENSE). Pricing data from [TradeSkillMaster](https://tradeskillmaster.com) public data (not affiliated with or endorsed by TSM); game data from [Wowhead](https://www.wowhead.com/forever) and [Method.gg](https://www.method.gg/wow-forever).
