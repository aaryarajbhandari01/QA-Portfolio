### ✏️ CREATE/ INSERT / UPDATE / DELETE Queries

The following .sql files contain scripts for modifying the example database (Sports) using MySQL.
[View GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png)
  
## Sample output captured from DBeaver. 

## Create Query

<details>
  <summary> Create Queries for All Other Tables</summary>

  ```sql


CREATE TABLE Customer (
    customerID INT PRIMARY KEY,
    fName VARCHAR(15),
    lName VARCHAR(15),
    email VARCHAR(35) UNIQUE,
    age INT,
    phoneNo VARCHAR(15) NOT NULL
);

CREATE TABLE Staff (
    staffID INT PRIMARY KEY,
    fName VARCHAR(15),
    lName VARCHAR(15),
    role VARCHAR(15),
    salary DECIMAL CHECK(salary > 0),
    phoneNo VARCHAR(15)
);

CREATE TABLE Manager (
    staffID INT PRIMARY KEY,
    department VARCHAR(15),
    FOREIGN KEY (staffID) REFERENCES Staff(staffID)
);

CREATE TABLE Facility (
    facilityID INT PRIMARY KEY,
    facilityName VARCHAR(30) NOT NULL,
    location VARCHAR(15),
    description VARCHAR(250),
    requirement VARCHAR(30),
    price INT NOT NULL
);

-- Merchandise Table
CREATE TABLE Merchandise (
    merchID INT PRIMARY KEY,
    merchName VARCHAR(15) NOT NULL,
    description VARCHAR(250),
    price INT
);

-- Order Table
CREATE TABLE Orders (
    orderID INT PRIMARY KEY,
    status VARCHAR(15) CHECK (status IN ('pending', 'confirm', 'cancelled')),
    orderDate DATE,
    customerID INT,
    FOREIGN KEY (customerID) REFERENCES Customer(customerID)
);

-- OrderMerch Table
CREATE TABLE OrderMerch (
    orderID INT,
    merchID INT,
    qty INT,
    PRIMARY KEY(orderID, merchID),
    FOREIGN KEY (orderID) REFERENCES Orders(orderID),
    FOREIGN KEY (merchID) REFERENCES Merchandise(merchID)
);

  ```
</details>

## Create Booking

```sql
CREATE TABLE Booking (
    bookingDate DATE,
    bookingTime TIME,
    bStatus VARCHAR(15) CHECK(bStatus IN ('pending', 'confirm', 'cancelled')),
    facilityID INT,
    customerID INT,
    staffID INT,
    PRIMARY KEY(bookingDate, bookingTime, facilityID, customerID, staffID),
    FOREIGN KEY (facilityID) REFERENCES Facility(facilityID),
    FOREIGN KEY (customerID) REFERENCES Customer(customerID),
    FOREIGN KEY (staffID) REFERENCES Staff(staffID)
);
```
---
- The Booking table uses a composite primary key consisting of bookingDate, bookingTime, facilityID, customerID, and staffID to ensure that each booking is uniquely identified by its real-world attributes. This prevents duplicate bookings for the same facility, customer, and staff at the same time. Using a composite key avoids unnecessary surrogate IDs while enforcing data integrity naturally. However, for a complex system and a big database, a surrogate key can be used for simplicity.
---


## Example Insert 

<details>
  <summary> Insert Queries for All Other Tables</summary>
  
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

---
- Note: Data for the parent table (Customer, Staff, Merchandise, Facility) has to be inserted before the child tables (Orders, OrderMerch, Booking) as they reference them.
---

## Example Update

```sql
UPDATE Booking
SET bStatus = 'confirm'
WHERE bStatus = 'pending';
```
<img width="632" height="325" alt="Update Booking" src="https://github.com/user-attachments/assets/16e5aa1c-b699-42ba-9e03-1bb927574429" />

---

## Example Delete
```sql
DELETE FROM Booking
WHERE bStatus = 'cancelled';
```
<img width="400" height="275" alt="Delete Query Booking" src="https://github.com/user-attachments/assets/d0c42d56-ac72-46d6-997a-b8bbd0fb6868" />

