# Retail and E-Commerce Business Intelligence System (Data Analytics Project)

An end-to-end Business Intelligence and Data Analytics solution built in **Microsoft Power BI Desktop** using the **Online Retail II** dataset (`1,067,371` raw transactions across 2009–2011). The system transforms multi-year international retail data into an interactive, five-page executive dashboard covering sales performance, product demand, customer retention, geographical distribution, and time-intelligence trends.

---

## Project Overview

* **Dataset:** Online Retail II (UCI Machine Learning Repository) — 1,067,371 records across two worksheets (`Year 2009-2010` and `Year 2010-2011`)
* **Tools Used:** Microsoft Power BI Desktop, Power Query (M), DAX, Microsoft Excel, PowerPoint
* **Architecture:** Star Schema Data Model (`FactSales`, `DimDate`, `DimProduct`, `DimCustomer`)
* **Key Metrics:** £16.29M Net Revenue | 45K Orders | ~6K Unique Customers | 10M Net Units Sold | ~£363 Average Order Value

---

## Dashboard Previews

### 1. Executive Overview
![Executive Overview](01.%20Executive%20Overview.PNG)

### 2. Product Analysis
![Product Analysis](02.%20Product%20Analysis.PNG)

### 3. Customer Analysis
![Customer Analysis](03.%20Customer%20Analysis.PNG)

### 4. Geographical Analysis
![Geographical Analysis](04.%20Geographical%20Analysis.PNG)

### 5. Time Intelligence
![Time Intelligence](05.%20Time%20Intelligence.PNG)

### 6. Star Schema Data Model
![Star Schema Data Model](06.%20Data%20Model%20Star%20Schema.PNG)

---

## Project Workflow (8 Phases)

1. **Business Requirement Analysis:** Defined 8 core business objectives and mapped calculation logic for 10 stakeholder questions in a Business Requirement Document (`BRD`).
2. **Data Import & Profiling:** Combined both Excel worksheets in Power Query Editor (`1,067,371` rows) and profiled column quality, distributions, and anomalies across the full dataset.
3. **Data Cleaning & Transformation (Power Query):**
   * Removed ~34,335 exact full-row duplicates to prevent revenue overstatement.
   * Preserved `null` Customer IDs as unassigned guest transactions without inventing synthetic IDs.
   * Standardized missing product descriptions as `"Unknown Product"`.
   * Retained negative `Quantity` rows for return analysis and flagged cancelled invoices (`Invoice` starting with `"C"`).
   * Engineered `Sales Amount = Quantity * Price` and `InvoiceDateOnly` for date modeling.
4. **Star Schema Data Modelling:** Designed a single-direction One-to-Many (`1:*`) Star Schema connecting `FactSales` to `DimDate` (marked as Date Table), `DimProduct`, and `DimCustomer`.
5. **DAX Measure Library:** Built 20 formatted DAX measures spanning Basic KPIs (`Total Revenue`, `Average Order Value`), Time Intelligence (`YoY Growth`, `MoM Growth`, `YTD`, `MTD`), and Advanced Analytics (`RANKX` Top 10 Products/Customers, `Running Total Revenue`, `Revenue Contribution %`, `Repeat Customers`, `New Customers`, `Return Rate`).
6. **Five-Page Interactive Dashboard:**
   * **Page 1 — Executive Overview:** High-level KPI cards, monthly revenue trend, country revenue breakdown, and MoM growth.
   * **Page 2 — Product Analysis:** Top 10 products by revenue and quantity, revenue contribution treemap, unit price vs. quantity scatter plot, product summary table, and returned products analysis.
   * **Page 3 — Customer Analysis:** Total, repeat, and new customer cards, Top 10 customers by revenue, order frequency distribution, and customer revenue table.
   * **Page 4 — Geographical Analysis:** Filled sales map by country, Top 10 countries by revenue and orders, revenue share donut chart, and country performance table.
   * **Page 5 — Time Intelligence:** YTD/MTD/PY revenue cards, YoY growth, running total area chart, year-over-year monthly comparison, and MoM growth trend.
7. **Performance Optimization:** Disabled Auto Date/Time, removed unused staging queries from model load, verified Import Mode compression, and benchmarked visual query speed with Performance Analyzer.
8. **Business Insights & Final Presentation:** Delivered a 10-question Business Insights Report and a 12-slide executive presentation.

---

## Key Business Insights

* **Market Concentration:** The **United Kingdom** generates **£13.5M (87.9%)** of identified country revenue across 41K orders, followed by **EIRE (£0.6M)**, **Netherlands (£0.5M)**, **Germany (£0.4M)**, and **France (£0.3M)**.
* **Strong Seasonality:** Sales remain steady from January through August before surging sharply in **Q4 (September–November)**, peaking every **November**.
* **High B2B Customer Retention:** Roughly **72%** of identified customers are **Repeat Customers**, led by high-volume wholesale accounts (`18102` at £0.57M and `14646` at £0.52M).
* **Product & Return Dynamics:** Flagship items like *Regency Cakestand 3 Tier* drive top revenue, while bulk returns on specific wholesale SKUs account for major negative quantity spikes.

---

## Repository Structure

```text
Retail-Ecommerce-PowerBI-Dashboard/
├── 01. Executive Overview.PNG
├── 02. Product Analysis.PNG
├── 03. Customer Analysis.PNG
├── 04. Geographical Analysis.PNG
├── 05. Time Intelligence.PNG
├── 06. Data Model Star Schema.PNG
├── BRD_Retail_Ecommerce_BI_System.docx
├── Business_Insights_Report.docx
├── DAX_Measure_Library.docx
├── Final_Presentation.pptx
├── Retail_Ecommerce_BI_System.pbix
└── README.md
```
