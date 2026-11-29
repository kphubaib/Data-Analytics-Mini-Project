# Power BI Report

This folder contains the Power BI report file developed for the Chocolate Sales Analysis project.

## File Included

### Chocolate Sales - Mini Project.pbix

The Power BI report was built using a cleaned and transformed version of the Chocolate Sales dataset and provides an interactive business intelligence solution for analyzing sales performance across products, countries, channels, and salespersons.

---

# Dashboard Pages

## 1. Executive Dashboard

Purpose:

Provides a high-level overview of business performance and key metrics.

Main Components:

- Total Sales
- Total Orders
- Total Boxes Shipped
- Average Discount
- Average Price per Box
- Revenue Per Box
- Marketing ROI
- Net Marketing Profit
- Monthly Sales Trend
- Sales by Country
- Channel Contribution
- Marketing Analysis
- Geographic Sales Distribution
- Top Performing Products
- Top Performing Salespersons

---

## 2. Product Analysis

Purpose:

Analyzes product-level sales performance and profitability.

Main Components:

- Revenue by Product
- Boxes Shipped by Product
- Product Category Analysis
- Product Marketing Analysis
- Product Discount Analysis
- Product Performance Comparison

---

## 3. Salesperson Performance

Purpose:

Evaluates salesperson contribution and performance across different countries and channels.

Main Components:

- Revenue by Salesperson
- Salesperson Rankings
- Country-wise Sales Analysis
- Channel Contribution Analysis
- Salesperson Performance Summary

---

# Data Model

The report was developed using a Star Schema model.

### Fact Table

- Chocolate_Sales_in_2022–2023

### Dimension Tables

- Date Table
- Product
- Country
- Channel
- Salesperson

Relationships were implemented using One-to-Many (1:*) relationships between dimension tables and the fact table.

---

# Power BI Features Implemented

## Filters and Slicers

Interactive filtering was implemented using:

- Year
- Country
- Product
- Channel
- Salesperson

---

## Drill Down

Implemented using Date Hierarchy:

- Year
- Quarter
- Month

Allows users to navigate sales trends at multiple levels of detail.

---

## Drill Through

Implemented to allow navigation from summary-level analysis to detailed records.

---

## Bookmarks

Bookmarks were created to enhance navigation and improve user experience.

---

## Buttons

Page navigation buttons were implemented for quick movement between dashboard pages.

---

# DAX Development

The report contains:

## Calculated Columns

- Order Size
- Price Category
- Discount Category
- Marketing Category

## Measures

- Total Sales
- Total Orders
- Total Marketing
- Total Boxes Shipped
- Revenue Per Box
- Average Price
- Average Discount
- Net Marketing Profit
- Marketing ROI

---

# Tools Used

- Microsoft Excel
- Power Query
- Power BI Desktop
- DAX (Data Analysis Expressions)

---

# Outcome

The final Power BI solution transforms raw sales data into an interactive analytical dashboard, enabling users to explore revenue trends, evaluate product performance, measure marketing effectiveness, and analyze salesperson contributions through dynamic visualizations and business intelligence reporting.

