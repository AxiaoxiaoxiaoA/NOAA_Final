---
title: "NOAA Storm Events, 2004–2023: Injuries, Reported Property Damage, and Where Fatalities Occur"
author: "Xiaochu Zhang (gha26001) · STAT/BIST 5225 Final Project"
date: "December 17, 2026"
header-includes:
  - \usepackage{fvextra}
  - \DefineVerbatimEnvironment{Highlighting}{Verbatim}{breaklines,breaksymbolleft={},breaksymbolright={},breakindent=0pt,commandchars=\\\{\}}
---
# AI Disclaimer

I declare that no generative AI tools were used in any part of this project, including the code, the analysis, and the report.  
Xiaochu Zhang, December 17, 2026

# Executive Summary

The data are NOAA's Storm Events records for 2004–2023. The event type list is not stable at the beginning, so the analysis starts in 2006 and covers 1,139,551 events and 15,433 fatality records. I look at two things: which event types have the most injuries and reported property damage, and where people were when they died. For the second question I also compare event types.

In the 60,808 injuries in the sample, 17,739 come from tornadoes. Excessive heat and heat add 7,691 and 6,266, with winter weather, thunderstorm wind, and hurricanes behind them. Reported property damage gives a different ranking: flash floods and hurricanes have the largest totals. Heat events cause many injuries but report very little damage.

Two types of events of excessive heat and heat, accounting for the largest part of the fatality records; tornadoes, flash floods, rip currents, and winter weather follow. Location also changes by type. Tornado deaths are common in mobile/trailer and permanent homes, flash flood deaths in vehicles or water, and nearly all rip current deaths in water. Excessive heat has many unknown locations. These are reported events, so the totals describe the records rather than all risk.

\newpage

# Detailed Report

## 1. Data and study period

The Storm Events Database is NOAA's record of severe weather that caused injuries, deaths, or notable damage. For each year, the bulk download has three gzipped CSV files. Details holds one row per event, fatalities holds one row per person killed, and locations holds points for some events (NOAA NCEI, 2026a). The column definitions are in the bulk format document (NOAA NCEI, 2026b). I downloaded the data of 2004–2023 from the NCEI directory; the selected files are recorded in `data/record.csv`. The download script picks the newest revision each time.

The loaded database have 1,245,936 events, 17,253 fatality rows, 229,212 episodes, and 55 event types. The event type list changes early in the period, so the analysis starts in 2006. This subset has 1,139,551 events and 15,433 fatality records. The database keeps all 20 years for the loading checks.

I didn't loaded the locations files because 102,709 of their 1,359,106 rows use event IDs which are not in the details files, and none of my questions use coordinates. Most of these orphan rows are in 2006 and 2022.

## 2. Database design and normalization

There are four tables. `events` is the main table. It has one row per event, `event_id` as primary key, and foreign keys to `episodes` and `event_types`. `episodes` holds one narrative per episode. `event_types` is a lookup table with the 55 type names. `fatalities` is a child of `events`, so an event can have zero, one, or many fatalities.

The raw details file repeats `EPISODE_NARRATIVE` for every event in an episode. I moved the narrative into `episodes` so it only has to be edited in one place. The event type name also repeats, so it becomes the `event_types` lookup. Fatalities are a seperate table because one event can have many of them. In the normalization terms, the narrative depends on `episode_id` rather than on the event, and the type name depends on `event_type_id`; these are the main 2NF/3NF points.

I kept the raw damage strings and the original date/time columns in `events` for checking; they are not used in the analysis. State names also stay in `events`, because the report does not rank states.

The `fatalities` table uses `(event_id, fatality_id)` as its primary key. `FATALITY_ID` is not unique across the period, because the same ID can appear in different events. The pair is unique, so every row is kept.

## 3. Cleaning and checks

The database was built directly from the raw CSVs. Damage values such as `10K`, `1.5M`, and `2B` are converted to dollars. Nine values that were just `K` or `M` are treated as missing. I keep missing damage as `NULL`, not zero, and keep the original strings as raw columns. About a quarter of property damage cells and just over a quarter of crop damage cells are missing.

Event date strings look like `25-OCT-23 02:30:00`, with a two-digit year. I parse them with pandas and store the result as `YYYY-MM-DD HH:MM:SS` so the text sorts correctly. All event start and end times parsed, and no event ends before it starts. Eleven fatality dates are missing; those stay `NULL`. The timezone column has 19 different forms, including `CST-6`, `CDT-5`, some names without a number, and `GST10`. I store the offset in `utc_offset_hours`, with `GST10` as +10, and leave the original string in place. The times stay in local time; the offset column records the difference with UTC.

The state column is not only the 50 states and DC. It also includes territories and bodies of water such as `GULF OF MEXICO` and `LAKE MICHIGAN`, and one row uses `IL`. I changed that one to `ILLINOIS` and left the water and territory labels alone. The number of territory or water rows is 47,630. I don't compare states, so I left out a separate state lookup.

`EVENT_YEARMONTH` was dropped from the fatality files. Six of the 20 files don't have it, the files that do include a 999999 value, and it often disagrees with the event month. The event year can be got by joining to `events`. For episodes, 62 ones have more than one distinct narrative and 37,447 ones have none. I keep the first narrative if there is one, and `NULL` if there is not.

After loaded, `build_db.py` runs eight assertions on row counts, links, dates, damage, and time zones; all pass.

`queries.sql` has the seven questions. `lookup.py` has `find_events(state)` with a `?` placeholder. I added indexes on `state` and `event_type_id`; the state query now uses the index instead of a scan (Appendix A3).

## 4. Research questions and methods

For the first question, "which event types have the most injuries and reported property damage in 2006–2023?", I use the events as the unit. I count events and sum injuries and reported property damage by event type. Events with missing damage still count in the event and injury totals, but not in the damage sum; the sums are not adjusted for inflation.

The second question asks "where people were when they were killed, and whether that changes by event type". I use fatality records and join them to events and event types. `FATALITY_LOCATION` has an `Unknown` category, which I keep; labels outside the largest groups are grouped as `Other` in the figures, while the SQL keeps the original labels.

## 5. Results

### 5.1 Injuries and reported property damage

Figure 1 and Table 1 show the leading event types for the two measures. Tornadoes account for the largest share of injuries, with excessive heat and heat next. Winter weather, thunderstorm wind, and hurricanes follow. Tornadoes stand out more when the event count is considered: thunderstorm wind is far more frequent but produces fewer injuries.

Reported property damage gives another ranking: flash floods and hurricanes have the largest totals, followed by wildfires, tornadoes, floods, hail, and coastal flooding. The top two accounts for almost half of reported damage. Heat events cause many injuries but report little property damage, while flash floods and hurricanes have high damage totals.

![Top 10 event types by injuries (left) and reported property damage (right), 2006–2023.](figures/fig1_injuries_damage.png)

| Event type | Injuries | Reported property damage (USD billion) |
|:-----------|---------:|---------------------------------------:|
| Tornado | 17,739 | 30.37 |
| Excessive Heat | 7,691 | 0.02 |
| Heat | 6,266 | 0.01 |
| Winter Weather | 5,784 | 0.10 |
| Thunderstorm Wind | 4,068 | 7.13 |
| Hurricane (Typhoon) | 2,854 | 71.08 |
| Lightning | 2,697 | 0.65 |
| Winter Storm | 2,107 | 2.62 |
| Wildfire | 1,831 | 33.29 |
| Ice Storm | 1,514 | 3.17 |

Table 1. Ten event types with the most injuries in 2006–2023. The last column is the sum of non-missing reported property damage. Source: cleaned NOAA Storm Events database.

About a fifth of events have no property damage value. The totals add only reported values, so Table 1 and Figure 1 should be read as lower bounds. Types with many missing values are harder to compare, and a few extreme events can move the top of the damage list.

### 5.2 Where fatalities occurred

Table 2 lists the ten event types with the most fatalities. Excessive heat and heat are the top two, and the six leading types account for almost 60 percent of the fatality records. The top ten account for about three quarters. Most of the reported deaths comes from a handful of event types.

![Fatality locations, 2006–2023. The nine largest categories are shown separately; the remaining labels are combined into Other.](figures/fig2_fatality_locations.png)

| Event type | Fatalities | Share of all fatalities (%) |
|:-----------|-----------:|----------------------------:|
| Excessive Heat | 2,357 | 15.3 |
| Heat | 2,129 | 13.8 |
| Tornado | 1,544 | 10.0 |
| Flash Flood | 1,259 | 8.2 |
| Rip Current | 989 | 6.4 |
| Winter Weather | 953 | 6.2 |
| Thunderstorm Wind | 621 | 4.0 |
| Lightning | 533 | 3.5 |
| Flood | 529 | 3.4 |
| Cold/Wind Chill | 487 | 3.2 |

Table 2. Ten event types with the most fatalities in 2006–2023. Shares use all 15,433 fatality records in the 2006–2023 sample. Source: cleaned NOAA Storm Events database.

The largest location groups are vehicles and towed trailers, unknown locations, and outside or open areas. Permanent homes and water are next. Figure 2 shows the distribution. With so many unknowns, this part of the data needs caution.

Figure 3 shows the location mix by event type. Heat deaths are mostly unknown or in permanent homes and outside or open areas. Tornado deaths cluster in mobile/trailer and permanent homes. Flash flood deaths are often in vehicles or water, and winter weather deaths are mostly in vehicles. Nearly all rip current deaths are in water.

\newpage

![Location shares for the six event types with the most fatalities, 2006–2023. Remaining location labels are grouped into Other.](figures/fig3_location_by_type.png)

## 6. Limitations and ethics

The Storm Events records are reports, not a full count of severe weather. Reporting is uneven across places, and damage values are often missing and not adjusted for inflation. The event type list changes, and coverage may also change inside 2006–2023. The death totals in the event and fatality files also differ; for the location questions I use the fatality records. Age, sex, and location are missing for some records. The results are descriptive: they cannot show that an event type caused a death or that a change in reporting explains a change in counts. The fatality records are about real people, so I only report aggregate counts and do not identify anyone.

\newpage

## References

NOAA National Centers for Environmental Information. (2026a). *Storm Events Database*. https://www.ncei.noaa.gov/access/storm-events-database/ (accessed December 17, 2026).

NOAA National Centers for Environmental Information. (2026b). *Storm Data Bulk Data Format* [PDF]. https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/Storm-Data-Bulk-csv-Format.pdf (accessed December 17, 2026).

\newpage

# Appendix

## A1. Entity-relationship diagram

Figure 4 shows the key columns and relationships. The full attribute diagram and the matching SQL schema are in the repository as `erd/erd_full.png` and `schema.sql`.

![Crow's foot ERD for the four-table database (key columns).](erd/erd_key.png)

## A2. Schema

```sql
PRAGMA foreign_keys = ON;
DROP TABLE IF EXISTS fatalities;
DROP TABLE IF EXISTS events;
DROP TABLE IF EXISTS event_types;
DROP TABLE IF EXISTS episodes;
CREATE TABLE episodes (episode_id INTEGER PRIMARY KEY,episode_narrative TEXT);
CREATE TABLE event_types (event_type_id INTEGER PRIMARY KEY,event_type_name TEXT NOT NULL UNIQUE);
CREATE TABLE events (
    event_id INTEGER PRIMARY KEY,episode_id INTEGER NOT NULL,event_type_id INTEGER NOT NULL,state TEXT NOT NULL,
    state_fips TEXT,year INTEGER NOT NULL,month_name TEXT,cz_type TEXT,cz_fips TEXT,cz_name TEXT,
    wfo TEXT,begin_yearmonth INTEGER,begin_day INTEGER,begin_time INTEGER,end_yearmonth INTEGER,end_day INTEGER,end_time INTEGER,begin_date_time TEXT NOT NULL,
    cz_timezone TEXT,utc_offset_hours INTEGER NOT NULL,end_date_time TEXT NOT NULL,injuries_direct INTEGER,injuries_indirect INTEGER,deaths_direct INTEGER,
    deaths_indirect INTEGER,damage_property REAL,damage_crops REAL,damage_property_raw TEXT,damage_crops_raw TEXT,source TEXT,magnitude REAL,magnitude_type TEXT,
    flood_cause TEXT,category TEXT,tor_f_scale TEXT,tor_length REAL,tor_width REAL,tor_other_wfo TEXT,tor_other_cz_state TEXT,tor_other_cz_fips TEXT,
    tor_other_cz_name TEXT,begin_range REAL,begin_azimuth TEXT,
    begin_location TEXT,end_range REAL,end_azimuth TEXT,end_location TEXT,begin_lat REAL,begin_lon REAL,end_lat REAL,end_lon REAL,
    event_narrative TEXT,data_source TEXT,
    FOREIGN KEY (episode_id) REFERENCES episodes(episode_id),
    FOREIGN KEY (event_type_id) REFERENCES event_types(event_type_id));
CREATE TABLE fatalities (
    event_id INTEGER NOT NULL,fatality_id INTEGER NOT NULL,fat_yearmonth INTEGER,
    fat_day INTEGER,fat_time INTEGER,fatality_type TEXT,fatality_date TEXT,fatality_age INTEGER,fatality_sex TEXT,fatality_location TEXT,
    PRIMARY KEY (event_id, fatality_id),
    FOREIGN KEY (event_id) REFERENCES events(event_id));
```

The build also creates `idx_events_state` on `events(state)` and `idx_events_type` on `events(event_type_id)`.



## A3. Reproducibility notes

The README rebuilds the project from the raw downloads. `build_db.py` reads the selected files listed in `data/record.csv`, cleans them, loads the four tables, and runs the assertions. `queries.sql` contains the SQL questions; `lookup.py` contains the parameterized lookup function; `analysis.py` produces Figures 1–3 and Tables 1–2. The raw files, the SQLite database, and the virtual environment are excluded from Git. The full-attribute ERD is in the repository.
