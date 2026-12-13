# Power BI Analytics Project

<div align="center">
<table>
  <tr>
    <td>
      <img src="docs/report-page-1.png" alt="Power BI report, Page 1: KPI cards, monthly sales and orders, and each month's share of its year's sales" width="600">
    </td>
  </tr>
</table>
<em>Two-page Power BI report answering five business questions on sales, products, and customers</em>
</div>

### Table of Contents

&emsp; 📌 [Overview](#-overview) \
&emsp; 🛠️ [Skills Demonstrated](#️-skills-demonstrated) \
&emsp; 🎯 [Project Brief](#-project-brief) \
&emsp; 📊 [Report Pages](#-report-pages) \
&emsp; 📈 [Business Q&A and Recommendations](#-business-qa-and-recommendations) \
&emsp; 🏗️ [Data Pipeline Context](#️-data-pipeline-context) \
&emsp; 📐 [Semantic Model](#-semantic-model) \
&emsp; 🧮 [DAX Measures](#-dax-measures) \
&emsp; 🛡️ [Data Quality & Validation](#️-data-quality--validation) \
&emsp; ⚙️ [Repository & Setup Guide](#️-repository--setup-guide) \
&emsp; ✨ [Credits](#-credits) \
&emsp; 📜 [Licenses](#-licenses) \
&emsp; 👩🏻‍💻 [About Me](#about-me)

💡 **Tip:** On the GitHub repository page, you can use the **Outline** button (☰) at the top right of this README to jump to any section.

## 📌 Overview

This is a **two-page Power BI report** built on the Gold layer of my **[SQL Data Warehouse Project](https://github.com/czarks-dataworks/sql-data-warehouse-project "Go to GitHub repository")** (DWP), with customer segments from the customer report view created in my **[SQL Data Analytics Project](https://github.com/czarks-dataworks/sql-data-analytics-project "Go to GitHub repository")** (DAP). It answers five business questions drawn from the DAP's open findings, testing and extending them interactively.

The report covers the three full years of sales data (2011 to 2013), and its totals reconcile with the DAP's SQL results.

<div align="center">

| Dataset at a Glance | Full dataset | In this report |
| :--- | ---: | ---: |
| **📅 Period covered** | Dec 2010 to Jan 2014 | Jan 2011 to Dec 2013 |
| **👥 Customers** | 18,484 | 17,977 |
| **📦 Products** | 295 (130 with sales) | 295 (130 with sales) |
| **💰 Total sales** | 29,356,250 | 29,267,189 |

</div>

The report excludes December 2010 and January 2014 because they are partial months. See [Data Quality & Validation](#️-data-quality--validation) for why the customer count differs.

This is the third project in a series: the **DWP** builds the warehouse, the **DAP** analyzes it in SQL, and this project turns selected findings into an interactive report (see [Data Pipeline Context](#️-data-pipeline-context)). Unlike the first two, this project is not guided: the business questions, model, measures, and design are my own (see [Credits](#-credits)).

## 🛠️ Skills Demonstrated

Power BI Desktop · Power Query (M) · Star schema modeling · Date table · DAX (CALCULATE, filter context, time intelligence) · Slicer sync & visual interactions · Conditional formatting · Reconciliation against SQL results · Sales performance analysis · Business question framing · Data-driven recommendations

> 💡 **DAX (Data Analysis Expressions)** is the formula language of Power BI. It looks like Excel formulas but works on whole tables and columns instead of individual cells.

## 🎯 Project Brief

**Objective**

- **Report:** Build a Power BI report that tests and extends the DAP's key business findings, with each visual answering one specific business question.
- **Analysis:** Use the answers to update the DAP's recommendations, including what the available data can and cannot support.

**Specifications**

- **Data source:** The Gold layer of the DWP (`gold.fact_sales`, `gold.dim_customers`, `gold.dim_products`), plus the DAP's `gold.report_customers` view for customer segments. The Gold layer is already clean, so Power Query only reapplies the DAP's rules (the NULL order date fill and customer segments) and adds report helpers.
- **Scope:** 2011 to 2013, the only full years in the data.
- **Consistency:** Definitions (such as the NULL order date fill and customer segments) and totals must match the DAP.
- **Measures:** Only those a visual needs. No DAX is written for its own sake.

> 💡 A **measure** in Power BI is a saved DAX calculation, such as total sales or average order value. Its result changes with what you're looking at: the same measure shows one year's sales on a card filtered to 2013 and one country's sales in a table row. It works like a value field in an Excel pivot table that recalculates for each row and filter.

**Outputs**

- **Semantic model:** A star schema with a generated date table, relationships, hidden technical columns, and sort orders
- **DAX measures:** 10 measures, including time intelligence and percentage-of-total calculations
- **Report:** Two pages answering five business questions (BQ1 to BQ5), with country and year slicers
- **Documentation:** This README and a [full analysis document](docs/business-q-a-recommendations.md) with answers, recommendations, and reconciliation with the DAP.

> 💡 **Semantic model** is the layer between the database and the report. It holds the tables, how they relate, and the measures, so every chart uses the same definitions. Think of it as the report's dictionary and rulebook: it decides what "sales" or "customer" means before any chart is drawn.

## 📊 Report Pages

Each visual is titled with the business question (BQ) it answers, and its subtitle gives the short answer.

[![Report Page 1: country slicer, year slicer, five KPI cards with year-over-year sales change, a line chart of monthly sales and orders (BQ1), and a line chart of each month's share of its year's sales (BQ2)](docs/report-page-1.png)](docs/report-page-1.png "View image file in this repository")
Page 1 · Answers BQ1 to BQ2

[![Report Page 2: country slicer, a column chart of category share by year (BQ3), a table and matrix comparing customer segments (BQ4), and a heatmap of bike model line shares by year (BQ5)](docs/report-page-2.png)](docs/report-page-2.png "View image file in this repository")
Page 2 · Answers BQ3 to BQ5

**How to read and use the report**

- **Answers in subtitles:** Apply to all countries combined, as stated in the note at the top of each page. With one country selected, the figures can differ from the answer. For example, in 2012, total company sales decreased while sales rose in France, Germany, and the United Kingdom.
- **Country slicer:** Synced across both pages. Select one or more countries, or "Deselect all" to show every country. "n/a" holds the 335 customers with no recorded country.
- **Year slicer (Page 1 only):** Controls the **KPI cards only**. The two line charts always show 2011 to 2013, so the selected year can be compared with the others.
- **Sales YoY %:** Shown under Total Sales. It is blank for 2011, because 2010 has only three days of sales.
- **No Year slicer on Page 2:** A customer's segment is their status at the end of the data (January 2014), not at the time of each purchase. Filtering segments by year would show 2011 buyers with labels they earned later, so Page 2 shows 2011 to 2013 as a whole. BQ3 and BQ5 already show years as columns. A note above the BQ4 visuals states this definition.
- **Percentages:** BQ2, BQ3, and BQ5 show each value as a share of **that year's total sales** (all categories), so shares stay comparable even though 2013 sales were nearly three times those of 2012. In BQ5, this is why the 2013 column adds up to 93.94%, not 100%: the rest is Accessories and Clothing. A note under the BQ5 matrix explains this.

## 📈 Business Q&A and Recommendations

The DAP's [Key Business Findings](https://github.com/czarks-dataworks/sql-data-analytics-project#key-business-findings "Go to section in DAP README") identified patterns but left some questions open, mostly because static SQL results made certain comparisons hard to see. Each business question (BQ) below picks up one of them. The short answers are the subtitles of the Power BI visuals and apply to all countries combined.

| # | Question | Short answer | vs DAP | Page and visual |
|:---|:---|:---|:---|:---|
| **BQ1** | Was 2013's growth broad-based, and what drove the 2012 dip? | Yes, volume-driven; the 2012 dip came from orders with smaller values. | *Confirms* Findings 3 and 5 | Page 1: KPI cards and line chart |
| **BQ2** | Is December strength seasonality, or growth within 2013? | Some of both: June was the peak in 2011; 2013's share includes in-year growth. | *Qualifies* Finding 7 | Page 1: line chart |
| **BQ3** | Is the dependence on Bikes shrinking? | Only in 2013, and modestly: Bikes still 94%. | *Confirms* Finding 1 | Page 2: clustered column chart |
| **BQ4** | How do VIP, Regular and New customers differ in what they buy? | VIPs spend about 8× as much per customer as New. Bikes dominate all segments; New customers diversify most (7% non-Bike). | *Extends* and *qualifies* Finding 6 | Page 2: table and matrix |
| **BQ5** | Which model lines lead each year? | Rotating leaders, smaller share per year. | *Confirms* Findings 3 and 4; *extends* Finding 4 | Page 2: matrix (heatmap) |

**Is the business growing?** Yes, but the growth is recent, driven by volume, and unconfirmed beyond 2013. Sales grew 131% from 2011 to 2013, but average order value fell by about three-quarters, and January 2014 has no Bikes sales, so the data cannot show whether the momentum continued.

**Recommendations in brief:** Grow the smaller categories through New customers, who already buy the most Accessories and Clothing. Keep watching model-line concentration and plan for both December and June peaks, but don't size plans on December 2013, which also reflects growth within that year. Measure growth by sales per customer and order value rather than counts, turn New customers into repeat buyers, and treat 2013 as one strong year rather than a trend. On the data side, don't calculate product margins, because the cost at each sale date can't be determined, and confirm whether January 2014, which has no Bikes sales, is complete. Track customer segments year by year, and add the data these questions need, such as marketing, inventory, pricing, and returns.

**What the data cannot support:** Product profit or margin. The Gold layer keeps only each product's current cost, and the source dates that would match a cost to a sale date are unreliable. See [Data Quality & Validation](#️-data-quality--validation).

📄 **Full analysis:** [Business Questions, Answers, and Recommendations](docs/business-q-a-recommendations.md "Open file in this repository") covers:

- What each BQ follows up in the DAP, and why it was chosen
- Detailed answers with figures
- Ten updated recommendations: six business recommendations revised from the DAP, and four new ones on data and analysis

<p align="right"><a href="#power-bi-analytics-project">↑ Back to top</a></p>

## 🏗️ Data Pipeline Context

This project sits downstream of the DWP and alongside the DAP. It reads the same `DataWarehouse` database: the DWP's Gold layer, plus one reporting view created by the DAP.

[![Pipeline context diagram: CRM and ERP CSV sources flow through the Bronze, Silver, and Gold layers of the SQL Data Warehouse Project; the SQL Data Analytics Project analyzes the Gold layer and adds reporting views; this Power BI report imports the Gold layer and the customer report view](docs/data-pipeline-context.png)](docs/data-pipeline-context.png "View image file in this repository")

| | SQL Data Warehouse Project | SQL Data Analytics Project | Power BI Analytics Project |
|---|---|---|---|
| **Purpose** | Build the data warehouse | Analyze the data warehouse | Test and extend the analysis interactively |
| **Input** | CRM and ERP CSV files | Gold layer (star schema) from the DWP | Gold layer from the DWP, plus `gold.report_customers` from the DAP |
| **Main work** | ELT pipelines, data cleansing, dimensional modeling | EDA, advanced analytics, reporting views | Power Query shaping, semantic modeling, DAX measures, report design |
| **Output** | Gold layer (star schema) | 13 SQL scripts, including those that create 2 reporting views | A 2-page Power BI report answering 5 business questions |
| **Tool** | SQL Server (T-SQL), SSMS | SQL Server (T-SQL), SSMS | Power BI Desktop |

Power BI connects to SQL Server in **Import mode**: it runs the queries once and stores a copy of the results inside the `.pbix` file, which makes the report fast and lets it open without a database connection. Clicking **Refresh** re-runs the queries against SQL Server.

## 📐 Semantic Model

### Data Model

[![Star schema in Power BI Model view: fact_sales in the center, related to dim_customers, dim_products, and dim_date in one-to-many relationships](docs/data-model.png)](docs/data-model.png "View image file in this repository")

The model is a **star schema**, the same design as the DWP's Gold layer: one fact table of sales transactions surrounded by dimension tables that describe them. A date table, `dim_date`, is added in Power Query because the Gold layer has no date table, which time intelligence and consistent date grouping require.

> 💡 **Time intelligence** is a set of DAX functions that compare or add up values across time periods, like the previous year or year-to-date. It shifts dates automatically at any level (year, month or day), which in SQL would need self-joins or window functions.

| Table | Type | Rows | Source |
|:---|:---|---:|:---|
| `fact_sales` | Fact | 60,398 | `gold.fact_sales` |
| `dim_customers` | Dimension | 18,484 | `gold.dim_customers`, with `customer_segment` from `gold.report_customers` |
| `dim_products` | Dimension | 295 | `gold.dim_products` |
| `dim_date` | Dimension | 1,826 | Generated in Power Query (2010-01-01 to 2014-12-31) |
| `_Measures` | Measure table | — | Holds the DAX measures only |

**Relationships.** All three are one-to-many (`1:*`), active, with single-direction filtering, so the dimensions filter the fact table and not the reverse. In SQL terms, each works like a `LEFT JOIN` from `fact_sales` to the dimension that Power BI applies automatically whenever a visual combines their columns.

| From (one) | To (many) |
|:---|:---|
| `dim_customers[customer_key]` | `fact_sales[customer_key]` |
| `dim_products[product_key]` | `fact_sales[product_key]` |
| `dim_date[Date]` | `fact_sales[order_date_filled]` |

**Date table.** `dim_date` is marked as the model's date table, which DAX time intelligence functions such as `SAMEPERIODLASTYEAR` require. Power BI's automatic date/time feature is turned off, so all date grouping goes through `dim_date`. Its columns are `Date`, `Year`, `Month Number`, `Month` (Jan to Dec, sorted by `Month Number`), and `Year Month` (the first day of each month, used for the monthly axis in BQ1).

**Hidden columns.** Hidden columns stay in the model but don't appear in the report's field list, so report users can't drag in the wrong field.

| Table | Hidden columns | Why |
|:---|:---|:---|
| `fact_sales` | `customer_key`, `product_key` | Join keys only |
| `fact_sales` | `order_date`, `order_date_filled`, `shipping_date`, `due_date` | Dates are analyzed through `dim_date`; the raw `order_date` has 19 NULLs |
| `dim_customers` | `customer_key`, `customer_id` | Keys and IDs, not for analysis |
| `dim_products` | `product_key`, `product_id`, `category_id`, `category_order` | Keys, IDs, and a helper sort column |
| `dim_products` | `start_date`, `cost` | Unreliable for time-based analysis (see [Data Quality & Validation](#️-data-quality--validation)) |

### Power Query Steps

Power Query is Power BI's data preparation tool. Each step is recorded in a language called **M** and reapplied on every refresh, much like a saved SQL script.

| Table | Step | What it does | Why |
|:---|:---|:---|:---|
| `fact_sales` | Custom column `order_date_filled` | Uses `shipping_date` minus 7 days where `order_date` is NULL (19 rows) | Applies the DAP's rule, so yearly totals match. Every dated order ships exactly 7 days after it is placed. |
| `dim_customers` | Merge with `report_customers` | Adds `customer_segment` (VIP, Regular, New) by `customer_key` | Reuses the DAP's segment definitions instead of rebuilding them in DAX. `report_customers` is a staging query and is not loaded into the model. |
| `dim_products` | Custom column `bike_model_line` | Takes the text before the first space of a bike's name (e.g., `Mountain-200 Black- 38` becomes `Mountain-200`); blank for other categories | BQ5 compares model lines, which the source does not store. The result has 15 lines, of which 13 have sales. |
| `dim_products` | Custom column `category_order` | Numbers the categories: Clothing 1, Accessories 2, Bikes 3, others 4 | Sorts categories by size in visuals, so the small categories appear next to each other. Built in Power Query because a DAX version used as a sort column created a circular dependency. |
| `dim_date` | Blank query | Generates one row per day from 2010-01-01 to 2014-12-31 | Gives a complete calendar for time intelligence |

<p align="right"><a href="#power-bi-analytics-project">↑ Back to top</a></p>

## 🧮 DAX Measures

All 10 measures used in this project are stored in a dedicated `_Measures` table. These measures run at query time in the context of each visual: a card, a chart point, or a matrix cell. The same `Total Sales` measure returns one year's sales on a card filtered to 2013 and one country's sales in a matrix row.

| Measure | What it calculates | Used in |
|:---|:---|:---|
| **Total Sales** | Sum of sales amounts | BQ1, BQ4 (matrix, as percent of row total); base of most other measures |
| **Total Orders** | Number of distinct orders | BQ1 |
| **Total Customers** | Number of distinct customers with sales | BQ1, BQ4 |
| **Sales per Customer** | Total Sales ÷ Total Customers | BQ1, BQ4 |
| **Avg Order Value** | Total Sales ÷ Total Orders | BQ1, BQ4 |
| **Sales PY** | Total Sales for the same period one year earlier | Helper for Sales YoY % |
| **Sales YoY %** | Change in sales against the previous year | BQ1 (Total Sales card) |
| **% of Year Sales** | Share of that year's total sales, across all products | BQ2, BQ3, BQ5 |
| **% of Total Sales** | Share of total sales across all customer segments | BQ4 |
| **Orders per Customer** | Total Orders ÷ Total Customers | BQ4 |

<details>
<summary><strong>DAX code</strong> - <i>click to expand</i></summary>

```dax
Total Sales = SUM(fact_sales[sales_amount])

Total Orders = DISTINCTCOUNT(fact_sales[order_number])

Total Customers = DISTINCTCOUNT(fact_sales[customer_key])

Sales per Customer = DIVIDE([Total Sales], [Total Customers])

Avg Order Value = DIVIDE([Total Sales], [Total Orders])

Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(dim_date[Date]))

Sales YoY % =
VAR SelectedYear = MAX(dim_date[Year])
RETURN
    IF(
        NOT HASONEVALUE(dim_date[Year]) || SelectedYear <= 2011,
        BLANK(),
        DIVIDE([Total Sales] - [Sales PY], [Sales PY])
    )

% of Year Sales =
DIVIDE(
    [Total Sales],
    CALCULATE(
        [Total Sales],
        ALLEXCEPT(dim_date, dim_date[Year]),
        REMOVEFILTERS(dim_products)
    )
)

% of Total Sales =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], REMOVEFILTERS(dim_customers[customer_segment]))
)

Orders per Customer = DIVIDE([Total Orders], [Total Customers])
```

</details>

\
**How the percentage-of-total measures work.** Each divides sales in the current context by a larger total. In SQL terms, the denominator is like `SUM(sales) OVER (PARTITION BY year)`:

- **% of Year Sales** keeps only the year filter on the date table (dropping month), and removes all product filters. A month's or a model line's sales are therefore divided by its whole year's sales across all categories. The Country slicer still applies, so shares are within the selected countries.
- **% of Total Sales** removes only the segment filter, so each segment's sales are divided by the sales of all segments.

**Why Sales YoY % has a guard or safety check (the IF condition).** Without it, the measure would give misleading results in two cases:

- **2011:** The previous year, 2010, has only three days of sales (29 to 31 December), so the change would be about +16,200%. The report-level filter (2011 to 2013) does not prevent this. When `SAMEPERIODLASTYEAR` shifts the dates back a year, the filter on the marked date table is replaced, so 2010 is reached anyway.
- **More than one year selected:** The comparison would mix several years against several prior years, which has no clear meaning.

In both cases the measure returns a blank instead of a number.

> 💡 A **guard** (or **guard clause**) is a check that runs before a calculation and returns a blank instead of a misleading number when the inputs don't make sense.

## 🛡️ Data Quality & Validation

The Gold layer was cleaned in the DWP, and the DAP added its own handling rules, such as the NULL order date fill and customer segments. This project applies the same rules in Power Query, so validation has two parts: **reconciliation**, confirming that Power BI returns the same numbers as the DAP's SQL results, and the **data issues** found and handled in the report, listed below.

### Reconciliation with the DAP

| Check | Power BI | DAP | Result |
|:---|:---|:---|:---:|
| Sales by year (all years, before the 2011–2013 filter) | 2010: 43,419 · 2011: 7,075,088 · 2012: 5,842,231 · 2013: 16,349,870 · 2014: 45,642 | Same | ✅ |
| Orders and customers by year | 2011: 2,216 / 2,216 · 2012: 3,269 / 3,255 · 2013: 21,289 / 17,429 | Same | ✅ |
| Sales YoY % | 2012: −17.4% · 2013: +179.9% | Same | ✅ |
| Total customers (all years) | 18,484 | 18,484 | ✅ |
| Customer segments (all years) | New 14,631 · Regular 2,198 · VIP 1,655 | Same | ✅ |
| Bikes' share of 2011 sales | 100% | 100% | ✅ |
| December's share of 2013 sales | 11.5% | 11.5% | ✅ |
| Row counts after import | 60,398 / 18,484 / 295 / 18,484 (sales, customers, products, customer report) | Same | ✅ |

The yearly totals match the DAP including the 19 rows with filled order dates.

### Issues Found & Handled

| Issue | Handling |
|:---|:---|
| **19 sales rows have a NULL `order_date`.** | Filled with `shipping_date` minus 7 days in Power Query (`order_date_filled`), the same rule as the DAP. Checked by filtering the 19 rows before and after the fill. |
| **Partial years.** 2010 holds only 29 to 31 December, and 2014 only 1 to 28 January. | A report-level filter limits all pages to 2011 to 2013. `Sales YoY %` is also guarded so it never compares 2011 with 2010 (see [DAX Measures](#-dax-measures)). |
| **Page 2 shows 17,977 customers, not the DAP's 18,484.** | Not an error. The 507 missing customers ordered only in December 2010 or January 2014, outside the report's period. All 507 are in the New segment (14,631 in the DAP vs 14,124 on Page 2), so VIP and Regular counts are unchanged. |
| **Segments are each customer's status at the end of the data**, not at the time of purchase. | Stated in a note above the BQ4 visuals. Page 2 has no Year slicer, so final labels are not applied to individual past years. |
| **Product `start_date` and `cost` are unreliable for time-based analysis.** All 130 sold products have sales before their start date. | Both columns are hidden and not used. See [Data Source Limitations](https://github.com/czarks-dataworks/sql-data-warehouse-project#data-source-limitations "Go to section in DWP README") in the DWP README. |
| **All 134 Components products have no sales.** | They remain in `dim_products` but do not appear in any visual, since every visual is based on sales. |
| **335 customers have no recorded country ("n/a").** | Kept as a separate "n/a" button in the Country slicer, so totals stay complete. |

<p align="right"><a href="#power-bi-analytics-project">↑ Back to top</a></p>

## ⚙️ Repository & Setup Guide

### Repository Structure

```
power-bi-analytics-project/
├── docs/                   # Screenshots, diagrams, and other references
│   ├── business-q-a-recommendations.md
│   ├── report-page-1.png
│   ├── report-page-2.png
│   ├── data-model.png
│   └── data-pipeline-context.png
├── .gitignore
├── LICENSE-DATA            # MIT License (data embedded in the report)
├── LICENSE.md              # CC BY-NC-ND 4.0 (report, documentation, and visuals)
├── README.md
└── sales_report.pbix       # Power BI report
```

You can either simply view the report or build the database on your computer and connect the report to live data.

### Option 1: View the Report Only

**Step-by-Step Setup**

The `.pbix` file contains a copy of the data, so you can open and explore the report without SQL Server:

1. Install **[Power BI Desktop](https://apps.microsoft.com/detail/9ntxr16hnw1t "Go to Microsoft Store")** (Windows only).
2. Download `sales_report.pbix` from this repository and open it.
3. To avoid moving visuals by accident, turn on `Lock objects` in the View ribbon after opening the file.

Clicking **Refresh** without the setup below will produce a connection error, but the data already in the file will not be affected.

### Option 2: Build the Database and Connect the Report

**Prerequisites for Refreshing the Data**

- **Power BI Desktop** (Windows only), from the Microsoft Store as above
- **Database:** [SQL Server 2022 Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads "Go to download page") (or later versions)
- **Client tool:** [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms "Go to download page")

**Step-by-Step Setup**

1. **Clone the repository**
   ```
   git clone https://github.com/czarks-dataworks/power-bi-analytics-project.git
   ```
2. **Get the `DataWarehouse` database.** Restore `DataWarehouse.bak` from the [SQL Data Analytics Project](https://github.com/czarks-dataworks/sql-data-analytics-project#️-repository--setup-guide "Go to setup guide") (step 2 of its step-by-step setup).
3. **Create the customer report view.** Download [`12_report_customers.sql`](https://github.com/czarks-dataworks/sql-data-analytics-project/blob/main/scripts/12_report_customers.sql "View script in DAP repository") from the DAP and run it against `DataWarehouse`. The Power BI report needs `gold.report_customers` for customer segments, and refresh will fail without it.
4. **Open `sales_report.pbix`** in Power BI Desktop.
5. **Point the report to your server.** In the Home ribbon, click `Transform data` → `Data source settings` → select the source → `Change Source...` → replace the server name (`CB-TP-L14\SQLEXPRESS`) with yours, for example `localhost\SQLEXPRESS`. Keep the database as `DataWarehouse` then click `OK`.
6. **Set credentials and encryption.** In the same window (Data source settings), click `Edit Permissions...` → `Edit...` under `Credentials, Type: Windows` → `Use my current credentials` → `Save`.

   > ⚠️ **Local SQL Server Express:** If refresh fails with a certificate or encryption error, untick `Encrypt connections` in `Edit Permissions...`. A local SQL Server Express installation uses a self-signed certificate, which Power BI does not trust by default.

7. **Refresh.** Click `OK` → `Close`, then `Refresh` on the Home ribbon. Check that the Page 1 cards for 2013 show Total Sales of 16.35M.

## ✨ Credits

This independent project builds on my DWP and DAP that are based on the guided [SQL Data Warehouse](https://github.com/DataWithBaraa/sql-data-warehouse-project "Go to GitHub repository") and [SQL Data Analytics Projects](https://github.com/DataWithBaraa/sql-data-analytics-project "Go to GitHub repository"), respectively, by [Data With Baraa](https://www.github.com/DataWithBaraa "Go to GitHub repository"), which provide the dataset and guide the upstream SQL work.

Unlike my two earlier projects, this one is not guided: the business questions, semantic model, Power Query steps, DAX measures, and report design are my own.

Unless otherwise stated, all images and documentation in this project are my own. This README is also written in my own words, especially catering to non-technical readers.

## 📜 Licenses

This repository uses two licenses, CC BY-NC-ND 4.0 and the MIT License, depending on the type of material:

| Material | License | Remarks |
|:---|:---|:---|
| **Power BI report** (`.pbix` file, including its data model, Power Query steps, and DAX measures), **documentation, and visual assets** (this README, code shown in it, diagrams, and screenshots) | **CC BY-NC-ND 4.0** (LICENSE.md) | You may download, clone, and modify the report for your own non-commercial use (for example, by connecting it to your own SQL Server), and share it unmodified for non-commercial purposes with attribution to Czarina Besares ([`czarks-dataworks`](https://github.com/czarks-dataworks)). You may not share modified versions or use the materials commercially. |
| **Sample data** embedded in the `.pbix` file and shown in screenshots | **MIT License** (LICENSE-DATA) | The notice carries the copyright of both Data With Baraa (the original dataset) and myself (my transformations in the [SQL Data Warehouse Project](https://github.com/czarks-dataworks/sql-data-warehouse-project)). |

See [LICENSE.md](LICENSE.md) and [LICENSE-DATA](LICENSE-DATA) for the full terms.

<a id="about-me"></a>
## 👩🏻‍💻 About Me

I am **Czarks**, an analytics professional with over a decade of experience in banking and government, turning messy data into decisions people trust. I am exploring **analytics engineering** and expanding my toolkit to include modern data tools.

- **GitHub:** [@czarks-dataworks](https://github.com/czarks-dataworks)
- **LinkedIn:** [Czarina Besares](https://www.linkedin.com/in/czarinabesares/)

Feel free to connect, or drop a star ⭐ if you found this project helpful.

<p align="right"><a href="#power-bi-analytics-project">↑ Back to top</a></p>
