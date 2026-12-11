# E-Commerce Customer Behavior Analytics

End-to-end customer behavior, cohort retention, RFM lifecycle scoring, and K-Means segmentation pipeline built on the **UCI Online Retail II** dataset (Dec 2009 – Dec 2011).

## Project Structure

```text
Ecommerce-Customer-Behavior-Analytics/
│
├── dataset/
│   └── online_retail_II.xlsx
│
├── notebooks/
│   └── customer_behavior_analysis.ipynb
│
├── output/
│   ├── cleaned_transactions.csv
│   ├── customer_rfm.csv
│   ├── customer_segments.csv
│   └── monthly_sales.csv
│
├── powerbi/
│   ├── POWERBI_GUIDE.md
│   ├── dax_measures.dax
│   └── theme.json
│
├── requirements.txt
└── README.md
```

> **Note on `powerbi/ecommerce_dashboard.pbix`:** `.pbix` is Microsoft Power BI Desktop's proprietary binary format and cannot be generated directly from Python/CLI. Follow [`powerbi/POWERBI_GUIDE.md`](powerbi/POWERBI_GUIDE.md) using the generated `output/*.csv` files, [`powerbi/dax_measures.dax`](powerbi/dax_measures.dax), and [`powerbi/theme.json`](powerbi/theme.json) to build and save `powerbi/ecommerce_dashboard.pbix` in Power BI Desktop.

---

## Key Dataset & Analysis Results

- **Source:** UCI Machine Learning Repository — *Online Retail II* (`Year 2009-2010` + `Year 2010-2011`)
- **Date Range:** `2009-12-01` to `2011-12-09` (25 months)
- **Cleaned Transactions:** `779,425` line items across `36,969` distinct orders
- **Unique Customers:** `5,878` across `41` countries
- **Total Revenue:** `£17,374,804.25`
- **Peak Revenue Month:** `2010-11` (`£1,166,460.02`)

### RFM Lifecycle Segmentation (`output/customer_rfm.csv`)
| RFM Segment | Customers | Total Revenue (GBP) |
| --- | ---: | ---: |
| Champions | 1,316 | 11,936,576.34 |
| Loyal Customers | 836 | 2,420,326.72 |
| Cannot Lose Them | 241 | 1,094,856.44 |
| At Risk | 732 | 765,633.36 |
| Potential Loyalists | 562 | 388,508.42 |
| Hibernating | 1,378 | 385,339.46 |
| Need Attention | 384 | 283,836.18 |
| About to Sleep | 211 | 50,445.92 |
| Promising | 142 | 31,056.11 |
| Recent Customers | 76 | 18,225.30 |

### K-Means Behavioral Clusters (`output/customer_segments.csv`)
Log-transformed (`log1p`) and z-score standardized RFM features (`k = 4`):
- **VIP / High-Value Loyalists** (`1,196` customers, avg spend `£10,731.16`)
- **Active Core Shoppers** (`1,459` customers, avg spend `£1,948.50`)
- **Occasional / Developing** (`1,250` customers, avg spend `£857.49`)
- **Low-Engagement / Churn Risk** (`1,973` customers, avg spend `£317.08`)

---

## Quick Start

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run or explore the analysis notebook**
   Open `notebooks/customer_behavior_analysis.ipynb` in JupyterLab / VS Code to review all EDA charts, cohort retention heatmaps, RFM tables, and K-Means cluster evaluations, or re-run it to regenerate `output/*.csv`.

3. **Build the Power BI Dashboard**
   Open Power BI Desktop and follow [`powerbi/POWERBI_GUIDE.md`](powerbi/POWERBI_GUIDE.md).
