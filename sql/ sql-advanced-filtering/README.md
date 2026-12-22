# SQL Advanced Filtering

## 1. Learning Objectives

After completing this session, I am expected to understand how to:

- Filter data using IN and NOT IN.
- Filter data within or outside a specific range using BETWEEN and NOT BETWEEN.
- Search for text patterns using LIKE and wildcards.
- Identify missing and available values using IS NULL and IS NOT NULL.
- Combine multiple conditions using AND, OR, and NOT.
- Filter aggregated results using HAVING.

## 2. Introduction to Advanced Filtering

Advanced filtering allows analysts to retrieve data based on more specific and complex conditions.

In data analysis, basic filtering with WHERE is sometimes not enough to answer business questions. Advanced filtering provides additional operators to make queries more flexible and precise.

Examples of analytical needs:

- Finding orders with multiple specific statuses.
- Filtering transactions within a certain date range.
- Searching for products containing specific words.
- Identifying records with missing information.
- Filtering grouped data based on aggregate values.

## 3. Dataset

This session uses the TheLook E-commerce dataset from Google BigQuery.

**Main tables:**

- `bigquery-public-data.thelook_ecommerce.orders`
- `bigquery-public-data.thelook_ecommerce.products`

Relevant columns from the orders table:

| Column | Description |
|---|---|
| order_id | Unique identifier for each order |
| user_id | Identifier of the customer |
| status | Current status of an order |
| created_at | Date and time when the order was created |
| shipped_at | Date and time when the order was shipped |
| num_of_item | Number of items in an order |

## 4. HAVING Clause

HAVING is used to filter aggregated results after GROUP BY.

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters grouped results |
| Applied before GROUP BY | Applied after GROUP BY |
| Generally filters column values | Can filter aggregate results such as COUNT(), SUM(), and AVG() |

Example:

```sql
SELECT
    status,
    COUNT(*) AS total_orders,
    SUM(num_of_item) AS total_items
FROM `bigquery-public-data.thelook_ecommerce.orders`
GROUP BY status
HAVING COUNT(*) > 100
ORDER BY total_orders DESC;
```

This query:
- Groups orders by status.
- Counts the number of orders in each status.
- Calculates the total items for each status.
- Displays only statuses with more than 100 orders.
- Sorts the results by total orders in descending order.

## 5. Advanced Filtering Operators

### 5.1 IN and NOT IN

IN selects records that match any value in a specified list.

NOT IN selects records that do not match the values in the list.

Example using IN:

```sql
SELECT
    order_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE status IN ('Complete', 'Shipped');
```

Example using NOT IN:

```sql
SELECT
    order_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE status NOT IN ('Cancelled');
```

### 5.2 BETWEEN and NOT BETWEEN

BETWEEN selects values within a specified range, including both boundary values.

NOT BETWEEN selects values outside the specified range.

Example using BETWEEN:

```sql
SELECT
    order_id,
    created_at,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31';
```

Example using NOT BETWEEN:

```sql
SELECT
    order_id,
    created_at,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE created_at NOT BETWEEN '2026-01-01' AND '2026-01-31';
```

Note: BETWEEN is inclusive, meaning the starting and ending values are included in the result.

### 5.3 LIKE and Wildcards

LIKE is used to search for records that match a specific text pattern.

Two commonly used wildcards:

| Wildcard | Meaning |
|---|---|
| `%` | Represents zero or more characters |
| `_` | Represents exactly one character |

Example using `%`:

```sql
SELECT
    id,
    name
FROM `bigquery-public-data.thelook_ecommerce.products`
WHERE name LIKE '%shirt%';
```

This query searches for product names containing the word "shirt".

Example using `_`:

```sql
SELECT
    id,
    name
FROM `bigquery-public-data.thelook_ecommerce.products`
WHERE name LIKE 'shirt_%';
```

This query searches for product names starting with "shirt" followed by at least one character.

Note: LIKE in BigQuery is case-insensitive for these examples, so 'shirt' and 'Shirt' are treated as equivalent.

### 5.4 IS NULL and IS NOT NULL

IS NULL identifies records where a column has no value.

IS NOT NULL identifies records where a column contains a value.

Example using IS NULL:

```sql
SELECT
    order_id,
    shipped_at,
    status
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE shipped_at IS NULL;
```

Example using IS NOT NULL:

```sql
SELECT
    order_id,
    shipped_at,
    status
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE shipped_at IS NOT NULL;
```

Important note:

NULL is not the same as zero (0) or an empty string (''). It represents a missing or unknown value.

### 5.5 AND and OR

AND combines conditions where all conditions must be true.

OR combines conditions where at least one condition must be true.

Example using AND:

```sql
SELECT
    order_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE status = 'Complete'
  AND num_of_item >= 3;
```

Example using OR:

```sql
SELECT
    order_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE status = 'Cancelled'
   OR status = 'Returned';
```

Parentheses can be used to control condition priority when combining AND and OR.

### 5.6 NOT

NOT reverses a condition.

Example:

```sql
SELECT
    order_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE NOT status = 'Complete';
```

NOT can also be used with operators such as IN, BETWEEN, and LIKE.

## 6. Independent Exercises

Use the `orders` table from TheLook E-commerce to answer the following questions.

| No. | Business Question | SQL Concept |
|---|---|---|
| 1 | Display all orders with status Complete or Shipped. | IN | 
| 2 | Display orders created between January 1 and January 31, 2026. | BETWEEN |
| 3 | Summarize the number of orders for each status, showing only statuses with more than 1,000 orders. | GROUP BY and HAVING |
| 4 | Display orders that have not been shipped yet (`shipped_at` is NULL). | IS NULL |
| 5 | Display orders with more than 3 items and a status other than Cancelled. | AND and NOT |

Answer:
1. `` 
  select count(*) as total_order, status
from `bigquery-public-data.thelook_ecommerce.orders`
Where status IN('Complete', 'Shipped')
group by status 
2. ``
   SELECT created_at 
FROM `bigquery-public-data.thelook_ecommerce.orders`
where created_at between '2026-01-01' and '2026-01-31' ;
``
3. ``
select count(*) as total_item,status 
from `bigquery-public-data.thelook_ecommerce.orders`
group by status 
having total_item > 1000
order by total_item desc ;
``
4. ``
select *
from `bigquery-public-data.thelook_ecommerce.orders`
where shipped_at is null;
``
5. ``
select *
from `bigquery-public-data.thelook_ecommerce.orders`
where shipped_at is null;
``
Relevant columns:

- `order_id`
- `user_id`
- `status`
- `created_at`
- `shipped_at`
- `num_of_item`

## 7. Key Takeaways

- Advanced filtering helps retrieve data using more specific conditions.
- IN and NOT IN filter records based on multiple possible values.
- BETWEEN and NOT BETWEEN filter values within or outside a range.
- LIKE and wildcards help search for specific text patterns.
- IS NULL and IS NOT NULL identify missing and available values.
- AND, OR, and NOT combine or reverse filtering conditions.
- HAVING filters aggregated results after GROUP BY.
- Choosing the correct filtering operator helps produce more relevant query results.
