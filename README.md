# OFW Remittances by Source Country — BSP Historical Data (2000–2026)

A clean, normalized, machine-readable version of the Bangko Sentral ng Pilipinas (BSP) monthly OFW cash remittance statistics, broken down by source country (corridor) and worker type.

**Coverage:** January 2000 – March 2026 · 312 corridors · 290,776 rows

> Pre-2000 data (1989–1999) is included in the file but has incomplete corridor coverage due to early-period bank reporting limitations. The 2000–2026 range is production-quality.

---

## Files

| File | Description |
|------|-------------|
| `bsp_cash_remittances_monthly.csv` | Monthly remittances by corridor and worker type (USD thousands) |
| `corridor_crosswalk.csv` | Maps corridor names to ISO3 codes, region, Gulf/non-Gulf bloc, and FX pair |
| `data_dictionary.md` | Full schema documentation, source file index, known data quality issues |

---

## Schema

### `bsp_cash_remittances_monthly.csv`

| Column | Type | Description |
|--------|------|-------------|
| `period` | string | Year-month in `YYYY-MM` format (e.g. `2024-03`) |
| `corridor` | string | Source country — standardized canonical name (e.g. `Saudi Arabia`) |
| `worker_type` | string | `Land-based`, `Sea-based`, or `Total` |
| `amount_usd_thousands` | float | Remittances in USD thousands (divide by 1,000 for millions) |
| `source` | string | Source file identifier for auditability (e.g. `ofw.xls::Monthly 2008-2020`) |

### `corridor_crosswalk.csv`

| Column | Description |
|--------|-------------|
| `corridor` | Canonical corridor name (matches `bsp_cash_remittances_monthly.csv`) |
| `iso3` | ISO 3166-1 alpha-3 country code |
| `region` | Geographic region (Gulf, East Asia, Southeast Asia, etc.) |
| `bloc` | Gulf / Non-Gulf bloc classification |
| `fx_pair` | Relevant PHP exchange rate pair (e.g. `PHP/SAR`) |

---

## Quick Start

```python
import pandas as pd

df = pd.read_csv("bsp_cash_remittances_monthly.csv")

# Annual Saudi Arabia remittances (USD millions)
saudi = df[(df["corridor"] == "Saudi Arabia") & (df["worker_type"] == "Total")]
saudi["year"] = saudi["period"].str[:4]
saudi.groupby("year")["amount_usd_thousands"].sum() / 1000
```

```r
library(tidyverse)

df <- read_csv("bsp_cash_remittances_monthly.csv")

# Gulf corridor totals by year
df |>
  filter(worker_type == "Total") |>
  mutate(year = substr(period, 1, 4)) |>
  inner_join(read_csv("corridor_crosswalk.csv"), by = "corridor") |>
  filter(bloc == "Gulf") |>
  group_by(year, corridor) |>
  summarise(remittances_usd_millions = sum(amount_usd_thousands) / 1000)
```

---

## Source & Methodology

**Primary source:** [BSP Statistics — OFW Remittances](https://www.bsp.gov.ph/statistics/statistics/remittances)

BSP publishes monthly OFW remittance data in two primary formats:
- **`ofw.xls`** — land-based and sea-based breakdown by source country, updated monthly with ~6–8 week lag
- **PXWeb tables** — aggregated totals, used to cross-check and extend coverage

### What was normalized

1. **Corridor names** — BSP uses variant spellings across file vintages (e.g. "Korea, Republic of" → `Korea (South)`; "USA" → `United States`). All variants are mapped to a single canonical name via a corridor crosswalk.

2. **Worker type categories** — `Land-based`, `Sea-based`, and `Total` are consistent throughout, but early files required remapping from column positions.

3. **Total derivation** — For 2020–2026, BSP's "Total" worker_type row was unavailable in some source files. In those cases, `Total = Land-based + Sea-based` was computed and flagged in the `source` column.

4. **Zero vs. null** — Early-period zero values (1989–1999) reflect absent reporting, not actual zero remittances. The `amount_usd_thousands` field retains the source value; consumers should filter to `period >= 2000-01` for reliable data.

### Source files used

17 distinct BSP source files spanning 1989–2026. See `data_dictionary.md` for the complete source index with file names, date ranges, and format notes.

---

## Known Limitations

- **Pre-2000 coverage gap:** Corridor-level reporting was incomplete before 2000. Use `period >= "2000-01"` for analysis.
- **Publication lag:** BSP typically publishes with a 6–8 week lag. The March 2026 data (latest as of this release) was published in May 2026.
- **Corridor reclassification:** Some small corridors were reclassified or renamed by BSP over the years. Where detected, these are mapped to the best canonical equivalent.
- **Sea-based attribution:** Sea-based worker remittances are attributed to the seafarer's country of registry (flag state), not necessarily where the worker physically departed.

---

## Update Cadence

BSP releases monthly data with ~6–8 weeks lag. This repository will be updated monthly as new BSP data is published, targeting the first week after each BSP release.

Latest data: **March 2026** (released May 2026)

---

## License

**Creative Commons Attribution 4.0 International (CC BY 4.0)**

You are free to share and adapt this data for any purpose, including commercial use, provided you give appropriate credit:

> OFW Remittance Intelligence. *BSP OFW Cash Remittances by Source Country, 2000–2026.* Derived from Bangko Sentral ng Pilipinas public statistics. https://github.com/arbie-samong/ofw-remittances-bsp

The underlying BSP data is published by the Bangko Sentral ng Pilipinas and is in the public domain.

---

## Citation

```
OFW Remittance Intelligence (2026). BSP OFW Cash Remittances by Source Country, 2000–2026.
GitHub: https://github.com/arbie-samong/ofw-remittances-bsp
Data source: Bangko Sentral ng Pilipinas, https://www.bsp.gov.ph/statistics/statistics/remittances
License: CC BY 4.0
```

---

## Contact

Questions, corrections, or partnership inquiries: **arbie.samong@gmail.com**

If you find this dataset useful for research or commercial work and want access to the analytical layer (corridor profiles, deployment ratios, early-warning signals, event log), please reach out.
