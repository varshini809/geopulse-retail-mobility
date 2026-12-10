# GeoPulse: Power BI Dashboard Layout, Version 1

Owner: Varshini (team lead, Power BI)
Status: first layout shown in the Mid Review. It is not the final dashboard.
Data: gps_pings.csv and stores.csv, created by the team (mock data, one day).

## Layout (one page)
- Title: GeoPulse: Hyper-Local Retail Mobility Analytics
- Top row: 5 cards
- Middle: column chart (wide) and donut chart
- Bottom: store table and donut chart area

## Cards
| Card | Value shown |
|---|---|
| Total Pings | 50K |
| Total Unique Devices | 2K |
| Avg Pings per Device | 25.00 |
| Morning Pings | 22K |
| Peak Hour | 8 (8 AM) |

## Charts and table
- Column chart "Total Pings by Hour of Day": two peaks, at 8 to 9 AM and at 5 PM.
  These peak bars are purple. The other bars are cyan.
- Donut chart "Total Pings by Part of Day":
  Morning 22K (44.67%), Evening / Night 14K (28.82%), Afternoon 13K (26.51%).
- Table "Stores": store_id, store_name and status for 5 stores.
  Existing: STORE_A, STORE_C, STORE_D. Proposed: STORE_B, STORE_E.

## Style
- Dark navy page background with darker blue visual panels and rounded corners.
- Accent colours: cyan, purple and blue.
- Light text on dark background for easy reading.
- The part-of-day slicer was removed to keep the layout clean.

## What the layout shows
- Traffic is highest in the morning (8 to 9 AM) and in the evening (5 PM).
- Morning has about 44.7% of all pings.

## Pending for the final dashboard
- Visitors per store and per hour, using the store visits table from the team.
- Overlap view for STORE_A and STORE_B (they are about 354 m apart).
- Store map and navigation between pages.
- Final check of all numbers against the data.
