# GeoPulse: Plan for Weeks 3 and 4

Team lead: Varshini
Team: Mosharib (Python/data), Chandana (SQL), Shubhangi (pandas analysis)
Tools: Python, SQL, Excel, Power BI, GitHub
Status of this file: plan. It will be updated when tasks change.

## What we have now
- gps_pings.csv: 50,000 pings from 2,000 devices, for one day (12 Nov 2026).
- stores.csv: 5 stores. Existing: STORE_A, STORE_C, STORE_D.
  Proposed: STORE_B and STORE_E.
- Traffic peaks at 8 to 9 am and at 5 pm.
- STORE_A and STORE_B are about 354 m apart, so their 500 m areas overlap.
- Open points: 13 rows with the same device at the same second, and only one day of data.

## Main question for Weeks 3 and 4
If a new store opens at STORE_B, how many visitors of the existing STORE_A
are also near STORE_B?

## Week 3: store analysis and dashboard version 1
- Mosharib: make the store visits table (pings within 500 m of each store).
- Chandana: unique visitors per store per hour in SQL.
- Shubhangi: overlap of STORE_A and STORE_B at 500 m and 250 m, and for
  morning hours (6 to 10 am).
- Varshini: Power BI pages: Overview, Store Locations, Store Traffic and
  Overlap. Connect the team's tables to the dashboard.
- Everyone: write findings in plain words and say which radius was used.

## Week 4: finish and submit
- Freeze the data. No more changes to the dataset.
- Final dashboard: store and part-of-day slicers, navigation bar, bookmarks,
  one colour theme.
- Project report, presentation and demo script.
- Viva preparation: each member explains their own files.
- Merge branches into main after the mentor confirms the timing.
- Final check: commits, weekly write-ups and all required submissions.

## Limits we will state honestly
- The data is mock data for one day only.
- The 500 m area is a straight-line distance and is approximate.
- Overlap of visitors is not proof of lost sales. It is one input for the
  store location decision.

## Team lead routine
- Ask for status (done / left / blocked) every 2 to 3 days.
- Update the task sheet and the Work Distribution Document when tasks change.
- Check team commits every night. Everyone commits daily on their own branch.
