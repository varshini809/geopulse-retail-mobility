# GeoPulse: Hyper-Local Retail Mobility Analytics
## Project Report (Draft, Part 1)

Infotact Solutions Data Analytics Internship, Month 2 project
Team lead: Varshini
Status: draft. Results and conclusion will be added after Week 4.

## 1. Introduction
Retail chains often choose a new store location using static data like census
numbers. They do not see how people really move through a city during the day.
A new store can also take customers from the chain's own old store.
GeoPulse studies foot traffic around stores to support this decision.

## 2. Objective
- Understand when and where people move around store locations.
- Measure how many visitors of an existing store are also near a proposed store.
- Show the results in a Power BI dashboard for a store planner.

## 3. Data
Real phone location data is private, so our team created a mock dataset.
- gps_pings.csv: 50,000 location pings from 2,000 devices, for one day
  (12 Nov 2026). Columns: device_id, latitude, longitude, timestamp.
- stores.csv: 5 stores with store_id, store_name, lat, lon and status.
  Existing: STORE_A, STORE_C, STORE_D. Proposed: STORE_B, STORE_E.
- Data checks: no empty values, no fully duplicated rows, rows in time order.
- Points to confirm: 13 rows where the same device has two pings at the same
  second in different places, and the data covers only one day.

## 4. Tools and approach
- Tools: Python, SQL, Excel, Power BI and GitHub.
- Each store gets a 500 m area. A ping inside the area is counted as a
  possible visit. Distance is a straight-line distance, so it is approximate.
- Visitors are counted by unique device id.
- The overlap between an existing store and a proposed store is measured at
  500 m and 250 m, and for the morning hours.

## 5. Dashboard (version 1)
- Cards: Total Pings 50K, Total Unique Devices 2K, Avg Pings per Device 25,
  Morning Pings 22K, Peak Hour 8 AM.
- Column chart of pings by hour of day.
- Donut chart of pings by part of day.
- Table of the 5 stores with their status.
- Dark theme with cyan and purple accent colours.

## 6. Early observations
- Traffic has two peaks, at 8 to 9 AM and at 5 PM.
- Morning (5 AM to 12 PM) has about 44.7% of all pings.
- STORE_A and STORE_B are about 354 m apart, so their 500 m areas overlap.

## 7. Limits
- Mock data for one day only.
- Straight-line distance and a fixed radius are approximate.
- Overlap of visitors is not proof of lost sales.

## 8. Still to add
- Visitors per store per hour.
- Overlap results for STORE_A and STORE_B from the team's final analysis.
- Conclusion and recommendation.
