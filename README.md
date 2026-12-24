# Tableau Capstone Project: UK Road Collision Analysis

## Project Summary
Road collisions in Great Britain cause deaths and serious injuries every year. This project analyses police-reported injury collisions from 2023 to 2025 to help road safety planners, traffic police and local transport authorities decide which areas, times and road user groups to prioritise.

The data has 306,710 collisions, 557,277 vehicles and 389,132 casualties. The report has three pages (Overview, Drivers and Vehicles, Casualties) and a Story of key findings.

## Tableau Public Link
Not published, as advised by my mentor. The packaged workbook (.twbx) is provided in tableau_workbook/.

## Key Insights
- 15:00 to 17:59 holds about 25% of collisions. Implication: prioritise weekday afternoon enforcement.
- Metropolitan Police has the most fatal and serious collisions (10,894, rate 17.0%), while Police Scotland's rate is 43.8%. Implication: compare counts and rates, allowing for reporting differences.
- 36.8% of collisions on 60 mph roads are fatal or serious, against 24.3% on 30 mph roads. Implication: review safety on 60 mph roads.
- On dry roads the rate is 38.2% in darkness with no lighting and 25.5% in daylight. Implication: examine unlit stretches.
- 32.1% of casualties aged 66 and over are killed or seriously injured, against 22.0% overall. Implication: prioritise older road users.

## Tableau Features Used
- Relationships and data blending
- Calculated fields, groups and a set (Top 5 police forces)
- FIXED, INCLUDE and EXCLUDE LOD expressions, and table calculations (year-on-year change, percent of total)
- Select Measure parameter and dynamic titles
- Context filters and a reference line
- Filter and highlight actions, navigation buttons, drill-down
- Viz-in-tooltip and Tableau Story

## Data and Limitations
Source: Department for Transport, GOV.UK Road Safety Open Data. Contains public sector information licensed under the Open Government Licence v3.0.

- Coded values were decoded and vehicle and road user types grouped.
- Collisions not reported to the police are missing.
- Contributory factors are not included, so results show patterns, not causes.
- Some values, such as driver age, are missing or unknown.
- Police reporting methods affect serious and slight severity comparisons.
- The Light by Road Surface table and the casualty age dot plot exclude missing and unknown values.
- Age groups have different widths, so age bars show counts, not risk per age.

## Repository Contents
- docs/: requirements, changes from plan, data dictionary, data-quality log, calculation register, daily notes, QA checklist and insights
- tableau_workbook/: packaged workbook (.twbx)
- screenshots/: dashboard pages, interactions and Story
- data/: source data notes

## Author
Hasna Febi Thari
