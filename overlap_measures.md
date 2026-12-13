# GeoPulse: Overlap Page Measures (Power BI)

Owner: Varshini (team lead, Power BI)
Page: Overlap (STORE_A vs STORE_B)
Table used: OverlapSummary, made with Enter data.
Columns: Radius, View, Group, Devices.
Group values: "Only A", "Only B", "Both".

## Measures
```
Devices Both =
CALCULATE(SUM(OverlapSummary[Devices]), OverlapSummary[Group] = "Both")

Devices Near A =
CALCULATE(SUM(OverlapSummary[Devices]), OverlapSummary[Group] IN {"Only A", "Both"})

Devices Near B =
CALCULATE(SUM(OverlapSummary[Devices]), OverlapSummary[Group] IN {"Only B", "Both"})

Overlap Share of A = DIVIDE([Devices Both], [Devices Near A])
```

## What each measure means
- Devices Both: devices that appear near STORE_A and near STORE_B.
- Devices Near A: devices near STORE_A (only A plus both).
- Devices Near B: devices near STORE_B (only B plus both).
- Overlap Share of A: the part of STORE_A's devices that are also near STORE_B.

## Check values
After filtering Radius and View, the card for Overlap Share of A should show:

| Radius | View | Overlap Share of A |
|---|---|---|
| 500 m | All day | 93.9% |
| 250 m | All day | 77.4% |
| 500 m | Morning 6 to 10 AM | 90.3% |
| 250 m | Morning 6 to 10 AM | 57.5% |

## Notes
- The numbers come from a check on the team's CSV files (one day of mock data).
- Replace the typed table with the team's final table when it is ready.
  The measures stay the same if the column names are the same.
- Format Overlap Share of A as a percentage.
- Overlap of visitors is not proof of lost sales.
