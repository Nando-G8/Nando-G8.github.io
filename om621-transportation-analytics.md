---
layout: default
title: Transportation Cost Estimation and Forecasting
---

# Transportation Cost Estimation and Forecasting

**OM 621 Advanced Visual Analytics** · Fernando Green


## Executive Summary

**The problem.** A company's divisions ship goods to customers and between their own facilities, mostly through third-party carriers by truck, ocean container, air and parcel. Invoices for these shipments often arrive **weeks to months after the goods ship**. That delay makes it hard for the director of supply chain to budget for transportation costs and to assign costs to the right division.

**How I approached it, across three assignments:**

| | Assignment | Tool | What it delivered |
|---|---|---|---|
| 1 | **The story** | Storytelling with data | Defined the audience, the 3-minute story, and a storyboard for solving the problem |
| 2 | **The analysis** | Python (pandas, plotnine) | Explored 208,799 shipment invoices and built refined "before and after" visuals |
| 3 | **The tool** | Power BI | Built an interactive dashboard with cost breakdowns, delay analysis and a 12-month cost forecast |

**The story** (Assignment 1) set the plan: invoice delays cause inaccurate budgets, so use historical shipment data to **project costs before the invoice arrives**, and check the projections against actual invoices.

**The analysis** (Assignment 2) tested that plan on real invoice data and found what drives the delay:
- Invoice delays range from **1 to 120 days** (median 12).
- **Transportation mode is the best predictor of invoice timing.** Parcels are invoiced the next day, while less-than-container ocean shipments can take up to 120 days.
- Delay is the **same in every region**, but the non-US sites (Guangzhou, Chon Buri, Rotterdam) have more invoices arriving after 5 weeks.
- Monthly costs show **both seasonality and trend**: they climb every January through November, drop in December, and grow each year.

**The tool** (Assignment 3) puts those findings in front of the director: total cost and average delay by site, delay variability by mode, and a **12-month forecast** of monthly transportation cost, filterable by site, division and mode.

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/pbi/dashboard_forecasting_by_mode.png" alt="Power BI forecast page: monthly transportation cost from 2022 to 2024 with a dashed 12-month forecast for 2025" width="800">

*Power BI dashboard, Forecasting by Mode page: solid line = actual monthly cost (2022–2024), dashed line = 12-month forecast with 95% confidence band.*

---

## Data

| File | Contents |
|---|---|
| `tr_data_22_24.csv` | 208,799 shipment invoices, January 2022 to December 2024: site, mode, division, region, destination, shipping date, invoice date, invoice amount (USD) |
| `site_data.csv` | Manufacturing site details: city, country, shipping options, preferred parcel carriers, measurement units, currency |
| `division_data.csv` | Division codes and division names |

All datasets were provided as course materials.

---

## Assignment 1: The 3-Minute Story and Storyboard

Before touching the data, I defined **who** needs to act, **what** they need to know, and **how** to tell them.

- **Who:** the director of supply chain and the leaders of the divisions that initiate internal (intra-company) and external (customer-order) transportation tasks.
- **What they need to know:** total transportation costs, which shipments are causing problems, which transportation methods have delay issues, and which divisions are affected.
- **How:** a live presentation to guide the audience through the issues and solution, supported by a detailed document with exact dates, costs and problem shipments.

### The 3-Minute Story

> You are having budgeting issues because there are significant delays in when you receive an invoice for shipments. The shipment invoices can come from intra-company or customer-order transportation. We need to figure out shipping expenses for each division and document the details such as costs, shipment origin and destination, total mileage, method of transportation, late shipments, and budget projections compared to actual expenses. If these key data points are not tracked and documented, it will be difficult to create budget projections and plan effectively. Inaccurate projections will have detrimental effects on your organization. You may discover that expenses are significantly higher or lower than expected. One proposed solution is to use any historical data you have to project costs based on confirmed previous expenses. You may have had a previous truck shipment from Carlsbad, CA to Houston, Texas, and that may have cost $10,000 plus static shipment fees. You have an upcoming shipment from Carlsbad, CA to El Paso, TX. Using cost per mile, you can estimate what the invoice cost will be. You can apply this method to any shipments by air or sea. This will be very helpful in creating accurate budget projections.

### Storyboard

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/plots/storyboard.jpg" alt="Five handwritten storyboard cards describing the problem and solution" width="700">

1. **The issue:** invoice delays for shipments are causing inaccurate budgets for transportation costs.
2. Gather any applicable historical data showing costs, mileage, shipping origin and end point, and method of transportation.
3. Create a database using the historical data to project recently shipped transportation costs instead of waiting for the invoice.
4. Compare projected transportation costs with the actual invoice, and determine whether the projections are close enough to continue with this model.
5. If the projected transportation costs are within 90% of actual invoice costs, the method is accurate enough to continue using.

**Measure of success:** the organization budgets within 90% of actual costs, without significantly higher or lower costs than planned.

**How the storyboard carried forward:** Assignment 2 tested the storyboard's idea on real historical invoice data, and Assignment 3 built the projection tool it calls for, as a 12-month forecast in Power BI.

---

## Assignment 2: Python Visual Analysis

Using pandas and plotnine, I explored the invoice data and refined each visual from a default "before" chart to a focused "after" chart, applying course design principles: decluttering, preattentive highlighting, small multiples and takeaway titles. Notebook: [View the notebook](https://github.com/Nando-G8/OM621-Assignments/blob/main/notebooks/assignment_2.ipynb)

**Key findings:**
- **Volume by site:** US77 (Louisville) placed the most transportation tasks (113,989), and it leads in every region.
- **Mode usage:** less-than-truckload (41,413 tasks) narrowly leads full truckload (41,175).
- **Delay feature:** created by converting both date columns to datetime and subtracting shipping date from invoice date.
- **Delay by region:** nearly identical in AMER, APAC and EMEA (median 12 days, 75% of invoices within 27 days), so region does not need to factor into delay estimates.
- **Delay by site:** CH22, NL6F and TH2E have more invoices arriving after 5 weeks than the two US sites.
- **Delay and cost:** shipments with longer invoice delays tend to cost more.
- **Delay by mode:** each mode has a predictable delay range, from 1 day for parcels to 120 days for less-than-container loads.
- **Time series:** costs climb every January through November and drop in December. In 2024, monthly cost rose from about $59M in January to $123M in November before falling to $68M in December. Less-than-container load drives most of the growth.

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/plots/mode_delay.png" alt="Histograms of invoice delay for each transportation mode" width="700">

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/plots/monthly_mode.png" alt="Monthly invoice totals by transportation mode, 2022 to 2024" width="700">

All final visuals are in the [plots folder](https://github.com/Nando-G8/OM621-Assignments/tree/main/plots).

---

## Assignment 3: Power BI Dashboard

An interactive dashboard built through the full ETL process (Power Query), a star-schema data model (shipments fact table joined to site and division tables), a DAX `Delay` column, and four report pages. Files: [pbi folder](https://github.com/Nando-G8/OM621-Assignments/tree/main/pbi)

### Overview
Total transportation cost and average delay by site city, with invoice amount by mode and region. Louisville has the highest cost (about $1.24B over three years); Chon Buri, Guangzhou and Rotterdam average about 27 days of delay versus about 19 for the US sites.

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/pbi/dashboard_overview.png" alt="Power BI overview page" width="800">

### Delay Analysis
Average delay by mode with ±1 standard deviation error bars, plus delay histograms for each mode. The slowest modes, the container shipments, are also the least predictable.

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/pbi/dashboard_delay_analysis.png" alt="Power BI delay analysis page" width="800">

### Forecasting by Mode
Monthly cost history with a 12-month forecast using 12-month seasonality, filterable by site city, division and mode (shown in the Executive Summary above).

### Data, Terms, and Definitions
Project overview, data sources, glossary and contact information, reachable from an information button on every page.

<img src="https://raw.githubusercontent.com/Nando-G8/OM621-Assignments/main/pbi/dashboard_data_terms_definitions.png" alt="Power BI data, terms and definitions page" width="800">

---

## Skills Demonstrated

- **Data storytelling:** defining the audience, a 3-minute story and a storyboard before analysis
- **Data cleaning and feature engineering:** handling missing values and creating an invoice delay feature in Python
- **Data visualization:** refining default charts into focused visuals with plotnine (decluttering, highlighting, small multiples)
- **Business intelligence:** Power BI ETL with Power Query, star-schema data modeling, DAX, interactive slicers and forecasting
- **Tools:** Python (pandas, NumPy, plotnine), Jupyter Notebook, Microsoft Power BI

## Contact

Fernando Green · green268@csusm.edu

[View the GitHub repository](https://github.com/Nando-G8/OM621-Assignments) · [← Back to Home](./)
