# SQL Testing

This project explores SQL queries and testing on a sample **Sports Database** using MySQL. It showcases:
- Designing tables with constraints and relationships  
- Performing CRUD operations with data validation  
- Retrieving and analysing data using SELECT, JOIN, GROUP BY, and subqueries  
- Testing error scenarios to ensure data integrity and constraint enforcement
  
---

## 📂 Repository Structure

- `System Analysis and DB Design/`
  - Documentation on the sample database design.
- `docs/`
  - Supporting diagrams (e.g., GRD, screenshots of query results)
- `.md` files for creating tables, inserting data, and running queries
  - Documentation of SQL testing in Markdown format
---

## 🔗 Quick Links

1. **Data Create, Insert, Update, and Delete**
   - Tables with constraints
   - Relationships and foreign keys
   - Data manipulation and CRUD testing for Customer, Staff, Facility, Merchandise, Orders, OrderMerch, and Booking
   - [View CREATE_INSERT_UPDATE_DELETE.md](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/CREATE_INSERT_UPDATE_DELETE.md)

2. **Basic Data Retrieval**
   - SELECT queries with filtering and ordering
   - [View SELECT_Queries.md)(https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/CREATE_INSERT_UPDATE_D](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/SELECT_Queries.md)
   - 
3. **GROUP BY Queries**
   - Aggregation examples (COUNT, SUM, AVG, MIN, MAX)
   - [View GROUP_BY_Queries.md](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/GROUP_BY_Queries.md)
     
4. **JOIN Queries**
   - Relational queries across multiple tables
   - Verifying correct query output and ensuring accurate joins and relationships
   - [View JOIN_Queries.md](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/JOIN_Queries.md)
     
5. **Subqueries**
   - Validating data integrity and verifying data relationships across multiple tables
   - Advanced SQL logic
   - [View Subquery.md](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/Subquery.md)
   
6. **Error Scenarios**
   - Negative testing and constraint validation:
     - Duplicate primary keys
     - Foreign key violations
     - Checking constraints (CHECK, NOT NULL, UNIQUE)
     - Invalid columns and data types
     - Invalid ENUM/status values
   - Screenshots included for results
   - [View db_Testing.md](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/db_Testing.md)
     
---

## 📊 GRD Diagram

The **Graphical Relational Diagram (GRD)** for the database is available here:


[View Full-Size GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png)

---

## Notes

- The testing covers **valid and invalid scenarios** to demonstrate enforcement of data integrity, constraints, and relational logic.
- Screenshots of DBeaver output are included to provide visual validation of each scenario.
  
---

All queries executed and verified in DBeaver using the Sports sample database.

---
