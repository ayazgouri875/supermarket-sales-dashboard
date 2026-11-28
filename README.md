# Supermarket Sales Performance Dashboard

**Student:** Ayaz Gouri  |  **Tool used:** Excel & Tableau (Python `pandas` for data preparation)

## 1. Project overview
Supermarket management needs a unified, interactive view of product-level sales, store-format performance, and shelf-visibility effectiveness across its 10 retail outlets. This project cleans and structures 8,523 retail product records into interactive Excel (`Supermarket_Sales_Dashboard.xlsx`) and Tableau (`Supermarket_Dashboard.twbx`) dashboards so store managers and category leads can track revenue drivers, compare outlet formats, and spot pricing or assortment opportunities.

## 2. Dataset
- **Original file:** `data/Supermarket Sales Analysis Dashboard (V.2).xlsx` (sheet `BlinkIT Grocery Data`, untouched original copy)
- **Cleaned file:** `data/clean_data.csv` (exported after standardization, imputation, and feature engineering)
- **Dimensions:** 8,523 rows × 12 original columns (expanded to 15 columns in `clean_data.csv`), covering 1,559 unique `Item_Identifier` SKUs across 16 `Item_Type` categories and 10 `Outlet_Identifier` stores established between 2011 and 2022 across Tier 1, Tier 2, and Tier 3 locations.
- **Brief coverage:** Overall KPIs, Top 4 Categories vs. Others, Outlet Type & Outlet Identifier comparisons, Low Fat vs. Regular split, Item Visibility vs. Sales correlation/trendline, Category × Outlet Type contribution heatmap, descriptive statistics & outlier analysis, and sales distribution.

## 3. Data preparation
- **Checks done:**
  - Inspected all 12 columns for nulls, duplicates, and inconsistent labels.
  - Found **0 duplicate rows** across all 8,523 records.
  - Standardized `Item_Fat_Content`: mapped `LF` (316) and `low fat` (112) → `Low Fat` (5,517 total); mapped `reg` (117) → `Regular` (3,006 total).
  - Imputed **1,463 missing `Item_Weight` values** (all occurring in `OUT027` and `OUT019`): 1,459 resolved using the mean weight of the same `Item_Identifier` across other outlets, and the remaining 4 resolved using the `Item_Type` group mean.
  - Replaced **526 zero `Item_Visibility` values** with the per-`Item_Identifier` median of non-zero visibility (all 1,559 items had non-zero observations in other stores).
- **Fields I created:**
  - `Visibility_Bucket`: Quartile-based shelf exposure tier — `Low` ($\le$ Q1 `0.0313`), `Medium` (Q1–Q3), `High` ($>$ Q3 `0.0981`).
  - `Sales_Z_Score`: Standardized score `(Sales - Mean) / StdDev` ($\mu = \$140.99$, $\sigma = \$62.28$).
  - `Outlier_Flag`: Tukey IQR classification (`Q1 = $93.83`, `Q3 = $185.64`, `IQR = $91.82`, fences `-$43.90` to `$323.37`).
  - `Is_Filtered` (Excel `tblSales` helper): Dynamic filter flag evaluating the 5 dashboard dropdowns (`1` = included, `0` = excluded).
- **How I treated zero visibility and missing weights:** Zero shelf visibility is physically impossible for stocked items in active stores and distorts averages and correlations downward; replacing zeros with item-level medians and missing weights with item-level means preserves SKU-level accuracy without dropping 1,463 store records.

## 4. KPI definitions
- **Total Sales** = `SUM([Sales])` in Tableau / `=SUMIFS(tblSales[Sales], tblSales[Is_Filtered], 1)` in Excel (`$1,201,681.49` baseline)
- **Average Sales per Record** = `AVG([Sales])` in Tableau / `=IFERROR(AVERAGEIFS(tblSales[Sales], tblSales[Is_Filtered], 1), 0)` in Excel (`$140.99` baseline; Median `$143.01`; CV `44.17%`)
- **Average Item Visibility** = `AVG([Item_Visibility])` in Tableau / `=IFERROR(AVERAGEIFS(tblSales[Item_Visibility], tblSales[Is_Filtered], 1), 0)` in Excel (`7.04%` baseline)
- **Record Count** = `COUNT([Item_Identifier])` in Tableau / `=COUNTIFS(tblSales[Is_Filtered], 1)` in Excel (`8,523` records)
- **Outlier % (IQR)** = `SUM(IF [Outlier_Flag] = "Outlier" THEN 1 ELSE 0 END) / COUNT([Item_Identifier])` in Tableau / `=IF(C9>0, C10/C9, 0)` in Excel (`0.0%` — 0 outliers under both IQR and $|Z| > 3$)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

*(Full-page PDF export is also available at [`screenshots/dashboard.pdf`](screenshots/dashboard.pdf).)*

## 6. Key findings
1. **Top 2 categories generate nearly 30% of revenue:** **Fruits and Vegetables** (`$178,124.08`, `14.8%`) and **Snack Foods** (`$175,433.92`, `14.6%`) lead all 16 categories, together producing `$353,558.00` (`29.4%` of total sales), while **Seafood** (`$9,077.87`, `0.76%`) is the lowest.
2. **Supermarket Type1 is the core revenue engine:** **Supermarket Type1** accounts for **65.5%** (`$787,549.89`) of total sales across 5,577 records, more than 5× any other single format (`Grocery Store`: `$151,939.15`, `Type2`: `$131,477.78`, `Type3`: `$130,714.67`).
3. **Grocery Stores match Supermarkets on unit ticket:** Despite lower total volume due to smaller footprints, **Grocery Stores** achieve an average item sale of **`$140.29`**, virtually identical to **Supermarket Type1** (`$141.21`) and **Type2** (`$141.68`). **OUT035** (`$133,103.91`) is the top-performing outlet and **OUT019** (`$73,807.58`) is the lowest.
4. **Low Fat products dominate across every store:** **Low Fat** items generate **`$776,319.69` (`64.6%`)** vs. **`$425,361.80` (`35.4%`)** for **Regular** items — a **1.83×** revenue lead that holds consistently across all 10 outlets.
5. **Shelf visibility does not drive higher sales:** Item visibility has near-zero linear correlation with sales (**$r = -0.0061$, $R^2 = 0.000037$**), and High-visibility items actually average slightly less (`$137.22`) than Low-visibility (`$141.18`) and Medium-visibility (`$142.78`) items.
6. **Uniform pricing across all city tiers:** Average sales per item are virtually flat across **Tier 1 (`$140.87`)**, **Tier 2 (`$141.17`)**, and **Tier 3 (`$140.94`)**, with **0 statistical outliers** across the `$31.29–$266.89` range.

## 7. Recommendations
1. **Protect stock availability in top staples rather than over-allocating prime shelf space:** Because Fruits & Vegetables, Snack Foods, Household, and Frozen Foods drive `50.6%` of sales while visibility shows `$R^2 = 0.000$`, management should prioritize zero-stockout replenishment on these top 4 categories and use high-visibility endcaps for high-margin impulse or underperforming items (e.g., Seafood, Breakfast).
2. **Expand SKU depth in high-performing Small/Grocery formats:** Since Grocery Stores achieve the same `$140.29` average ticket as large supermarkets and Small-sized `OUT035` is the #1 store overall (`$133.1K`), expanding curated Low Fat assortment in compact stores can lift total revenue without sacrificing basket value.
3. **Align procurement 65/35 toward Low Fat SKUs:** Maintain a ~2:1 Low Fat-to-Regular inventory mix across all outlet tiers to match demonstrated consumer purchasing behavior (`64.6%` Low Fat share).

## 8. How to use the dashboard
- **Tableau (`dashboard/Supermarket_Dashboard.twbx`):** Open in Tableau Desktop or Tableau Public. Use the 5 top dropdown filters (**Outlet Type**, **Outlet Location Type**, **Outlet Size**, **Item Type**, **Item Fat Content**) — configured with *All Using This Data Source* — to slice all 5 KPI cards and 9 charts simultaneously. Click any bar, slice, or cell to filter/highlight related charts via dashboard actions.
- **Excel (`dashboard/Supermarket_Sales_Dashboard.xlsx`):** Open on the `Dashboard` tab and change any of the 5 blue-bordered dropdown cells (`C4`, `E4`, `G4`, `I4`, `K4`) between `"All"` and a specific value. All KPIs, charts, heatmap, and analysis tabs (`Overall_Performance`, `Category_Outlet`, `Relationships`, `Statistics`) recalculate automatically via `tblSales[Is_Filtered]`.

## 9. Limitations
- **No time-series transaction dates:** The dataset includes `Outlet_Establishment_Year` (store opening year) rather than order/transaction dates, so monthly or seasonal sales trends cannot be plotted.
- **No cost, profit, or return columns:** The dataset provides `Sales` and `Rating` (`1.0–5.0`, mean `3.97`) without COGS, profit margin, or order-return/cancellation flags, so profitability and return rates are outside the scope of this dataset.
