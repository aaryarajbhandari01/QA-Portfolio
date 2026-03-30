# Testing Database

The following queries test the SQL error scenarios and constraint enforcement in the Sports Database.
[View GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png)

**Tested Constraints & Scenarios:**
- Duplicate Primary Key
- Foreign Key Violation
- CHECK Constraint Violation
- NULL Violation
- Invalid Column Reference
- Data Type Violation
- Invalid ENUM Value

### Invalid Queries & Constraint Testing

## 1. Duplicate Primary Key
**Scenario:** Attempting to insert a customer with an existing customerID
  
```sql
INSERT INTO Customer 
VALUES (1, 'Duplicate', 'User', 'dup@email.com', 25, '0400000000');
```

**Expected**: Error – Duplicate entry '1' for key 'PRIMARY'.

**Result**: Primary key uniqueness has been enforced.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>

<img width="598" height="338" alt="Screenshot 2026-03-30 at 4 37 01 pm" src="https://github.com/user-attachments/assets/3a455390-bd10-4822-b135-72204e16872c" />

</details>

---

## 2. Foreign Key Violation
**Scenario:** Inserting a booking with a non-existing customer, staff, and facility ID.
  
```sql
INSERT INTO Booking 
VALUES ('2026-03-26', '11:00:00', 'confirm', 99, 99, 99);
```

**Expected**: Error – Cannot add or update a child row: a foreign key constraint fails.

**Result**: Foreign key integrity has been maintained.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>

<img width="629" height="343" alt="Screenshot 2026-03-30 at 4 40 37 pm" src="https://github.com/user-attachments/assets/cf03ca75-c597-4b42-96cb-4bcbd39f5b98" />

</details>

---

## 3. CHECK Constraint Violation
**Scenario:** Inserting a staff member with a negative salary

```sql
INSERT INTO Staff 
VALUES (3, 'Test', 'User', 'Trainer', -5000, '0400000000');
```

**Expected**: Error – CHECK constraint failed.

**Result**: Column level data validation has been enforced.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>

<img width="656" height="291" alt="Screenshot 2026-03-30 at 4 43 35 pm" src="https://github.com/user-attachments/assets/9e8602d9-090e-4dcb-9946-34f23d0e5c1d" />

</details>

---

## NULL Violation
**Scenario:** Inserting NULL into a NOT NULL column
  
```sql
INSERT INTO Customer (customerID, fName) 
VALUES (NULL, 'Invalid');
```

**Expected**: Error – Column 'customerID' cannot be null.

**Result**: NOT NULL enforcement works.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>
  
<img width="606" height="238" alt="Screenshot 2026-03-30 at 4 44 22 pm" src="https://github.com/user-attachments/assets/8a2b2b41-7a0c-42dc-9a33-e116530e8ca2" />

</details>

---

## Invalid Column
**Scenario:** Selecting a non-existent column

```sql
SELECT non_existing_column 
FROM Customer;
```

**Expected**: Error – Unknown column 'non_existing_column' in 'field list'.

**Result**: Query validation.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>

<img width="606" height="215" alt="Screenshot 2026-03-30 at 4 46 35 pm" src="https://github.com/user-attachments/assets/526d2d96-4706-4581-b6ac-a5ad64b49c77" />

</details>

---

## Invalid Data Type
**Scenario:** Inserting a string into an integer column

```sql
INSERT INTO Staff (staffID, fName, lName, role, salary, phoneNo) 
VALUES ('ABC', 'John', 'Doe', 'Trainer', 50000, '0412345678');
```

**Expected**: Error – Incorrect integer value: 'ABC' for column 'staffID'.

**Result**: Data type constraint enforced.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>

<img width="619" height="244" alt="Screenshot 2026-03-30 at 4 50 46 pm" src="https://github.com/user-attachments/assets/6313f547-173e-486f-bca0-4def96207bcb" />

</details>

---

## CHECK Constraint on ENUM Values
**Scenario:** Inserting an invalid booking status

```sql
INSERT INTO Booking (bookingDate, bookingTime, bStatus, facilityID, customerID, staffID) 
VALUES ('2026-03-27', '09:00:00', 'rescheduled', 1, 1, 101);
```

**Expected**:  Error – CHECK constraint failed.

**Result**: Only valid values for enumerated data are allowed.

<details>
  <summary>Click to expand/collapse SQL Attachment</summary>

<img width="629" height="311" alt="Screenshot 2026-03-30 at 4 52 46 pm" src="https://github.com/user-attachments/assets/46d539c5-fdd9-4e47-b065-db81ef7a9a36" />

</details>

---
