# GeoPulse: Final Dashboard Checklist (Week 4)

Owner: Varshini (team lead, Power BI)
Purpose: check the dashboard before the Final Review.
Tick a box only when it is really done and checked.

## 1. Data freeze
- [ ] Final gps_pings.csv and stores.csv are agreed with the team.
- [ ] Store visits table from the team is loaded.
- [ ] No more data changes after the freeze.

## 2. Numbers to check on the dashboard
These values come from the current CSV files (50,000 pings, one day).

| Item | Expected value |
|---|---|
| Total Pings | 50,000 |
| Total Unique Devices | 2,000 |
| Avg Pings per Device | 25 |
| Peak Hour | 8 (8 AM) |
| Morning Pings | about 22.3K (44.7%) |
| Afternoon share | 26.5% |
| Evening / Night share | 28.8% |
| Stores | 5 (3 existing, 2 proposed) |
| Distance STORE_A to STORE_B | about 354 m |
| Overlap Share of A, 500 m all day | 93.9% |
| Overlap Share of A, 250 m all day | 77.4% |

If the final data is different, update this table first.

## 3. Pages
- [ ] Overview: cards, hourly chart, part-of-day chart, store table.
- [ ] Store visitors: visitors per store and per hour.
- [ ] Overlap: STORE_A and STORE_B at 500 m and 250 m.
- [ ] Page navigator works on every page.

## 4. Look and clarity
- [ ] One dark theme with the same colours on all pages.
- [ ] Every visual has a clear title.
- [ ] No names like "Count of ...". Measures have clear names.
- [ ] Hour axis shows hours in order, from 0 to 23.
- [ ] Text is readable on the dark background.
- [ ] The title is written as GeoPulse.

## 5. Honest notes on the dashboard
- [ ] A short note says: mock data, one day only.
- [ ] A short note says: the 500 m area is approximate.
- [ ] A short note says: overlap is not proof of lost sales.

## 6. Before submitting
- [ ] Every member can explain their own files.
- [ ] Weekly write-ups are submitted in the Infotact dashboard.
- [ ] Commits are on each member's own branch, every day.
- [ ] Branches are merged into main when the mentor confirms.
- [ ] Report, presentation and demo script are ready.
