# Grid Watch

**An automated watch on where PG&E's distribution grid is running out of room, and where truck and bus fleets are already asking for power.**

<!-- TODO screenshot: reports/DIGEST.md rendered on GitHub, showing the tier counts and top leads -->

## What it does and why

Electrifying trucks and buses means plugging megawatts of new load into distribution feeders that were not built for it. PG&E publishes its distribution planning data through GRIP (the Grid Resource Integration Portal), but that data is a moving target: ratings, load forecasts and the queue of new load requests change between releases, and nobody keeps the old versions around.

Grid Watch keeps them. On a schedule, it:

1. Checks PG&E's public GRIP ArcGIS service for changes (no API key needed).
2. When something changed, saves a dated snapshot of the raw layers.
3. Scores every feeder for spare capacity from 2026 through 2030 and sorts it into a tier.
4. Flags constrained feeders where medium and heavy duty (truck and bus) EV load requests are already on file.
5. Reruns a set of small experiments and writes a plain-language digest to [`reports/DIGEST.md`](reports/DIGEST.md).

Over time the snapshots become a record of how PG&E's own forecasts for the same feeder move from release to release.

> GRIP is an illustrative planning tool, not a guarantee of capacity (PG&E Advice Letter 7899-E). Nothing here replaces a utility engineering study.

## Features

- **Change-aware polling.** Reads each layer's `lastEditDate` first and exits early when PG&E has not changed anything, so a scheduled run is cheap.
- **Feeder scoring.** Effective headroom per year is the lower of the feeder's and its substation bank's headroom (rating minus forecast peak load, in MW).
- **Tier classification.** Every scored feeder lands in exactly one tier (see [Definitions](#definitions)).
- **Fleet demand signal.** Counts non-cancelled Transportation load requests in the MD or HD categories, from both PG&E's known and pending load layers, per feeder.
- **Snapshot diff.** Each new snapshot lists tier changes, 2027 headroom moves of 0.5 MW or more, new feeders, and new truck and bus requests versus the previous snapshot.
- **Experiments.** Four scripts that each answer one question and write one CSV to `reports/`.
- **Daily digest.** A short Markdown summary so readers never have to open the raw data.
- **Proof-checked tier rules.** The tier logic is restated in [Bend](https://bend-lang.com), four safety laws are proven by exhaustive case analysis, and CI cross-checks the Bend tiers against the Python output on the newest snapshot.
- **Zero cost to run.** Python standard library only, on free GitHub Actions minutes, with no keys or paid services.

## Sample site power reports

The same public data, taken down to a single site. Each report finds the likely serving feeder and bank, estimates hour-by-hour grid headroom and flexible-connection limits, and models how many vehicles the site can charge per day and at what cost. Both are anonymized and built entirely from public data.

- [Sample Site Power Report A: California school bus depot](sample-reports/Sample_Site_Power_Report_A_School_Bus_Depot.pdf)
- [Sample Site Power Report B: California truck-charging hub](sample-reports/Sample_Site_Power_Report_B_Truck_Charging_Hub.pdf)

Method, findings and caveats: [`sample-reports/README.md`](sample-reports/README.md). The code that produced these reports is not part of this repository.

<!-- TODO screenshot: one page from a sample site power report (for example the month x hour headroom chart) -->

## Architecture

```mermaid
flowchart LR
    A[PG&E GRIP<br/>ArcGIS FeatureServer] -->|lastEditDate check| B{Changed since<br/>last snapshot?}
    B -- no --> E
    B -- yes --> C[pipeline/pge_grip.py<br/>pull 7 layers, classify, diff]
    C --> D[(data/pge_grip/&lt;timestamp&gt;/<br/>raw layers + feeders_classified.csv<br/>+ summary.json)]
    C --> S[reports/latest_summary.json]
    D --> E[experiments/e01..e04]
    E --> R[reports/*.csv]
    S --> G[pipeline/digest.py]
    R --> G
    G --> H[reports/DIGEST.md]
    D --> X[bend/check.sh<br/>proof gate + cross-check]
```

**Pipeline** (`pipeline/pge_grip.py`) pulls these layers from PG&E's `DRPComplianceRelProd` FeatureServer:

| Layer | Saved as | Used for |
|---|---|---|
| 28 | `gna_sub` | Saved with the snapshot |
| 31 | `df_sub` | Bank ratings and forecast loading |
| 11 | `gna_circ` | Need date and primary driver per feeder |
| 13 | `df_circ` | Feeder ratings and forecast loading |
| 33 | `pending` | Pending load requests (fleet signal) |
| 19 | `known` | Known load requests (fleet signal) |
| 2 | `feeders` | Saved with the snapshot |

**GitHub Actions** (`.github/workflows/grid-watch.yml`) has two jobs:

- `run`: every 6 hours (cron `17 */6 * * *`) and on manual dispatch, sets up Python 3.12, runs `./run_all.sh`, and commits `data/` and `reports/` as `grid-watch-bot` only when something changed.
- `laws`: installs Bend and runs `./bend/check.sh`, which requires `bend PROOF.bend` to print `ALL PROOFS CHECK` and then compiles `tiers.bend` to JavaScript and compares its tiers with the newest `feeders_classified.csv`.

## Definitions

- **Feeder**: one medium-voltage line leaving a substation bank and serving an area.
- **Headroom** = rating minus forecast peak loading (MW). Negative means a deficiency.
- **Effective headroom** = the lower of the feeder's headroom and its bank's headroom.
- **Tiers**, checked in this order:

| Tier | Rule (as implemented) |
|---|---|
| `PERSISTENT` | Effective headroom below 0 in every year 2026 to 2030 |
| `CONSTRAINED_NOW` | Effective headroom below 0 in 2026 or 2027, but not every year |
| `TIGHT` | Not short in 2026 or 2027, but 2027 peak loading is at least 90% of rating (feeder or bank) |
| `EMERGING` | Fine through 2027, first shortfall in 2028 to 2030 |
| `OPEN` | None of the above |

- A GRIP value of -99.99 means redacted or blank; any value at or below -99 is treated as missing.

## Experiments

| # | Question | Output |
|---|---|---|
| E01 | Which `PERSISTENT`, `CONSTRAINED_NOW`, `TIGHT` or `EMERGING` feeders already have truck or bus fleets asking for power? | `reports/leads.csv` |
| E02 | How does PG&E's 2027 headroom forecast for the same feeder drift between the first and the newest snapshot? | `reports/drift.csv` |
| E03 | How sensitive is the "constrained" count to the definition (headroom and loading thresholds)? | `reports/definition_sensitivity.csv` |
| E04 | Which PG&E divisions have the most constrained feeders and fleet requests on them? | `reports/by_division.csv` |

To add one, drop `experiments/eNN_name.py` that reads snapshots through `experiments/common.py` (`snapshots()`, `classified()`, `raw()`) and writes one CSV to `reports/` with `out()`. `run_all.sh` picks it up automatically.

## Install and run

**Requirements:** Python 3 (CI uses 3.12). No third-party packages and no API keys. Network access to `services2.arcgis.com`.

```bash
git clone https://github.com/Elshowaya/grid-watch.git
cd grid-watch
./run_all.sh            # pull only if PG&E changed, then run experiments and the digest
./run_all.sh --force    # pull and save a new snapshot even if nothing changed
```

`run_all.sh` runs, in order: `python3 pipeline/pge_grip.py`, each `experiments/e*.py`, then `python3 pipeline/digest.py`. Read the results in `reports/DIGEST.md` and the CSVs beside it.

**Tier proofs (optional).** Needs [Bend](https://bend-lang.com) and Node.js:

```bash
curl -fsSL https://bend-lang.com/install.sh | BEND_NO_TELEMETRY=1 sh
export PATH="$HOME/.bend/bin:$PATH"
BEND_NO_TELEMETRY=1 ./bend/check.sh
```

Rules for editing the tier laws are in [`bend/README.md`](bend/README.md).

## Configuration

There is no config file. Everything is set in code:

| Setting | Where | Current value |
|---|---|---|
| GRIP service URL and layer list | `B`, `LAYERS` in `pipeline/pge_grip.py` | `DRPComplianceRelProd` FeatureServer, layers 28, 31, 11, 13, 33, 19, 2 |
| Forecast years | `YEARS` in `pipeline/pge_grip.py` | 2026 to 2030 |
| Tier thresholds | `classify()` in `pipeline/pge_grip.py` (mirrored in `bend/tiers.bend`) | headroom below 0 MW; loading at least 90% |
| Schedule | `cron` in `.github/workflows/grid-watch.yml` | every 6 hours at minute 17 (UTC) |
| Force re-pull | command line | `--force` |

If you change a tier rule in Python, change `bend/tiers.bend` to match and keep `bend PROOF.bend` at `ALL PROOFS CHECK`.

## Repository layout

```
.github/workflows/grid-watch.yml   scheduled pipeline and Bend proof gate
run_all.sh                         pull, experiments, digest
pipeline/
  pge_grip.py                      poll GRIP, snapshot, classify, diff, summary
  digest.py                        writes reports/DIGEST.md
experiments/
  common.py                        snapshot loaders and CSV writer
  e01_leads.py ... e04_division_map.py
data/pge_grip/<YYYY-MM-DD_HHMM>/   one folder per snapshot: raw layers (.json.gz),
                                   edit_dates.json, feeders_classified.csv, summary.json
reports/                           DIGEST.md, latest_summary.json, experiment CSVs
bend/                              tier rules, laws, proofs, check.sh, crosscheck.mjs
sample-reports/                    two anonymized site power reports (PDF)
SOURCES.md                         live data source and candidate sources
```

## Roadmap

Candidate sources from [`SOURCES.md`](SOURCES.md). None of these are implemented or verified yet.

- [ ] SCE DRPEP / ICA and grid needs maps (Inland Empire)
- [ ] SDG&E ICA and grid needs data
- [ ] PG&E ICA hosting capacity by line section, for finer than feeder level
- [ ] CPUC distribution planning filings (GNA/DDOR), to grade PG&E's past forecasts year over year
- [ ] CEC, CALeVIP and EnergIIZE funded charging sites
- [ ] CARB Advanced Clean Fleets and HVIP vouchers
- [ ] FMCSA motor-carrier census, to match feeder areas to fleet operators
- [ ] County building and electrical permits for charger installs

## Data and caveats

- All data comes from PG&E's public GRIP service. See [`SOURCES.md`](SOURCES.md).
- GRIP is illustrative and does not guarantee capacity availability (PG&E Advice Letter 7899-E).
- Tiers are a working definition built for screening. E03 exists to show how much the count depends on that definition.

## Author

Built by Hussein Elshowaya, an electrical engineer interested in power systems. GitHub: [@Elsh22](https://github.com/Elsh22).

<!-- TODO: add contact or LinkedIn link if desired -->

## License

No license file is included yet, so default copyright applies. <!-- TODO: choose a license (for example MIT) and add LICENSE -->
