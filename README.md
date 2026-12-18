# U.S. Backup Power Price, Spec & 10-Year Payback Index (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25367785.svg)](https://doi.org/10.5281/zenodo.25367785)

Open-data CSV dataset combining a dated, source-verified snapshot of U.S. home backup power product prices and specs with 10-year state outage reliability and modeled backup ownership costs.

- **Full Interactive Study, Methodology & State Payback Calculator:** [BackupPowerIndex — U.S. Backup Power Price, Spec & 10-Year Payback Index](https://backuppowerindex.com/data/backup-power-price-index)
- **Interactive 5-Year TCO Calculator:** [BackupPowerIndex Battery vs. Generator TCO Calculator](https://backuppowerindex.com/calculators/battery-vs-generator-cost)
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Files

| File | Rows | Description |
| :--- | ---: | :--- |
| `us-backup-power-price-index-2026.csv` | 8 | Verified product price ranges, nameplate capacity, continuous/surge output, 240V support, cycle life, warranty, derived $/rated kWh and $/continuous W, source URLs, verification date |
| `us-power-outage-state-2016-2025.csv` | 50 | EIA Form EIA-861 customer-weighted state reliability metrics (2016–2025), 2025 residential electricity rates, modeled 10-year backup TCO columns, and rankings |

## Primary Federal Data Sources

1. **U.S. Energy Information Administration (EIA) Form EIA-861 Reliability Files, 2016–2025** (final 2025 data released October 2026): utility-level SAIDI and SAIFI filings aggregated customer-weighted to state totals, using IEEE 1366 where filed and the utility's other-standard filing otherwise. 2024/2025 state values were cross-checked against EIA Electric Power Annual Table 11.3.
2. **U.S. EIA Electric Power Annual Table 2.10 (2025):** average residential electricity price by state (`cents/kWh`).
3. **Official manufacturer product pages verified 2026-12-16:** EcoFlow, BLUETTI, Jackery, Anker SOLIX, and Renogy U.S. stores/spec pages.

## 10-Year TCO Model Assumptions

- **LiFePO4 station archetype:** `$4,200` modeled installed capital (roughly a 3.8 kWh station plus 30A/50A interlock inlet hardware and installation); recharge electricity at `0.9 kWh` per outage hour × 10 years; no fuel or maintenance; no Time-of-Use arbitrage.
- **Dual-fuel portable generator (7.5 kW):** `$1,750` modeled installed capital; `0.65 gal/hr` during outage hours plus 6 exercise hours/year; `$150/yr` maintenance; default fuel `$3.50/gal`.
- **18 kW standby generator:** `$12,500` turnkey installed capital; `1.1 gal-equivalent/hr` during outage hours plus 12 exercise hours/year; `$300/yr` dealer maintenance.
- **Outage scenario:** 10-year average annual SAIDI hours (2016–2025, All Events With Major Events) by default; 5-year average, worst year, and no-major-events averages are included in the state CSV.

## Key Findings (2026 Snapshot)

- **Highest 10-year average outage hours:** Louisiana (`19.75 hrs/yr`), Maine (`19.32`), West Virginia (`14.31`), South Carolina (`11.69`), Mississippi (`11.00`). Lowest: Arizona (`1.60 hrs/yr`).
- **South Carolina's 2024 SAIDI of `52.28` hours fell to `2.52` hours in 2025**, illustrating why 10-year averages are more stable than single-year rankings.
- **Modeled 10-year cash cost at state averages and $3.50/gal fuel:** a dual-fuel portable generator is lowest in all 50 states; a LiFePO4 station costs roughly `$386–$779` more and saves roughly `$11,822–$12,501` versus an 18 kW standby generator.
- **Battery vs. portable breakeven:** about `39` outage hours/year at default assumptions; six states exceed this in their worst year from 2016–2025 (Louisiana, South Carolina, Oklahoma, Connecticut, Florida, Maine).
- **Verified product price spread:** Renogy 48V battery (`$700–$1,199`, DC-only) is `$292–$500` per rated kWh; Anker SOLIX F3800/F3800 Plus is `$911–$1,250` per rated kWh with native 240V output; the BLUETTI Apex 200 leads cycle life at 6,000 cycles to 70%.

## File Schema

### `us-backup-power-price-index-2026.csv`

| Column | Description |
| :--- | :--- |
| `id` | Internal offer identifier |
| `name` | Product name |
| `category` | Product category |
| `capacity_wh` | Nameplate rated energy capacity (Wh) |
| `continuous_w` | Rated continuous AC output (W); blank for DC-only battery |
| `surge_w` | Published surge or lifting-mode rating (W); blank if none |
| `split_phase_240v` | Whether the unit provides native 120V/240V output |
| `cycles` / `cycle_threshold_pct` | Published cycle life and end-of-life capacity threshold |
| `warranty_years` | Published warranty term (years) |
| `price_low_usd` / `price_high_usd` | Verified official/street price range (USD) |
| `usd_per_rated_kwh_low` / `_high` | Price divided by nameplate kWh (before depth-of-discharge/inverter losses) |
| `usd_per_continuous_w_low` | Price divided by continuous AC watts |
| `source_url` / `last_verified` | Official source page and verification date (YYYY-MM-DD) |
| `notes` | Important caveats (promos, lifting modes, DC-only, shipping) |

### `us-power-outage-state-2016-2025.csv`

| Column | Description |
| :--- | :--- |
| `state` / `abbr` | U.S. state |
| `avg10yr_saidi_hours` | 2016–2025 average annual SAIDI hours (customer-weighted, with major events) |
| `avg5yr_saidi_hours` | 2021–2025 average annual SAIDI hours |
| `avg10yr_saidi_hours_without_med` | 2016–2025 average without Major Event Days |
| `saidi_2025_hours` / `saidi_2024_hours` | Single-year SAIDI hours |
| `avg10yr_saifi` | Average annual interruption frequency (2016–2025) |
| `worst_year` / `worst_year_hours` | Highest single-year SAIDI in 2016–2025 |
| `rate_2025_cents_kwh` | EIA 2025 residential average electricity price (`¢/kWh`) |
| `tco10yr_battery_usd` / `tco10yr_portable_usd` / `tco10yr_standby_usd` | Modeled 10-year cash costs at 10-year average outage hours, state rate, and `$3.50/gal` fuel |
| `lowest_cost_option` | Lowest 10-year cash option at default assumptions |
| `avg10yr_rank` | Rank by 10-year average outage hours (1 = highest) |

## Limitations

State averages are not household or utility-specific reliability forecasts. Product prices are dated price ranges, not live quotes; promotions change frequently. Nameplate capacity is not measured usable capacity. Local permits, panel upgrades, utility interconnection, and fuel prices vary. See the live methodology page for full notes.

## Citation

> BackupPowerIndex (2026). *U.S. Backup Power Price, Spec & 10-Year Payback Index (2026)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25367785 — Full study: https://backuppowerindex.com/data/backup-power-price-index
