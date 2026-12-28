# Carrefour Egypt — retail sales cleaning and EDA

A dirty Egyptian retail export taken from raw file to an analysis someone could act on: profiling, documented cleaning decisions, and the exploratory charts that follow.

![Revenue by category](images/01_chart.png)

## Why this notebook exists

The export arrives with missing values, placeholder sentinels in the money columns, negative prices, and a datetime column stored as text. Every one of those has to be handled *before* a chart is worth looking at, and each decision changes the numbers downstream — so each decision is written down in the notebook rather than buried in code.

The headline result is a data-quality one: **a naive sum of the export reports 826.8M EGP of revenue; after validation it is 43.2M.** The raw total is 19× too high because 244 rows carry placeholder values and another 360 have a total that disagrees with their own line items.

## What the notebook does

**1. Profile.** Shape, dtypes, missing count and share per column, duplicate rows and duplicate transaction IDs, parsed date range.

**2. Screen for invalid values.** IQR outlier counts, negative and zero counts per numeric column, the most repeated values at the edge of each money column (a real price does not repeat exactly; a placeholder does), an arithmetic check of every recorded total against price × quantity × (1 − discount) + tax + shipping, a cross-tab of negatives against returned/non-returned, and a range check on age and rating.

**3. Clean, with a stated rule for each case.**
- Text fields stripped, not re-cased: every text column has zero case or whitespace variants, so there is nothing to normalise, and blanket title-casing rewrites `TXN-100001` as `Txn-100001` and `3kg` as `3Kg`.
- The datetime column parsed with `errors='coerce'`; unparseable rows stay missing rather than being back-filled.
- Categorical gaps filled with explicit labels (`No Loyalty Card`, `No Promotion`, `Unknown`) instead of dropping rows.
- Numeric gaps filled with the median, for description only — never for revenue.
- Negative money or quantity treated as invalid on every row: negatives appear on returned *and* non-returned transactions, and a returned order here carries a positive amount.
- Placeholder sentinels (`999,999.99` and `500,000` prices, `999` and `500` quantities, `15,000,000`, `8,888,888` and `-99,999` totals) flagged and **excluded from revenue rather than imputed** — filling a 15,000,000 total with the 257 EGP median would invent revenue.
- Age outside 15–90 and rating outside 1–5 set to missing.
- 9,447 of 10,000 transactions (94.5%) pass validation and carry the revenue analysis.

**4. Explore.** Category revenue share, top 10 products by revenue and by units, regional split, quantity vs value, rating by store type, and the monthly revenue trend.

## What the data says

- **Two different businesses in one file.** Electronics is 6.1% of units and 94.2% of revenue; the five grocery categories are 73.9% of units and 4.2% of revenue. Which category matters depends on whether the question is volume or value.
- **Three products carry 87% of revenue.** Sharp Refrigerator (39.2%), LG Washing Machine (26.8%) and Samsung Smart TV 55" (21.1%), from 940 transactions. The best sellers by units are staples: Dove Soap 1,876, Ariel Detergent 1,874, Sunsilk Shampoo 1,827.
- **Region is a footprint story, not a basket story.** Greater Cairo 56.9% of revenue, Delta 28.9%, Alexandria 13.9% — but average basket is 4,542 / 4,650 / 4,574 EGP. The regions spend the same per transaction; the difference is how many there are.
- **Volume and value move in opposite directions.** Quantity sold and transaction value correlate at −0.31: the highest-unit transactions are the cheapest. A single "average basket" number hides that.
- **Ratings do not separate the store formats.** Hypermarket 2.97 vs Supermarket 3.00 on a 1–5 scale.
- **Revenue is stable rather than trending.** Monthly revenue 1.58M–2.85M EGP, coefficient of variation 0.17, no upward drift over 20 months. August 2026 is a partial month and should not be read as a fall.

## Caveats

Revenue covers transactions that pass validation, not the raw file, so totals here are lower than a naive sum of the export. Median imputation on the remaining numeric gaps compresses variance and should be replaced with a model-based approach before forecasting. The `Unknown` label is a bucket, not a real category. No statistical test was run on the rating comparison.

## Files

```
notebook/carrefour_cleaning_eda.ipynb   the full notebook, with outputs
images/                                  the seven charts exported from it
```

The source workbook (`Carrefour_Comprehensive_Sales_Data.xlsx`, 10,000 transactions × 28 columns) is a course dataset and is not committed here. The notebook was run top to bottom on it; the outputs and charts in this repository come from that run.

## Fixes applied to the original notebook

The original notebook had errors that made its saved outputs unreproducible. Each is fixed here, and the figures in this README are the corrected ones.

- **A crash on the monthly trend.** `categorical_columns` was captured before the datetime column was parsed, so the "fill categorical gaps" step wrote the string `Unknown` into a datetime column. The trend cell then failed with `TypeError: '<' not supported between instances of 'str' and 'Timestamp'`, and a phantom `Unknown` region appeared in the regional split. The column list is now explicit and the date column is parsed before any fill.
- **Text "cleaning" that corrupted the data.** A blanket `.str.title()` on every text column rewrote IDs (`TXN-100001` → `Txn-100001`, `STR-003` → `Str-003`, `CUST-91416` → `Cust-91416`) and product names (`3kg` → `3Kg`, `TV` → `Tv`, `TBS` → `Tbs`) while fixing nothing: the profile shows zero case or whitespace variants in any text column. Removed.
- **A false finding about returns.** The notebook claimed negative prices and totals appear only on returned transactions. Its own output contradicted that — 44 negative prices sit on non-returned rows against 18 on returns — so the "keep negatives for returns" rule left 18 impossible prices in the data. Negatives are now invalid on every row.
- **Placeholder values never screened.** Unit prices of 999,999.99 and 500,000, quantities of 999 and 500, and totals of 15,000,000, 8,888,888 and −99,999 were printed in the outlier step and then left in the analysis. They produced 94.7% of the reported revenue — a loaf of bread with 77.8M EGP of sales. Now flagged and excluded.
- **Impossible demographics kept.** Customer age ran from −5 to 500 and rating from −5.5 to 99; both are now range-checked.
- **Missing `seaborn` import**, a broken multi-line assignment, a markdown cell containing code, and a stray `%matplotlib inline` mid-notebook — fixed in the original pass and still fixed here.
