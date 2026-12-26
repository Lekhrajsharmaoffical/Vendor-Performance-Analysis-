# 📦 Vendor Performance Analysis
### Python · SQL · Power BI | End-to-End Data Pipeline & Business Intelligence

A complete vendor performance analytics project that turns 15.6 million transactional records into actionable purchasing, pricing, and inventory insights — from automated data ingestion through statistical validation to an interactive Power BI dashboard.

---

## 📌 Project Overview

This project analyses vendor and brand performance for a multi-brand retail/wholesale business. Six large source tables (purchases, purchase prices, sales, freight, and related transactional data) containing **15.6 million records** were ingested, transformed, cleaned, and analysed.

**Pipeline summary:**
1. Automated Python ingestion with logging → SQLite
2. Complex SQL (CTEs) consolidation → single vendor-brand summary (10,692 rows)
3. Python cleaning & feature engineering → 8,565 reliable records across 119 vendors
4. Statistical analysis & hypothesis testing (95% CI + Welch t-test)
5. Interactive Power BI dashboard + 9-page business report with 5 clear recommendations

---

## 📁 Repository Structure

| File / Folder | Description |
|---------------|-------------|
| `data/raw/` | Original source CSV files (6 tables, 15.6M records) |
| `data/processed/` | Cleaned vendor-brand summary table |
| `src/ingestion_db.py` | Automated Python pipeline — reads CSVs, logs steps, loads into SQLite via SQLAlchemy |
| `src/get_vendor_summary.py` | SQL CTE query that joins & aggregates into the vendor-brand summary |
| `notebooks/` | Exploratory analysis, cleaning, statistical tests, and visualisations (seaborn / matplotlib) |
| `sql/vendor_summary.sql` | Standalone version of the multi-CTE SQL query |
| `dashboard/` | Power BI `.pbix` file (or screenshots + data model description) |
| `reports/Vendor_Performance_Report.pdf` | 9-page business report with findings & recommendations |
| `README.md` | This file |

---

## 🗂️ Data Model & Source Tables

Six source tables were loaded into SQLite:

| Source Table | Content |
|--------------|---------|
| Purchases | Transaction-level purchase quantity & cost |
| Purchase Prices | Vendor-brand unit pricing |
| Sales | Sales quantity, dollars, price, excise tax |
| Freight | Freight cost by vendor |
| (+ related dimension tables) | Product / brand / vendor reference data |

**Final analytical grain:** Vendor × Brand (10,692 rows before cleaning → 8,565 after cleaning)

### Engineered Business Metrics

After the SQL consolidation, the following metrics were calculated in Python:

```python
Gross Profit          = Total Sales Dollars − Total Purchase Dollars
Profit Margin (%)     = (Gross Profit / Total Sales Dollars) × 100
Stock Turnover        = Total Sales Quantity / Total Purchase Quantity
Sales-to-Purchase Ratio = Total Sales Dollars / Total Purchase Dollars
```

---

## 🔧 Technical Pipeline

### 1. Data Ingestion (`ingestion_db.py`)
- Loops through all CSV files in a folder
- Loads each into a pandas DataFrame
- Writes to SQLite using SQLAlchemy
- Full logging of every step and total runtime
- Fully re-runnable and automated

### 2. SQL Transformation (CTEs)
A multi-CTE query performed the heavy lifting inside the database:

```sql
WITH FreightSummary AS (
    -- total freight cost per vendor
),
PurchaseSummary AS (
    -- purchases joined with purchase prices, grouped by vendor + brand
),
SalesSummary AS (
    -- total sales quantity, dollars, price, excise tax per vendor + brand
)
SELECT ...
FROM PurchaseSummary
LEFT JOIN SalesSummary   USING (vendor, brand)
LEFT JOIN FreightSummary USING (vendor)
ORDER BY total_purchase_dollars DESC;
```

**Result:** One clean table of ~10,700 vendor-brand records ready for analysis. All heavy joins and aggregations ran inside the database engine, keeping memory usage low.

### 3. Data Cleaning & Profiling (Python)
- Fixed data types (Volume object → float)
- Filled missing values with 0 (many products had no sales)
- Stripped leading/trailing spaces from Vendor Name and Description
- Removed 2,127 records where Gross Profit ≤ 0 **or** Profit Margin ≤ 0 **or** Sales Quantity = 0
- **Final clean dataset:** 8,565 records across ~119 vendors (19.9% of rows removed)

### 4. Analysis & Statistical Validation
- Concentration analysis (top-10 vendor share)
- Bulk vs small-order unit cost comparison
- Capital locked in unsold inventory
- Identification of low-sales / high-margin brands
- **Hypothesis test:** Low-sales vendors have higher margins than high-sales vendors
  - 95% confidence intervals (non-overlapping)
  - Welch t-test (unequal variances) → p < 0.05 → statistically significant

### 5. Visualisation & Reporting
- Interactive Power BI dashboard (vendor contribution, margin vs sales, inventory value locked, brand performance with filters)
- Professional 9-page written report for leadership

---

## 🔑 Key Findings

| # | Finding | Headline Number |
|---|---------|-----------------|
| 1 | Purchase concentration risk is high | **65.69%** of all purchases come from only the top 10 vendors |
| 2 | Bulk ordering delivers major cost advantage | **~72%** lower unit cost on large (bulk) orders vs small orders |
| 3 | Significant capital is tied in slow-moving stock | **$2.71 million** locked in unsold inventory |
| 4 | High-margin, low-sales brands are under-leveraged | **198 brands** identified as strong promotion / pricing candidates |
| 5 | Low-sales vendors earn higher margins | Low-sales vendors: **~41.6%** margin vs High-sales vendors: **~31.2%** (Welch t-test p < 0.05) |

---

## 💡 Recommendations Delivered to Leadership

1. **Diversify the vendor base** — top 10 vendors currently control 65.7% of spend (concentration risk).
2. **Incentivise bulk purchasing** — bulk orders deliver ~72% lower unit cost.
3. **Free up working capital** — $2.71 M is currently locked in slow-moving unsold stock.
4. **Run targeted promotions / price adjustments** on the 198 high-margin, low-sales brands.
5. **Support high-volume vendors** to improve their margins through better cost control or selective pricing.

---

## 🛠️ Tools & Technologies

| Tool | Role in the Project |
|------|---------------------|
| **Python** | Automated ingestion, logging, data cleaning, metric calculation, exploratory analysis, statistical testing (scipy), visualisation (seaborn / matplotlib) |
| **SQL (SQLite + SQLAlchemy)** | Multi-table joins, CTEs, aggregations — heavy computation pushed to the database engine |
| **Power BI** | Interactive dashboard for business users + accompanying 9-page written report |
| **pandas / numpy** | In-memory analysis after the summary table was created |
| **scipy** | Welch t-test and confidence interval calculations |

---

## 📐 SQL & Python Concepts Demonstrated

| Category | Techniques Used |
|----------|-----------------|
| Data Engineering | Automated CSV → database pipeline, logging, SQLAlchemy |
| SQL | Common Table Expressions (CTEs), LEFT JOINs, GROUP BY, aggregations |
| Data Cleaning | Type conversion, missing-value handling, string cleaning, business-rule filtering |
| Feature Engineering | Gross Profit, Profit Margin, Stock Turnover, Sales-to-Purchase Ratio |
| Statistics | 95% Confidence Intervals, Welch’s t-test (unequal variance) |
| BI / Visualisation | Interactive Power BI dashboard, professional written report |

---

## 🚀 How to Reproduce

1. Place the six source CSV files in `data/raw/`.
2. Run the ingestion script:
   ```bash
   python src/ingestion_db.py
   ```
3. Execute the vendor summary SQL (either via `src/get_vendor_summary.py` or the standalone `.sql` file).
4. Open the analysis notebook and run the cleaning + statistical sections.
5. Connect the final clean table to Power BI and open the dashboard.

---

## 📈 Project Highlights for Recruiters

- **Scale** — Handled 15.6 million source records without loading everything into memory.
- **End-to-end ownership** — Ingestion → SQL transformation → cleaning → statistical validation → dashboard & report.
- **Business impact focus** — Every technical step maps to a concrete purchasing / inventory / pricing recommendation.
- **Statistical rigour** — Key insight validated with confidence intervals and a formal hypothesis test.
- **Reproducible** — Fully scripted pipeline with logging; any analyst can re-run the entire flow.

---

## 📄 Resume Bullet (Ready to Copy)

**Vendor Performance Analysis — Python, SQL & Power BI**  
Engineered an automated Python + SQL pipeline that ingested 6 source tables (15.6 M records) into a database. Consolidated purchases, pricing, freight and sales into a 10,692-record vendor-brand dataset. Cleaned data (removed 2,127 loss-making / zero-sale records → 8,565 reliable records across 119 vendors). Key findings: 65.69% of purchases concentrated in top 10 vendors, 72% lower unit cost on bulk orders, $2.71 M capital tied in unsold stock, 198 low-sales high-margin brands. Validated with 95% CI and Welch t-test (p < 0.05). Built interactive Power BI dashboard + 9-page report.

---

## 🤝 Connect

If you have questions about the methodology, want to discuss the findings, or are interested in collaborating — feel free to reach out via GitHub Issues or LinkedIn.

---

*Vendor Performance Analysis Project | Python · SQL · Power BI | 15.6 M source records → 8,565 clean vendor-brand records | Statistical validation + interactive dashboard*

