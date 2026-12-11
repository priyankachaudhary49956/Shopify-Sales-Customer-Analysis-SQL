# Shopify Customer & Sales Analysis (SQL)

End-to-end SQL analysis of a Shopify store dataset: sales KPIs, customer loyalty metrics and sales trends by region, product and time.

## Objective
Understand how the store is performing and how customers behave, by answering:
- How much revenue, quantity and how many customers does the store have?
- How loyal are customers (single-order vs repeat, repeat rate, lifetime value)?
- Which provinces and product types drive sales?
- When do customers buy (daily and hourly trends)?

## Tools
- MySQL 8.0, MySQL Workbench
- SQL: aggregations, `GROUP BY` / `HAVING`, CTEs, `CASE`, window functions (`LAG`), date functions

## Dataset
Shopify order export (`shopify_sales` table) containing order, customer, product and payment details.

| Column | Description |
|---|---|
| Order Number | Unique order reference |
| Customer Id | Unique customer identifier |
| Invoice Date | Date and time of the invoice |
| Billing Address Province | State / region of the buyer |
| Product Type | Product category |
| Quantity | Units purchased |
| Subtotal Price | Order value before tax, shipping and discounts |
| Gateway | Payment processor |

- 7,431 rows, one row per order (7,431 unique orders), 4,431 unique customers
- All orders are from the United States, in USD
- Period: 18 Mar 2025 to 24 Mar 2025 (7 days)
- Source: _add dataset source here_

> The raw data is not included in this repository because it contains customer information.

## KPIs

| KPI | Definition |
|---|---|
| Net Sales | Total revenue before tax (`SUM(Subtotal Price)`) |
| Total Quantity | Total number of products sold |
| Net Avg Order Value | Net sales / unique orders |
| Total Customers | Count of unique buyers |
| Single Order Customers | Customers with exactly one order |
| Repeat Customers | Customers with more than one order |
| Lifetime Value (LTV) | Average revenue generated per customer |
| Repeat Rate | Repeat customers / total customers (%) |
| Purchase Frequency | Unique orders / unique customers |

## Chart Data
Net Sales, Total Quantity and Total Customers are calculated for:
- **Province**: bar chart
- **Product type**: bar chart
- **Daily trend**: line chart
- **Hourly trend**: column chart

## Results

| KPI | Value |
|---|---|
| Net Sales | $4,180,874 |
| Total Quantity | 7,534 |
| Net Avg Order Value | $563 |
| Total Customers | 4,431 |
| Single Order Customers | 2,392 (54.0%) |
| Repeat Customers | 2,039 (46.0%) |
| Lifetime Value (avg per customer) | $944 |
| Repeat Rate | 46.0% |
| Purchase Frequency | 1.68 orders per customer |

## Key Insights
1. **Three states drive about a third of sales.** California ($487K, 11.7%), Texas ($473K, 11.3%) and Florida ($364K, 8.7%) together make up 31.7% of net sales, across 49 provinces.
2. **Running Shoes lead by a wide margin.** They bring in $1.47M (35.2% of sales). The top 3 categories (Running, Tennis, Walking) account for 71.3%.
3. **Strong repeat behaviour.** 46% of customers ordered more than once, and they generate about 68% of net sales. The 54% who ordered only once are the biggest retention opportunity.
4. **Sales peak during working hours.** 9:00 to 17:00 brings 61% of sales, with the highest hour at 11:00 ($318K). The 0:00 to 5:00 window brings only 3.7%, so promotions and emails can be timed for late morning.
5. **Payment mix.** Shopify Payments handles 58.5% of sales, followed by PayPal (17.6%) and gift cards (16.3%).

Daily sales stay between $526K and $684K, with the highest day on 24 Mar 2025. The dataset covers only one week, so weekly trends and seasonality cannot be judged.

## Recommendations
- Run a post-purchase email or discount campaign for single-order customers to lift repeat rate above 46%.
- Focus inventory and ads on Running and Tennis Shoes, and on California, Texas and Florida.
- Schedule campaigns and email sends for 9:00 to 17:00, when buying intent is highest.

## Data Preparation
- `Invoice Date` was imported as text (format `3/19/2025 17:27`) and converted to `DATETIME` with `STR_TO_DATE(..., '%m/%d/%Y %H:%i')` so daily and hourly trends could be calculated.
- Each order has one row in this dataset, but orders are still counted with `COUNT(DISTINCT Order Number)` so the queries stay correct for exports with several line items per order.
- Net Sales uses `Subtotal Price`, which excludes tax (`Total Tax` is about 10% of it in this data).
- Customer counts in the province, product type, daily and hourly tables are unique customers per group, so they do not add up to the overall 4,431.

## SQL Queries
All queries used in this project (MySQL 8.0). Run section 1 first, then the KPI and chart queries one by one.

```sql
-- =====================================================================
-- SHOPIFY CUSTOMER & SALES ANALYSIS
-- Tool     : MySQL 8.0 (MySQL Workbench)
-- Table    : shopify_sales
-- Author   : Priyanka Chaudhary
-- =====================================================================
-- Sections
--   0. Setup & data checks
--   1. Data preparation (date conversion)
--   2. KPIs (9 requirements)
--   3. Charts: Net Sales, Total Quantity, Total Customers by
--        Province / Product Type / Daily trend / Hourly trend
--   4. Extra analysis (payment gateway, monthly trend)
-- =====================================================================


-- =====================================================================
-- 0. SETUP & DATA CHECKS
-- =====================================================================
CREATE SCHEMA IF NOT EXISTS shopify_project;
USE shopify_project;

-- Preview the data and column types
SELECT * FROM shopify_sales LIMIT 10;
DESCRIBE shopify_sales;

-- Rows vs unique orders / customers (in this dataset every order has exactly one row)
-- (If total_rows > unique_orders, one order has multiple rows, which is why
--  DISTINCT is used when counting orders below.)
SELECT COUNT(*)                          AS total_rows,
       COUNT(DISTINCT `Order Number`)    AS unique_orders,
       COUNT(DISTINCT `Customer Id`)     AS unique_customers
FROM shopify_sales;


-- =====================================================================
-- 1. DATA PREPARATION: Invoice Date (TEXT -> DATETIME)
-- =====================================================================
-- Step A: test the format first. "converted" must NOT be NULL.
-- Dates look like 3/19/2025 17:27 (no seconds), so the format is '%m/%d/%Y %H:%i'.
SELECT `Invoice Date`,
       STR_TO_DATE(`Invoice Date`, '%m/%d/%Y %H:%i') AS converted
FROM shopify_sales
LIMIT 10;

-- Step B: run ONLY if Step A shows correct dates.
-- Note: UPDATE changes the data permanently, so keep the original CSV as backup.
SET SQL_SAFE_UPDATES = 0;

UPDATE shopify_sales
SET `Invoice Date` = STR_TO_DATE(`Invoice Date`, '%m/%d/%Y %H:%i');

ALTER TABLE shopify_sales
MODIFY COLUMN `Invoice Date` DATETIME;

SET SQL_SAFE_UPDATES = 1;


-- =====================================================================
-- 2. KPIs
-- =====================================================================

-- 2.1 NET SALES: total revenue before tax
SELECT ROUND(SUM(`Subtotal Price`), 0) AS net_sales
FROM shopify_sales;

-- 2.2 TOTAL QUANTITY: total number of products sold
SELECT SUM(Quantity) AS total_quantity
FROM shopify_sales;

-- 2.3 NET AVERAGE ORDER VALUE: average revenue per order (excluding tax)
SELECT ROUND(SUM(`Subtotal Price`) / COUNT(DISTINCT `Order Number`), 0) AS net_avg_order_value
FROM shopify_sales;

-- 2.4 TOTAL CUSTOMERS: unique buyers
SELECT COUNT(DISTINCT `Customer Id`) AS total_customers
FROM shopify_sales;

-- 2.5 SINGLE ORDER CUSTOMERS: customers with exactly one order
WITH single_order_customers AS (
    SELECT `Customer Id`,
           COUNT(DISTINCT `Order Number`) AS order_count
    FROM shopify_sales
    GROUP BY `Customer Id`
    HAVING COUNT(DISTINCT `Order Number`) = 1
)
SELECT COUNT(*) AS single_order_customers
FROM single_order_customers;

-- 2.6 REPEAT CUSTOMERS: customers with more than one order
WITH repeat_order_customers AS (
    SELECT `Customer Id`,
           COUNT(DISTINCT `Order Number`) AS order_count
    FROM shopify_sales
    GROUP BY `Customer Id`
    HAVING COUNT(DISTINCT `Order Number`) > 1
)
SELECT COUNT(*) AS repeat_customers
FROM repeat_order_customers;

-- 2.7 LIFETIME VALUE (LTV): average revenue generated per customer
SELECT ROUND(SUM(`Subtotal Price`) / COUNT(DISTINCT `Customer Id`), 0) AS life_time_value
FROM shopify_sales;

-- 2.7b Top 10 customers by lifetime revenue
SELECT `Customer Id`,
       ROUND(SUM(`Subtotal Price`), 2) AS customer_ltv
FROM shopify_sales
GROUP BY `Customer Id`
ORDER BY customer_ltv DESC
LIMIT 10;

-- 2.8 REPEAT RATE: % of customers who ordered more than once
WITH customer_orders AS (
    SELECT `Customer Id`,
           COUNT(DISTINCT `Order Number`) AS order_count
    FROM shopify_sales
    GROUP BY `Customer Id`
)
SELECT COUNT(*) AS total_customers,
       SUM(CASE WHEN order_count > 1 THEN 1 ELSE 0 END) AS repeat_customers,
       ROUND(100.0 * SUM(CASE WHEN order_count > 1 THEN 1 ELSE 0 END) / COUNT(*), 1) AS repeat_rate_pct
FROM customer_orders;

-- 2.9 PURCHASE FREQUENCY: average orders per customer
SELECT ROUND(COUNT(DISTINCT `Order Number`) / COUNT(DISTINCT `Customer Id`), 2) AS purchase_frequency
FROM shopify_sales;


-- =====================================================================
-- 3. CHART DATA (Net Sales, Total Quantity, Total Customers)
-- =====================================================================

-- 3.1 BY PROVINCE (bar chart)
SELECT `Billing Address Province` AS province,
       ROUND(SUM(`Subtotal Price`), 2)    AS net_sales,
       SUM(Quantity)                      AS total_quantity,
       COUNT(DISTINCT `Customer Id`)      AS total_customers
FROM shopify_sales
GROUP BY `Billing Address Province`
ORDER BY net_sales DESC;

-- 3.2 BY PRODUCT TYPE (bar chart)
SELECT `Product Type` AS product_type,
       ROUND(SUM(`Subtotal Price`), 2)    AS net_sales,
       SUM(Quantity)                      AS total_quantity,
       COUNT(DISTINCT `Customer Id`)      AS total_customers
FROM shopify_sales
GROUP BY `Product Type`
ORDER BY net_sales DESC;

-- 3.3 DAILY TREND (line chart)
SELECT DATE(`Invoice Date`)               AS sales_date,
       ROUND(SUM(`Subtotal Price`), 2)    AS net_sales,
       SUM(Quantity)                      AS total_quantity,
       COUNT(DISTINCT `Customer Id`)      AS total_customers
FROM shopify_sales
GROUP BY DATE(`Invoice Date`)
ORDER BY sales_date;

-- 3.4 HOURLY TREND (column chart)
SELECT HOUR(`Invoice Date`)               AS sales_hour,
       ROUND(SUM(`Subtotal Price`), 2)    AS net_sales,
       SUM(Quantity)                      AS total_quantity,
       COUNT(DISTINCT `Customer Id`)      AS total_customers
FROM shopify_sales
GROUP BY HOUR(`Invoice Date`)
ORDER BY sales_hour;


-- =====================================================================
-- 4. EXTRA ANALYSIS
-- =====================================================================

-- 4.1 Net sales by payment gateway
SELECT Gateway,
       ROUND(SUM(`Subtotal Price`), 2) AS net_sales,
       COUNT(DISTINCT `Order Number`)  AS total_orders
FROM shopify_sales
GROUP BY Gateway
ORDER BY net_sales DESC;

-- 4.2 Monthly sales trend
SELECT DATE_FORMAT(`Invoice Date`, '%Y-%m') AS sales_month,
       ROUND(SUM(`Subtotal Price`), 2)      AS net_sales
FROM shopify_sales
GROUP BY sales_month
ORDER BY sales_month;

-- 4.3 Month-over-month growth (%)
WITH monthly AS (
    SELECT DATE_FORMAT(`Invoice Date`, '%Y-%m') AS sales_month,
           SUM(`Subtotal Price`)                AS net_sales
    FROM shopify_sales
    GROUP BY sales_month
)
SELECT sales_month,
       ROUND(net_sales, 2) AS net_sales,
       ROUND(100.0 * (net_sales - LAG(net_sales) OVER (ORDER BY sales_month))
             / LAG(net_sales) OVER (ORDER BY sales_month), 1) AS growth_pct
FROM monthly
ORDER BY sales_month;
```

## How to Run
1. Import the Shopify CSV into MySQL as table `shopify_sales` (Table Data Import Wizard).
2. Copy the SQL above into MySQL Workbench.
3. Run section 1 (date conversion), then the KPI and chart queries one by one.

## Author
**Priyanka Chaudhary**
[LinkedIn](https://linkedin.com/in/priyanka-chaudhary-338597311) | [GitHub](https://github.com/priyankachaudhary49956)
