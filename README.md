# Carrefour Egypt — retail sales cleaning and EDA

A dirty Egyptian retail transaction export taken from raw file to an analysis someone could act on: profiling, documented cleaning decisions, and the exploratory charts that follow.

![Category sales](images/01_chart.png)

## Why this notebook exists

The export arrives with missing values, duplicated transactions, negative unit prices and totals, text fields with inconsistent casing and whitespace, and a datetime column stored as text. Every one of those has to be handled *before* a chart is worth looking at, and each decision changes the numbers downstream — so each decision is written down in the notebook rather than buried in code.

## What the notebook does

**1. Profile.** Shape, dtypes, missing counts and percentages per column, duplicate count, date range.

**2. Screen for invalid values.** IQR outlier counts per numeric column, negative-value counts, zero-value counts, and a check of whether negative values line up with returned transactions.

**3. Clean, with a stated rule for each case.**
- Text columns stripped and title-cased.
- The datetime column parsed with `errors='coerce'`, and missing dates inspected against neighbouring rows before being left missing.
- Categorical gaps filled with explicit labels (`No Loyalty Card`, `No Promotion`, `Unknown`) instead of dropping rows.
- Numeric gaps filled with the median.
- **Negative values on non-returned sales converted to missing and then imputed; negatives on returned transactions kept**, because a return legitimately reverses a sale.

**4. Explore.** Category revenue share, top 10 products by revenue and by units, regional split, quantity vs value, customer rating by store type, and the monthly revenue trend.

## What the data says

- **Revenue is concentrated.** Produce, Bakery and Electronics carry the majority of sales; the tail categories are a rounding error. Category strategy means three categories, not ten.
- **Grand Cairo dominates.** It accounts for the large majority of revenue, with Delta second and Alexandria a distant third — a footprint story before it is a demand story.
- **Monthly revenue swings hard** rather than trending, which points to promotion-driven months rather than steady growth.
- **Ratings do not differ meaningfully by store type**, so store format is not what drives satisfaction here.

## Caveats

Median imputation on money columns compresses variance and should be replaced with a model-based approach before any forecasting. The `Unknown` category is a bucket, not a product group. No statistical test was run on the rating comparison.

## Files

```
notebook/carrefour_cleaning_eda.ipynb   the full notebook, with outputs
images/                                  the seven charts exported from it
```

The source workbook (`Carrefour_Comprehensive_Sales_Data.xlsx`) is a course dataset and is not committed here. The notebook was run top to bottom on it; outputs are saved in the file.

## Fixes applied to the original notebook

- Added the missing `seaborn` import (the charts called `sns.*` without it, so the plotting cells failed on a fresh kernel).
- Repaired a broken assignment (`df['Customer_Age']` and `=` split across two lines, a syntax error).
- A markdown cell that contained Python code was converted back to a code cell.
- Removed the stray `%matplotlib inline` magic mid-notebook.
- Added section structure and a closing findings section.
