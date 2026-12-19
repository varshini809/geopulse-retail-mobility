# GeoPulse: Data Issues Log

Owner: Varshini (team lead)
Data checked: gps_pings.csv (50,000 rows) and stores.csv (5 stores)
Purpose: keep a clear list of data questions, so the team can confirm them
with the data owner before the data is frozen.

## Issues
| # | Issue | Evidence | Why it matters | Status |
|---|---|---|---|---|
| 1 | Same device at the same second in two places | 13 rows. Example: DEV_00005 at 13:16:02 has two different locations | A phone cannot be in two places at the same time. This can create false visits | Open, confirm with Mosharib |
| 2 | Only one day of data | All pings are on 12 Nov 2026 | We cannot compare weekdays and weekends or show trends over days | Open, ask the mentor if more days are needed |
| 3 | Column names are different in the two files | pings use latitude and longitude, stores use lat and lon | Joins and formulas need the same names | Open, rename before the final data |
| 4 | Every device is near a store | All 2,000 devices have at least one ping within 500 m of a store | The mock data may be placed too close to the stores. Visit counts may look high | Open, confirm if this is on purpose |
| 5 | Two stores are close together | STORE_A and STORE_B are about 354 m apart | Their 500 m areas overlap, so a visitor can be counted for both | Known, handled in the overlap view |

## Other examples for issue 1
- DEV_00212 at 06:46:17 has two different locations.
- DEV_00345 at 13:05:11 has two different locations.

## Checks that passed
- No empty values in any column.
- No fully duplicated rows.
- Rows are in time order.
- Device ids follow the same format.

## Next steps
- Ask Mosharib about issues 1, 3 and 4.
- Ask the mentor about issue 2.
- Update this log when each issue is closed, and write what we decided.
