# 📄 SELECT Queries

### Basic Data Retrieval, Filtering, Ordering
The following queries demonstrate simple retrieval, filtering with conditions, and ordering results for the Sports DB. 
[View GRD Diagram](https://github.com/aaryarajbhandari01/QA-Portfolio/blob/main/SQL%20Queries/docs/GRD.png)



## 1. List all customers ordered by last name

```sql
SELECT fName, lName, email
FROM Customer
ORDER BY lName ASC;
```

<img width="1284" height="572" alt="image" src="https://github.com/user-attachments/assets/3389bebc-c3c3-4ca8-973e-b05122836b65" />

---

## 2. Facility count

```sql
SELECT COUNT(*) AS total_facilities 
FROM Facility;
```

<img width="1278" height="558" alt="image" src="https://github.com/user-attachments/assets/56561143-36f5-4595-9edc-dfe80247afa9" />

---

## 3. Facilities with requirements and prices

```sql
SELECT facilityName as Facility, requirement, price 
FROM Facility;
```

<img width="1284" height="542" alt="image" src="https://github.com/user-attachments/assets/80aa3088-4445-425c-9dc0-447d4d28f42d" />

---

## 4. Merchandise with price inder $30

```sql
SELECT merchName, price
FROM Merchandise
WHERE price < 30;
```

<img width="1246" height="590" alt="image" src="https://github.com/user-attachments/assets/78eb8709-7514-4ce4-b74b-85a6627b2abc" />

---

## 5. Bookings on Monday

```sql
SELECT *
FROM Booking
WHERE DAYOFWEEK(bookingDate) = 2;
```

<img width="1150" height="564" alt="image" src="https://github.com/user-attachments/assets/85be5e8b-769d-423a-a9b1-70f339dd03d2" />

---

## 6. Confirmed bookings for a specific facility ordered by date and time

```sql
SELECT bookingDate, bookingTime, customerID, staffID
FROM Booking
WHERE facilityID = 1 AND bStatus = 'confirm'
ORDER BY bookingDate, bookingTime;
```

<img width="1280" height="644" alt="image" src="https://github.com/user-attachments/assets/88bde569-8e37-4753-b7f6-f2d30e36a509" />

---

## 7. Booking count for specific date/time 

```sql
SELECT COUNT(customerID) AS Booking_Count
FROM Booking
WHERE bookingDate = '2026-03-25'
  AND bookingTime = '10:00:00';
```

<img width="1212" height="620" alt="image" src="https://github.com/user-attachments/assets/a499c9eb-350f-4079-94ca-fa30b13afd7e" />

---



