 🏦 Banking Transactions SQL Project
 
📌 Project Overview:
🔹 This project focuses on building and analyzing a banking transaction database using SQL.
🔹 It covers database creation, data cleaning, and analytical queries to extract meaningful insights from customer and transaction data.
🔹 Designed as a portfolio-ready SQL project for data analysis and database management practice.

🗄️ Database Schema:

1. 👤Customer Table:

Stores customer-level information:

customer_id (Primary Key)

customer_name

city

account_type

balance

join_date

2.💳 Transactions Table:

Stores transaction-level details:

transaction_id (Primary Key)

customer_id (Foreign Key → customer.customer_id)

transaction_date

transaction_type (e.g., UPI, Card, Transfer)

amount

status (Success / Failed)

🧹 Data Cleaning:

Identified and removed records containing NULL values from both tables.

Ensured referential integrity between customers and transactions.


📊 Key SQL Analysis Performed:

--Account Types Available

--Identified distinct account types used by customers.

--Total Money Moved

--Calculated the total value of all transactions.

--Customer-wise Transaction Value

--Aggregated total transaction amount per customer.

--High-Spending Customers

--Listed customers whose total spending exceeds 100,000.

--Failed Transactions Analysis

--Counted failed transactions by transaction type.

--Transaction Success Rate

--Calculated overall success percentage of transactions.

--Inactive Customers

--Identified customers who never made any transactions.

--City-wise Transaction Volume

--Determined which city sends the most money.

--Low Balance Customers with Transactions

--Found customers who transact but still maintain a low balance.

--UPI Users

--Listed customers who used UPI for transactions.

--Most Used Transaction Type

--Identified the transaction type with the highest usage.


🎯 Skills Demonstrated:

Database design & normalization

Data cleaning using SQL

Joins, aggregations, subqueries

Filtering with HAVING and WHERE

Business insight generation from raw data

🚀 Tools Used

--SQL 

