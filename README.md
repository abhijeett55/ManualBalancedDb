# ManualBalancedDb

<p align="center">
  <b>A lightweight relational database model with data storage powered by balanced-tree indexing.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Build-CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-Relational-336791?style=for-the-badge&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Indexing-Balanced%20Trees-success?style=for-the-badge" />
</p>

---

## 📖 Overview

**ManualBalancedDb** is a C++ project that implements a relational database model with data storage based on balanced-tree indexing.

The project explores fundamental database concepts, including table management, data insertion, record retrieval, and query processing.

Instead of relying entirely on an existing database management system, this project focuses on understanding how database operations can be implemented internally using data structures and a SQL-style query interface.

## ✨ Features

- **Table Management:** Create and drop database tables.
- **Table Listing:** Display the tables available in the database.
- **Data Insertion:** Insert records into existing tables.
- **Data Display:** Retrieve and display table contents.
- **Record Searching:** Search for records within tables.
- **Balanced-Tree Indexing:** Uses balanced-tree-based indexing for data storage and retrieval.
- **SQL-Style Queries:** Supports a set of SQL-inspired commands.

## 🧩 Supported Queries

The system currently supports the following operations:

| No. | Operation | Description |
|---|---|---|
| 1 | `SHOW TABLES` | Display available tables |
| 2 | `CREATE TABLE` | Create a new table |
| 3 | `INSERT INTO` | Insert records into a table |
| 4 | `DISPLAY TABLE` | Display table contents |
| 5 | `SEARCH INTO` | Search records in a table |
| 6 | `DROP TABLE` | Remove an existing table |

> **Note:** These are the supported operation names. Refer to the source code for the exact query syntax and accepted arguments.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| C++ | Core database implementation |
| Balanced Trees | Indexing and data organization |
| CMake | Build configuration |
| SQL Parser | Query parsing components |
| Git | Version control |

### Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,cmake,git" alt="C++, CMake and Git" />
</p>

## 🏗️ Core Concepts

### 1. Relational Database Model

The project follows a relational database approach in which data is organized into tables and manipulated through database operations.

### 2. Balanced-Tree Indexing

Balanced trees are used as the underlying indexing approach for organizing data.

Balanced-tree structures help maintain ordered data and support efficient search operations by keeping the tree height controlled as records are added or removed.

### 3. Query Processing

The system supports SQL-inspired commands for interacting with database tables.

The `sqlparser` component is part of the project structure and is used in the query-processing implementation.

## 📁 Project Structure

```text
ManualBalancedDb/
│
├── include/
│   └── ...
│
├── sqlparser/
│   └── ...
│
├── src/
│   └── ...
│
├── CMakeLists.txt
│
└── ReadMe.MD
```

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- C++ compiler (GCC/G++ or MSVC)
- CMake
- Git

Verify your installations:

```bash
g++ --version
cmake --version
git --version
```

### 1. Clone the Repository

```bash
git clone https://github.com/abhijeett55/ManualBalancedDb.git
```

### 2. Navigate to the Project

```bash
cd ManualBalancedDb
```

### 3. Configure the Project

```bash
cmake -S . -B build
```

### 4. Build the Project

```bash
cmake --build build --config Release
```

## 🚀 Usage

After building the project, execute the generated application according to its output location and command-line interface.

The database supports operations for creating tables, inserting records, displaying contents, searching records, listing tables, and dropping tables.

For the exact command format and execution examples, refer to the implementation in the `src/` and `sqlparser/` directories.

## 🎯 Learning Objectives

This project provides an opportunity to explore:

- Relational database fundamentals.
- Internal database operation implementation.
- Balanced-tree data structures and indexing.
- SQL-style query parsing.
- Table and record management.
- C++ application architecture.
- Building database-related systems from the ground up.

## 🛣️ Future Improvements

Potential enhancements for the project:

- [ ] Support additional SQL operations.
- [ ] Add `UPDATE` and conditional `DELETE` queries.
- [ ] Introduce primary-key and constraint handling.
- [ ] Support multiple data types.
- [ ] Implement transaction management.
- [ ] Add persistent storage and recovery mechanisms.
- [ ] Improve query validation and error handling.
- [ ] Add automated database operation tests.
- [ ] Provide query execution and indexing benchmarks.

## 🤝 Contributing

Suggestions, improvements, and bug reports are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit your changes.
5. Open a Pull Request.

## 📄 License

Add a license file to the repository if you intend to distribute the project under an open-source license.

---

<p align="center">
  <b>Built with C++ ❤️</b>
  <br/>
  <i>Understanding databases, one data structure at a time.</i>
</p>
