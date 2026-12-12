# GeoPulse: Overlap View Plan (Power BI Page 3)

Owner: Varshini (team lead, Power BI)
Status: plan. The page is not built yet.
Question: if a new store opens at STORE_B, how many visitors of the existing
STORE_A are also near STORE_B?

## What the page will show
- Cards: devices near STORE_A, devices near STORE_B, devices near both.
- Bar chart: devices near only A, only B, and both.
- Comparison of two radii: 500 m and 250 m.
- Morning view (6 to 10 AM), because many visits are morning commutes.
- A short note: "Overlap is not proof of lost sales."

## Reference numbers
These numbers come from a check on gps_pings.csv and stores.csv with
straight-line distance. They are one day of mock data. We will confirm them
against the team's final analysis before the final dashboard.

STORE_A and STORE_B are about 354 m apart.

| View | Radius | Only A | Only B | Both | Both as % of A devices |
|---|---|---|---|---|---|
| All day | 500 m | 107 | 103 | 1,636 | 93.9% |
| All day | 250 m | 282 | 233 | 964 | 77.4% |
| Morning 6 to 10 AM | 500 m | 117 | 139 | 1,088 | 90.3% |
| Morning 6 to 10 AM | 250 m | 284 | 279 | 385 | 57.5% |

Counting each device once, for its nearest store (500 m): STORE_A 1,576
devices and STORE_B 1,539 devices.

## How to read this
- With 500 m areas, the two stores share almost all their visitors because
  the areas overlap a lot.
- With 250 m areas, the overlap is smaller, so the result depends on the radius.
- We should always say which radius we used.

## Build steps in Power BI
1. Make a table with Home > Enter data: Radius, View, Group, Devices.
2. Add the rows from the table above.
3. Clustered bar chart: Group on the axis, Devices as the value, Radius as the legend.
4. Cards for the "Both" devices at 500 m and 250 m.
5. Same dark style as the other pages.
6. Replace the typed numbers with the team's final table when it is ready.

## Limits
- Mock data, one day only.
- Straight-line distance is approximate.
- Overlap of visitors is one input for the store decision, not a sales result.
