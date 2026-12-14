# 🛒 Retail Sales Analytics: MySQL + Power BI

<p align="center">
  An end-to-end data analysis project: from raw retail data and a <b>MySQL</b> database<br>
  to business queries and an interactive <b>Power BI</b> dashboard with actionable insights.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/ODBC-Connection-blue?style=for-the-badge" alt="ODBC">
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

1. **Data understanding:** reviewed the source files, identified facts and dimensions, and planned the data model.
2. **Database design (MySQL):** created the `RetailAnalytics` database with properly typed columns, primary keys, and foreign keys, and loaded the data.
3. **SQL analysis:** answered business questions using MySQL queries, joins, aggregations, filters, and window functions.
4. **Power BI connectivity:** connected Power BI to the MySQL database using an **ODBC driver**.
5. **Power BI modeling:** loaded fact and dimension tables and managed relationships.
6. **DAX measures and KPIs:** created measures for revenue, profit, margin, transactions, AOV, return rate, and year-over-year growth.
7. **Dashboard and storytelling:** designed a multi-page report with interactive slicers (Date, Country, Store Type).

## 🗂️ Dashboard Pages

| # | Page | What it shows |
|---|---|---|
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

- **MySQL:** database design, table creation, primary and foreign keys, data management, joins, aggregations, and window functions.
- **MySQL ODBC Driver:** database connectivity between MySQL and Power BI.
- **Power BI Desktop:** data modeling, visualizations, and interactive dashboard development.
- **DAX:** KPI measures, including YoY growth, return rate, AOV, and more.

## 🎬 Project Walkthrough

A full video walkthrough is available in [`demo/Project_Walkthrough.mp4`](demo/Project_Walkthrough.mp4).

<!-- Tip: upload the video to YouTube and replace the line above with:
[![Watch the demo](screenshots/01-executive-overview.png)](https://youtu.be/YOUR_VIDEO_ID)
-->

## 🚀 Getting Started

**Requirements:**

- MySQL Server
- MySQL Workbench (optional, for database management)
- Power BI Desktop (Windows)
- MySQL ODBC Driver
- Git LFS

**Setup:**

```bash
git lfs install
git clone https://github.com/Yehiama7moud/<repo-name>.git
```

1. Install and configure MySQL Server.
2. Install the MySQL ODBC Driver.
3. Run `sql/01_database_schema_and_data.sql` in MySQL Workbench to create the `RetailAnalytics` database and load the data.
4. Run the queries in `sql/02_business_queries.sql` to reproduce the business analysis.
5. Configure an ODBC connection to your MySQL database.
6. Open `powerbi/Retail_Sales_Dashboard.pbix` in Power BI Desktop.
7. If needed, update the ODBC data source settings to point to your local MySQL instance.

> ℹ️ The `.mp4` file is stored with **Git LFS**. If you download the ZIP from GitHub instead of cloning, it may be provided as a small pointer file.

## 📁 Repository Structure

```text
.
├── sql/
│   ├── 01_database_schema_and_data.sql
│   └── 02_business_queries.sql
├── powerbi/
│   └── Retail_Sales_Dashboard.pbix
├── docs/
│   └── Project_Brief.pdf
├── screenshots/
├── demo/
│   └── Project_Walkthrough.mp4
├── .gitattributes
└── README.md
```

## 👤 Author

**Yehia Mahmoud**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yehia-mahmoud-hamed-saeed-b3a46526a/)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github)](https://github.com/Yehiama7moud)

---

<p align="center">If you found this project useful, consider giving it a ⭐</p>
