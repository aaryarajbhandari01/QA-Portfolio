# Subqueries 

### Finding Missing Relationships
The following example subqueries use the result of one query as input in another. In testing, it is useful when validating data integrity, implementing complex test conditions, and verifying data relationships across multiple tables

The queries below use the example database (Sports) using MySQL ([View GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png)) to identify:

## Facilities booked more than once
```sql
SELECT facilityName
FROM Facility
WHERE facilityID IN (
    SELECT facilityID
    FROM Booking
    GROUP BY facilityID
    HAVING COUNT(*) > 1
);
```

<img width="1082" height="568" alt="image" src="https://github.com/user-attachments/assets/938d98bd-1f11-42d8-a367-da89207d68da" />

---

## Facilities with no bookings
```sql
SELECT facilityName
FROM Facility
WHERE facilityID NOT IN (
    SELECT facilityID
    FROM Booking
);
```

<img width="650" height="410" alt="image" src="https://github.com/user-attachments/assets/5f2c49c5-747c-48f2-97bd-17515c82f8ba" />


---

## Customers who ordered a specific merchandise item
```sql
SELECT fName, lName
FROM Customer
WHERE customerID IN (
    SELECT o.customerID
    FROM `Orders` o
    JOIN OrderMerch om ON o.orderID = om.orderID
    WHERE om.merchID = 1
);
```

<img width="528" height="345" alt="Screenshot 2026-03-30 at 4 26 17 pm" src="https://github.com/user-attachments/assets/96f09333-ef84-4227-8fcd-e3de1ff1aa65" />

---
