# 📚 Library Management System | MySQL

<p align="center">
  <b>A Relational Database Project using MySQL</b>
</p>

<p align="center">
  🗄️ Database Design • 🔗 Relationships • 📊 SQL Analysis
</p>

---

## 📌 Project Overview

The **Library Management System** is a relational database project developed using **MySQL Workbench**.

This project demonstrates database design, table relationships, data manipulation, and practical SQL queries to manage books, authors, categories, members, librarians, borrowings, and fines.

It also explores real-world library operations through SQL analysis and reporting queries.

## 🎯 Project Objectives

The main objectives of this project are:

- 📖 Manage books and author information.
- 🏷️ Organize books into different categories.
- 👥 Maintain library member and librarian records.
- 🔄 Track book borrowings and returns.
- ⏰ Identify overdue books.
- 💰 Manage fines and payment status.
- 📊 Perform analytical queries to extract meaningful insights.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| MySQL | Database management |
| MySQL Workbench | Database development |
| SQL | Querying and data analysis |
| RDBMS | Relational database design |

## 🗺️ Database Schema

The database follows a relational structure with primary keys and foreign keys to establish relationships between tables.

**Main relationships:**
- Books are connected to Authors and Categories.
- Borrowings connects Books, Members, and Librarians.
- Fines are connected to Borrowings through a foreign key.

## 📋 Database Tables

The database consists of seven main tables:

| Table Name | Description |
|---|---|
| Authors | Stores author information and country |
| Categories | Stores book categories and descriptions |
| Books | Stores book details, publication year, and copy availability |
| Members | Stores library member information |
| Librarians | Stores librarian information |
| Borrowings | Tracks issued books, due dates, and return dates |
| Fines | Stores fines and payment status |

## 📊 Project Data

The project includes sample records across the following tables:

| Table | Records |
|---|---:|
| Authors | 100 |
| Categories | 15 |
| Books | 100 |
| Members | 100 |
| Librarians | 10 |
| Borrowings | 50 |
| Fines | 20 |

**Total sample records: 395**

## 🔑 SQL Concepts & Skills Practiced

### 1️⃣ Database & Table Design
- CREATE DATABASE
- USE
- CREATE TABLE
- Primary Keys
- Foreign Keys
- NOT NULL
- UNIQUE
- ALTER TABLE

### 2️⃣ Data Manipulation & Retrieval
- INSERT INTO
- SELECT
- WHERE
- ORDER BY
- LIMIT

### 3️⃣ Aggregate Functions
- COUNT()
- SUM()
- AVG()
- MAX()
- GROUP BY
- HAVING

### 4️⃣ Joins
- INNER JOIN
- LEFT JOIN

Used to retrieve related information from multiple tables.

### 5️⃣ Subqueries

Used to identify:
- Books above the average number of copies.
- Books with the highest number of copies.
- Members who have borrowed books.
- Books that have never been borrowed.
- Members with the highest borrowing activity.

### 6️⃣ Common Table Expressions (CTEs)

Used through WITH clauses for:
- Category summaries.
- Fine summaries.

### 7️⃣ Date Functions

- YEAR()
- CURDATE()
- DATEDIFF()

Used for membership-year analysis, identifying overdue books, and calculating late-return days.

### 8️⃣ Window Functions

- RANK()
- ROW_NUMBER()

Used for:
- Ranking books by total copies.
- Ranking members by borrowing activity.

### 9️⃣ Views

Two reusable database views were created:

- **BookDetails** – Combines book information with related details.
- **BorrowingDetails** – Combines borrowing information from related tables.

## 🔍 SQL Analysis & Business Questions

This project answers practical questions related to library operations:

📚 **Book Analysis**
- What is the total number of books?
- How many copies are available?
- How many copies are currently borrowed?
- Which books are the newest?
- Which books have never been borrowed?

👥 **Member Analysis**
- Which members have never borrowed a book?
- Which members have borrowed more than one book?
- Which members borrowed the most books?

📊 **Borrowing Analysis**
- What are the top 5 most-borrowed books?
- Which categories contain more than 5 books?
- Which books are currently overdue?
- How many days late was a returned book?

💰 **Fine Analysis**
- What is the total amount of paid fines?
- What is the total amount of unpaid fines?

## 🚀 How to Run the Project

Follow these steps to execute the project:

1. Install MySQL and MySQL Workbench.
2. Clone or download this repository.
3. Open `library.sql` in MySQL Workbench.
4. Execute the SQL script from the beginning.
5. The `library_management` database and its tables will be created.
6. Sample data will be inserted into the tables.
7. Execute the analysis queries to explore the database.

**Note:** Execute the SQL script in the intended order because tables have foreign-key dependencies.

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing relational databases.
- Creating normalized and connected tables.
- Implementing primary and foreign key relationships.
- Writing SQL queries for real-world scenarios.
- Joining multiple tables.
- Performing data aggregation and analysis.
- Using subqueries and CTEs.
- Applying SQL window functions.
- Creating reusable database views.
- Working with date functions and overdue calculations.

## 🔮 Future Improvements

Possible enhancements for this project include:

- Adding stored procedures for common library operations.
- Implementing triggers for automatic fine calculation.
- Adding indexes for query performance optimization.
- Developing a frontend application connected to the database.
- Building a reporting dashboard using the database.

## 👩‍💻 Author

**Chethna**

🎯 Aspiring Data Analyst 

**Technical Skills:** MySQL | SQL | Excel | Data Analysis

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

