# Astra Query Language (AQL) & Mini-DB Engine

A lightweight C++ relational database engine featuring Astra Query Language (AQL), primary key constraints, and conditional querying. Developed as part of the Compiler Design Lab (CS-315) at NIT Hamirpur.

## 🚀 Key Features
* **Custom Syntax:** Uses unique `::` delimiters and `->` operators for data manipulation.
* **CRUD Operations:** Supports `new` (Create), `add` (Insert), `print` (Select), `update`, and `remove` (Delete).
* **Data Persistence:** Capability to export and save the database state to a file.
* **Logical Filtering:** Supports complex queries using `&&` (AND) and `||` (OR) operators.

## 📋 AQL Syntax Examples


| Operation | Command Example |
| :--- | :--- |
| **Create Table** | `new students :: primary int id, string 20 name, float gpa` |
| **Insert Data** | `add students :: [1, "Student Name", 9.0]` |
| **Query Data** | `print students :: gpa > 8.5 && id == 1` |
| **Update** | `update students :: id == 1 -> gpa = 9.5` |
| **Delete** | `remove students :: id == 1` |
