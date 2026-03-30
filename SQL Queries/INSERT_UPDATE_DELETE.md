### ✏️ CREATE/ INSERT / UPDATE / DELETE Queries

The following .sql files contain scripts for modifying the example database (Sports) using MySQL.
(Find the GRD for Database here)
- Create Table:
- Insert Table:
- Update Table:
- Delete Table:
  
### Sample output captured from DBeaver. 

## Insert Customer

INSERT INTO Customer (customerID, fName, lName, email, age, phoneNo) VALUES
(1, 'Alice', 'Smith', 'alice.smith@email.com', 28, '0412345678'),
(2, 'Bob', 'Johnson', 'bob.johnson@email.com', 35, '0423456789'),
(3, 'Charlie', 'Lee', 'charlie.lee@email.com', 22, '0434567890');



## Insert Staff
```sql
INSERT INTO Staff VALUES
(1, 'David', 'Brown', 'Trainer', 65000, '0412333444'),
(2, 'Emma', 'Davis', 'Receptionist', 50000, '0412444555');
```

## Insert Booking
```sql
INSERT INTO Booking VALUES
('2026-03-25', '09:00:00', 'cancelled', 1, 1, 1),
('2026-03-25', '10:00:00', 'confirm', 2, 2, 2);
```

## Example Update
```sql
UPDATE Booking
SET bStatus = 'confirm'
WHERE bStatus = 'pending';
```

## Example Delete
```sql
DELETE FROM Booking
WHERE bStatus = 'cancelled';
```
