# SQL Store Database

A four-table MySQL database for a small store, with 25 queries for order analysis.

## Tables

- `customers`
- `products`
- `orders`
- `order_items`

The schema uses primary keys, foreign keys and CHECK constraints.

## Sample data

10 customers, 12 products, 15 orders and 35 order items. The data includes customers with no orders and cancelled orders.

## Queries

The 25 queries use:

- Joins
- GROUP BY and HAVING
- CASE and COALESCE
- CTEs
- Window functions

They answer questions such as order totals per customer, monthly running sales and best-selling products.

## How to run

1. Open MySQL Workbench.
2. Run `[schema file name].sql` to create the tables.
3. Run `[data file name].sql` to load the sample data.
4. Run `[queries file name].sql` to see the query results.

## Tools

MySQL, MySQL Workbench
