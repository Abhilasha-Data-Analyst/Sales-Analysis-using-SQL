# Sales-Analysis-using-SQL
# AtliQ Mart Festive Promotion: Sales Analysis

## 1. About the Project

This project analyzes the effectiveness of Diwali and Sankranti (Indian Festivals) promotional campaigns for AtliQ Mart, an FMCG retailer. Using SQL, the analysis evaluates sales performance before and after promotions across 50 stores, 10 cities, 15 products, and 5 product categories.

## 2. Project Domain

- Industry: FMCG (Fast-Moving Consumer Goods)
- Domain: Retail
- Business Function: Sales and Promotions

## 3. Dataset Information

The project uses the `retail_events_db` database, consisting of four CSV tables:

- `dim_campaigns`: Campaign names and duration.
- `dim_products`: Product codes, names, and categories.
- `dim_stores`: Store IDs and city information.
- `fact_events`: Sales records, product pricing, promotional types, and quantities sold before and after promotions.

**Dataset Scope:** 2 Campaigns | 50 Stores | 10 Cities | 15 Products | 5 Product Categories.

The four tables are connected through SQL joins to perform campaign-wise, product-wise, category-wise, and city-wise sales analysis.

## 4. Business Problem Statement

AtliQ Mart's Sales Director wanted to evaluate the effectiveness of its festive promotional campaigns and understand which products, offers, and categories generated stronger sales results. The objective was to identify meaningful findings that could support future promotional planning.

## 5. Project Objectives

1. Evaluate total revenue before and after promotional campaigns.
2. Calculate incremental revenue generated through promotional activities.
3. Measure ISU% for each product category during Diwali.
4. Identify the top five products based on IR% across both campaigns.
5. Identify products with base prices above ₹500 included in BOGOF promotions.
6. Analyze the distribution of supermarkets across different cities.
7. Provide data-driven recommendations for future promotional planning.

## 6. Business Metrics and KPIs

- **Total Revenue:** Revenue generated before and after promotional campaigns.

- **Incremental Sold Quantity Percentage (ISU%):** Measures the percentage change in units sold after promotions compared with before promotions.

  Formula: `((Quantity After - Quantity Before) / Quantity Before) × 100`

- **Incremental Revenue Percentage (IR%):** Measures the percentage change in revenue after promotions compared with before promotions.

  Formula: `((Revenue After - Revenue Before) / Revenue Before) × 100`

## 7. Tools and Technical Approach

**Tool Used:** SQL

Key SQL concepts and techniques applied:

- SELECT, DISTINCT, WHERE
- JOIN operations
- GROUP BY and ORDER BY
- Aggregate functions: SUM, COUNT
- CASE statements
- Common Table Expressions (CTEs)
- Ranking functions

These techniques were used to combine multiple tables, calculate business metrics, compare promotional performance, and identify key results.

## 8. Data Analysis and Key Findings

### 1. BOGOF Promotion Analysis

- Out of 15 products, only two products with a base price above ₹500 were included in BOGOF promotions.
- P08 – Atliq Double Bedsheet Set: ₹1,190 (effective unit price: ₹595).
- P14 – Atliq Waterproof Immersion Rod: ₹1,020 (effective unit price: ₹510).

### 2. City-wise Store Distribution

- Bengaluru had the highest store count with 10 stores.
- Chennai followed with 8 stores, and Hyderabad had 7 stores.
- These three cities accounted for 25 out of 50 stores, representing 50% of the retail network.
- Trivandrum and Vijayawada had the lowest store counts, with 2 stores each.

### 3. Overall Revenue Performance

- Revenue before promotions: ₹140.70 million.
- Revenue after promotions: ₹247.98 million.
- Incremental revenue: ₹107.28 million.
- Overall revenue growth: 76.25%.

### 4. Diwali Campaign hithubCategory-wise ISU% Analysis

- Home Appliances recorded the highest ISU% at 244.2%.
- Combo1 ranked second with 202.4%.
- Home Care recorded 79.6%.
- Personal Care recorded 31.1%.
- Grocery & Staples recorded the lowest ISU% at 18.0%, while contributing the highest sales volume in both periods.
- Overall Diwali campaign ISU% was 66.2%.

### 5. Top Five Products by Incremental Revenue Percentage

The analysis identified the following five products among the highest IR% performers across both campaigns:

- P14 – Atliq Waterproof Immersion Rod
- P13 – Atliq High Glo 15W LED Bulb
- P15 – Atliq Home Essential 8 Product Combo
- P08 – Atliq Double Bedsheet Set
- P07 – Atliq Curtains

**Note:** The product ranking shown in the presentation's visual differs from the numerical ranking in its SQL result table. The final rank order should be validated against the SQL output before publishing.

## Recommendation

The following are additional areas for future analysis and are recommendations rather than findings established by the current dataset:

1. **Profitability Analysis:** Include product cost and profit margin data to evaluate the impact of promotional discounts on profitability.
2. **Promotion Type Analysis:** Compare BOGOF, percentage discounts, and cashback offers to understand their impact on sales volume and revenue.
3. **City-wise Sales Analysis:** Evaluate revenue and sales performance across cities to identify regional opportunities.
4. **Inventory Planning:** Combine sales performance with inventory data to support stock allocation during promotional periods.
5. **Customer Analysis:** Incorporate customer-level data to study repeat purchases and customer response to different promotional offers.
