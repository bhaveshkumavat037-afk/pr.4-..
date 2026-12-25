# pr.5-..# Asian Paints Executive Analytics Dashboard (PR. 5)

## Project Overview
This project is a 5-page interactive *Microsoft Power BI* business intelligence dashboard built for *Asian Paints*. It provides end-to-end visibility into sales performance, profitability, regional growth, product analytics, dealer efficiency, and future revenue forecasting across India.

---

## Folder Structure
text
PR5_Asian_Paints_Dashboard/
│
├── 01_Datasets/                    # 11 raw CSV data files
├── 02_Assets/                      # Asian Paints logo and UI graphics
├── 03_Reference_Images/            # Reference dashboard layouts
├── 04_Dashboard_Screenshots/       # Final exported dashboard screenshots
├── Asian_Paints_Dashboard.pbix     # Main Power BI report file
└── README.md                       # Project documentation


---

## Datasets Used (11 CSV Files)
* *Fact Tables (4):*
  * FactSales.csv — Transaction-level sales, discount, cost, and profit data
  * FactDealerVisits.csv — Sales representative visits and revenue generated
  * FactInventory.csv — Opening and closing stock levels across products and regions
  * FactTargets.csv — Revenue and profit targets by date, region, and product
* *Dimension Tables (5):*
  * DimDate.csv — Calendar hierarchy (Date, Year, Quarter, Month, MonthName)
  * DimProduct.csv — Product catalog (Category, SubCategory, ProductName)
  * DimRegion.csv — Geographic hierarchy (Region, Zone, State, City)
  * DimDealer.csv — Dealer master (DealerName, DealerType, City, State)
  * DimCustomer.csv — Customer details and segmentation
* *Supporting Tables (2):*
  * MarketingCampaigns.csv — Campaign budgets and actual spends
  * ProductCostMaster.csv — Manufacturing, packaging, and transportation costs

---

## Data Preparation & Modeling
* *Power Query Cleaning:* Standardized data types across all tables (DateKey and *ID keys matched consistently, numerical metrics set to Decimal/Whole Number), trimmed text fields, and validated column quality (0% errors, 0% blanks).
* *Star Schema Data Model:* Built 1-to-Many (1:*) single-direction relationships connecting dimension tables (DimDate, DimProduct, DimRegion, DimDealer, DimCustomer) to fact tables (FactSales, FactTargets, FactInventory, FactDealerVisits).
* *Date Sorting:* Configured DimDate[MonthName] to sort chronologically by DimDate[Month].

---

## Key DAX Measures (_Measures Table)
* *Core Financials:* Total Revenue, Revenue (Cr), Total Profit, Profit (Cr), Profit Margin %, Total Orders, Total Cost, Avg Order Value
* *Targets & Variance:* Total Target, Target (Cr), Target Achievement %, Profit Achievement %, Revenue Variance
* *Time Intelligence:* PY Revenue, PY Profit, Revenue YoY Growth %, Profit YoY Growth %, YTD Revenue, PY YTD Revenue, YTD Profit
* *Product & Dealer Metrics:* Total Products, Avg Inventory Turnover, Total Dealers, Avg Revenue per Dealer, Total Visits, Orders Booked (Visits)

---

## Dashboard Pages (5 Interactive Views)
1. *Executive Overview:* Top KPI cards (Revenue, Profit, Margin %, Orders, Target Achievement %), monthly revenue trend, revenue vs target combo chart, category treemap, state-level filled map, and executive scorecard.
2. *Regional Performance:* Performance breakdown across Region, Zone, State, and City with a filled map, region & top 10 state rankings, revenue vs target by region, and a conditional-formatted profit margin % heatmap.
3. *Product Analytics:* Top 10 products by revenue and profit, category contribution donut chart, inventory turnover by category, top products summary table, and revenue vs profit scatter analysis.
4. *Dealer Performance:* Total dealers, average revenue per dealer, total visits, top 10 dealers by revenue, revenue by dealer type, monthly dealer visits trend, dealer distribution donut chart, and dealer location map.
5. *Trends & Executive Summary:* YTD performance KPIs, monthly revenue & profit comparison (Current vs Previous Year), executive scorecard, cumulative YTD revenue chart, 6-month revenue forecast, and YoY growth trend analysis.

---

## Features & UX
* *Unified Navigation:* Left dark-navy sidebar featuring a dynamic Power BI *Page Navigator* across all 5 pages.
* *Interactive Filtering:* Page-specific dropdown slicers (Category, Dealer Type, Region, Zone, State, City) and header date-range filters.
* *Visual Consistency:* Standardized 1280 × 720 custom canvas, clean card layouts with rounded corners, and a cohesive Asian Paints corporate color theme.

---

## Screenshots
* 04_Dashboard_Screenshots/01_Executive_Overview.png
* 04_Dashboard_Screenshots/02_Regional_Performance.png
* 04_Dashboard_Screenshots/03_Product_Analytics.png
* 04_Dashboard_Screenshots/04_Dealer_Performance.png
* 04_Dashboard_Screenshots/05_Trends_Executive_Summary.png

---

## Tools & Technologies
* *Microsoft Power BI Desktop*
* *Power Query Editor*
* *DAX (Data Analysis Expressions)*
