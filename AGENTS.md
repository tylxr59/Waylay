# AGENTS.md

## Stack

Zero-dependency Python 3.11+ static site generator (`waylay/`) driven by JSON game data (`data/`), daily price snapshots (`history/`), and GitHub Actions -> GitHub Pages (`.github/workflows/report.yml`).

## Commands

```sh
python -m unittest discover -s tests
python -m waylay build --all                  # build all region/ruleset pages into site/
python -m waylay build --all --no-snapshot    # build without modifying history/
python -m waylay build                        # US region-wide page only
python -m waylay summary -n 15                # terminal summary, no HTML
```

`build` also accepts `--region`, `--realm <tsm slug>` (e.g. `roleplay-pvp-alliance`), and `--csv items.csv`; `summary` accepts `--basis market|sale|buyout|historical`.

## Conventions and pitfalls

- **Zero third-party dependencies.** Keep the generator stdlib-only Python 3.11+.
- **TSM volume data scope.** TSM only publishes `sold/day` region-wide, so ruleset/faction pages intentionally borrow region-wide volume numbers for the planner's volume caps.
- **Data provenance.** When confirming a writ requirement against Wowhead in `data/writs.json`, set `"requiresSource": "wowhead-quest"`. Keep `data/sources.json` as the single source of truth for which region/ruleset pages get built.
- **Avoid dirtying `history/` during local testing.** Pass `--no-snapshot` when running `waylay build` locally so you don't commit test snapshots.

## Daily builds and deployment

`.github/workflows/report.yml` runs daily at 10:17 UTC (and on pushes to `main` touching `data/**`, `waylay/**`, or the workflow). It runs unit tests, builds `site/`, commits the day's snapshot to `history/`, and deploys to GitHub Pages. No version tags are used.
