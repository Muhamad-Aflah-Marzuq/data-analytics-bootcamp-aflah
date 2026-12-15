# Session 1 - Introduction to Data Analytics & Dataset

## 1. Learning Objectives

- Understand the fundamentals of Data Analytics.
- Understand the basic workflow of Data Analytics.
- Get familiar with the TheLook E-commerce dataset.
- Understand the structure of a dataset.
- Identify rows, columns, dimensions, and measures.
- Explore data using a simple SQL query in Google BigQuery.

## 2. Introduction to Data Analytics

Data Analytics is the process of collecting, organizing, processing, and analyzing data to discover useful information and support decision-making.

## 3. Data Analytics Workflow

1. Understand the business problem.
2. Collect and explore the data.
3. Prepare and process the data.
4. Analyze the data.
5. Communicate findings and insights.

## 4. Understanding the Dataset

A dataset is a collection of structured data organized into tables.

### Basic Components

- **Rows:** Represent individual records in a table.
- **Columns:** Represent attributes or fields describing each record.
- **Dimensions:** Descriptive attributes used to categorize or group data.
- **Measures:** Numerical values that can be measured or aggregated.

## 5. Dataset: TheLook E-commerce

TheLook E-commerce is the dataset used throughout the SQL learning sessions.

- **Platform:** Google BigQuery Public Dataset
- **Project:** `bigquery-public-data`
- **Dataset:** `thelook_ecommerce`

Some tables used in the dataset:

- `products`
- `users`
- `orders`
- `order_items`
## 6. First SQL Exploration

### Exploring the Orders Table

Retrieve all columns from the `orders` table:

```sql
SELECT *
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

Retrieve selected columns from the `orders` table:

```sql
SELECT
    order_id,
    user_id,
    status,
    num_of_item
FROM `bigquery-public-data.thelook_ecommerce.orders`
LIMIT 10;
```

### Exploring the Users Table

Retrieve selected columns from the `users` table:

```sql
SELECT
    id,
    gender,
    country,
    created_at
FROM `bigquery-public-data.thelook_ecommerce.users`
LIMIT 25;
```

## 7. Key Takeaways

- Data Analytics helps transform raw data into useful information.
- Understanding the dataset is an important first step before analysis.
- Rows represent records, while columns represent attributes.
- Dimensions describe data, while measures represent values that can be measured.
- SQL and BigQuery can be used to explore structured datasets.


