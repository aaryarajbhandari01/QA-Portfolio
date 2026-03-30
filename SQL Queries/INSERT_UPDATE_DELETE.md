### ✏️ CREATE/ INSERT / UPDATE / DELETE Queries

The following .sql files contain scripts for modifying the example database (Sports) using MySQL.
(Find the GRD for Database here)
- Create Table:
- Insert Table:
- Update Table:
- Delete Table:
  
## Sample output captured from DBeaver. 

<details>
  <summary>Full Insert Queries for All Tables</summary>
  
## Insert Customer

```sql
INSERT INTO Customer (customerID, fName, lName, email, age, phoneNo) VALUES
(1, 'Alice', 'Smith', 'alice.smith@email.com', 28, '0412345678'),
(2, 'Bob', 'Johnson', 'bob.johnson@email.com', 35, '0423456789'),
(3, 'Charlie', 'Lee', 'charlie.lee@email.com', 22, '0434567890');
```


## Insert Staff
```sql
INSERT INTO Staff (staffID, fName, lName, role, salary, phoneNo) VALUES
(101, 'David', 'Brown', 'Trainer', 60000, '0456789012'),
(102, 'Eva', 'Davis', 'Reception', 45000, '0467890123');
```

## Insert Manage
```sql
INSERT INTO Manager (staffID, department) VALUES
(101, 'Fitness'),
(102, 'Front Desk');
```

## Insert Facility
```sql
INSERT INTO Facility (facilityID, facilityName, location, description, requirement, price) VALUES
(1, 'Gym', 'Building A', 'Fully equipped gym', 'Membership', 50),
(2, 'Swimming Pool', 'Building B', 'Indoor pool', 'Swim cap', 30),
(3, 'Yoga Studio', 'Building C', 'Peaceful yoga studio', 'Yoga mat', 20);
```

## Insert Merchandise
```sql
INSERT INTO Merchandise (merchID, merchName, description, price) VALUES
(1, 'Protein Powder', 'Chocolate flavor, 1kg', 60),
(2, 'Yoga Mat', 'Eco-friendly', 25),
(3, 'Gym Towel', 'Soft cotton towel', 15);
```
## Insert Orders

```sql
INSERT INTO Orders (orderID, status, orderDate, customerID) VALUES
(1, 'pending', '2026-03-01', 1),
(2, 'confirm', '2026-03-05', 2),
(3, 'cancelled', '2026-03-10', 3);
```

## Insert OrderMerch

```sql
INSERT INTO OrderMerch (orderID, merchID, qty) VALUES
(1, 1, 2),
(1, 3, 1),
(2, 2, 1),
(3, 1, 1),
(3, 2, 2);
```

</details>


## Insert Booking

```sql
INSERT INTO Booking (bookingDate, bookingTime, bStatus, facilityID, customerID, staffID) VALUES
('2026-03-15', '10:00:00', 'confirm', 1, 1, 101),
('2026-03-16', '12:00:00', 'pending', 2, 2, 102),
('2026-03-17', '14:00:00', 'cancelled', 3, 3, 101);
```
<img width="642" height="369" alt="Inset Data into Bookings" src="https://github.com/user-attachments/assets/8aed3400-e2d1-43ea-b8cb-c24b936788e9" />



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
