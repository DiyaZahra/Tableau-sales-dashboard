# Sales & Customer Dashboard | Tableau

An interactive Tableau dashboard that compares current year (CY) with previous year (PY) performance across sales, profit, quantity, orders and customers.

**[View the Live Dashboard on Tableau Public]([YOUR-TABLEAU-PUBLIC-LINK](https://public.tableau.com/app/profile/diya.zahra1071/viz/Book1_17965029640930/salesdashboard?publish=yes))**

![Sales Dashboard]([sales-dashboard.png](https://github.com/DiyaZahra/Tableau-sales-dashboard/blob/main/sales_dashboard.png))
![Customer Dashboard]([customer-dashboard.png](https://github.com/DiyaZahra/Tableau-sales-dashboard/blob/main/customer_dashboard.png))

## Overview

The project has two linked dashboards:

- **Sales Dashboard**: overall sales, profit and quantity performance
- **Customer Dashboard**: orders, customers, sales per customer and customer behavior

A single **year selector** controls every chart, so any year can be compared with the one before it.

## Key Features

- KPI cards for **total sales, profit, quantity, orders, customers and sales per customer**
- **% change vs previous year** with up/down arrow indicators
- CY vs PY monthly trend lines with **max and min month markers**
- **Sales & Profit by Sub-Category** comparison with profit/loss colors
- **Weekly trends** for sales and profit with average reference lines
- **Top 10 customers** table
- **Customer distribution** by number of orders
- Dashboard filters: Category, Sub-Category, Region, State
- Navigation buttons between the two dashboards

## Data

Four related CSV files joined with Tableau relationships:

| File | Description |
|------|-------------|
| Orders.csv | Order details, sales, profit, quantity, discount |
| Customers.csv | Customer IDs and names |
| Products.csv | Category, sub-category, product names |
| Location.csv | Country, region, state, postal code |

Customers, Products and Location connect to Orders (Customer ID, Product ID, Postal Code).

**Data cleaning:** the source CSVs use commas as decimal separators (e.g. `261,96`), so Tableau read the numeric columns as text. These were converted using calculated fields.

## Tableau Techniques Used

- Data modeling with relationships
- Calculated fields and parameters (year selector)
- CY vs PY logic using `IF YEAR([Order Date]) = [select year]`
- **LOD expressions** (`FIXED`) for stable KPI totals
- **Table calculations** (`WINDOW_MAX`, `WINDOW_MIN`) for max/min markers
- Dual-axis charts with synchronized axes
- Custom number formats and conditional formatting
- Dashboard containers, filters, navigation buttons and custom layout

## Files

| File | Description |
|------|-------------|
| `sales_dashboard_tableau1.twbx` | Packaged Tableau workbook (includes data) |
| `sales-dashboard.png` | Sales dashboard screenshot |
| `customer-dashboard.png` | Customer dashboard screenshot |

## How to Open

1. Download `sales_dashboard_tableau1.twbx`
2. Open it with Tableau Desktop or Tableau Public
3. Or view it online using the live link above

## Author

**Diya Zahra**
BS Software Engineering student | AI/ML Engineer
GitHub: [Diya Zahra](https://github.com/DiyaZahra)

