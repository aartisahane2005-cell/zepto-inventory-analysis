# Zepto Product Data Analysis

A PostgreSQL project for exploring and cleaning Zepto product data, then answering practical questions about discounts, pricing, stock, revenue, and inventory weight.

## Overview

The script creates a `zepto` table, runs initial data checks, applies a few cleaning steps, and includes eight analysis queries. It expects the product data to be loaded into the table separately; this script does not include an import or sample dataset.

## Table schema

| Column | Type | Description |
| --- | --- | --- |
| `sku_id` | `SERIAL PRIMARY KEY` | Unique product/SKU row identifier |
| `category` | `VARCHAR(120)` | Product category |
| `name` | `VARCHAR(150) NOT NULL` | Product name |
| `mrp` | `NUMERIC(8,2)` | Maximum retail price |
| `discountPercent` | `NUMERIC(5,2)` | Discount percentage |
| `availableQuantity` | `INTEGER` | Available inventory quantity |
| `discountedSellingPrice` | `NUMERIC(8,2)` | Discounted selling price |
| `weightInGms` | `INTEGER` | Product weight in grams |
| `outOfStock` | `BOOLEAN` | Whether the product is out of stock |
| `quantity` | `INTEGER` | Quantity field from the source data |

## How to use

1. Run the table creation statement in a PostgreSQL database.
2. Import the product data into `zepto`.
3. Run the exploration, cleaning, and analysis queries as needed.

> **Note:** The cleaning section removes rows where `mrp = 0` and divides both price columns by 100. This assumes source prices are stored in paise. Run it only once on the intended dataset; repeated execution would scale prices again.

## SQL script

### Create the table

```sql
DROP TABLE IF EXISTS zepto;

CREATE TABLE zepto (
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    availableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightInGms INTEGER,
    outOfStock BOOLEAN,
    quantity INTEGER
);
```

### Initial data exploration

```sql
-- Number of rows
SELECT COUNT(*) FROM zepto;

-- Preview rows
SELECT * FROM zepto
LIMIT 10;

-- Check for missing values
SELECT * FROM zepto
WHERE name IS NULL
   OR category IS NULL
   OR mrp IS NULL
   OR discountPercent IS NULL
   OR discountedSellingPrice IS NULL
   OR weightInGms IS NULL
   OR availableQuantity IS NULL
   OR outOfStock IS NULL
   OR quantity IS NULL;

-- List product categories
SELECT DISTINCT category
FROM zepto
ORDER BY category;

-- Count products by stock status
SELECT outOfStock, COUNT(sku_id)
FROM zepto
GROUP BY outOfStock;

-- Find product names that appear on multiple SKU rows
SELECT name, COUNT(sku_id) AS "Number of SKUs"
FROM zepto
GROUP BY name
HAVING COUNT(sku_id) > 1
ORDER BY COUNT(sku_id) DESC;
```

### Data cleaning

```sql
-- Inspect rows with zero prices
SELECT * FROM zepto
WHERE mrp = 0 OR discountedSellingPrice = 0;

-- Remove rows with zero MRP
DELETE FROM zepto
WHERE mrp = 0;

-- Convert prices from paise to rupees (if source values are in paise)
UPDATE zepto
SET mrp = mrp / 100.0,
    discountedSellingPrice = discountedSellingPrice / 100.0;

-- Review converted prices
SELECT mrp, discountedSellingPrice
FROM zepto;
```

### Analysis queries

#### 1. Top 10 products by discount percentage

```sql
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;
```

#### 2. High-MRP products that are out of stock

```sql
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE AND mrp > 300
ORDER BY mrp DESC;
```

#### 3. Estimated revenue by category

```sql
SELECT category,
       SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue;
```

#### 4. Products with MRP above 500 and discount below 10%

```sql
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
WHERE mrp > 500 AND discountPercent < 10
ORDER BY mrp DESC, discountPercent DESC;
```

#### 5. Five categories with the highest average discount

```sql
SELECT category,
       ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;
```

#### 6. Price per gram for products weighing at least 100g

```sql
SELECT DISTINCT name,
       weightInGms,
       discountedSellingPrice,
       ROUND(discountedSellingPrice / weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;
```

#### 7. Group products by weight

```sql
SELECT DISTINCT name,
       weightInGms,
       CASE
           WHEN weightInGms < 1000 THEN 'Low'
           WHEN weightInGms < 5000 THEN 'Medium'
           ELSE 'Bulk'
       END AS weight_category
FROM zepto;
```

#### 8. Total inventory weight by category

```sql
SELECT category,
       SUM(weightInGms * availableQuantity) AS total_weight
FROM zepto
GROUP BY category
ORDER BY total_weight;
```
