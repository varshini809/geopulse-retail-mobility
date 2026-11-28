# GeoPulse: Dataset Review (Week 1)

Files received from Mosharib: gps_pings.csv and stores.csv
Review by: Varshini
Method: pandas checks and a first distance count (see data_review.py)

## gps_pings.csv
- 50,000 rows and 4 columns: device_id, latitude, longitude, timestamp.
- 2,000 unique devices. Device ids look like DEV_00005.
- No empty values in any column.
- No fully duplicated rows.
- 13 rows have the same device with two pings at the same second but in
  different places. To confirm with Mosharib if this is on purpose.
- Time range: 12 Nov 2026 00:00:14 to 23:59:39. This is one day only.
- Rows are in time order.
- Latitude 12.921 to 12.994 and longitude 77.591 to 77.762.

## Traffic by hour (pings)
- Busiest hours: 8 am (5,433 pings), 9 am (5,011) and 5 pm (4,513).
- Quietest hours: about 250 to 280 pings per hour between 11 pm and 3 am.
- So the data shows a morning peak and an evening peak.

## stores.csv
- 5 stores with columns: store_id, store_name, lat, lon, status.
- Existing: STORE_A, STORE_C, STORE_D. Candidate (proposed): STORE_B, STORE_E.
- Column names are lat and lon here, but latitude and longitude in the pings
  file. We must rename them before joining.

## First catchment count (500 m, straight-line distance)
| Store | Pings within 500 m | Unique devices |
|---|---|---|
| STORE_A | 9,843 | 1,743 |
| STORE_B | 9,915 | 1,739 |
| STORE_C | 5,975 | 1,352 |
| STORE_D | 5,858 | 1,327 |
| STORE_E | 5,406 | 1,307 |

## Things to be careful about
- STORE_A and STORE_B are about 354 m apart, so their 500 m areas overlap a lot.
  1,636 devices appear in both areas. This is mostly because of the overlap,
  so it does not prove cannibalization yet. We need a better method in Week 2.
- All 2,000 devices appear inside at least one store area. The mock data
  seems to be concentrated near the stores. To confirm with Mosharib.

## Next steps
- Ask Mosharib about the 13 same-second rows and the single day of data.
- Rename lat/lon columns and repeat the count in SQL and pandas.
- Build a method to measure overlap between STORE_A and STORE_B.
