# E-commerce Sales Analytics Dashboard

### Google BigQuery | SQL | Google Sheets | Looker Studio

## Project Overview

This project focuses on analyzing e-commerce sales data using Google BigQuery and SQL and visualizing business performance through an interactive Looker Studio dashboard.

The dashboard helps understand revenue trends, customer activity, product performance, category-wise sales and city-wise revenue.

## Technologies Used

- Google BigQuery
- SQL
- Google Sheets
- Looker Studio
- Google Cloud Platform
- CSV

## Dataset Description

- Dataset Name: sales_data
- Total Records: 20
- Total Columns: 10

### Dataset Columns

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| order_date | Date of purchase |
| customer_id | Customer identifier |
| customer_name | Customer name |
| product_name | Product purchased |
| category | Product category |
| city | Customer city |
| quantity | Number of products |
| unit_price | Price per product |
| revenue | Total order revenue |

## SQL Analysis

The following SQL concepts were used:

- SELECT
- SUM()
- COUNT()
- COUNT(DISTINCT)
- GROUP BY
- ORDER BY
- FORMAT_DATE()
- LIMIT

### Analysis Performed

1. Display all sales records.
2. Calculate total revenue.
3. Count total orders.
4. Count unique customers.
5. Analyze category-wise revenue.
6. Analyze monthly revenue.
7. Identify the top 5 products.
8. Analyze city-wise revenue.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | ₹5,07,000 |
| Total Orders | 20 |
| Unique Customers | 20 |
| Average Order Value | ₹25,350 |

## Business Insights

- Electronics generated the highest category revenue.
- Pune recorded the highest city-wise revenue.
- January and May recorded the highest monthly revenue.
- Laptop was the highest revenue-generating product.

## Dashboard Features

- Total Revenue KPI
- Total Orders KPI
- Total Customers KPI
- Average Order Value KPI
- Monthly Revenue Trend
- Revenue by Product Category
- Top 5 Products by Revenue
- City-wise Revenue
- Interactive Date, Category and City Filters

## Project Workflow

CSV Dataset → BigQuery → SQL Analysis → Google Sheets → Looker Studio Dashboard

## Repository Structure

```text
ecommerce-sales-analytics/
│
├── dataset/
│   └── sales_data.csv
│
├── sql/
│   └── sales_analysis.sql
│
├── dashboard/
│   └── dashboard_screenshot.png
│
└── README.md
```

## Dashboard Link

Add your published Looker Studio dashboard link here.

## Project Outcome

This project demonstrates practical skills in cloud data storage, SQL-based data analysis, data aggregation, business reporting and interactive dashboard development.

## Author

B.E. Computer Science Student | Aspiring cloud engineer
