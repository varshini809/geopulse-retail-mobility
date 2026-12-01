# GeoPulse: Power BI Page 2 Build Notes

Owner: Varshini (team lead, Power BI)
Page: Store Locations and Time of Day
Data: stores.csv and gps_pings.csv (already loaded on page 1)

## Stores in the data (from stores.csv)
| store_id | store_name | status |
|---|---|---|
| STORE_A | Indiranagar Flagship (Existing) | existing |
| STORE_B | 5th Street Proposed (Candidate) | proposed |
| STORE_C | Koramangala Hub (Existing) | existing |
| STORE_D | MG Road Central (Existing) | existing |
| STORE_E | Whitefield Tech Park (Candidate) | proposed |

## Steps done
1. Added a new page and named it "Store Locations".
2. Map visual: latitude = stores[lat], longitude = stores[lon],
   legend = stores[status]. This shows existing and proposed stores in
   different colours.
3. Table visual with store_id, store_name and status.
4. Slicer on gps_pings[Part of Day] to filter the page.
5. Column chart: Total Pings by Hour of Day, which reacts to the slicer.
6. Two new measures:
```
Morning Pings = CALCULATE([Total Pings], gps_pings[Part of Day] = "Morning")
Morning Share = DIVIDE([Morning Pings], [Total Pings])
```
7. Added a page navigator (Insert > Buttons > Navigator) so I can move
   between page 1 and page 2.
8. Kept the same colour theme as page 1.

## What I checked
- The map shows 5 stores: 3 existing and 2 proposed.
- Morning Share is about 44.7% (pings from 5 am to 11:59 am out of 50,000).
- The hourly chart changes when I pick a part of day in the slicer.

## Pending
- Store-level visitors (pings inside each store's 500 m area) need the
  store visits file from the team.
- Overlap view for STORE_A and STORE_B.
- Bookmarks and final layout polish.
