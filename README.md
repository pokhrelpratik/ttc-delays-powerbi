# TTC Subway Delays 2021–2023 (Power BI)

![Overview page](overview.png)

**Question:** Where and when does the Toronto subway lose the most time, and is it getting better or worse?

**Tools:** Power BI (Power Query, DAX, data modelling) · Python (pandas, to cross-check row counts)

**Data:** [TTC Subway Delay Data](https://open.toronto.ca/dataset/ttc-subway-delay-data/) (City of Toronto Open Data). 59,214 delay incidents across 3 Excel files, Jan 2021 – Dec 2023.

## Process
1. **Loading and cleaning (Power Query)**
   - The 2021 file had one sheet per month (12 sheets), so I combined all of them before appending 2022 and 2023
   - Checked the row count per year against the source files (16,370 / 19,895 / 22,949 = 59,214). This caught a filter I had copied from an older version of this project that was silently dropping 2,839 rows, including the whole SRT line
   - The Line column had 33 different spellings for 5 lines ("YU / BD", "BD/YU", "YUS AND BD"...). Instead of filtering them out, I built a small mapping table (`Line_Map.csv`) and merged it in. 99.7% of rows matched; the other 151 (blanks and bus routes) are labelled OTHER so the totals still match the source
   - Trimmed and uppercased text, cleaned station names, filled blank directions with UNKNOWN, added Hour and Time Band (Overnight / AM Peak / Midday / PM Peak / Evening)
2. **Model**
   - Star schema: one fact table (Delays) and 4 dimensions (Calendar, Line, Station, Time Band)
   - Calendar built in DAX and marked as a date table; one-to-many, single-direction relationships
3. **DAX (13 measures)**
   - Basics: Total Incidents, Total Delay Min, Real Delays (more than 0 min), Avg Delay Min, Long Delays (10+ min)
   - Share of total with `REMOVEFILTERS`, station ranking with `RANKX` + `ALL`
   - Time intelligence: last year with `SAMEPERIODLASTYEAR`, YoY % (blank unless one year is selected, using `HASONEVALUE`), year-to-date with `TOTALYTD`
   - Average incidents per day with `AVERAGEX`
4. **Report (3 pages)**
   - **Overview:** KPI cards, Year and Line slicers, monthly trend, top 10 stations, findings
   - **When:** weekday × hour heatmap of real delays, average delay length by time of day
   - **Station Detail:** drill-through page (right-click any station) with its rank, trend and top delay codes
   - Extras: tooltip page on hover, red/green YoY card, reset-filters button, synced slicers

## Findings
- **18% of delays cause 52% of lost minutes.** Only 18.3% of real delays last 10+ minutes, but they account for 52.2% of all delay minutes. My earlier analysis of 2024–25 data found the same pattern (51.4%), so this holds over 5 years.
- **Eglinton is the worst station 5 years running.** 7,275 minutes lost (3.7% of all), #1 in 2021–23 and again in 2024–25. Finch (6,524) and Kennedy BD (5,866) follow.

  ![Station detail](station_detail.png)

- **Real delays spike when service starts and in the afternoon rush.** Sunday 8 AM, when Sunday service opens, is the single worst hour (340 real delays over 3 years). Weekday 6 AM openings reach 226–269 and 3–6 PM reaches 205–288. 10 PM logs the most incidents overall, but about 75% of those are 0-minute log entries, not real delays.

  ![When delays happen](when.png)

- **Delays are getting longer.** Delay minutes jumped 36.6% in 2022, then fell 6.7% in 2023, but the share of delays lasting 10+ minutes rose every year (15.5% → 18.3% → 20.7%). Incidents per day went from 44.8 to 62.9.

## Recommendations
- Focus on shortening long disruptions (10+ min), since they cause more than half of all lost time.
- Look at start-of-service checks, especially Sunday mornings.
- Start any station-level review with Eglinton and its most common delay codes.

## Limitations
- 58% of incidents are 0-minute entries. I kept them as incidents but excluded them from delay averages.
- The Station field is typed by hand and includes track sections and addresses (e.g. "BATHURST TO CASTLE FRA"). I kept them so totals stay true; they don't affect the top 10.
- The TTC code description file only covers streetcar/LRT codes and matched 0% of subway codes, so delay codes are shown as raw codes.
- The heatmap shows totals over 3 years, not daily averages.

## Files
- `ttc_2021_2023_delays.pbix` – Power BI report
- `Line_Map.csv` – mapping table used to clean the Line column
- `overview.png`, `when.png`, `station_detail.png` – screenshots of the report pages
