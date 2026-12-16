# SQL Basic – Aggregation

## 1. Learning Objectives

After completing this session, I am expected to understand how to:

- Use COUNT() to count rows and non-NULL values.
- Use SUM() to calculate the total of numeric values.
- Use AVG() to calculate the average of numeric values.
- Use MIN() and MAX() to find the lowest and highest values.
- Use GROUP BY to summarize data by category.
- Combine multiple aggregate functions in a single SQL query.

## 2. Introduction to Aggregation

Aggregation is a process of summarizing multiple rows of data into one or more meaningful values.

Instead of examining thousands of individual records, aggregation helps transform raw data into summary information that is easier to understand.

For example, in an e-commerce business, aggregation can help answer questions such as:

- How many orders are recorded?
- How many items are included in all orders?
- What is the average number of items per order?
- What are the minimum and maximum items in an order?
- How many orders belong to each status?

## 3. Dataset

This session uses the TheLook E-commerce dataset from Google BigQuery.

**Table:**
`bigquery-public-data.thelook_ecommerce.orders`

Some relevant columns:

| Column | Description |
|---|---|
| order_id | Unique identifier for each order |
| status | Current status of an order |
| num_of_item | Number of items in an order |

## 4. Aggregate Functions

### 4.1 COUNT()

COUNT() is used to count rows or non-NULL values in a column.

There are two common ways to use COUNT():

- COUNT(*) counts all rows.
- COUNT(column_name) counts non-NULL values in a specific column.

Example:

```sql
SELECT
    COUNT(*) AS total_orders
FROM `bigquery-public-data.thelook_ecommerce.orders`;
```

This query counts the total number of rows in the orders table.

### 4.2 SUM()

SUM() is used to calculate the total value of a numeric column.

Example:

```sql
SELECT
    SUM(num_of_item) AS total_items
FROM `bigquery-public-data.thelook_ecommerce.orders`;
```

This query calculates the total number of items across all orders.

Note: Total items are different from total orders.

### 4.3 AVG()

AVG() is used to calculate the average value of a numeric column.

Example:

```sql
SELECT
    AVG(num_of_item) AS avg_items_per_order
FROM `bigquery-public-data.thelook_ecommerce.orders`;
```

This query calculates the average number of items per order.

Note: AVG() ignores NULL values when calculating the average.

### 4.4 MIN() and MAX()

MIN() returns the smallest value, while MAX() returns the largest value in a column.

Example:

```sql
SELECT
    MIN(num_of_item) AS min_items,
    MAX(num_of_item) AS max_items
FROM `bigquery-public-data.thelook_ecommerce.orders`;
```

This query identifies the lowest and highest number of items in an order.

## 5. Combining Aggregate Functions

Multiple aggregate functions can be used in a single query to create a summary.

Example:

```sql
SELECT
    COUNT(*) AS total_orders,
    SUM(num_of_item) AS total_items,
    AVG(num_of_item) AS avg_items,
    MIN(num_of_item) AS min_items,
    MAX(num_of_item) AS max_items
FROM `bigquery-public-data.thelook_ecommerce.orders`;
```

This query produces several summary metrics in one row.

Using multiple aggregate functions makes it easier to understand the overall characteristics of the dataset.

## 6. GROUP BY

GROUP BY is used to group rows that have the same value in a specified column.

It allows aggregate functions to produce summaries for each category instead of calculating only one overall result.

Example:

```sql
SELECT
    status,
    COUNT(*) AS total_orders,
    SUM(num_of_item) AS total_items
FROM `bigquery-public-data.thelook_ecommerce.orders`
GROUP BY status;
```

This query summarizes the total orders and total items for each order status.

For example, the result can show:

- Total orders with Complete status.
- Total orders with Shipped status.
- Total orders with Cancelled status.

### Important Rule

When using GROUP BY, every selected column that is not inside an aggregate function must be included in the GROUP BY clause.

## 7. Common Mistakes

Some common mistakes when working with aggregation:

- Using COUNT(*) when the intention is to calculate the total value of a column.
- Using SUM() on a column that does not have a meaningful numeric value to add.
- Misinterpreting an average without understanding what the column represents.
- Forgetting GROUP BY when selecting non-aggregated columns alongside aggregate functions.
- Not using clear aliases to make query results easier to understand.

## 8. Independent Exercises

The following exercises are based on the session materials:

| No. | Business Question | SQL Function |
|---|---|---|
| 1 | How many total orders are recorded? | COUNT(*) |
| 2 | How many total items are included in all orders? | SUM() |
| 3 | What is the average number of items per order? | AVG() |
| 4 | What are the minimum and maximum items in one order? | MIN() and MAX() |
| 5 | How many orders and total items are there for each order status? | GROUP BY, COUNT(), SUM() |

All exercises use the `orders` table from TheLook E-commerce dataset.

ANSWER:
```SQL
  #1
SELECT COUNT(*) as total_order
FROM `bigquery-public-data.thelook_ecommerce.orders`;
  #2
SELECT SUM(NUM_OF_ITEM)
FROM `bigquery-public-data.thelook_ecommerce.orders`;
  #C
SELECT AVG(NUM_OF_ITEM)AS RATA_RATA_ORDER
FROM `bigquery-public-data.thelook_ecommerce.orders`;
  #4 
SELECT MAX(NUM_OF_ITEM) AS MAX_NUM_OF_ITEM,MIN (NUM_OF_ITEM) AS MIN_NUM_OF_ITEM
FROM `bigquery-public-data.thelook_ecommerce.orders`;
  #5
SELECT COUNT(*) AS TOTAL_ORDER, SUM(NUM_OF_ITEM) AS TOTAL_ITEM, status 
FROM `bigquery-public-data.thelook_ecommerce.orders`
GROUP BY STATUS ;
```

## 9. Key Takeaways

- Aggregation transforms multiple rows into meaningful summary information.
- COUNT() counts rows or non-NULL values.
- SUM() calculates the total of numeric values.
- AVG() calculates the average of numeric values.
- MIN() and MAX() identify the lowest and highest values.
- GROUP BY creates summaries based on categories.
- Multiple aggregate functions can be combined in one query.
- Understanding the meaning of each column is important to avoid incorrect interpretations.
