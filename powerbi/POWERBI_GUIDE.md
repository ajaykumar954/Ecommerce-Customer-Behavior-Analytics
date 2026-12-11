# Power BI Dashboard Build Guide (`ecommerce_dashboard.pbix`)

> **Note:** `.pbix` is Microsoft Power BI Desktop's proprietary binary file format and must be saved from Power BI Desktop itself. Use the CSV outputs in `../output/`, `dax_measures.dax`, and `theme.json` in this folder to assemble `ecommerce_dashboard.pbix` in ~10 minutes.

## 1. Data Sources to Load
Open **Power BI Desktop** → **Get Data** → **Text/CSV** and import all four generated files from `output/`:
1. `cleaned_transactions.csv` (Fact table — transaction line items)
2. `customer_rfm.csv` (Customer RFM scores & metrics)
3. `customer_segments.csv` (RFM segments & K-Means clusters)
4. `monthly_sales.csv` (Pre-aggregated monthly KPIs & MoM growth)

Ensure Power Query sets data types properly:
- `InvoiceDate`, `FirstPurchaseDate`, `LastPurchaseDate`: **Date/Time** or **Date**
- `CustomerID`: **Whole Number** (or **Text** consistently across all tables)
- `Quantity`, `Recency`, `Frequency`, `R_Score`, `F_Score`, `M_Score`, `RFM_Score`: **Whole Number**
- `Price`, `TotalAmount`, `Monetary`, `AvgOrderValue`, `TotalRevenue`, `MoM_Growth_Pct`: **Decimal Number**

## 2. Data Model & Relationships
Create a **Date** calendar table (`Model` → `New Table`):
```dax
Date =
ADDCOLUMNS(
    CALENDARAUTO(),
    "Year", YEAR([Date]),
    "MonthNumber", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "YearMonth", FORMAT([Date], "YYYY-MM")
)
```
Configure relationships in **Model View**:
- `customer_rfm[CustomerID]` (1) → `cleaned_transactions[CustomerID]` (*)
- `customer_rfm[CustomerID]` (1) ↔ `customer_segments[CustomerID]` (1)
- `Date[Date]` (1) → `cleaned_transactions[InvoiceDate]` (*) *(using date-only column if needed)*

## 3. Apply Theme & Measures
1. **View** → **Themes** → **Browse for themes** → select `powerbi/theme.json`.
2. **Home** → **Enter Data** → create an empty table named `_Measures`, then add the measures from `powerbi/dax_measures.dax`.

## 4. Recommended 3-Page Dashboard Layout

### Page 1: Executive Revenue Overview
- **KPI Cards (Top Row):** `Total Revenue`, `Total Orders`, `Total Customers`, `Average Order Value (AOV)`, `Repeat Purchase Rate %`
- **Line + Clustered Column Chart:** `YearMonth` on X-axis; `TotalRevenue` (column) and `MoM_Growth_Pct` (line) from `monthly_sales`
- **Filled Map / Horizontal Bar Chart:** `Total Revenue` by `Country` (Top 10 countries)
- **Top Products Table:** `Description`, `Total Units Sold`, `Total Revenue`

### Page 2: RFM & Customer Segmentation
- **Treemap / Donut Chart:** Customer count and `Total Revenue` by `RFM_Segment`
- **Scatter Plot:** `Average Recency (Days)` (X-axis) vs `Average Monetary Value` (Y-axis), sized by `Average Frequency (Orders)`, legend = `Cluster_Profile`
- **Matrix Visual:** `RFM_Segment` × `R_Score` / `F_Score` heatmap of Customer Count
- **Slicers:** `Country`, `RFM_Segment`, `Cluster_Profile`, `Year`

### Page 3: Retention & Purchase Behavior
- **Bar Chart:** Revenue & Order Volume by `DayOfWeek` and `Hour`
- **KPI Cards:** `Champion Customers`, `Champion Revenue Share %`, `At-Risk Customers`
- **Customer Drill-Through Table:** `CustomerID`, `Country`, `RFM_Segment`, `Cluster_Profile`, `Recency`, `Frequency`, `Monetary`, `LastPurchaseDate`

## 5. Save
Save the finished report as `powerbi/ecommerce_dashboard.pbix`.
