<h1 align="center">🛒 Retail Sales Analytics: SQL Server + Power BI</h1>

<p align="center">
  An end-to-end data analysis project: from raw retail data and a <b>SQL Server</b> database<br>
  to business queries and an interactive <b>Power BI</b> dashboard with actionable insights.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-Measures-red?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Pages-5-success?style=for-the-badge" alt="5 pages">
</p>

<p align="center">
  <img src="screenshots/01-executive-overview.png" alt="Executive Overview" width="900">
</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Business Questions](#-business-questions)
- [Key Metrics](#-key-metrics)
- [Project Workflow](#-project-workflow)
- [Dashboard Pages](#-dashboard-pages)
- [Gallery](#-gallery)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Repository Structure](#-repository-structure)
- [Author](#-author)

---

## 🎯 Overview

A retail company operating multiple stores across regions collects sales and returns data from different systems and years (1997–1998), but decision makers lack a unified analytical view.

This project builds **one trusted data model**, defines **clear KPIs**, and delivers an **interactive Power BI dashboard** so management can understand what drives sales growth, where performance lags, and what returns cost the business.

## ❓ Business Questions

The SQL file answers **15 business questions** grouped in four areas:

| Area | Questions |
|---|---|
| **Sales** | Revenue per year · best month on average · YoY growth · transactions per quarter · AOV overall and by store |
| **Products** | Top 10 products by revenue · brands with highest margin · products with highest return rate · low-fat / recyclable performance |
| **Customers** | Revenue by income bracket · by loyalty-card tier · gender differences in spend · countries by customers and revenue |
| **Returns** | Total returns and return rate · estimated revenue lost to returns |

## 📈 Key Metrics

Headline figures from the Executive Overview page:

| Metric | Value |
|---|---|
| Total Revenue | **$1.76M** |
| Total Profit | **$1.05M** (59.7% margin) |
| Total Transactions | **269.7K** |
| Total Customers | **8,842** |
| Return Rate | **0.99%** |
| Avg. Order Value | **$6.54** |

> Figures reflect the dashboard's default filters (all dates, all countries).

## 🔄 Project Workflow

1. **Data understanding:** reviewed the source files, identified facts and dimensions, planned the data model.
2. **Database design (SQL Server):** created the `RetailAnalytics` database with typed columns, primary and foreign keys, and loaded the data.
3. **SQL analysis:** answered the business questions using joins, aggregations, filters, and window functions.
4. **Power BI modeling:** connected to SQL Server, loaded fact and dimension tables, and managed relationships.
5. **DAX measures and KPIs:** revenue, profit, margin, transactions, AOV, return rate, and year-over-year growth.
6. **Dashboard and storytelling:** designed a multi-page report with interactive slicers (Date, Country, Store Type).

## 🗂️ Dashboard Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | **Executive Overview** | KPI cards, monthly revenue vs. profit, sales by region, returns overview, monthly YoY growth, cumulative revenue |
| 2 | **Revenue & Returns** | Monthly revenue, sales vs. returns comparison, revenue trend 1997 vs. 1998, revenue map |
| 3 | **Products & Brands** | Catalog size, top brands by sales volume, top 10 products by revenue, revenue lost by brand (returns), recyclable vs. non-recyclable mix |
| 4 | **Customers** | Customer counts and spend, transactions by age group, revenue by income bracket, family composition, loyalty-card tiers, customer map |
| 5 | **Stores** | Store performance table (revenue, profit, margin, growth, returns), store opening and remodel timeline |

## 🖼️ Gallery

<table>
  <tr>
    <td align="center"><b>Revenue & Returns</b><br><img src="screenshots/02-revenue-and-returns.png" width="440"></td>
    <td align="center"><b>Products & Brands</b><br><img src="screenshots/03-products-and-brands.png" width="440"></td>
  </tr>
  <tr>
    <td align="center"><b>Customers</b><br><img src="screenshots/04-customers.png" width="440"></td>
    <td align="center"><b>Stores</b><br><img src="screenshots/05-stores.png" width="440"></td>
  </tr>
</table>

## 🛠️ Tech Stack

- **SQL Server (T-SQL):** database design, joins, aggregations, window functions
- **Power BI Desktop:** data modeling, visuals, interactivity
- **DAX:** KPI measures (YoY growth, return rate, AOV, and more)

## 🎬 Project Walkthrough

A full video walkthrough is available in [`demo/Project_Walkthrough.mp4`](demo/Project_Walkthrough.mp4).

<!-- Tip: upload the video to YouTube and replace the line above with:
[![Watch the demo](screenshots/01-executive-overview.png)](https://youtu.be/YOUR_VIDEO_ID)
-->

## 🚀 Getting Started

**Requirements:** SQL Server, [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows), and [Git LFS](https://git-lfs.com/).

```bash
git lfs install
git clone https://github.com/Yehiama7moud/<repo-name>.git
```

1. Run `sql/01_database_schema_and_data.sql` in SQL Server to create the `RetailAnalytics` database and load the data.
2. Run the queries in `sql/02_business_queries.sql` to reproduce the analysis.
3. Open `powerbi/Retail_Sales_Dashboard.pbix` in Power BI Desktop. If needed, update the data source to point to your SQL Server instance.

> ℹ️ The `.mp4` file is stored with **Git LFS**. If you download the ZIP from GitHub instead of cloning, it will be a small pointer file.

## 📁 Repository Structure

```
.
├── sql/
│   ├── 01_database_schema_and_data.sql   # Database, tables, keys, data load
│   └── 02_business_queries.sql           # Business questions + window functions
├── powerbi/
│   └── Retail_Sales_Dashboard.pbix       # Power BI report
├── docs/
│   └── Project_Brief.pdf                 # Project requirements
├── screenshots/                          # Dashboard page previews
├── demo/
│   └── Project_Walkthrough.mp4           # Video walkthrough
├── .gitattributes                        # Git LFS rules
└── README.md
```

## 👤 Author

**Yehia Mahmoud**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yehia-mahmoud-hamed-saeed-b3a46526a/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Yehiama7moud)

---

<p align="center">If you found this project useful, consider giving it a ⭐</p>
