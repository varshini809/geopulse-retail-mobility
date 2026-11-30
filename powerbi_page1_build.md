# GeoPulse: Power BI Page 1 Build Notes

Owner: Varshini (team lead, Power BI)
Page: Overview
Data: gps_pings.csv and stores.csv from the team (loaded as CSV files)

## Steps done
1. Loaded gps_pings.csv and stores.csv with Get Data > Text/CSV.
2. In Power Query, set the data types:
   - timestamp = Date/Time
   - latitude and longitude = Decimal Number
3. Added two calculated columns in the gps_pings table:
```
Hour of Day = HOUR(gps_pings[timestamp])

Part of Day =
SWITCH(
    TRUE(),
    gps_pings[Hour of Day] >= 5 && gps_pings[Hour of Day] < 12, "Morning",
    gps_pings[Hour of Day] >= 12 && gps_pings[Hour of Day] < 17, "Afternoon",
    "Evening / Night"
)
```
4. Created the measures:
```
Total Pings = COUNTROWS(gps_pings)
Total Unique Devices = DISTINCTCOUNT(gps_pings[device_id])
Avg Pings per Device = DIVIDE([Total Pings], [Total Unique Devices])
Peak Hour =
MAXX(TOPN(1, VALUES(gps_pings[Hour of Day]), [Total Pings]), gps_pings[Hour of Day])
```

## Visuals on page 1
- 4 cards: Total Pings, Total Unique Devices, Avg Pings per Device, Peak Hour
- Column chart: Total Pings by Hour of Day
- Donut chart: Total Pings by Part of Day
- One colour theme with light and dark shades

## What I checked
- Total Pings and Total Unique Devices match the numbers from the data review.
- The hourly chart shows a morning peak and an evening peak.

## Pending
- Store-level visitors need the store visits file from the team
  (pings inside each store's 500 m area).
- Store slicer, map, navigation bar and bookmarks.
- Pages 2 and 3.
