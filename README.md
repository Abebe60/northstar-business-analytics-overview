# Northstar Business Analytics & Admin AI (Public Overview)

> **Note:** This public repository provides a functional and architectural overview only. Full application source code is maintained privately and cannot be cloned or downloaded from here.

**Northstar Business Analytics** is an enterprise Business Intelligence (BI), self-service Analytics Workbench, Governance portal, and private Admin-Only AI Business Analyst built with React, Vite, Python, and PostgreSQL.

---

## Core Capabilities

### 1. Executive Summary & KPI Intelligence
- **6 Live KPI Scorecards with Target Attainment & Sparklines:**
  - Net Revenue, Gross Margin %, Units Sold, Active Customers, Repeat Purchase Rate, and Average Order Value (AOV).
- **Multi-Granularity Time Intelligence:**
  - **Daily**, **ISO-Weekly**, **Monthly**, and **Annual** aggregation.
  - **Gregorian** and **Fiscal (July–June)** calendar modes.
  - Regional business-day cutoff timezones (`UTC`, `EAT +3`, `CET +1`, `EST -5`).
  - Automatic **DoD / WoW / MoM / YoY**, **SPLY** (Same Period Last Year), and running **WTD / MTD / YTD** metrics.
- **Interactive Visualizations:**
  - **Sales & Profit Trend** combo chart (Revenue, Gross Profit, Margin %) with bar drill-down and cross-filtering.
  - **New vs. Returning Buyers** stacked trend chart.

### 2. Product Performance & Customer Insights
- **Dynamic ABC Pareto Analysis:** Classifies products into `Class A`, `Class B`, and `Class C` revenue/profit drivers with Category Mix charts.
- **4-Level Product Hierarchy Drill-Down:** Interactive exploration from `Category → Sub-Category → Brand → SKU → Order Lines`.
- **RFM Loyalty Segmentation:** Classifies buyers into `Champions`, `Loyal`, `Potential`, `At Risk`, and `Hibernating`.
- **Cohort Retention Matrix (`+0 .. +12`):** Monthly and annual cohort retention heatmap with bidirectional cross-filtering.

### 3. Direct File Import & Universal Analyst Workbench
- **Multi-Format Data Import (`Executive Summary → + Import Data`):**
  - Supports **CSV**, **Excel (`.xlsx` / `.xls`)**, **PDF** tables/text, **DOCX** tables, and structured **JSON**.
  - Previews sheets/tables, maps fields, and ingests normalized data into the PostgreSQL star-schema warehouse (`fact_sales`, `dim_customer`, `dim_product`, `dim_fx_rate`, `agg_daily_region_sales`).
- **Schema-Agnostic Analyst Workbench (Works on Any CSV or Excel File):**
  - **Pivot Tables:** Build interactive `Rows × Columns` summaries with `SUM`, `AVG`, `COUNT`, `MIN`, or `MAX` and export formatted `.xlsx` Pivot workbooks containing live Excel formulas.
  - **Excel / Power BI Formula Engine:** Create live calculated columns and measures using familiar spreadsheet/DAX-style expressions.
  - **What-If & Forecast Simulator:** Model price, volume, and cost percentage adjustments, generate linear sales forecasts, and detect statistical anomalies (Z-score outliers).

### 4. Security, RBAC/RLS Governance & Exports
- **Single Login Portal (`Finance Admin`, `Analyst`, `Viewer`):**
  - Authenticated session cookies and salted password hashing.
  - **Regional Row-Level Security (RLS):** Scopes rows and aggregates to a user's assigned region.
  - **PII Protection:** Automatically masks customer contact details for non-admin roles.
- **Admin Console (`Finance Admin` Only):**
  - User & Role management, KPI target configuration, accounting month close/lock governance, GL reconciliation checks, and security/export audit trail.
- **Enterprise Exports:** CSV, multi-sheet Excel `.xlsx` workbooks with formulas, Pivot `.xlsx` exports, and formatted PDF Executive Snapshots.

### 5. Private In-Project Admin AI Business Analyst
- **Admin-Only Access:** Strictly gated to `Finance Admin` accounts (`401`/`403` blocked for unauthenticated users, `Analyst`, and `Viewer`).
- **100% Local / Zero External Cloud Egress:** Runs entirely inside the local application (`northstar-bi-nlp-quant-v1`, a trained TF-IDF Business NLP intent model paired with live BI/statistical tools, with optional `127.0.0.1`-only Ollama support). External internet hosts are rejected.
- **Plain-English Answers & Multi-Turn Follow-Up Memory:**
  - Explains KPIs, MoM/YoY drivers, regions, sales channels, currencies, ABC products, customer loyalty, refunds, forecasts, What-If scenarios, and governance checks in clear business language.
  - Tracks region, category, and topic context across follow-up questions and stores persistent admin notes locally.
- **Flexible UI:** Zoom, reduce, drag-corner resize, and fullscreen drawer modes.

---

## High-Level System Architecture

```text
React + Vite BI Frontend (Executive Summary, Products, Customers, Workbench, Admin Console)
        │
        ├──► Python HTTP Backend (Auth, RBAC/RLS, Multi-Format Upload Parser, XLSX/PDF Exports)
        │           │
        │           ├──► PostgreSQL Star-Schema Warehouse (fact_sales, dim_product, dim_customer, dim_date, agg_daily_region_sales)
        │           │
        │           └──► Admin-Only Local AI Layer (TF-IDF Business NLP + 6 Live BI Tools + Persistent Follow-Up Memory)
```
