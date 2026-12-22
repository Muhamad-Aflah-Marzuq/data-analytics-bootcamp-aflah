# Session 5 - CASE WHEN & INNER JOIN

## 1. Learning Objectives

- Understand the concept and syntax of the CASE WHEN statement.
- Create new columns based on specific conditions.
- Categorize data using conditional logic.
- Understand how INNER JOIN combines data from two tables.
- Apply CASE WHEN and INNER JOIN together to answer business questions.
- Understand the basics of creating a data analytics portfolio using GitHub.

## 2. Introduction to CASE WHEN

`CASE WHEN` is a conditional expression in SQL used to evaluate conditions and return different values based on the results.

It can be used to:
- Create new columns based on specific conditions.
- Categorize data into meaningful groups.
- Simplify data interpretation and analysis.

### Basic Syntax

```sql
CASE
    WHEN condition_1 THEN result_1
    WHEN condition_2 THEN result_2
    ELSE result_other
END AS new_column
```

SQL evaluates each condition sequentially. If none of the conditions are met, the `ELSE` value is returned. The `END` keyword closes the CASE expression.

## 3. Implementing CASE WHEN

### 3.1 Categorizing Order Status

The following query converts order statuses into more understandable categories.

```sql
SELECT
    order_id,
    status,
    CASE
        WHEN status = 'Complete' THEN 'Selesai'
        WHEN status = 'Shipped' THEN 'Dikirim'
        WHEN status = 'Processing' THEN 'Diproses'
        WHEN status = 'Cancelled' THEN 'Dibatalkan'
        WHEN status = 'Returned' THEN 'Dikembalikan'
        ELSE 'Status Lain'
    END AS status_category
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

### 3.2 Categorizing Orders by Number of Items

CASE WHEN can also be applied to numerical conditions.

```sql
SELECT
    order_id,
    num_of_item,
    CASE
        WHEN num_of_item <= 2 THEN 'Sedikit'
        WHEN num_of_item <= 4 THEN 'Sedang'
        ELSE 'Banyak'
    END AS item_category
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

The conditions are evaluated from top to bottom:
- 1–2 items are categorized as `Sedikit`.
- 3–4 items are categorized as `Sedang`.
- More than 4 items are categorized as `Banyak`.

### 3.3 Combining CASE WHEN with AND

The `AND` operator allows multiple conditions to be evaluated together. Both conditions must be true for the result to be returned.

```sql
SELECT
    order_id,
    status,
    num_of_item,
    CASE
        WHEN status = 'Complete'
             AND num_of_item >= 3
            THEN 'Complete - Banyak Item'
        WHEN status = 'Complete'
            THEN 'Complete - Sedikit Item'
        ELSE 'Status Lain'
    END AS order_category
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

### 3.4 Combining CASE WHEN with OR

The `OR` operator is used when at least one condition must be true.

```sql
SELECT
    order_id,
    status,
    CASE
        WHEN status = 'Complete'
             OR status = 'Shipped'
            THEN 'Order Selesai/Dikirim'
        WHEN status = 'Cancelled'
             OR status = 'Returned'
            THEN 'Order Bermasalah'
        ELSE 'Dalam Proses'
    END AS order_category
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

## 4. Introduction to INNER JOIN

`INNER JOIN` combines data from two tables based on a matching condition.

It only returns records that have matching values in both tables.

### Basic Syntax

```sql
SELECT
    table_a.column_name,
    table_b.column_name
FROM table_a
INNER JOIN table_b
    ON table_a.key = table_b.key;
```

### Example: Joining Orders and Users

The `orders` table contains order information, while the `users` table contains customer information.

Both tables can be joined using `user_id` from the orders table and `id` from the users table.

```sql
SELECT
    o.order_id,
    o.status,
    u.first_name,
    u.last_name
FROM `bigquery-public-data.thelook_ecommerce.orders` AS o
INNER JOIN `bigquery-public-data.thelook_ecommerce.users` AS u
    ON o.user_id = u.id
LIMIT 10;
```

### Understanding the Query

- `FROM`: Specifies the main table (`orders`).
- `INNER JOIN`: Combines the orders and users tables.
- `ON`: Defines the matching condition between `o.user_id` and `u.id`.
- The result only includes orders with matching customer records.

## 5. Combining CASE WHEN and INNER JOIN

CASE WHEN and INNER JOIN can be combined to create more informative datasets.

For example, customer information from the `users` table can be combined with order information from the `orders` table, while order statuses are categorized using CASE WHEN.

```sql
SELECT
    o.order_id,
    u.first_name,
    u.last_name,
    o.status,
    CASE
        WHEN o.status = 'Complete' THEN 'Selesai'
        WHEN o.status = 'Shipped' THEN 'Dalam Pengiriman'
        WHEN o.status = 'Processing' THEN 'Diproses'
        WHEN o.status = 'Cancelled' THEN 'Dibatalkan'
        ELSE 'Lainnya'
    END AS order_category
FROM `bigquery-public-data.thelook_ecommerce.orders` AS o
INNER JOIN `bigquery-public-data.thelook_ecommerce.users` AS u
    ON o.user_id = u.id
LIMIT 10;
```

This query combines customer information with order details and creates a new column to make order statuses easier to understand.

## 6. Practical Exercise

Using the TheLook E-commerce dataset in BigQuery, create a query that displays:

- `order_id`
- `first_name`
- `last_name`
- `status`
- `order_category`

Requirements:
1. Use the `orders` and `users` tables.
2. Combine both tables using `INNER JOIN`.
3. Match records using `orders.user_id = users.id`.
4. Use CASE WHEN to create the `order_category` column based on order status.

### Expected Categorization

| Status | Order Category |
|---|---|
| Complete | Selesai |
| Shipped | Dalam Pengiriman |
| Processing | Diproses |
| Cancelled | Dibatalkan |
| Other statuses | Lainnya |

## 7. Introduction to GitHub Portfolio

GitHub can be used to store and showcase data analytics projects, SQL queries, and analysis documentation.

### Key Components

- **Repository:** A place to store and organize project files.
- **README.md:** A document explaining the project, its objectives, dataset, tools, and findings.
- **Project Files:** Files containing SQL queries, datasets, or other project materials.

### Recommended README Structure

1. Project Title & Description
2. Objectives
3. Dataset
4. Tools
5. Analysis Results
6. Project Structure

### Portfolio Development Steps

1. Create a GitHub account.
2. Create a new repository.
3. Configure repository details and visibility.
4. Upload project files.
5. Create and organize the README.md.
6. Review the repository to ensure the project is properly documented.

## 8. Key Takeaways

- CASE WHEN allows conditional logic to be applied in SQL queries.
- Multiple conditions can be combined using AND and OR.
- CASE WHEN can create new columns to categorize existing data.
- INNER JOIN combines records that have matching values in both tables.
- The ON clause defines the relationship between tables.
- CASE WHEN and INNER JOIN can be combined to produce more informative datasets.
- GitHub helps organize and showcase data analytics projects through repositories and README documentation.
