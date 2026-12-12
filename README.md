# DIGGER – SQL Database Management Project

## 📌 Project Overview

**DIGGER** is a beginner-friendly SQL Database Management System project built using MySQL.

The project demonstrates how to create and manage a relational database for customers, orders, products, and order details. It covers essential SQL operations such as creating tables, inserting records, updating data, deleting records, retrieving information, aggregate functions, and foreign key relationships.

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Tool:** MySQL Workbench

## 🗄️ Database Structure

Database Name: `DIGGER`

The database contains four tables:

| Table Name | Description |
|---|---|
| CUSTOMERS | Stores customer information |
| ORDERS | Stores customer order information |
| PRODUCTS | Stores product details and stock |
| ORDERDETAILS | Stores products associated with orders |

## 🔗 Database Relationships

- Each customer can place multiple orders.
- Each order belongs to one customer.
- Each order detail references an order.
- Each order detail references a product.

Foreign keys are used to establish relationships between the tables and maintain referential integrity.

## 📚 SQL Concepts Covered

### 1. Database Operations
- CREATE DATABASE
- USE DATABASE

### 2. Table Operations
- CREATE TABLE
- ALTER TABLE
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- UNIQUE

### 3. Data Manipulation
- INSERT INTO
- UPDATE
- DELETE

### 4. Data Retrieval
- SELECT
- WHERE
- BETWEEN
- ORDER BY
- GROUP BY

### 5. Aggregate Functions
- MAX()
- MIN()
- AVG()
- SUM()
- COUNT()

### 6. Date Functions
- CURDATE()
- DATEDIFF()

## 📊 Project Queries and Features

Some of the important operations performed in this project include:

- Creating a customer database and inserting customer records.
- Retrieving customer information by name.
- Updating customer addresses.
- Creating orders linked to customers using foreign keys.
- Retrieving orders placed within the last 30 days.
- Calculating the highest, lowest, and average order amounts.
- Managing product prices and stock availability.
- Finding products within a specific price range.
- Calculating total revenue using SUM().
- Counting how many times each product appears in order details.
- Identifying frequently ordered products.

## 📁 Project Structure

```text
DIGGER-SQL-Project/
│
├── README.md
└── digger.sql
```

## 🚀 How to Run This Project

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Copy the SQL commands into the query editor.
5. Execute the SQL script.
6. Use the following command to access the database:

```sql
USE DIGGER;
```

7. Run SELECT queries to explore the database records.

## 🎯 Learning Objectives

Through this project, I practiced
