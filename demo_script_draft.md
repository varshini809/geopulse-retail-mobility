# GeoPulse: Demo Script (Draft)

Presenter: Varshini (team lead, Power BI)
Length: about 5 minutes
Status: draft. It follows the dashboard as built now. It will be updated
when the store visitor and overlap pages are final.

## 1. Introduction (30 seconds)
- GeoPulse studies how people move around store locations during the day.
- A retail chain can use it to choose a new store place without taking
  customers from its own old store.
- We used Python, SQL, Excel and Power BI.

## 2. Data (30 seconds)
- Real phone location data is private, so our team created mock data.
- 50,000 location pings from 2,000 devices, for one day.
- 5 stores: 3 existing and 2 proposed.

## 3. Dashboard walk-through (2 minutes)
- Cards: Total Pings 50K, Unique Devices 2K, Average Pings per Device 25,
  Morning Pings 22K and Peak Hour 8 AM.
- Column chart: pings by hour. There are two peaks, at 8 to 9 AM and at 5 PM.
  The peak bars are purple.
- Donut chart: morning is about 44.7%, evening and night about 28.8%,
  afternoon about 26.5%.
- Table: the 5 stores and their status, existing or proposed.

## 4. Main finding (1 minute)
- STORE_A (existing) and STORE_B (proposed) are about 354 m apart.
- With 500 m areas, almost all of STORE_A's visitors are also near STORE_B
  (93.9%). With 250 m areas it is 77.4%.
- So the result depends on the radius. We say which radius we use.
- If the overlap page is not ready, say: "The overlap page is pending."

## 5. Limits (30 seconds)
- Mock data, one day only.
- The 500 m area is a straight-line distance, so it is approximate.
- Overlap of visitors is not proof of lost sales.

## 6. Next steps (30 seconds)
- Visitors per store per hour.
- Final overlap page and a clear recommendation.

## Tips for the demo
- Keep the dashboard open before the meeting starts.
- Click a donut slice to show how the other visuals change.
- Say only what is really built. For teammates say "Mosharib created the data".
- If I do not know an answer: "I am not sure. I will check and reply."
