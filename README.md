
# <img width="131" height="131" alt="image" src="https://github.com/user-attachments/assets/427930c3-b741-4d9a-acb0-71ce241910d0" /> Sales-Analysis-using-SQL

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

## 6. Business Metrics and KPIs

1. Total Revenue
2. Incremental Sold Quantity Percentage (ISU%)
3. Incremental Revenue Percentage (IR%)

## 7. Tools and Technical Approach

**Tool Used:** SQL

Key SQL concepts and techniques applied:

- SELECT and DISTINCT – Data retrieval and identification of unique records.
- WHERE – Filtering campaign and promotional information.
- JOIN – Combining sales, product, campaign, and store tables.
- GROUP BY – Category-wise and city-wise aggregation.
- ORDER BY – Sorting and ranking analytical results.
- Aggregate Functions – SUM and COUNT for sales and store metrics.
- CASE Statements – Calculating revenue based on promotional pricing structures.
- Common Table Expressions (CTEs) – Organizing complex analytical queries.
- Ranking Functions – Identifying top-performing products.

These techniques were used to combine multiple tables, calculate business metrics, compare promotional performance, and identify key results.

## 8. Data Analysis and Key Findings

### Q1. Which products with a base price greater than ₹500 are featured in 'BOGOF' promotions?

- Out of 15 products, only two products with a base price above ₹500 were included in BOGOF promotions.
- P08 – Atliq Double Bedsheet Set: ₹1,190 (effective unit price: ₹595).
- P14 – Atliq Waterproof Immersion Rod: ₹1,020 (effective unit price: ₹510).

#### Key Findings:
- BOGOF offers creates a substantial price reduction, making it important to evaluate the associated sales volume and profitability before repeating the same offer. (Get advice from an industry expert)

### Q2. What is the overview of the number of stores across each city?

- Bengaluru had the highest store count with 10 stores.
- Chennai followed with 8 stores, and Hyderabad had 7 stores.
- These three cities accounted for 25 out of 50 stores, representing 50% of the retail network.
- Trivandrum and Vijayawada had the lowest store counts, with 2 stores each.

#### Key Findings:
- Bengaluru, Chennai, and Hyderabad collectively account for 25 of the 50 stores, representing 50% of the retail network.

- The remaining 25 stores are distributed across seven cities. This distribution provides an opportunity to evaluate promotional performance in both larger retail markets and smaller regional markets.


### Q3. What is the total revenue generated before and after promotional campaigns?

- Revenue before promotions: ₹140.70 million.
- Revenue after promotions: ₹247.98 million.
- Incremental revenue: ₹107.28 million.
- Overall revenue growth: 76.25%.

#### Key Findings:
- Festive campaigns are a proven revenue growth engine for AtliQ Mart, justifying continued promotional investment with appropriate discount targeting and also get advice from an industry expert. 

- Further analysis of category-level revenue and profit margins would help identify the specific contributors to this growth and assess its financial sustainability

### Q4. What is the Incremental Sold Quantity (ISU%) and rank order for each category during Diwali?

- Home Appliances recorded the highest ISU% at 244.2%.
- Combo1 ranked second with 202.4%.
- Home Care recorded 79.6%.
- Personal Care recorded 31.1%.
- Grocery & Staples recorded the lowest ISU% at 18.0%, while contributing the highest sales volume in both periods.
- Overall Diwali campaign ISU% was 66.2%.

#### Key Findings:
- The product-level results highlight the importance of evaluating individual product performance rather than relying exclusively on category-level averages


### Q5. Which Top 5 products rank highest by Incremental Revenue Percentage (IR%) across all campaigns?

The analysis identified the following five products among the highest IR% performers across both campaigns:

- 1st Rank-P14 – Atliq Waterproof Immersion Rod
- 2nd Rank-P13 – Atliq High Glo 15W LED Bulb
- 3rd Rank-P15 – Atliq Home Essential 8 Product Combo
- 4th Rank-P08 – Atliq Double Bedsheet Set
- 5th Rank-P07 – Atliq Curtains

#### Key Findings:
- All five products belong to Home Appliances, Combo1, and Home Care. Grocery & Staples and Personal Care did not feature in the top five.

- These results can help prioritize further evaluation of high-performing products and identify opportunities to improve promotional strategies for other categories.
  
#### **Contact**

Abhilasha- Data Analyst

📧 Email: connectspace.abhilasha@gmail.com
