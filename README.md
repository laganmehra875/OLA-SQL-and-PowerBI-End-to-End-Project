# OLA Ride-Hailing Data Analytics (SQL & Power BI)

End-to-end data analytics project analyzing OLA ride booking data (`bookings-100000-rows` / `July`) using **SQL** for business metric extraction and **Power BI** for interactive dashboard reporting.

## Project Structure

```mermaid
flowchart LR
    Repo["OLA-SQL-and-PowerBI-End-to-End-Project"]

    Repo --> PBIX["OLA Project End to End.pbix — Power BI Dashboard"]
    Repo --> DOCX["SQL Question and Query.docx — 8 SQL Views"]
    Repo --> CSV["Bookings-100000-Rows.csv — Sample Query Output"]
    Repo --> PPT["OLA_Project_Presentation.pptx — 10-Slide Project Deck"]
    Repo --> SHOTS["screenshots/ — 5 Dashboard Page Images"]
    Repo --> META["README.md & .gitignore — Docs & Git Config"]

    PBIX --> P1["overall — Volume & Status KPIs"]
    PBIX --> P2["vehicle — 7 Vehicle Categories"]
    PBIX --> P3["Revenue — Payments & Top 5 Customers"]
    PBIX --> P4["Cancellation — Customer & Driver Reasons"]
    PBIX --> P5["Riding — Driver & Rider Ratings"]
```

## Power BI Dashboard Overview

The Power BI report ([`OLA Project End to End.pbix`](./OLA%20Project%20End%20to%20End.pbix)) is built on the `July` bookings table and organized into **5 interactive pages** with `Date` slicers and page navigation buttons:

1. **`overall`** — High-level booking volume and value KPIs (`Booking_ID` count, `Booking_Value` total), **Ride Volume Over Time** line chart by `Date`, and **Booking Status Break Down** pie chart (`Booking_Status`).
2. **`vehicle`** — Performance cards across the 7 vehicle categories (**Prime Sedan**, **Prime SUV**, **Prime Plus**, **Mini**, **Auto**, **Bike**, **eBike**) tracking total `Booking_Value`, total `Ride_Distance`, and average `Ride_Distance` (filtered for successful rides).
3. **`Revenue`** — **Revenue By Payment Method** (`Payment_Method` vs. `Booking_Value`), ride distance trend by `Date`, and a **Top 5 Customer** table ranked by booking value.
4. **`Cancellation`** — Summary KPI cards (**Total Booking**, **Success Booking**, **Cancelled Booking**, and **Cancelled Rate** using `Canceled Percentage`) alongside pie charts for **Cancelled Ride By Customer** (`Canceled_Rides_by_Customer`) and **Cancelled Ride By Driver** (`Canceled_Rides_by_Driver`).
5. **`Riding`** — Side-by-side **Driver Ratings** (`Avg(Driver_Ratings)`) and **Rider Ratings** (`Avg(Customer_Rating)`) cards broken down by all 7 vehicle types.

## Dashboard Screenshots

### 1. Overall
![Overall Dashboard](./screenshots/01-overall-dashboard.jpg)

### 2. Vehicle Type
![Vehicle Type Dashboard](./screenshots/02-vehicle-type-dashboard.jpg)

### 3. Revenue
![Revenue Dashboard](./screenshots/03-revenue-dashboard.jpg)

### 4. Cancellation
![Cancellation Dashboard](./screenshots/04-cancellation-dashboard.jpg)

### 5. Ratings (`Riding`)
![Ratings Dashboard](./screenshots/05-ratings-dashboard.jpg)

## SQL Business Questions & Queries

The queries documented in [`SQL Question and Query.docx`](./SQL%20Question%20and%20Query.docx) create reusable SQL views against the `` `bookings-100000-rows` `` table:

1. **Retrieve all successful bookings**
   ```sql
   CREATE VIEW Successful_booking AS
   SELECT *
   FROM `bookings-100000-rows`
   WHERE Booking_Status = 'Success';
   ```

2. **Find the average ride distance for each vehicle type**
   ```sql
   CREATE VIEW Avg_ride_distance AS
   SELECT Vehicle_Type, AVG(Ride_Distance) AS `Ride Distance`
   FROM `bookings-100000-rows`
   GROUP BY Vehicle_Type;
   ```

3. **Get the total number of cancelled rides by customers**
   ```sql
   CREATE VIEW cancelled_ride_by_customers AS
   SELECT COUNT(Canceled_Rides_by_Customer) AS cancelled_ride_by_customer
   FROM `bookings-100000-rows`;
   ```

4. **List the top 5 customers who booked the highest number of rides**
   ```sql
   CREATE VIEW top_5_customers AS
   SELECT Customer_ID, COUNT(Booking_ID) AS total_rides
   FROM `bookings-100000-rows`
   GROUP BY Customer_ID
   ORDER BY total_rides DESC
   LIMIT 5;
   ```

5. **Get the number of rides cancelled by drivers due to personal and car-related issues**
   ```sql
   CREATE VIEW canclled_by_driver AS
   SELECT COUNT(*) AS "cancelled by Driver"
   FROM `bookings-100000-rows`
   WHERE Canceled_Rides_by_Driver = 'Personal & Car related issue';
   ```

6. **Find the maximum and minimum driver rating for Prime Sedan bookings**
   ```sql
   CREATE VIEW maxium_and_minimum_driver_rating AS
   SELECT Vehicle_Type,
          MAX(Driver_Ratings) AS Maximum_Rating,
          MIN(Driver_Ratings) AS Minimum_Rating
   FROM `bookings-100000-rows`
   WHERE Vehicle_Type = 'Prime Sedan';
   ```

7. **Retrieve all rides where payment was made using UPI**
   ```sql
   CREATE VIEW payments_using_UPI AS
   SELECT *
   FROM `bookings-100000-rows`
   WHERE Payment_Method = 'UPI';
   ```

8. **Find the average customer rating per vehicle type**
   ```sql
   CREATE VIEW customer_rating_vehicle_type AS
   SELECT Vehicle_Type, AVG(Customer_Rating) AS Avg_customer_rating
   FROM `bookings-100000-rows`
   GROUP BY Vehicle_Type;
   ```

## Average Ride Distance Output (`Bookings-100000-Rows.csv`)

| Vehicle Type | Avg Distance |
| --- | ---: |
| Prime Sedan | 15.76 |
| Bike | 15.53 |
| Prime SUV | 15.27 |
| eBike | 15.58 |
| Mini | 15.51 |
| Prime Plus | 15.51 |
| Auto | 15.53 |

## How to Use

1. **Power BI Report**: Open `OLA Project End to End.pbix` in [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (or upload it to [app.powerbi.com](https://app.powerbi.com)) to explore all 5 dashboard pages and interactive `Date` slicers.
2. **Project Presentation**: Open [`OLA_Project_Presentation.pptx`](./OLA_Project_Presentation.pptx) for a 10-slide executive summary covering KPIs, SQL views, dashboard pages, and recommendations.
3. **SQL Queries**: Import your full OLA bookings dataset into MySQL as table `` `bookings-100000-rows` `` and run the `CREATE VIEW` statements from `SQL Question and Query.docx` (or the SQL section above).
