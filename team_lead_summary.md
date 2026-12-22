# GeoPulse: Team Lead Summary

Author: Varshini (team lead, Power BI)
Project: GeoPulse: Hyper-Local Retail Mobility Analytics
Team: Mosharib (Python/data), Chandana (SQL), Shubhangi (pandas analysis)

## Project in one paragraph
GeoPulse studies how people move around store locations during the day.
A retail chain can use it to choose a new store place without taking
customers from its own existing store. We used mock location data for one day:
50,000 pings from 2,000 devices and 5 stores.

## What I did as team lead
- Created the GitHub repository, my own branch, and invited the team.
- Connected the repository and my branch to the Infotact dashboard.
- Split the tasks for every week with due dates and asked for status.
- Checked the team's commits and worked to keep a commit on every day.
- Kept the task sheet and work distribution updated when tasks changed.
- Wrote the project plan, data plan, Week 3 and 4 plan, report draft, demo
  script and review notes.

## What I built in Power BI
- Hour of day and part of day columns.
- Measures: Total Pings, Total Unique Devices, Average Pings per Device,
  Peak Hour, Morning Pings and Morning Share.
- Overlap measures: devices near both stores and the overlap share of STORE_A.
- A dark dashboard layout with cards, an hourly column chart, a part-of-day
  donut chart and a store table.

## Main findings
- Traffic has two peaks, at 8 to 9 AM and at 5 PM.
- Morning has about 44.7% of all pings.
- STORE_A and STORE_B are about 354 m apart, so their areas overlap.
  At 500 m, 93.9% of STORE_A's devices are also near STORE_B. At 250 m it is 77.4%.

## Challenges and how I handled them
- I was on leave for some days, so the work started late. I restarted on
  21 Nov, gave new due dates and asked for status.
- The data had open questions: same-second rows, one day only and different
  column names. I kept them in the data issues log.

## Limits
- Mock data for one day only.
- The 500 m area is a straight-line distance, so it is approximate.
- Overlap of visitors is not proof of lost sales.

## What I learned
- Ask the team for status early and often.
- Commit every day, because a missed day cannot be fixed.
- Write only what is really done, and be able to explain every file.
