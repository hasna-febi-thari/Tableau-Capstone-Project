# Day 5: Core Dashboard Development

## Summary
Built the first full draft of the report: three dashboard pages, all fixed at 1600 x 800, using tiled horizontal containers for layout. Each page has a title row, a filter row, a KPI row and two chart rows.

## Pages

### 1. Overview
- KPI cards: Total Collisions (306.7K), Total Casualties (389.1K), Fatal Collisions (4.5K), Fatal and Serious Rate (25.94%), Collisions vs previous year (+0.6%)
- Monthly trend (line), driven by the Select Measure parameter in the title row
- Day Hour Heatmap
- Severity by Weather (100% stacked bar)

### 2. Drivers and Vehicles
- KPI cards: Total Vehicles (557.3K), Vehicles per Collision (1.82)
- Vehicle Type (bar, percent of vehicles)
- Driver Age (bar)
- Severity by Speed Limit (100% stacked bar)
- Light x Road Surface (highlight table, fatal and serious rate)

### 3. Casualties
- KPI cards: Total Casualties (389.1K), Fatal Casualties (4.8K), Casualties per Collision (1.27)
- Casualty Age (bar)
- Road User Type (bar, darker colour = higher fatal and serious rate)
- Fatal and Serious Rate by Age (dot plot with a dashed all-ages average line)

## Filters
- Four filters on every page: Year, Police Force, Collision Severity, Urban or Rural (multiple values dropdown, default "All").
- Filters are applied to all sheets using the data source.
- The Year filter does not apply to the YoY Growth% sheet, because the year-on-year change needs the previous year to be present.
- On the Casualties page, Collision Severity filters collisions, so it affects casualty counts through those collisions.

## Design decisions
- KPI cards use short number format (K) for counts; rates and ratios keep their exact values.
- One blue palette for volumes, orange and red only for serious and fatal severity.
- No heatmap or highlight table is repeated across pages; repeated chart types are bar charts only.
- Number format set to English (United Kingdom) so figures read 137,522, not 1,37,522.
- Fatal Collision Map removed from the Overview to reduce crowding. The sheet is kept in the workbook.
- Casualty dot plot kept after review feedback: all dots the same size, axis titled "% fatal or serious", a descriptive title, and a tooltip explaining the all-ages line.
- Monthly trend axis labelled every 6 months (Jan 23, Jul 23, ...).

## Known issues and next steps
- Fatal Collision Map and Police Force Ranking are not on any page yet. Plan: restore them through sheet swapping on Day 6.
- Monthly trend chart title does not yet change with the Select Measure parameter.
- The map sheet shows a "14 nulls" indicator. To be checked in Day 7 QA, as the data-quality log states all 4,477 fatal collisions have a location.
- Navigation buttons, filter and highlight actions, and drill-down (year to quarter to month) are planned for Day 6.
