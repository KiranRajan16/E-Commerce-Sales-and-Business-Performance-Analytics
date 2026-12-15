# E-Commerce Sales & Business Performance Analytics

## Project Overview

This project focuses on analysing e-commerce transaction data to understand sales performance, product performance, customer purchasing behaviour, geographical revenue distribution, and order cancellations.

Using **Microsoft Power BI**, the project transforms raw retail transaction data into an interactive business intelligence dashboard. The dashboard helps explore key business metrics, identify sales patterns, and understand customer and product performance.

## Business Objectives

- Analyse overall sales and revenue performance.
- Identify top-performing products based on revenue and quantity sold.
- Understand customer purchasing behaviour and repeat customer patterns.
- Evaluate revenue contribution across different countries.
- Track monthly and quarterly sales trends.
- Analyse order cancellations and their revenue impact.
- Present key business metrics through interactive dashboards.

## Dataset

**Dataset:** Online Retail Dataset  
**Source:** UCI Machine Learning Repository  
**Data Period:** December 2010 – December 2011

The dataset contains transactional records from a UK-based online retail business.

### Key Columns

| Column | Description |
|---|---|
| InvoiceNo | Unique invoice number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Quantity purchased |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per unit |
| CustomerID | Customer identification number |
| Country | Customer's country |

**Dataset Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

## Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualisation
- **Power Query Editor** – Data cleaning and transformation
- **DAX** – Measures, calculated columns, and business calculations
- **Microsoft Excel** – Dataset inspection and preparation

## Data Preparation

The raw dataset was imported into Power BI and prepared using Power Query Editor and DAX.

Key preparation activities included:

- Examining the dataset structure and identifying missing values.
- Separating sales transactions from cancellation records.
- Renaming columns for better readability.
- Creating a revenue calculation using quantity and unit price.
- Creating dimension tables for dates, products, customers, and countries.
- Removing duplicate product identifiers from the product dimension.
- Creating date-only columns to support accurate date relationships.
- Establishing relationships between fact and dimension tables.
- Creating calculated measures for business performance analysis.

**Revenue Calculation:**

`Revenue = Quantity × Unit Price`

The dataset does not contain product cost information. Therefore, this project focuses on revenue and sales performance rather than profit or profit margin.

## Data Model

The project uses a dimensional data model with sales and cancellation transaction data supported by dimension tables.

### Fact Tables
- FactSales
- FactReturns (used for cancellation analysis)

### Dimension Tables
- DimDate
- DimProduct
- DimCustomer
- DimCountry

Relationships between the fact and dimension tables support filtering and analysis across the dashboard.

## Key DAX Measures

The project uses DAX measures to calculate important business metrics, including:

- Total Revenue
- Total Orders
- Total Customers
- Total Quantity
- Average Order Value
- Total Products
- Previous Month Revenue
- Month-over-Month Growth
- Previous Year Revenue
- Year-over-Year Growth
- Repeat Customers
- Repeat Customer Rate
- Revenue per Customer
- Cancelled Orders
- Cancellation Revenue Impact
- Product Revenue Contribution
- Country Revenue Contribution

These measures support interactive analysis across different reporting dimensions.

## Dashboard Pages

The Power BI report contains five interactive dashboard pages.

### 1. Executive Overview

Provides a high-level summary of overall e-commerce business performance.

Key visuals:
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Total Quantity
- Monthly Revenue Trend
- Top 10 Countries by Revenue
- Top 10 Products by Revenue
- Monthly Sales Volume and Revenue
- Customer Purchase Behaviour
- Geographical Revenue Distribution

### 2. Sales Performance Analysis

Focuses on sales trends and performance over time.

Key visuals:
- Monthly Order Trend
- Quarterly Revenue Analysis
- Monthly Average Order Value Trend
- Quarterly Sales Quantity
- Monthly Revenue Growth
- Revenue by Day of Week

### 3. Product Performance Analysis

Evaluates product-level sales performance and revenue contribution.

Key visuals:
- Top 10 Products by Quantity Sold
- Product Revenue Contribution
- Top 10 Products by Revenue
- Product Quantity vs Revenue
- Product Revenue vs Sales Volume
- Product Performance Summary

### 4. Customer Behaviour Analysis

Examines customer purchasing patterns and revenue contribution.

Key visuals:
- Repeat vs One-Time Customers
- Top 10 Customers by Revenue
- Repeat Customer Rate
- Revenue per Customer
- Top 10 Customers by Number of Orders
- Monthly Customer Trend

### 5. Cancellation Analysis

Focuses on order cancellations and their impact on business performance.

Key visuals:
- Total Cancelled Orders
- Cancellation Revenue Impact
- Monthly Cancellation Trend
- Top 10 Countries by Cancelled Orders

## Interactive Features

The report includes interactive elements to support detailed analysis:

- Date slicers for time-based analysis.
- Country slicers for geographical filtering.
- Product slicers for product-level exploration.
- Top 10 filters for identifying leading products, customers, and countries.
- Page navigation for moving between dashboard sections.
- Interactive charts and cross-filtering across visuals.

## Key Business Insights

The dashboard is designed to help business users explore:

- Changes in revenue and order volume over time.
- Products contributing most to overall revenue and sales quantity.
- Countries contributing significantly to business revenue.
- Differences between repeat and one-time customer purchasing behaviour.
- Customer revenue contribution and order frequency.
- Monthly and geographical patterns in order cancellations.

Actual numerical findings should be added after reviewing the final dashboard results.

## Project Outcomes

Through this project, I developed practical experience in:

- Preparing and transforming transactional datasets.
- Building a dimensional data model in Power BI.
- Creating calculated columns and DAX measures.
- Developing interactive business intelligence dashboards.
- Analysing sales, product, customer, and cancellation performance.
- Presenting business metrics through meaningful visualisations.

## Repository Structure

```text
E-Commerce-Sales-and-Business-Performance-Analytics/
│
├── E-Commerce_Analytics.pbix
│
├── Dataset/
│   └── OnlineRetail.xlsx
│
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Sales_Performance.png
│   ├── Product_Performance.png
│   ├── Customer_Behaviour.png
│   └── Cancellation_Analysis.png
│
└── README.md
```

## Dataset Attribution & License

The Online Retail Dataset is provided by the UCI Machine Learning Repository.

Dataset: [Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

License: **CC BY 4.0**

The dataset is used for educational and portfolio purposes. Please refer to the original dataset source for licensing and attribution requirements.

---

**Project:** E-Commerce Sales & Business Performance Analytics  
**Tool:** Microsoft Power BI  
**Focus Areas:** Data Analytics | Business Intelligence | Data Visualisation | DAX | Power Query