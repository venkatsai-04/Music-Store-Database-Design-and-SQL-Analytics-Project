# 🎵 Music Store Database Design and SQL Analytics Project

## 📌 Overview

This project focuses on designing a relational **Music Store database** and performing SQL-based analysis to generate business insights. It combines database design principles with analytical querying to understand customer behavior, sales performance, and music trends.

The project reflects real-world data analysis tasks typically performed in data analyst roles.

---

## 🎯 Problem Statement

A digital music store wants to analyze its data to:

* Understand customer purchasing patterns
* Identify high-revenue regions
* Discover popular music genres and artists
* Improve business decision-making using data

---

## 🧱 Database Design

The database is designed using a **normalized relational schema** to ensure data consistency and eliminate redundancy.

### Key Entities:

* Customer
* Employee
* Invoice
* InvoiceLine
* Track
* Album
* Artist
* Genre
* Playlist

### 🔗 Relationships:

* Customer → Invoice (1:N)
* Invoice → InvoiceLine (1:N)
* Artist → Album → Track
* Playlist ↔ Track (M:N)

---

## ⚙️ SQL Techniques Used

* **Joins** (multi-table data retrieval)
* **Aggregations** (SUM, COUNT, AVG)
* **Subqueries** (nested logic)
* **Window Functions** (DENSE_RANK for ranking)
* **Data Filtering & Sorting**
* **Bulk Data Loading** using `LOAD DATA INFILE`

---

## 📊 Key Business Insights

* Identified **top customers** based on spending
* Determined **highest revenue-generating cities**
* Found **most popular genres by country**
* Analyzed **artist performance based on track count**
* Evaluated **customer spending across artists**
* Detected **long-duration tracks compared to average**

---

## 🚀 Execution Steps

1. Created database and tables using SQL
2. Established relationships using primary and foreign keys
3. Loaded large datasets efficiently
4. Performed analysis using optimized SQL queries

---

## 🛠 Tools & Technologies

* MySQL
* SQL
* MySQL Workbench
* Git & GitHub

---

## 💡 Key Learnings

* Applying normalization in database design
* Writing efficient and scalable SQL queries
* Performing data analysis directly using SQL
* Solving real-world business problems with structured data

---

## 📌 Conclusion

This project demonstrates the integration of **database design and SQL analytics** to extract actionable insights from structured data. It showcases practical skills in relational modeling and query-based analysis relevant to data-driven roles.
