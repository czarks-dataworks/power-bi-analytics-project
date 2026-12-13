# Business Questions, Answers, and Recommendations

**Power BI Analytics Project** · Czarina Besares ([czarks-dataworks](https://github.com/czarks-dataworks)) · December 2026

This document is the full analysis behind the [Power BI Analytics Project](https://github.com/czarks-dataworks/power-bi-analytics-project "Go to GitHub repository"). The project's README gives a summary.

## About This Analysis

- **Purpose:** Test and extend the findings of the [SQL Data Analytics Project](https://github.com/czarks-dataworks/sql-data-analytics-project "Go to GitHub repository") (DAP) with a two-page Power BI report built on the Gold layer of the [SQL Data Warehouse Project](https://github.com/czarks-dataworks/sql-data-warehouse-project "Go to GitHub repository") (DWP).
- **Period:** 2011 to 2013, the only full years in the data. December 2010 and January 2014 are partial months and are excluded.
- **Countries:** All figures are for all countries combined. Some patterns differ for individual countries. For example, sales rose in 2012 in France, Germany, and the United Kingdom.
- **Customer segments:** As defined in the DAP's customer report (`gold.report_customers`). **VIP:** lifespan of 12+ months and total sales above 5,000. **Regular:** lifespan of 12+ months and total sales of 5,000 or less. **New:** lifespan under 12 months. Segments are each customer's status at the end of the data (January 2014), not at the time of purchase.
- **References:** "Finding" and "Rec" refer to the DAP's [Key Business Findings](https://github.com/czarks-dataworks/sql-data-analytics-project#key-business-findings "Go to section in DAP README") and [Recommendations](https://github.com/czarks-dataworks/sql-data-analytics-project#business--data-analysis-recommendations "Go to section in DAP README").

## Report Pages

![Report Page 1: When: Sales over Time](report-page-1.png)
Page 1: BQ1 and BQ2

![Report Page 2: What and Who: Sources of Sales](report-page-2.png)
Page 2: BQ3 to BQ5

## 1. Business Questions

The DAP's findings identified patterns but left some questions open, mostly because static SQL results made certain comparisons hard to see. Each question below picks up one of them.

| BQ | Question | Follows up (DAP) | What the DAP left open | Page and visual |
|:---|:---|:---|:---|:---|
| **BQ1** | Was 2013's growth broad-based, and what drove the 2012 dip? | Findings 2, 3, 5; Recs 4, 6 | Whether the 2012 dip and the 2013 rebound came from volume (orders, customers) or value (revenue per order), seen month by month | Page 1: KPI cards and line chart |
| **BQ2** | Is December strength seasonality, or growth within 2013? | Finding 7; Rec 3 | The pooled monthly ranking was weighted toward 2013, the largest year. Each month's share of its own year removes that size effect. | Page 1: line chart |
| **BQ3** | Is the dependence on Bikes shrinking? | Finding 1; Rec 1 | Rec 1 asks to track category shares over time. This visual is that tracker. | Page 2: clustered column chart |
| **BQ4** | How do VIP, Regular and New customers differ in what they buy? | Finding 6; Rec 5 | The DAP described individual top spenders and frequent buyers, not how whole segments compare on spend, frequency, and product mix | Page 2: table and matrix |
| **BQ5** | Which model lines lead each year? | Finding 4; Rec 2 (also Finding 3) | The DAP ranked individual products (by color and size). Rolling them up to model lines shows how concentrated leadership is each year. | Page 2: matrix (heatmap) |

## 2. Answers

Figures cover 2011 to 2013 and all countries. Each answer states whether it **confirms**, **extends**, or **qualifies** the DAP finding it follows up. Values marked ≈ are read from a chart.

### BQ1 · Was 2013's growth broad-based, and what drove the 2012 dip?

**vs DAP:** *Confirms* Findings 3 and 5.

- **2012 dip:** Sales fell 17.4% (7.08M to 5.84M) while orders rose from 2,216 to 3,269 and customers from 2,216 to 3,255. Sales per customer fell from about 3,193 to 1,795, and average order value from about 3,193 to 1,787.
- **2013 growth:** Sales rose 179.9% to 16.35M, driven by volume (21,289 orders from 17,429 customers), while average order value fell further to 768. Orders climb more steeply than sales from January 2013, and monthly sales in 2013 are above 2012 in every month.
- **Takeaway:** Growth came from more orders and customers, not from higher order values. This supports Rec 4 (measure growth by sales and revenue per customer, not counts).

### BQ2 · Is December strength seasonality, or growth within 2013?

**vs DAP:** *Qualifies* Finding 7.

- December's share of its year's sales was **9.5% (2011), 10.7% (2012), and 11.5% (2013)**. December is the top month in 2012 and 2013, but not in 2011, when June (≈10.4%) and October (≈10.0%) were higher.
- June is a recurring secondary peak (≈9.5% to 10.4% in every year).
- The 2013 line rises steadily from February (≈4.7%) to December, which is consistent with growth within the year. In 2012, January and February were relatively strong (≈8.5% to 8.7%).
- **Takeaway:** December strength is consistent but not universal, and part of its 2013 size likely reflects growth within the year rather than seasonality alone.

### BQ3 · Is the dependence on Bikes shrinking?

**vs DAP:** *Confirms* Finding 1.

- Bikes made up **100% of sales in 2011, 99.95% in 2012** (when Accessories and Clothing first appeared), and **93.9% in 2013**, when Accessories reached 4.1% and Clothing 2.0%.
- Over 2011 to 2013, Bikes account for **96.6%** of sales.
- **Takeaway:** Dependence on Bikes eased only in 2013, and only modestly.

### BQ4 · How do VIP, Regular and New customers differ in what they buy?

**vs DAP:** *Extends* and *qualifies* Finding 6.

| Segment | Customers | Share of sales | Avg order value | Orders per customer | Sales per customer | Bikes share of segment's sales |
|:---|---:|---:|---:|---:|---:|---:|
| VIP | 1,655 (9%) | 36.7% | 2,552 | 2.54 | 6,493 | 99.0% |
| Regular | 2,198 (12%) | 25.6% | 1,619 | 2.10 | 3,404 | 98.6% |
| New | 14,124 (79%) | 37.7% | 615 | 1.27 | 782 | 92.9% |
| **Total** | **17,977** | **100.0%** | **1,093** | **1.49** | **1,628** | **96.6%** |

- **Product mix:** New customers buy proportionally more Accessories (4.8%) and Clothing (2.3%) than VIP and Regular customers, whose spending is almost all on Bikes.
- **Spend and frequency:** VIPs, about 9% of customers, generate 36.7% of sales. They also order about twice as often as New customers on average (2.54 vs 1.27 orders).
- **Takeaway:** The segments differ in what they buy, not only in how much. New customers are where the smaller categories are gaining ground. The result also qualifies Finding 6: at the segment level, VIPs do order more often than New customers. Finding 6 described individual extremes (high-spending VIPs with few orders, frequent buyers classed as New), which still hold. The gap is partly built into the segment definitions, since VIP and Regular require a lifespan of 12 months or more, which implies at least two orders.

### BQ5 · Which model lines lead each year?

**vs DAP:** *Confirms* Findings 3 and 4, and *extends* Finding 4.

- The leading line changes every year: **Road-150 (78.1%) in 2011**, **Road-250 (46.5%) in 2012**, with Mountain-200 close behind (38.7%), and **Mountain-200 (34.6%) in 2013**, followed by Touring-1000 (18.2%).
- Road-150 and Mountain-100 (18.7% in 2011) have no sales after 2011, which is consistent with Finding 3's explanation of the 2012 dip.
- **The leader's share fell each year (78% to 47% to 35%)** as more lines contributed.
- Over 2011 to 2013, Mountain-200 leads with 27.1% of sales, followed by Road-150 (18.9%) and Road-250 (15.2%).
- **Takeaway:** Leadership rotates (Finding 4), but sales have become less concentrated in a single line each year. That lowers, but does not remove, the risk Rec 2 addresses.

## 3. Business & Data Analysis Recommendations

This section updates the DAP's [Business & Data Analysis Recommendations](https://github.com/czarks-dataworks/sql-data-analytics-project#business--data-analysis-recommendations "Go to section in DAP README") with what the report added. Recommendations 1 to 6 update the DAP's six, in the same order, and each is labeled as retained or revised. Recommendations 7 to 10 are new and cover what the available data can and cannot support.

### Is the business growing?

**Answer:** Yes, but the growth is recent, driven by volume, and unconfirmed beyond 2013.

- **Sales grew 131% from 2011 to 2013** (7.08M to 16.35M), despite a 17.4% fall in 2012.
- **The growth came from more customers and orders, not bigger orders.** From 2011 to 2013, customers grew from 2,216 to 17,429 and orders from 2,216 to 21,289. Over the same period, average order value fell from about 3,193 to 768. *(BQ1)*
- **Momentum built through 2013.** Every month of 2013 beat the same month of 2012, and monthly shares of the year rose from about 4.7% in February to 11.5% in December. *(BQ1, BQ2)*
- **Concentration eased.** Bikes fell from 100% of sales in 2011 to 93.9% in 2013, and the leading model line's share fell from 78% to 35%. *(BQ3, BQ5)*
- **What the data cannot show:**
  - **Whether growth continued:** January 2014 has no Bikes sales at all, so the data ends without showing whether the 2013 momentum carried on ([DAP Observation 7.6](https://github.com/czarks-dataworks/sql-data-analytics-project/blob/main/scripts/07_change_over_time_analysis.sql "View script in DAP repository")).
  - **Whether new customers return:** 79% of customers are New, and they bring in 37.7% of sales. *(BQ4)*
  - **What caused the 2013 jump:** Customers grew more than fivefold from 2012 to 2013, and the warehouse holds no marketing, channel, or pricing data that could explain why.

### Business recommendations

1. **Reduce dependence on Bikes, starting with New customers.** *(Revised)* Use the BQ3 chart as the tracker Rec 1 called for, with 2013 as the baseline: Accessories 4.1% and Clothing 2.0% of sales. New customers already spend proportionally more on these categories than VIP and Regular customers do (Accessories 4.8% and Clothing 2.3% of their sales), so offers at or after a first purchase are a natural place to start. *(Finding 1, Finding 6; BQ3, BQ4)*

2. **Keep watching model-line concentration.** *(Revised)* Leadership still rotates, but each year's leader has held a smaller share (Road-150 78% in 2011, Road-250 47% in 2012, Mountain-200 35% in 2013), so a single line fading is less damaging than it was in 2011. Mountain-200 remains the largest single exposure, at 27.1% of 2011 to 2013 sales. Use the BQ5 heatmap to spot a leading line losing share early, and plan its replacement then. *(Findings 3 and 4; BQ5)*

3. **Plan for December and June, but don't size plans on December 2013.** *(Revised)* December was the strongest month in 2012 and 2013, but not in 2011, and June was a secondary peak in all three years. December 2013's 11.5% share partly reflects growth within 2013, so it overstates the seasonal effect. The DAP's "slow start to the year" also did not hold in 2012, when January and February were relatively strong. *(Finding 7; BQ2)*

4. **Measure growth by sales and revenue per customer, not by counts.** *(Retained, with stronger evidence)* In 2013, orders rose 551% while sales rose 180%, and average order value fell 57% (1,787 to 768). Counts overstate growth, so report Sales per Customer and Avg Order Value alongside them, as Page 1 does. Also decide whether the falling order value is acceptable: if it comes from many small accessory orders, those orders add volume but little revenue. *(Findings 3 and 5; BQ1)*

5. **Grow value by turning New customers into repeat customers.** *(Revised)* VIPs are 9% of customers but bring in 36.7% of sales. New customers are 79% of customers but spend 782 each on average, against 6,493 for VIPs. Reaching Regular or VIP status requires a later purchase about 12 months or more after the first, so the key measure is how many New customers buy again (see Rec 9). As in the DAP, use total sales and tenure, not order frequency alone, to identify high-value individuals. *(Finding 6; BQ4)*

6. **Do not project 2013 growth into 2014.** *(Retained, with a new reason)* Beyond having only three full years of data, the record ends with a January 2014 that has no Bikes sales. Until Rec 8 is resolved, treat 2013 as one strong year, not a trend. *(Finding 2; BQ1)*

### Data and analysis recommendations

7. **Do not calculate product profit or margin from the current data.** The cost that applied on each sale date cannot be determined:

   - `gold.dim_products` keeps only each product's current version, so `cost` is today's cost, not the cost when the product was sold.
   - The source product file holds earlier versions with different costs: 77 products have more than one version, and the cost differs between versions for all 77. Of these, 39 have sales.
   - The version dates that would match a cost to a sale date are unreliable: 200 of 397 source rows end before they start, and all 130 sold products have sales before their recorded start date ([DWP Data Source Limitations](https://github.com/czarks-dataworks/sql-data-warehouse-project#data-source-limitations "Go to section in DWP README")).

   Applying current cost to three years of sales would produce margins that look precise but are wrong. Request a cost history with valid effective dates from the source system, and model it as a slowly changing dimension (SCD Type 2) in the warehouse. Until then, keep the analysis to revenue.

8. **Confirm with the source system owners whether January 2014 is complete.** The month has Accessories and Clothing sales (45,642) but no Bikes sales. It is unclear whether bike sales stopped or the extract is incomplete, and the answer decides whether 2014 can be used at all.

9. **Track customer segments over time, not only at the end of the data.** Segments are each customer's status in January 2014, so the Power BI report cannot show whether New customers later became Regular or VIP. This can be done with the existing data: recalculate each customer's lifespan and total sales from their orders up to the end of each year, and store the segment per year. That would show the repeat purchase and conversion rates Rec 5 depends on, and allow a Year slicer on Page 2.

10. **Add the data the recommendations above need.** The warehouse holds customers, products, and sales only. Several recommendations need data it does not have:
    - **Explain the 2013 customer jump:** marketing campaigns, sales channels, or customer acquisition sources
    - **Act on seasonality (Rec 3):** inventory and stock levels
    - **Explain the falling order value (Rec 4):** list prices, discounts, and promotions
    - **Measure true sales:** returns and cancellations

    For product launch timing in the meantime (Rec 2), use each product's first sale date instead of the unreliable `start_date`.

---

© 2026 Czarina Besares ([czarks-dataworks](https://github.com/czarks-dataworks)). Licensed under CC BY-NC-ND 4.0. Data: sample dataset by Data With Baraa (MIT License).
