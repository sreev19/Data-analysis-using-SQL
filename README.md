# Task 4 – SQL for Data Analysis

## Objective
Perform data analysis using SQL queries on a sample SQLite database created with Python in Jupyter Notebook.

## Dataset
We use **three tables**:
1. **Items** – item_id, item_name, category, price
2. **Clients** – client_id, client_name, country
3. **Transactions** – transaction_id, item_id, quantity, transaction_date, client_id

The tables are related as follows:
- `Transactions.item_id` → `Items.item_id`
- `Transactions.client_id` → `Clients.client_id`

## Steps Performed
1. **Database Creation**
   - Created three tables (`Items`, `Clients`, `Transactions`).
   - Inserted sample records.

2. **Basic SQL Queries**
   - `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` to filter and summarize data.

3. **Joins**
   - **INNER JOIN** – Show transactions with related item and client details.
   - **LEFT JOIN** – Show all clients even if they have no purchases.
   - **RIGHT JOIN Simulation** – Show all transactions, even if no matching client.

4. **Subqueries**
   - Found items priced above the average price.

5. **Aggregate Functions**
   - Calculated average quantity sold per item.
   - Calculated total revenue per item.

6. **Views**
   - Created `transactions_summary` view for quick aggregated insights.

7. **Optimization**
   - Added indexes on `item_id` and `client_id` in the `Transactions` table to speed up queries.

## Tools Used
- **Python** (sqlite3, pandas)
- **SQLite** (lightweight relational database)
- **Jupyter Notebook** (for running code and capturing outputs)

## Deliverables
- Python code (`.ipynb`)
- SQL queries (`.sql`)
- Screenshots of query outputs
