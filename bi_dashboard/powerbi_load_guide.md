# Power BI Desktop Quick-Start Import Guide

## 1. Load Data (Parquet — Native Fast Import)
1. Unzip `uk_housing_powerbi_package.zip` to a local folder (e.g., `C:\UK_Housing_BI\`).
2. In Power BI Desktop: **Home -> Get Data -> Parquet** (or **Folder** filtered to `.parquet`), load all **7 files** from `dimensions/` and all **16 files** from `facts/`.
3. Disable Power BI Auto Date/Time (**File -> Options -> Current File -> Data Load -> uncheck Auto Date/Time**) since `dim_date` and `dim_year` handle all time intelligence.

## 2. Verify Star Schema Relationships (Model View)
Wire all **25 relationships** listed in `star_schema_relationships.csv`:
- Cardinality: **Many-to-One (`*:1`)** from Fact -> Dimension.
- Cross-filter direction: **Single** (never bidirectional).
- Mark `dim_date` as the official Date Table keyed on `date_key`.
- Sort `dim_epc_band[epc_rating]` by `epc_sort_order`, `dim_property_type[property_type_name]` by `sort_order`, and `dim_date[year_month]` by `month_sort`.

## 3. Apply Visual Theme & DAX Measures
1. **View -> Themes -> Browse for themes** -> select `powerbi_theme.json`.
2. **Modeling -> New Table** -> create the `Price Basis` parameter table from the top of `dax_measures.dax`.
3. **Home -> Enter Data** -> create an empty `_Measures` table and add the measures from `dax_measures.dax`.

## 4. Analytical Caveats to Include in Report Footnotes
- **Dual Scope:** Historical Macro & Repeat Sales cover `1995-2026 YTD` (`31.78M` sales); EPC & ML Valuation cover `2009-2026` (`15.2M` EPC-matched sales).
- **2026 YTD Coverage:** Registration-lagged months (`Aug-Oct 2026`) are excluded from trends and ML scoring; 2026 covers complete `Jan-Jul 2026` registrations.
- **Inner London Forecast Volatility:** `SW`, `N`, and `E` London carry `8.8%-14.1%` backtest MAPE due to monthly luxury/flat mix shifts (national England & Wales MAPE is `1.43%`).
