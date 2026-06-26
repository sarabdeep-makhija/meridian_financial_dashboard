# Meridian Group Financial Performance Dashboard

## Project Overview
An end-to-end financial analytics dashboard built using Excel, Power Query, and Power BI to analyse revenue performance, P&L breakdown, department profitability, and regional distribution for a fictional mid-size company — Meridian Group. The dashboard covers FY2025 (Apr 2025 – Mar 2026) across 144 rows of monthly financial data spanning 4 departments and 3 regions.

## Dashboard Screenshots

### Page 1 — Executive Summary
![Executive Summary](screenshots/page1_executive_summary.png)

### Page 2 — P&L Breakdown
![P&L Breakdown](screenshots/page2_pl_breakdown.png)

### Page 3 — Department Analysis
![Department Analysis](screenshots/page3_departments.png)

### Page 4 — Regional Analysis
![Regional Analysis](screenshots/page4_regional.png)

### Page 5 — Glossary
![Glossary](screenshots/page5_glossary.png)

## Business Problem
Meridian Group needed a centralized financial dashboard to track revenue vs budget performance, understand P&L composition, identify top-performing departments, and analyse regional revenue distribution. The goal was to give finance stakeholders a single interactive view to support quarterly planning and budget decisions.

## Dashboard Pages

- **Page 1 — Executive Summary:** Hero revenue figure, 4 KPI cards (Net Profit, Net Margin %, Gross Margin %, Budget Variance %), monthly revenue column chart, budget vs actual line chart, net profit by department bar chart, revenue by region donut, dynamic insight box auto-updating with slicer selection
- **Page 2 — P&L Breakdown:** Full-year P&L horizontal bar chart (Revenue → COGS → Gross Profit → OpEx → Net Profit), quarterly P&L summary table, gross vs net margin % by quarter clustered column chart
- **Page 3 — Department Analysis:** Revenue vs budget by department, net profit by department, monthly revenue trend by department (multi-line)
- **Page 4 — Regional Analysis:** Revenue by region donut, net profit by region, monthly revenue by region, revenue vs budget by region
- **Page 5 — Glossary:** Complete metric definitions, DAX measure documentation, data source notes, and project footer

## Key Insights
- Meridian Group closed FY2025 with ₹3,708L total revenue — exceeding annual budget by 2.6%
- Operations is the top-performing department at ₹401L net profit, contributing 36% of total company profit
- North region leads revenue at ₹1,633L (44% share) — East shows fastest growth trajectory across months
- Gross margin held steady at 59.7% across all 4 quarters — indicating consistent cost control
- Net margin compressed slightly in Q2 and Q3 due to R&D expense spikes — recovered in Q4 at 30.9%
- Marketing department underperformed vs budget in Q1 despite festive season OpEx increase in Q3

## Tools and Technologies
- Excel — synthetic dataset creation with realistic seasonality and business logic
- Power Query — data transformation, column typing, and load into Power BI
- Power BI Desktop (May 2026) — 5-page interactive dashboard, DAX measures, custom cream and burgundy theme

## Data Pipeline
Synthetic data generated in Python → Saved as Excel (.xlsx) → Loaded into Power BI via Excel connector → Single flat table model → Dashboard built with custom Annual Report theme

## Data Model
- **Single Fact Table:** Financial_Data (144 rows) — one row per department per region per month
- **Supporting Table:** PL_Structure (5 rows) — P&L item ordering for Page 2 chart
- **Measures Table:** _Measures — all DAX measures isolated from data tables
- **No relationships required** — flat table design suited for monthly aggregated financial data

## DAX Measures Created
**Core Financials:** Total Revenue, Total COGS, Total Gross Profit, Total OpEx, Total Net Profit, Total Budget Revenue

**Margin Metrics:** Net Margin %, Gross Margin %, Budget Variance %

**P&L Visual:** PL Value (SWITCH-based measure for P&L chart)

**Dynamic Insight:** Auto-updating text measure using TOPN + CONCATENATEX — updates with every slicer selection to surface the top-performing department and key metrics in plain English

## Dataset
Synthetic dataset generated using Python with realistic Indian financial patterns including seasonal weighting — revenue dips in Q1 (Apr–Jun), builds through Q2–Q3, peaks in Q4 (Jan–Mar). Marketing OpEx spikes in Oct–Dec to simulate festive campaign spend. R&D costs are lumpy — one heavy quarter, rest lean. Company beats budget in 3 out of 4 quarters with a slight Q1 miss. Covers 4 departments (Operations, Sales, R&D, Marketing) and 3 regions (North, East, West).

## Design
Custom Annual Report theme — warm cream `#FBF6EA` canvas with burgundy `#6B0F1A` left panel and header, gold `#F4C430` accents throughout. Unique hybrid layout: left panel holds hero number + KPI cards + dynamic insight, right canvas holds charts in a 2×2 grid, slim filter strip always visible on top. Completely different layout and colour scheme from Projects 1 and 2. 5-page structure with consistent navigation buttons embedded in header.

## Files in This Repository
- `meridian_financial_data.xlsx` — Excel dataset with Financial_Data and Summary sheets
- `Meridian_Financial_Dashboard_FY2025.pbix` — Power BI dashboard file
- `screenshots/` — All 5 dashboard page screenshots

## Skills Demonstrated
- Synthetic financial dataset creation with realistic business logic and seasonality
- Excel data structuring and Power Query transformation
- Flat table data modelling in Power BI — appropriate for aggregated financial data
- 10 DAX measures covering revenue, margins, budget variance, and dynamic text insights
- Dynamic insight measure using TOPN + CONCATENATEX — auto-updates with slicer selection
- Custom Annual Report dashboard theme with unique hybrid layout
- Multi-page dashboard with header navigation buttons and dedicated Glossary page
- Financial data storytelling — P&L composition, margin analysis, budget vs actual

## Author
**Sarabdeep Singh Makhija**
Data Analyst | Power BI | SQL | Python | Excel | Operations Analytics
[LinkedIn](https://www.linkedin.com/in/sarabdeepmakhija/) | [GitHub](https://github.com/sarabdeep-makhija)
