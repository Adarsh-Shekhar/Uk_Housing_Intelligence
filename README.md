# UK Housing Intelligence (1995–2026)

End-to-end UK residential real estate analytics, machine learning valuation, and business intelligence platform analyzing **31.78 million** HM Land Registry Price Paid transactions (England & Wales) enriched with **15.20 million** Energy Performance Certificates (EPC), ONS CPIH inflation series, and Bank of England policy rates.

Built on a zero-cost, laptop-scale **DuckDB Medallion Lakehouse** architecture that compresses **~10.3 GB** of raw public registry data into **18 Gold Parquet tables (24.68 MB)** powering an interactive **5-page Power BI Star Schema dashboard** and a standalone **6-tab Excel Fair-Price Valuation Workbook**.

---

## Problem Statement & Business Questions

UK homebuyers, landlords, and property analysts routinely make six-figure decisions with poor market visibility: consumer portal valuations are opaque and frequently biased 10%–15% above completion prices, UK listings obscure floor-area pricing (`£/m²`), HM Land Registry feeds suffer 3–9 month registration lags and non-arm's-length outlier transfers, raw EPC averages conflate energy efficiency with build era, and national nominal headlines hide inflation erosion and a stark North–South divide.

This platform solves **five concrete business questions** end-to-end using public UK registries:

1. **Fair-Price Valuation & `£/m²` Transparency:** *What is a property actually worth using verified floor area, street-sector comparables, tenure, build era, and mortgage-rate lags?*  
   → **LightGBM achieves R² = 0.8831, MdAPE = 10.64%, 75.7% within ±20%, and +0.90% median bias** across **337,037** unseen 2026 completions—operationalized as a Power BI Deal Scanner and live Excel calculator.
2. **Causal EPC Pricing (Green Premium vs. Brown Discount):** *Does energy efficiency truly shift resale value once location, size, property type, and build era are held constant?*  
   → **Exact TreeSHAP** proves the raw ~20%–22% gap is nearly half confounding; true A-vs-G impact is **12.76%**, concentrated as a steep **Brown Discount on Bands E (-2.19%), F (-4.04%), and G (-9.46% / -£28,371 on a £300k home)** while Bands B–D stay statistically flat.
3. **Inflation-Adjusted Regional Allocation:** *Once inflation and Stamp Duty rushes are stripped out, which UK postcode districts actually delivered real capital growth, liquidity, and short-term renovation ("flip") returns?*  
   → **K-Means (`k=5`) across 2,122 liquid districts** exposes real-term North–South convergence: Prime London (`C1`) fell **-1.86%/yr** in real terms (`0.16%` flip rate), whereas affordable regional hotspots (`C5`) gained **+2.20%/yr** (`0.88%` flip rate).
4. **Macro Rate Transmission & 12-Month Outlook:** *How quickly do Bank of England rate moves hit completions, and how will 16 major UK housing hubs behave under Hold (4.00%), Dovish (3.50%), and Hawkish (4.50%) scenarios?*  
   → **BoE Bank Rate (3-Month Lag)** ranks as the **#10 global price driver**; head-to-head `Ridge_AR` vs. `SARIMAX` forecasts achieve **1.43% national backtest MAPE** (`4.26%` 16-hub average), projecting **-2.64% real national drift (roughly flat nominal)** by July 2027 with **Liverpool (+3.29%)** and **Bristol (+0.22%)** leading.
5. **Auditable, Zero-Code Operationalization:** *How do you turn 10.3 GB of noisy 30-year public records into instant self-service tools for both executives and non-technical analysts?*  
   → **99.7%+ DuckDB compression** (`24.68 MB` Gold layer, `345,179` anomalies quarantined, `25/25` zero-orphan Star Schema relationships) feeding a **5-page Power BI dashboard** and a **1.95 MB Excel Valuation Tool**.

---

## Executive Snapshot

| Metric | Verified Result | Scope & Validation |
|---|---|---|
| **Transactions Processed** | **31,781,796** sales (`1995–2026 YTD`) | England & Wales HM Land Registry PPD; `Aug–Oct 2026` registration lag excluded |
| **EPC-Enriched Bridge** | **15,199,510** matched sales (`2009–2026`) | Standardized address + postcode linkage with `£/m²` outlier bounds |
| **Data Compression** | **~10.3 GB → 24.68 MB** (`99.7%+`) | 18 ZSTD Parquet Gold marts; `345,179` (`1.1%`) statistical anomalies quarantined |
| **Fair-Price ML Model** | **R² = 0.8831** \| **MdAPE = 10.64%** | LightGBM trained on `8.66M` sales (`2015–2025 H1`), tested out-of-time on `337,037` 2026 sales |
| **Isolated EPC Impact** | **+2.09% (Band A)** to **-9.46% (Band G)** | Exact TreeSHAP (`25,000` test homes) holding location, floor area, type & build era constant |
| **Investor Segmentation** | **5 Personas** across **2,122** districts | K-Means (`k=5`) + 2D PCA (`64.3%` variance explained) on 8 growth/risk/liquidity/flip features |
| **12-Month Forecasts** | **1.43% National MAPE** (`4.26%` 16-hub avg) | `Ridge_AR` vs. `SARIMAX` (`Aug 2026 – Jul 2027`) anchored to **4.00%** Dec 2026 BoE Bank Rate |
| **BI & Excel Delivery** | **25/25 Star Schema links** (`0` orphans) | 5-page Power BI report (`14.12 MB` package) + `1.95 MB` Excel tool (`141` `INDEX/MATCH` formulas) |

---

## Key Analytical Findings

### 1. The EPC "Green Premium" Is Primarily a "Brown Discount"
Raw averages suggested Band A/B homes traded **~20%–22%** higher per m² than Band G. Controlling for street-sector location, floor area, property type, tenure, and construction era via exact **TreeSHAP** isolates the true ceteris paribus impact relative to Band D:
- **Band A:** **+2.09%** (`+£6,284` on a £300k home)
- **Bands B (-0.18%), C (-0.21%), and D (0.00%):** Statistically flat once build era and new-build status are separated
- **Bands E (-2.19%), F (-4.04%), and G (-9.46% / `-£28,371`):** Steep valuation penalties reflecting heating costs and UK landlord Minimum Energy Efficiency Standards (MEES) exposure

![Isolated EPC Green Premium](reports/figures/phase6_epc_shap_premium.png)

### 2. Local Spatial Priors, Floor Area & Mortgage-Rate Lags Drive Pricing
- Trailing 12-month street-sector and district `£/m²` priors (~48% SHAP share) combined with internal floor area and room count (~30%) explain **~78%** of UK residential valuation.
- **BoE Bank Rate (3-Month Lag)** ranks as the **#10 global feature**, outranking the 6-month lag—confirming mortgage-offer lock timing directly transmits into completion prices.

![Global SHAP Price Drivers](reports/figures/phase6_shap_beeswarm.png)

### 3. Real-Term North–South Convergence (2019–2025)
Clustering all **2,122** liquid postcode districts uncovered five distinct investment profiles:

| Cluster | Investor Persona | Districts | Median 2026 £ | 6Y Real CAGR | YoY Volatility | Flip Rate | Example Districts |
|---|---|---:|---:|---:|---:|---:|---|
| **C1** | Prime Wealth & Luxury Anchors | 409 | £550,663 | -1.86% | 6.94% | 0.16% | `SW11`, `E14`, `E17`, `CR0` |
| **C2** | Modern Energy-Efficient Commuter Core | 632 | £351,324 | -0.98% | 5.63% | 0.28% | `BS16`, `BN3`, `LU7`, `LE12` |
| **C3** | Volatile & Older-Stock Niche Markets | 306 | £312,976 | -0.34% | 11.34% | 0.33% | `M15`, `S11`, `SA3`, `M6` |
| **C4** | High-Liquidity Regional Mainstream | 543 | £235,533 | +0.15% | 6.06% | 0.63% | `NG5`, `PR4`, `ST5`, `LE67` |
| **C5** | Affordable High-Growth & Flip Hotspots | 232 | £196,666 | +2.20% | 7.24% | 0.88% | `BL1`, `ST6`, `NG17`, `WN7` |

![Investor Clusters 2D PCA](reports/figures/phase6_investor_clusters_pca.png)

### 4. 12-Month Regional Outlook Under BoE Rate Scenarios (Aug 2026 – Jul 2027)
Anchored to the Bank of England's **4.00%** December 2026 Bank Rate across three forward paths (`Hold 4.00%`, `Dovish -50 bps to 3.50%`, `Hawkish +50 bps to 4.50%`):
- **England & Wales:** Projected **-2.64%** in real Oct 2026 £ under a 4.00% hold (`£286,108` vs. `£293,861` in Jul 2026)—translating to **roughly flat nominal prices** alongside ~2.5%–3% inflation (`1.43%` backtest MAPE, `£4,903` RMSE).
- **Regional Resilience:** **Liverpool (+3.29%)** and **Bristol (+0.22%)** beat inflation at 4.00%, while expensive Southern hubs (**Brighton -3.41%**, **East London -3.36%**, **Reading -3.26%**) see mild real affordability relief.
- **Economic Monotonicity:** All **16/16** markets satisfy `Dovish > Baseline > Hawkish`, exhibiting a `0.5%–1.4%` July 2027 spread across the 100 bps policy corridor.

![12-Month Regional Forecast Fan Chart](reports/figures/phase6_forecasts_fan_chart.png)

---

## System Architecture (7-Phase Pipeline)

| Phase | Notebook | Core Engineering & Analytical Deliverables |
|---|---|---|
| **1–2** | `notebooks/01`–`02` | DuckDB out-of-core ingestion, schema normalization, Category A/B & commercial filtering, registration-lag boundary detection (`31.78M` clean records) |
| **3** | `notebooks/03` | Daily macro alignment (`dim_macro_daily`): ONS CPIH deflation to Oct 2026 real £, BoE Bank Rate 3M/6M lags, 5 Stamp Duty tax-rush flags, ONS UKHPI validation |
| **4** | `notebooks/04` | High-precision PPD-to-EPC address bridge (`15.20M` matched sales), `£/m²` outlier bounds, unadjusted EPC Green Premium baseline |
| **5** | `notebooks/05` | Gold Mart layer: `12.7M` repeat-sales resale & house-flip tracker, `25,640` sector & `8,112` district fair-price benchmarks, `345,179` anomaly quarantine |
| **6** | `notebooks/06` | Anti-leakage trailing-12M spatial priors (`95.4%+` sector coverage), LightGBM regressor (`R² 0.8831`), exact TreeSHAP, K-Means (`k=5`), `Ridge_AR`/`SARIMAX` 16-hub forecasting |
| **7** | `notebooks/07` | 7 conformed Power BI Dimensions + 16 Facts (`25/25` zero-orphan Star Schema), corporate theme JSON, DAX library, and programmatically built 6-tab `openpyxl` Excel Valuation Tool |

---

## Interactive Deliverables

### 1. Power BI Executive Dashboard (5 Pages)
- **Page 1 — Executive Macro & 30-Year Cycle:** Real vs. Nominal £ toggle, BoE 3M-lag overlay, 5 Stamp Duty tax-rush cliffs, ONS UKHPI audit.
- **Page 2 — Regional Explorer:** Postcode Area → District → Street Sector drilldown matrix, 30-year price trajectories, 5Y real growth leaders.
- **Page 3 — Investor Clusters & Flip Tracker:** Interactive 2D PCA quadrant scatter, 5-persona centroid table, top flip hotspots.
- **Page 4 — ML Valuation Engine & EPC SHAP:** 337k-home 2026 Deal Scanner, Top 12 TreeSHAP drivers, band-colored EPC impact curve.
- **Page 5 — 12-Month Forecasts & QA Audit:** Interactive 16-market rate scenario fan chart and 30-year anomaly quarantine audit.

> **Download & Setup:** Explore the theme, DAX measures, relationship map, and import guide inside [`bi_dashboard/`](bi_dashboard/), view [`bi_dashboard/UK_Housing_Intelligence_Dashboard.pdf`](bi_dashboard/UK_Housing_Intelligence_Dashboard.pdf), or download the full **`UK_Housing_Intelligence.pbix`** report and **`uk_housing_powerbi_package.zip`** (`14.12 MB`) from **[Release v1.0.0](https://github.com/Adarsh-Shekhar/Uk_Housing_Intelligence/releases/tag/v1.0.0)**.

#### Dashboard Preview

![Page 1 — Executive Macro & 30-Year Cycle](reports/figures/pbi_page1_macro.png)
![Page 2 — Regional Explorer](reports/figures/pbi_page2_explorer.png)
![Page 3 — Investor Clusters & Flip Tracker](reports/figures/pbi_page3_clusters.jpg)
![Page 4 — ML Valuation Engine & EPC SHAP](reports/figures/pbi_page4_ml_valuation_epc.jpg)
![Page 5 — 12-Month Forecasts & QA Audit](reports/figures/pbi_page5_forecasts.jpg)

### 2. Interactive Excel Valuation Tool (`UK_Housing_Valuation_Tool_2026.xlsx`)
Download [`excel_tool/UK_Housing_Valuation_Tool_2026.xlsx`](excel_tool/UK_Housing_Valuation_Tool_2026.xlsx) (`1.95 MB`) — built programmatically with **141 universal `INDEX/MATCH` formulas** (`0` `_xlfn`/XLOOKUP risks across Excel 2016–365, LibreOffice, and Google Sheets):
- **`01_Fair_Price_Calculator`:** Type any UK postcode sector or district, property type, floor area, EPC band, and asking price for instant sector/district fallback pricing, TreeSHAP EPC adjustment, traffic-light deal grade, and K-Means district profile.
- **`02_Forecast_Simulator`:** Interactive dropdowns for all 16 UK markets × 3 BoE rate scenarios with a dynamic 80%/95% CI forecast chart.
- **`03_Investor_Screener` & `04_2026_Value_Deals_Top500`:** Filterable Excel Tables covering all 2,122 districts and top 500 out-of-time 2026 value opportunities.

---

## Modeling Rigor & Transparent Caveats

- **Zero Temporal Leakage:** Trailing 12-month spatial `£/m²` priors use strictly prior complete months (`m-12` to `m-1`); room imputation medians are fit exclusively on `TRAIN` (`2015–2025 H1`); Duan's smearing factor (`1.02614`) is calibrated exclusively on `VAL` (`2025 H2`).
- **Property-Type Error Spread:** Semi-detached (`9.99%` MdAPE) and terraced (`10.52%`) homes predict tightest; flats (`13.03%`) carry wider variance because lease length, service charges, and floor level are unobserved in public HM Land Registry records.
- **Inner London Forecast Volatility:** `SW` (`14.12%`), `N` (`10.22%`), and `E` (`8.77%`) London exhibit higher backtest MAPE than England & Wales (`1.43%`) and major regional hubs (`1.65%–2.93%`) due to monthly shifts in luxury townhouse vs. flat transaction mix.
- **2026 YTD Boundary:** Registration-lagged months (`Aug–Oct 2026`) are excluded so trends and ML holdout tests reflect complete `Jan–Jul 2026` registrations.

---

## Tech Stack & Public Data Sources

- **Stack:** Python, DuckDB, LightGBM, SHAP, Scikit-Learn, Statsmodels, OpenPyXL, Power BI Desktop (Star Schema & DAX)
- **Public Data Sources:** HM Land Registry Price Paid Data (Open Government Licence v3.0), DLUHC Energy Performance of Buildings Register, Office for National Statistics (CPIH & UKHPI), Bank of England Statistical Interactive Database.

## Author
**Adarsh Shekhar** — [GitHub](https://github.com/Adarsh-Shekhar) · [LinkedIn](https://www.linkedin.com/in/adarsh-shekhar-tiwari)
