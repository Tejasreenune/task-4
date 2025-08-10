 E-Commerce Sales Report (MySQL)

## 📌 Project Overview

This project demonstrates how to create and query an **E-Commerce Sales Database** in MySQL, including:

* Creating database tables for **Customers**, **Products**, **Orders**, and **Order Details**.
* Inserting sample records.
* Performing **JOIN operations** to generate a combined sales report.
* Calculating **Revenue** for each product in each order.

---

## 🗂 Database Structure

### 1. **customers**

| Column Name  | Data Type   | Description          |
| ------------ | ----------- | -------------------- |
| CustomerID   | INT         | Primary key          |
| CustomerName | VARCHAR(50) | Name of the customer |

### 2. **products**

| Column Name  | Data Type     | Description          |
| ------------ | ------------- | -------------------- |
| ProductID    | INT           | Primary key          |
| ProductName  | VARCHAR(50)   | Name of the product  |
| ProductPrice | DECIMAL(10,2) | Price of the product |

### 3. **orders**

| Column Name | Data Type | Description                |
| ----------- | --------- | -------------------------- |
| OrderID     | INT       | Primary key                |
| OrderDate   | DATE      | Date of the order          |
| CustomerID  | INT       | Foreign key from customers |

### 4. **orderdetails**

| Column Name     | Data Type     | Description                |
| --------------- | ------------- | -------------------------- |
| DetailID        | INT           | Primary key                |
| DetailOrderID   | INT           | Foreign key from orders    |
| DetailProductID | INT           | Foreign key from products  |
| DetailQuantity  | INT           | Quantity ordered           |
| DetailPrice     | DECIMAL(10,2) | Price at the time of order |

---

## 🛠 Steps Performed

### Step 1 – Create Database & Tables

```sql
CREATE DATABASE ecommerce;
USE ecommerce;

CREATE TABLE customers (
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(50)
);

CREATE TABLE products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(50),
    ProductPrice DECIMAL(10,2)
);

CREATE TABLE orders (
    OrderID INT PRIMARY KEY,
    OrderDate DATE,
    CustomerID INT,
    FOREIGN KEY (CustomerID) REFERENCES customers(CustomerID)
);

CREATE TABLE orderdetails (
    DetailID INT PRIMARY KEY,
    DetailOrderID INT,
    DetailProductID INT,
    DetailQuantity INT,
    DetailPrice DECIMAL(10,2),
    FOREIGN KEY (DetailOrderID) REFERENCES orders(OrderID),
    FOREIGN KEY (DetailProductID) REFERENCES products(ProductID)
);
```

---

### Step 2 – Insert Sample Data

```sql
INSERT INTO customers VALUES
(1, 'John Smith'),
(2, 'Mary Jones'),
(3, 'Alex Brown');

INSERT INTO products VALUES
(101, 'Smartphone', 599.99),
(102, 'T-Shirt', 19.99),
(103, 'Novel', 9.99);

INSERT INTO orders VALUES
(101, '2025-08-01', 1),
(102, '2025-08-03', 2),
(103, '2025-08-05', 3),
(104, '2025-08-07', 1);

INSERT INTO orderdetails VALUES
(1, 101, 101, 2, 599.99),
(2, 101, 102, 5, 19.99),
(3, 102, 103, 3, 9.99),
(4, 103, 101, 1, 599.99),
(5, 104, 102, 10, 19.99);
```

---

### Step 3 – Generate Sales Report

```sql
SELECT
    o.OrderID,
    o.OrderDate,
    c.CustomerName,
    p.ProductName,
    od.DetailQuantity,
    od.DetailPrice,
    (od.DetailQuantity * od.DetailPrice) AS Revenue
FROM orders o
JOIN customers c ON o.CustomerID = c.CustomerID
JOIN orderdetails od ON o.OrderID = od.DetailOrderID
JOIN products p ON od.DetailProductID = p.ProductID
ORDER BY o.OrderDate, p.ProductName;
```

---

## 📊 Sample Output

| OrderID | OrderDate  | CustomerName | ProductName | DetailQuantity | DetailPrice | Revenue |
| ------- | ---------- | ------------ | ----------- | -------------- | ----------- | ------- |
| 101     | 2025-08-01 | John Smith   | Smartphone  | 2              | 599.99      | 1199.98 |
| 101     | 2025-08-01 | John Smith   | T-Shirt     | 5              | 19.99       | 99.95   |
| 102     | 2025-08-03 | Mary Jones   | Novel       | 3              | 9.99        | 29.97   |
| 103     | 2025-08-05 | Alex Brown   | Smartphone  | 1              | 599.99      | 599.99  |
| 104     | 2025-08-07 | John Smith   | T-Shirt     | 10             | 19.99       | 199.90  |

---

## 📌 Key Learnings

* Creating relational tables with **primary and foreign keys**.
* Using **JOINs** to combine data from multiple tables.
* Calculating **derived fields** (Revenue) directly in SQL queries.
* Sorting results using **ORDER BY**.

---


