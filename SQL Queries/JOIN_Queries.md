# JOIN Queries

### Relational Logic Across Multiple Tables
The queries below in the Sports sample database explore relationships across tables.
[View GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png)

## 1. Average age of customers with bookings
```sql
SELECT AVG(age) AS AverageAge
FROM Customer c
JOIN Booking b ON c.customerID = b.customerID
WHERE b.bookingDate = '2026-03-25';
```

<img width="902" height="444" alt="image" src="https://github.com/user-attachments/assets/5674da6d-10ce-4b5a-b869-b1618c329b43" />

---

## 2. Customer bookings and orders (VIEW)
```sql
CREATE VIEW cus_booking_order AS
SELECT c.customerID, c.fName, c.lName, b.bookingDate, o.orderDate
FROM Customer c
LEFT JOIN Booking b ON c.customerID = b.customerID
LEFT JOIN Orders o ON c.customerID = o.customerID;

SELECT * FROM cus_booking_order;
```

<img width="1634" height="884" alt="image" src="https://github.com/user-attachments/assets/c3c29e87-ded6-44c1-b302-24805d301601" />

### Created View:
  <img width="466" height="302" alt="image" src="https://github.com/user-attachments/assets/c774b52b-f4c9-4662-9037-704768f54373" />

- Note: The above view combines customer booking and order information into a single cus_booking_order view for easier reporting.
---

## 3. Customers with bookings or orders on Monday
```sql
SELECT DISTINCT c.fName, c.lName 
FROM Customer c 
LEFT JOIN Booking b ON c.customerID = b.customerID 
LEFT JOIN Orders o ON c.customerID = o.customerID 
WHERE DAYOFWEEK(b.bookingDate) = 2 OR DAYOFWEEK(o.orderDate) = 2;
```

<img width="1270" height="600" alt="image" src="https://github.com/user-attachments/assets/cb6d24e0-b4b8-45e6-888b-59a56e1d71a1" />

---

## 4. Customers with unconfirmed bookings
```sql
SELECT c.fName, c.lName, b.bStatus
FROM Booking b
JOIN Customer c ON b.customerID = c.customerID
WHERE b.bStatus != 'confirm';
```

<img width="1024" height="542" alt="image" src="https://github.com/user-attachments/assets/479c1ffb-fff8-4e40-88f2-be1e59787028" />


---

## 5. Merchandise ordered by customer 1
```sql
SELECT c.fName, c.lName, m.merchName, om.qty
FROM OrderMerch om
JOIN Orders o ON om.orderID = o.orderID
JOIN Merchandise m ON om.merchID = m.merchID
JOIN Customer c ON o.customerID = c.customerID
WHERE c.customerID = 1;
```

<img width="1180" height="784" alt="image" src="https://github.com/user-attachments/assets/53095976-520d-4f66-b873-43d3374576d0" />

---


