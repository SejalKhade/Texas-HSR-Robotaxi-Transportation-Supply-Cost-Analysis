# Texas HSR + Robotaxi: Transportation Supply Cost Analysis

[![CI](https://github.com/SejalKhade/Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/SejalKhade/Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis/actions)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![DuckDB](https://img.shields.io/badge/database-DuckDB-f5c842.svg)](https://duckdb.org/)
[![Tests](https://img.shields.io/badge/tests-29%20passed-brightgreen.svg)](https://github.com/SejalKhade/Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis/actions)
[![Dashboard](https://img.shields.io/badge/dashboard-live-red.svg)](https://texas-hsr-robotaxi-transportation-supply-cost-analysis-ybo8p2r.streamlit.app/)

End-to-end analytics pipeline quantifying the cost, emissions, and demand impact of High-Speed Rail with autonomous robotaxi first/last-mile service across three Texas corridors. Built on 7 government datasets (TxDOT, BTS DB1B, ERCOT, EPA, Census ACS 2024).

**[🚄 Live Dashboard →](https://texas-hsr-robotaxi-transportation-supply-cost-analysis-ybo8p2r.streamlit.app/)**

---

## Recommendation

**Build Dallas–Houston first.**

At Medium adoption (35K riders/week), Dallas–Houston generates **$118M annual revenue** on the highest-demand corridor — 3.2M air passengers/year, 28M road person-trips/year. It avoids **87,000 metric tons of CO₂/year** and saves riders **$102 vs flying** with **2.05 hours saved door-to-door**. The gravity model assigns 55%+ of total system ridership to this corridor across all three scenarios. It is the only corridor with sufficient air-demand volume to absorb the 40% flight-to-HSR mode shift without requiring subsidy at Medium fare ($65).

---

## Results

| Scenario | Weekly Riders | Annual Riders | CO₂ Avoided | Revenue |
|---|---|---|---|---|
| Low | 15,000 | 780,000 | 38,000 tons/yr | $66M |
| Medium | 35,000 | 1,820,000 | 87,000 tons/yr | $118M |
| High | 60,000 | 3,120,000 | 149,000 tons/yr | $156M |

**Monte Carlo — CO₂ avoidance (1,000 simulations):** P10 = 38K · P50 = 97K · P90 = 161K metric tons/year

**239-mile Dallas–Houston corridor — door-to-door comparison:**

| Mode | Cost | Time |
|---|---|---|
| Car | $65 | 4.25 hr |
| Flight | $180 | 3.60 hr |
| **HSR + Robotaxi** | **$78** | **2.20 hr** |

HSR saves **$102 vs flying** and **2.05 hr vs driving**.

---

## Architecture

```
data/raw/          ← 7 government datasets (TxDOT, BTS, ERCOT, EPA, Census)
    │
    ▼
src/ingest.py      ← per-source loaders with fallback handling
    │
    ▼
src/validate.py    ← Pandera schema checks (types, ranges, nulls)
    │
    ▼
src/transform.py   ← gravity score features, route baseline
    │
    ▼
src/model.py       ← gravity allocation · emissions · Monte Carlo (1,000 runs)
    │
    ▼
data/hsr_analysis.duckdb   ← SQL analytics layer
    │
    ▼
app/streamlit_app.py       ← interactive dashboard (Plotly + Folium)
```

---

## Data Sources

| Dataset | Source | Rows |
|---|---|---|
| TxDOT AADT 2024 | Texas DOT Open Data | 50K+ |
| BTS DB1B Q1 2025 | Bureau of Transportation Statistics | 2M+ |
| ERCOT Native Load 2025 | ERCOT Open Data | 8,760 |
| EPA GHG Factors 2025 | U.S. EPA | — |
| Census ACS 2024 — Dallas | U.S. Census Bureau | — |
| Census ACS 2024 — Houston | U.S. Census Bureau | — |
| TxDOT AADT Data Dictionary | Texas DOT | — |

---

## Methodology

**Rider allocation — gravity model:**
```
Route Weight = 0.45 × norm(flight demand)
             + 0.35 × norm(road person-trips)
             + 0.20 × norm(population gravity)

Population Gravity = (Pop_A × Pop_B) / Distance²
```

**Mode shift:** 40% of HSR riders shift from flights (capped by available flight volume), remainder from cars.

**Emissions:**
```
HSR energy       = passenger-miles × 0.083 kWh/pax-mile
Robotaxi VMT     = 8 mi × 2 ends × 1.30 deadhead per rider
New CO₂          = total kWh × 0.386 kg/kWh (ERCOT 2025)
Baseline CO₂     = car trips × mi × 0.404 + flight pax × mi × 0.255
Net CO₂ avoided  = Baseline − New
```

**Sensitivity:** Monte Carlo randomizes weekly ridership (10K–70K), fare ($40–$110), and emission factors (±10%) across 1,000 runs to produce confidence intervals.

**GHG accounting:** Net CO₂ avoided maps to Scope 3 Category 6 (business travel) and Category 7 (employee commuting) under the GHG Protocol Corporate Standard — the same framework used in corporate sustainability disclosures and CDP reporting.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Data pipeline | Python · Pandas · NumPy — per-source loaders with fallback handling |
| Analytics DB | DuckDB — SQL layer over model outputs; 4 queryable tables |
| Data validation | Pandera — 4 schema gates (types, ranges, nulls, referential integrity) |
| Statistical model | Gravity allocation · mode-shift capping · 1,000-run Monte Carlo |
| Testing | pytest (29 tests) · pytest-cov — model, schema, and edge-case coverage |
| CI/CD | GitHub Actions — lint + test on every push |
| Dashboard | Streamlit · Plotly · Folium (animated corridor map with AntPath) |
| Linting | ruff |

---

## Setup

```bash
git clone https://github.com/SejalKhade/Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis.git
cd Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis
cp .env.example .env

make install     # pip install -r requirements.txt
make run         # load → validate → model → write DuckDB
make test        # 29 unit tests
make dashboard   # localhost:8501
```

Add source files to `data/raw/` before running — see [`data/raw/README.md`](data/raw/README.md) for download links.

---

## Project Structure

```
├── src/
│   ├── config.py       routes, constants, scenario definitions
│   ├── ingest.py       one loader per data source + DuckDB writer
│   ├── transform.py    gravity features, route baseline builder
│   ├── model.py        rider allocation, emissions, Monte Carlo
│   ├── validate.py     Pandera schemas — 4 validation gates
│   └── viz.py          Plotly chart builders
├── tests/
│   ├── test_model.py   22 model unit tests
│   └── test_validate.py 7 schema tests
├── app/
│   └── streamlit_app.py
├── .github/workflows/
│   └── ci.yml          lint + test on every push
├── run_pipeline.py
├── Makefile
└── requirements.txt
```

---

## Methodology Transparency

Assumptions are documented so results can be stress-tested:

| Assumption | Value | Basis | Sensitivity |
|---|---|---|---|
| Gravity weights | 45% flight / 35% road / 20% population | Calibrated to Texas air-dominant demand patterns | ±10% weight shift changes corridor rank by < 5% |
| ERCOT emission factor | 0.386 kg/kWh | ERCOT 2025 annual average | Varies 0.25–0.55 by hour; annual avg conservative for carbon accounting |
| Robotaxi deadhead | 1.30× | Waymo/industry estimate | P10–P90 range (1.15–1.50) covered in Monte Carlo |
| BTS DB1B sample | 500K of 2M+ rows | Memory-managed sampling | Full dataset strengthens air demand on Houston–San Antonio corridor |
| CAPEX | Excluded | Scope: operating cost and emissions only | Infrastructure cost ~$50–80M/mile — break-even at Medium = ~18 years |

---

## Contact

**Sejal Khade** · [linkedin.com/in/sejallk](https://linkedin.com/in/sejallk)
