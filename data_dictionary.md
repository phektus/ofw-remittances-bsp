# OFW Remittance Intelligence — Data Dictionary

**Project:** Philippine Remittance Intelligence Data Product
**Last updated:** 2026-05-25
**Database file:** `data/processed/ofw_remittances.db` (SQLite)

To rebuild the database from CSVs: run `rebuild_db.bat`

---

## Tables

### 1. `bsp_cash_remittances`

Monthly OFW cash remittances as reported by the Bangko Sentral ng Pilipinas.

**Source:** BSP Statistics — OFW Remittances
**URL:** https://www.bsp.gov.ph/statistics/statistics/remittances
**Update cadence:** Monthly, ~6–8 week lag
**Raw files:** `data/raw/bsp/remittances/`

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `period` | string | YYYY-MM | Reference month (e.g. 2023-12) |
| `corridor` | string | — | Source country/region, standardized. "World" = national total |
| `channel` | string | — | `bank`, `money_transfer`, or `total` |
| `amount_usd_millions` | float | USD millions | Cash remittances received in the Philippines |
| `source_file` | string | — | Raw file this row was parsed from (for auditability) |

**Notes:**
- "World" + channel="total" is the headline BSP monthly remittance figure
- Corridor names are normalized to canonical form (see `corridor_crosswalk`)
- Data available from 2005 onward at corridor level; earlier years national only

---

### 2. `corridor_crosswalk`

Maps all corridor name variants to a single canonical name and ISO code.

**Source:** Manually built during normalization
**File:** `data/processed/corridor_crosswalk.csv`

| Column | Type | Description |
|--------|------|-------------|
| `raw_name` | string | Name as it appears in BSP source files |
| `canonical_name` | string | Standardized corridor name used throughout the DB |
| `iso_country_code` | string | ISO 3166-1 alpha-3 country code where applicable |
| `currency_code` | string | ISO 4217 currency code |

---

### 3. `ofw_corridor_annual`

Annual view joining BSP remittance volumes with DMW OFW deployment data by corridor. Primary analytical table.

**Source:** Derived — BSP monthly summed to annual + DMW annual deployment
**Script:** `scripts/join_remittance_deployment.py`
**File:** `data/processed/ofw_corridor_annual.csv`

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `year` | int | — | Calendar year |
| `corridor` | string | — | Canonical corridor name |
| `remittance_usd_millions` | float | USD millions | Annual BSP cash remittances for corridor |
| `deployed_workers` | float | workers | DMW OFW deployments to corridor that year |
| `remittance_per_worker_usd` | float | USD/worker | Implied earnings intensity (remittance / deployed) |
| `data_source_bsp` | string | — | Flag: Y/N BSP data available for this year |
| `data_source_dmw` | string | — | Flag: Y/N DMW deployment data available |

**Notes:**
- DMW data has a gap from 2018–2022 (agency transition POEA → DMW; data not publicly archived)
- COVID years 2020–2021 show anomalous deployment volumes (lockdowns / repatriation)
- `remittance_per_worker_usd` should be interpreted as a proxy for earnings intensity, not actual individual remittances

---

### 4. `dmw_deployment_annual`

Annual OFW deployment data by destination country and job category, from the Department of Migrant Workers (formerly POEA).

**Source:** DMW Statistical Compendium PDFs + Tab 11 XLSX releases
**URL:** https://dmw.gov.ph/statistics
**Script:** `scripts/parse_dmw.py`
**File:** `data/processed/dmw_deployment_annual.csv`
**Coverage:** 2000–2017 (from compendium PDFs), 2023 (from monthly Tab 11 releases)

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `year` | int | — | Deployment year |
| `destination_country` | string | — | Country of work assignment |
| `job_category` | string | — | Occupational category (PSA/DMW classification) |
| `new_hires` | int | workers | First-time OFW departures |
| `rehires` | int | workers | Returning OFW departures |
| `total_deployed` | int | workers | new_hires + rehires |
| `land_sea` | string | — | `land-based` or `sea-based` |
| `source_file` | string | — | Raw file this row was parsed from |

**Gap:** 2018–2022 data not publicly accessible. PSA OpenStat, Wayback Machine, and DMW direct searches all exhausted. Recommend treating this period as missing and interpolating if needed for modeling.

---

### 5. `fx_php_usd_daily`

Daily PHP/USD exchange rate derived from ECB series.

**Source:** ECB Statistics Data Warehouse — EXR series
**URL:** https://data-api.ecb.europa.eu/service/data/EXR/D.{CCY}.EUR.SP00.A
**Script:** `scripts/fetch_fx.py`
**File:** `data/processed/fx/php_usd_daily.csv`
**Coverage:** 1999-01-04 to present (updated daily at 7:05 AM)

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `date` | date | YYYY-MM-DD | Trading date (weekdays only) |
| `php_per_usd` | float | PHP per 1 USD | Cross-rate: PHP/EUR divided by USD/EUR |

---

### 6. `fx_php_corridor_daily`

Daily PHP exchange rates for all major OFW corridor currencies.

**Source:** ECB (floating pairs) + fixed pegs (Gulf currencies)
**Script:** `scripts/fetch_fx.py`
**File:** `data/processed/fx/php_corridor_daily.csv`
**Coverage:** 1999-01-04 to present

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `date` | date | YYYY-MM-DD | Trading date |
| `php_per_usd` | float | PHP per 1 USD | US Dollar |
| `php_per_eur` | float | PHP per 1 EUR | Euro |
| `php_per_gbp` | float | PHP per 1 GBP | British Pound |
| `php_per_hkd` | float | PHP per 1 HKD | Hong Kong Dollar |
| `php_per_jpy` | float | PHP per 1 JPY | Japanese Yen |
| `php_per_sgd` | float | PHP per 1 SGD | Singapore Dollar |
| `php_per_sar` | float | PHP per 1 SAR | Saudi Riyal (fixed peg: 3.75 SAR/USD) |
| `php_per_aed` | float | PHP per 1 AED | UAE Dirham (fixed peg: 3.6725 AED/USD) |
| `php_per_qar` | float | PHP per 1 QAR | Qatari Riyal (fixed peg: 3.64 QAR/USD) |
| `php_per_bhd` | float | PHP per 1 BHD | Bahraini Dinar (fixed peg: 0.376 BHD/USD) |
| `php_per_omr` | float | PHP per 1 OMR | Omani Rial (fixed peg: 0.3845 OMR/USD) |
| `php_per_kwd` | float | PHP per 1 KWD | Kuwaiti Dinar (managed float ~0.307; approximated) |

**Notes:**
- Gulf pairs (SAR, AED, QAR, BHD, OMR, KWD) derived from PHP/USD using published fixed pegs
- ECB does not track KWD; rate approximated at 0.307 KWD/USD (historically stable)
- Weekends and ECB non-trading days have no entry (do not forward-fill)

---

### 7. `psa_fies_regional`

Estimated remittance income by Philippine administrative region, derived from the 2023 Family Income and Expenditure Survey (FIES).

**Source:** PSA OpenStat — FIES 2023, Table 1 and Table 3
**URL:** https://openstat.psa.gov.ph/Database/Income-and-Consumption
**Script:** `scripts/parse_psa_fies.py`
**File:** `data/processed/psa/psa_remittance_households_regional.csv`
**Coverage:** 2023 (FIES is triennial: 2015, 2018, 2021, 2023)

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `region_label` | string | — | Short display name (e.g. "Region I - Ilocos") |
| `geography` | string | — | PSA official geography name |
| `fies_year` | int | — | FIES survey year |
| `families_thousands` | float | thousands of families | Estimated total families in region |
| `avg_income_php_thousands` | float | PHP thousands/year | Average annual family income |
| `avg_expenditure_php_thousands` | float | PHP thousands/year | Average annual family expenditure |
| `cash_abroad_pct` | float | percent | Share of total family income from cash remittances abroad |
| `avg_remittance_php_thousands` | float | PHP thousands/year | Estimated avg remittance income per family = avg_income * cash_abroad_pct / 100 |
| `total_remittance_php_billions` | float | PHP billions | Total estimated remittance income = families_thousands * avg_remittance_php_thousands / 1000 |
| `source` | string | — | Data source citation |

**Important caveats:**
- FIES captures income across ALL families, including those with no OFW household members
- `cash_abroad_pct` is the average share across all families — the actual rate for OFW families is much higher
- FIES is known to undercount remittances vs. BSP flow data (different methodology + survey underreporting)
- Philippines total: PHP 757 billion estimated vs. BSP-reported ~PHP 1.9 trillion (2023) — FIES captures ~40%
- Best use: regional distribution of remittance income, not absolute amounts; compare to SOF for OFW-household-specific data

---

### 8. `psa_fies_all_geographies_2023`

Same as `psa_fies_regional` but includes all 138 province/HUC/city geographies, not just the 19 main regions.

**Source:** Same as above
**File:** `data/processed/psa/psa_fies_all_geographies_2023.csv`

---

## Views

### `gulf_corridor_annual`
Filters `ofw_corridor_annual` to the 6 Gulf corridors: Saudi Arabia, UAE, Qatar, Kuwait, Bahrain, Oman.

### `remittances_total`
National BSP monthly totals only (`corridor = 'World'`, `channel = 'total'`). Use for headline time-series analysis.

---

## Data Gaps and Quality Flags

| Dataset | Gap | Status |
|---------|-----|--------|
| DMW deployment | 2018–2022 | Not publicly accessible; all sources exhausted |
| PSA SOF | Annual OFW household data by region | PSA website Cloudflare-protected; manual download required |
| FIES prior rounds | 2015, 2018, 2021 | Available via PSA OpenStat (different DB paths); not yet loaded |
| BSP corridor detail | Pre-2005 | National totals only; no corridor breakdown |
| KWD/PHP rate | All dates | Approximated at 0.307 KWD/USD; ECB does not track KWD |

---

## Outstanding: PSA SOF Data

The Survey on Overseas Filipinos (SOF) provides **annual** data specifically on OFW households and their remittances — more targeted than FIES. It is the preferred source for:
- Number of OFW families by region of origin
- Average cash remittances received (April–September reference period)
- Breakdown by destination country

**To collect SOF data manually:**
1. Visit https://psa.gov.ph/statistics/survey/labor-and-employment/survey-overseas-filipinos/stat-tables
2. Download the Excel statistical tables for each year (2014–2023 available)
3. Run `scripts/parse_psa_sof.py` (to be written after manual download)

**Key SOF tables to download:**
- Table 5: Cash remittances by region of origin
- Table 7: OFW families by region and destination country
- Table 9: Average cash remittances received per OFW family
