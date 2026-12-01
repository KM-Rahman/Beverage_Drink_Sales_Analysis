# Beverage Drink Sales Analysis

A Power BI dashboard project analyzing beverage sales performance across brands, regions, states, retailers, revenue, units sold, profitability, and trends.

## Project Overview

This project presents a two-page Power BI report built to explore beverage sales performance. The report combines revenue and profitability indicators with sales-volume, retailer, geographic, brand, and time-based analysis.

The report pages are:

- **Beverage Revenue Analysis** — revenue by brand and date, regional performance, revenue trend, and a four-month forecast.
- **Beverage Sales Performance** — retailer-level unit sales, state-wise retailer impact, and monthly sales performance.

## Dashboard Preview

### Page 1 — Beverage Revenue Analysis

![Beverage Revenue Analysis](screenshots/beverage-revenue-analysis.png)

### Page 2 — Beverage Sales Performance

![Beverage Sales Performance](screenshots/beverage-sales-performance.png)

## Project Objectives

- Analyze revenue and units sold across beverage brands.
- Compare revenue performance across regions.
- Explore retailer and state-level sales performance.
- Review monthly sales patterns.
- Examine revenue trends and forecast the following four months.
- Monitor profitability indicators, including estimated costs, net profit, and profit margin.

## Dashboard Features

### Beverage Revenue Analysis

- Revenue KPI
- Total Units Sold KPI
- Average Price per Unit KPI
- Profit Margin KPI
- Revenue by Beverage Brand
- Revenue by Date and Beverage Brand
- Revenue by Region
- Revenue Trend and Forecast of the Next Four Months

### Beverage Sales Performance

- State-wise retailer impact on units sold
- Units sold by retailer
- Monthly revenue

## Data Model and Fields

The report uses beverage sales data with fields and measures including:

- Beverage Brand
- Date
- Estimated Costs
- Month
- Month Name
- Net Profit
- Price per Unit
- Profit Margin
- Region
- Retailer
- Retailer ID
- Revenue
- State
- Units Sold

The report also uses a second data table for sales-performance analysis, with fields such as Beverage Brand, Date, Month, Price per Unit, Region, Retailer, Retailer ID, State, and Units Sold.

## DAX Measures

### Estimated Costs

```DAX
Estimated Costs = SUM('Data'[Revenue]) * 0.7
```

### Net Profit

```DAX
Net Profit = SUMX('Data','Data'[Revenue] - [Estimated Costs])
```

### Profit Margin

```DAX
Profit Margin = DIVIDE([Net Profit], SUM('Data'[Revenue]))
```

## Tools Used

- Microsoft Power BI
- DAX
- Data visualization
- Sales analysis
- Forecasting

## Repository Structure

```text
Beverage_Drink_Sales_Analysis/
├── dashboard/
│   └── Beverage Drink Sales Dashboard.pbix
├── documentation/
│   └── Beverage_Drink_Sales_Analysis_Case_Study.pdf
├── screenshots/
│   ├── beverage-revenue-analysis.png
│   ├── beverage-sales-performance.png
│   ├── beverage-data-fields-1.png
│   ├── beverage-data-fields-2.png
│   └── beverage-source-data.png
└── README.md
```

## Repository Contents

- **Dashboard:** Power BI report file.
- **Documentation:** PDF case study documenting the dashboard and analysis.
- **Screenshots:** Dashboard pages, data fields, and source-data preview.

## Case Study

The detailed case study is available in the `documentation` folder:

[**Beverage Drink Sales Analysis Case Study (PDF)**](documentation/Beverage_Drink_Sales_Analysis_Case_Study.pdf)

## Interpretation and Authenticity Note

This repository documents the report based on the dashboard, screenshots, fields, and DAX measures supplied for the project. Interpretations and forecast descriptions are limited to the visible report elements and provided information.

---

**Author:** Kazi Mahfujur Rahman
