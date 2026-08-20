````markdown
# Oscar Analytics — Electronics Sales Analytics Dashboard

## Project Overview

This project demonstrates an end-to-end **Excel sales analytics workflow** built for an electronics sales dataset.

The project transforms sales data into a structured analytical solution using data cleaning, standardization, PivotTables, KPI cards, charts, slicers, and business recommendations.

**Business flow:**

`Raw Sales Data → Clean Data → PivotTables → KPI Cards & Charts → Interactive Dashboard → Business Recommendations`

---

## Project Preview

### Interactive Dashboard

![Oscar Analytics Electronics Sales Dashboard](screenshots/dashboard.png)

### KPI Cards

![Oscar Analytics KPI Cards](screenshots/KPI.png)

### Workbook Cover

![Oscar Analytics Workbook Cover](screenshots/cover.png)

---

## Business Objective

Management needs a clear view of electronics sales performance to understand revenue, units sold, pricing, product performance, brand performance, regional performance, and sales trends.

This project converts the underlying sales data into an interactive management dashboard that allows users to explore performance through filters and visualizations.

---

## Dashboard Features

### KPI Cards

The dashboard contains five headline KPIs:

- **Total Revenue**
- **Total Units Sold**
- **Average Selling Price**
- **Top Brand**
- **Top Product Category**

The KPI cards are connected to supporting PivotTable calculations using formulas such as `GETPIVOTDATA`.

### Interactive Slicers

The dashboard includes slicers for:

- Product
- Brand
- Region
- Sales Year
- Sales Quarter
- Day of Week

These allow users to dynamically filter the dashboard and investigate specific segments of the business.

### Charts

The dashboard includes:

- Revenue by Product Category
- Top 5 Brands by Revenue
- Revenue by Region
- Monthly Revenue Trend
- Revenue by RAM

---

## Data Preparation

The `Clean_Data` layer standardizes and prepares the dataset for analysis.

Key fields include:

- Product
- Brand
- Product Code
- Product Specification
- Price
- Inward Date
- Dispatch Date
- Quantity Sold
- Customer Name
- Customer Location
- Region
- Core Specification
- Processor Specification
- RAM
- ROM
- SSD

Additional analytical date fields support filtering by:

- Sales Year
- Sales Quarter
- Month
- Day of Week

Data quality checks were also incorporated to validate areas such as:

- Missing values
- Duplicate records
- Product consistency
- Region consistency
- Brand consistency
- Price validation
- Quantity validation

---

## Workbook Structure

| Sheet | Purpose |
|---|---|
| `Start_Here` | Project overview and navigation |
| `Data_Dictionary` | Definitions and data types for the dataset |
| `Clean_Data` | Cleaned and standardized analytical dataset |
| `Pivot_Tables` | Supporting calculations for KPIs and charts |
| `Sales_Dashboard` | Final interactive management dashboard |
| `Executive Summary` | Key findings and business recommendations |

---

## Business Questions

The dashboard is designed to answer questions such as:

- How much revenue has been generated?
- How many units have been sold?
- What is the average selling price?
- Which brand generates the most revenue?
- Which product category performs best?
- Which regions contribute the most revenue?
- How does revenue change throughout the year?
- Which RAM configurations generate the most revenue?
- How does performance change across different years?
- How does performance change across quarters?
- Which products and brands should receive greater management attention?

---

## Business Recommendations

### 1. Focus on High-Performing Brands

Prioritize inventory planning, promotions, and supplier relationships around brands that consistently generate strong revenue.

### 2. Monitor Regional Performance

Compare regional performance regularly and investigate the factors driving differences between high-performing and lower-performing regions.

### 3. Optimize Product Mix

Use product-category and specification analysis to identify products that contribute strongly to revenue and prioritize them in inventory and promotional decisions.

### 4. Monitor Monthly Trends

Use the monthly revenue trend to identify strong and weak periods and improve inventory planning, promotions, and sales forecasting.

### 5. Use Interactive Filtering

Combine slicers such as **Year + Quarter + Region + Brand** to investigate specific business segments instead of relying only on overall totals.

---

## Tools & Techniques

- Microsoft Excel
- WPS Spreadsheets
- PivotTables
- PivotCharts
- `GETPIVOTDATA`
- Excel formulas
- Slicers
- Data cleaning
- Data validation
- Data standardization
- Dashboard design
- Business analysis
- Data storytelling
- GitHub

---

## Project Structure

```text
oscar-analytics-electronics-dashboard/
│
├── README.md
│
├── workbook/
│   └── Oscar_Analytics_Electronics_Sales.xlsx
│
├── screenshots/
│   ├── cover.png
│   ├── dashboard.png
│   └── KPI.png
│
└── documentation/
    └── data_dictionary.xlsx
````

---

## Data Analytics Workflow

The project follows a structured analytics workflow:

### 1. Data Preparation

Raw sales information is reviewed, cleaned, standardized, and validated.

### 2. Analytical Layer

The cleaned dataset provides the foundation for PivotTables and supporting calculations.

### 3. KPI Development

Business KPIs are connected to the analytical layer using PivotTable references and `GETPIVOTDATA`.

### 4. Visualization

Charts transform the underlying data into visual insights covering products, brands, regions, RAM specifications, and monthly trends.

### 5. Interactivity

Slicers allow users to dynamically explore the dashboard by product, brand, region, year, quarter, and day of week.

### 6. Business Interpretation

The final analysis translates the dashboard results into practical business observations and recommendations.

---

## Key Skills Demonstrated

This project demonstrates practical experience in:

* Data cleaning
* Data validation
* Data standardization
* Excel analytics
* PivotTables
* PivotCharts
* KPI development
* Interactive dashboard design
* Slicer-based analysis
* Data visualization
* Business interpretation
* Executive reporting
* Data storytelling

---

## Repository Contents

This repository contains the supporting materials for the complete analytics project, including:

* Cleaned sales data
* Data dictionary
* PivotTable analysis
* Interactive dashboard
* Executive summary
* Business recommendations
* Dashboard screenshots
* Project documentation

---

## About Oscar Analytics

**Oscar Analytics**

*Turning Data Into Smarter Decisions.*

This project represents a practical approach to transforming business data into actionable insights using accessible analytics tools and business-focused reporting.

```
```
