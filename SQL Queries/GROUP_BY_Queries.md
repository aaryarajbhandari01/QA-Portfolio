# 📊 GROUP BY Queries

### Aggregation & Analysis
The following example queries extract insights across entities of the example database (Sports) using MySQL [View GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png).

## 1. Total order per Customer

```sql
SELECT customerID, COUNT(*) AS total_orders
FROM Orders
GROUP BY customerID;
```

<img width="1204" height="614" alt="image" src="https://github.com/user-attachments/assets/435464df-1388-4fb1-b61b-0254aee7f1a1" />

---

## 2. Bookings for a specific time slot on a specific date per customer

```sql
SELECT COUNT(customerID) AS Booking_Count, customerID
FROM Booking
WHERE bookingDate = '2026-03-25'
  AND bookingTime = '10:00:00'
GROUP BY customerID;
```

<img width="1100" height="712" alt="image" src="https://github.com/user-attachments/assets/8d893d36-c5f3-495a-9f18-cab04663caba" />

---

## 3. Salary statistics and staff name

```sql
SELECT
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    AVG(salary) AS avg_salary,
    CONCAT(fName, ' ', lName) AS Staff_Name
FROM
    Staff
GROUP BY
    fName, lName;
```

<img width="1236" height="626" alt="image" src="https://github.com/user-attachments/assets/bba007ed-7e6e-4bad-b126-f57893758df7" />


---

## Query 4. Total merchandise revenue

```sql
SELECT SUM(m.price * om.qty) AS total_revenue, m.merchID
FROM OrderMerch om
JOIN Merchandise m ON om.merchID = m.merchID
GROUP BY merchID;
```

<img width="1300" height="612" alt="image" src="https://github.com/user-attachments/assets/7f04f39d-7975-42b8-a960-4cd3ab9504a4" />

---

## Query 5. Bookings per facility

```sql
 SELECT f.facilityName,
       COUNT(b.bookingDate) AS total_bookings
FROM Booking b
JOIN Facility f ON b.facilityID = f.facilityID
GROUP BY f.facilityName;
```

<img width="1238" height="728" alt="image" src="https://github.com/user-attachments/assets/8cfcb398-e64d-4e03-ab56-3284a90d85a9" />

---


