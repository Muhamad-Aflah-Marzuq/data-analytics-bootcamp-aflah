# Session 2 — SQL Basic with TheLook E-commerce

## 1. Learning Objectives

- Understand the basic structure of SQL queries.
- Select specific columns from a table.
- Filter rows based on certain conditions.
- Sort query results.
- Limit the number of returned rows.
- Retrieve unique values from a column.
- Practice basic SQL queries using Google BigQuery.

## 2. Introduction to SQL Basic

SQL (Structured Query Language) is used to retrieve and manage data stored in relational databases.

In this session, SQL is used to explore the TheLook E-commerce dataset and retrieve relevant information from its tables.

## 3. SELECT and FROM

### SELECT

`SELECT` specifies the columns to be displayed in the query result.

- `SELECT *` retrieves all columns.
- `SELECT column_name` retrieves a specific column.
- Multiple columns can be selected by separating them with commas.

### FROM

`FROM` specifies the table from which the data is retrieved.

Example:

```sql
SELECT
    order_id,
    status
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

## 4. WHERE — Filtering Data

`WHERE` filters rows based on specified conditions.

Example:

```sql
SELECT
    order_id,
    status,
    created_at
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE status = 'Complete'
LIMIT 10;
```

### Comparison Operators

| Operator | Description |
|---|---|
| `=` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

### Logical Operators

- **AND:** All conditions must be true.
- **OR:** At least one condition must be true.

Example:

```sql
SELECT
    order_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
WHERE status = 'Complete'
AND num_of_item > 1;
```

## 5. ORDER BY — Sorting Data

`ORDER BY` sorts query results based on a selected column.

- `ASC`: Sorts values in ascending order.
- `DESC`: Sorts values in descending order.
- Default sorting order is `ASC` when not specified.

Example:

```sql
SELECT
    order_id,
    num_of_item,
    status
FROM `bigquery-public-data.thelook_ecommerce.orders`
ORDER BY num_of_item DESC
LIMIT 10;
```

## 6. LIMIT — Restricting Query Results

`LIMIT` restricts the number of rows returned by a query.

Example:

```sql
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.users`
LIMIT 20;
```

**Important Notes:**

- LIMIT controls the maximum number of returned rows.
- LIMIT does not guarantee that the selected rows are the newest or randomly selected.
- Use `ORDER BY` together with `LIMIT` when a specific sorting order is required.

## 7. DISTINCT — Retrieving Unique Values

`DISTINCT` removes duplicate rows from the query result based on the selected columns.

Example:

```sql
SELECT DISTINCT status
FROM `bigquery-public-data.thelook_ecommerce.orders`;
```

It is useful for identifying unique values, such as order statuses or product categories.

## 8. Basic SQL Query Structure

The general writing order of a basic SQL query is:

```sql
SELECT column_name
FROM table_name
WHERE condition
ORDER BY column_name ASC/DESC
LIMIT number_of_rows;
```

For unique values, `DISTINCT` is written after `SELECT`:

```sql
SELECT DISTINCT column_name
FROM table_name;
```

## 9. Independent Exercises

Practice the concepts covered in this session using the TheLook E-commerce dataset.

1. Display the 10 most recent orders based on the order date.
   ```sql
    SELECT order_id, created_at
    FROM `bigquery-public-data.thelook_ecommerce.orders`
    order by created_at desc
    limit 10;
   ```
2. Display orders with a `Complete` status and more than one item.
   ```sql
   SELECT order_id, status, num_of_item
   FROM `bigquery-public-data.thelook_ecommerce.orders`
   where status= 'Complete'
   and num_of_item > 1
   limit 10;
   ```
3. Display a list of unique order statuses without duplicates.
   ```sql
   SELECT DISTINCT STATUS
   FROM `bigquery-public-data.thelook_ecommerce.orders`;
   ```
4. Display the 10 orders with the highest number of items.
   ```sql
   SELECT ORDER_ID, NUM_OF_ITEM
   FROM `bigquery-public-data.thelook_ecommerce.orders`
   ORDER BY NUM_OF_ITEM DESC
   LIMIT 10;
   ```

## 10. Key Takeaways

- `SELECT` determines which columns are displayed.
- `FROM` specifies the source table.
- `WHERE` filters rows based on conditions.
- Comparison and logical operators define filtering conditions.
- `ORDER BY` sorts query results in ascending or descending order.
- `LIMIT` restricts the number of returned rows.
- `DISTINCT` retrieves unique values without duplicates.
- These SQL clauses can be combined to explore and retrieve relevant data efficiently.
