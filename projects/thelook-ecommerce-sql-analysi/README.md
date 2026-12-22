# TheLook E-commerce SQL Analysis

## 1. Project Overview

This project explores the TheLook E-commerce dataset using SQL in Google BigQuery. The analysis focuses on product characteristics, premium products, product distribution across categories, customer orders, and sales performance by product category.

The project demonstrates how SQL can be used to retrieve, organize, and analyze structured data to answer basic business questions.

## 2. Project Objectives

- Explore product information and identify products with higher retail prices.
- Analyze the number of products across different categories.
- Understand the relationship between users and their orders.
- Calculate total sales by product category.
- Practice SQL querying, aggregation, and table joins.

## 3. Dataset

**Dataset:** TheLook E-commerce  
**Platform:** Google BigQuery  
**Project ID:** `bigquery-public-data.thelook_ecommerce`

Tables used:
- `products`
- `users`
- `orders`
- `order_items`

## 4. Tools & Technologies

- SQL
- Google BigQuery
- GitHub

## 5. Business Questions & SQL Analysis

### Q1. What are the characteristics of the products sold?

**Business Objective:**  
Retrieve product information to understand the characteristics of products available in the catalog.

**SQL Query:**
```sql
SELECT name, category, department, brand, retail_price
FROM `bigquery-public-data.thelook_ecommerce.products`
LIMIT 20;
```

**Result & Analysis:**

The query returned 20 product records containing product names, categories, departments, brands, and retail prices.

The results include several product categories, such as Accessories, Plus, and Swim, with products from brands including MG and MW. The displayed retail prices also vary across products.

This provides an initial overview of the product catalog, although the results are limited to the first 20 records.

### Q2. Which products have a retail price above 100?

**Business Objective:**  
Identify products with retail prices above 100 to explore higher-priced products in the catalog.

**SQL Query:**
```sql
SELECT name, category, brand, retail_price
FROM `bigquery-public-data.thelook_ecommerce.products`
WHERE retail_price > 100
ORDER BY retail_price DESC;
```

**Result & Analysis:**

The query returned products with retail prices above 100, sorted from the highest to the lowest price.

Some of the highest-priced products include Alpha Industries Rip Stop Short and Darla, both with a retail price of 999. The results also contain products from brands such as Woolrich, Nobis, The North Face, Nike, and Jordan.

This query demonstrates how filtering and sorting can help identify higher-priced products within a catalog.

### Q3. How many products are available in each category?

**Business Objective:**  
Analyze the distribution of products across categories to identify categories with the largest and smallest product counts.

**SQL Query:**
```sql
SELECT COUNT(*) AS jumlah_produk, category
FROM `bigquery-public-data.thelook_ecommerce.products`
GROUP BY category
ORDER BY jumlah_produk DESC;
```

**Result & Analysis:**

The query identified 26 product categories.

- Intimates has the highest number of products, with 2,363 records.
- Jeans ranks second, with 1,999 records.
- Clothing Sets has the lowest number, with 37 records.

The results indicate that product distribution varies considerably across categories.

### Q4. How are users associated with their orders?

**Business Objective:**  
Retrieve user information alongside their order details to understand the relationship between customers and their transactions.

**SQL Query:**
```sql
SELECT o.order_id, o.status, o.created_at, u.first_name, u.last_name
FROM `bigquery-public-data.thelook_ecommerce.users` AS u
LEFT JOIN `bigquery-public-data.thelook_ecommerce.orders` AS o
ON u.id = o.user_id;
```

**Result & Analysis:**

The query combines the users and orders tables using a LEFT JOIN.

The results show customer names alongside their order IDs, order statuses, and order creation dates. Some records contain NULL values in the order-related columns, indicating that those users do not have matching order records.

Using LEFT JOIN ensures that users remain in the results even when they have no matching orders.

### Q5. Which product categories generate the highest total sales?

**Business Objective:**  
Calculate total sales by product category to identify categories with the highest and lowest sales amounts.

**SQL Query:**
```sql
SELECT SUM(o.sale_price) AS jumlah_penjualan, p.category
FROM `bigquery-public-data.thelook_ecommerce.order_items` AS o
INNER JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
ON o.product_id = p.id
GROUP BY p.category
ORDER BY jumlah_penjualan DESC;
```

**Result & Analysis:**

The query calculates total sales by summing `sale_price` from the order_items table and grouping the results by product category.

The results show:

- Outerwear & Coats has the highest total sales, approximately 1,323,785.25.
- Jeans ranks second, with approximately 1,263,942.54.
- Clothing Sets has the lowest total sales, approximately 16,920.37.

The results show differences in sales contribution across product categories.

## 6. Key Findings

- The product catalog contains various categories, departments, and brands.
- Higher-priced products include items from brands such as Alpha Industries, Woolrich, and Nobis.
- Intimates has the highest product count, with 2,363 products.
- Clothing Sets has the lowest product count, with 37 products.
- Outerwear & Coats generates the highest total sales, followed by Jeans.
- A higher product count does not necessarily correspond to higher total sales. For example, Intimates has the largest product count, while Outerwear & Coats generates the highest total sales.
- LEFT JOIN helps identify users who do not have matching order records.

## 7. Conclusion

This project demonstrates the use of SQL to explore and analyze e-commerce data through basic querying, filtering, aggregation, and table joins.

By answering five business questions, the analysis provides an overview of product characteristics, product distribution, customer order relationships, and sales performance across categories.

The project also highlights the importance of selecting appropriate SQL techniques to retrieve relevant information and support data-driven business understanding.

## 8. Skills Demonstrated

- Data Exploration
- SQL SELECT and WHERE
- ORDER BY and LIMIT
- Aggregate Functions (COUNT and SUM)
- GROUP BY
- LEFT JOIN and INNER JOIN
- Business Question Analysis
- Google BigQuery
