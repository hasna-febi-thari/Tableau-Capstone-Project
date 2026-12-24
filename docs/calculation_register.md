# Calculation Register

Project: UK Road Collision Analysis, 2023 to 2025 (Tableau)
Status: final (Day 8).

Severity codes used in every formula: 1 = Fatal, 2 = Serious, 3 = Slight. The formulas use the raw codes, not the decoded aliases.

## 1. Calculated fields

| # | Field | Formula | Purpose | Check value |
|---|---|---|---|---|
| 1 | Total Collisions | `COUNTD([collision_index])` | Unique collisions (KPI 1) | 306,710 |
| 2 | Fatal Collisions | `COUNTD(IF [collision_severity] = 1 THEN [collision_index] END)` | Collisions with fatal severity (KPI 3) | 4,477 |
| 3 | Fatal and Serious Collisions | `[Fatal Collisions] + SUM([collision_adjusted_severity_serious])` | Fatal collisions plus adjusted serious collisions | 79,557 (4,477 + 75,080) |
| 4 | Fatal and Serious Rate | `[Fatal and Serious Collisions] / [Total Collisions]` | Share of collisions that are fatal or adjusted serious (KPI 4) | 25.94% |
| 5 | Vehicles per Collision | `COUNT([vehicle_reference]) / [Total Collisions]` | Average vehicles involved per collision | 1.82 |
| 6 | Casualties per Collision | `COUNT([casualty_reference]) / [Total Collisions]` | Average casualties per collision (KPI 5) | 1.27 |
| 7 | Fatal Casualties | `COUNT(IF [casualty_severity] = 1 THEN [casualty_reference] END)` | Casualty records with fatal severity | 4,764 |
| 8 | Casualty Fatal and Serious Rate | `SUM(IF [casualty_severity] <= 2 THEN 1 ELSE 0 END) / COUNT([casualty_reference])` | Share of casualties who were fatal or serious, by age group and road user | 22.0% (known ages only) |

Notes:
- `collision_adjusted_severity_serious` holds values from 0 to 1, the probability that a collision is serious. It is 0 for fatal collisions. Adding the serious rows (71,983) and the slight rows (3,097) gives 75,080.
- Field 8 uses the reported casualty severity, not an adjusted value, because the requirements mapping lists `casualty_severity` for casualty analysis.
- Total Casualties (389,132) and Total Vehicles (557,277) use the automatic Casualty (Count) and Vehicle (Count) fields.

## 2. Groups

| Group field | Built from | Groups |
|---|---|---|
| Vehicle Group | Vehicle Type Name (23 values) | Car; Motorcycle (all motorcycle types and electric motorcycle); Pedal cycle; Van or goods vehicle; Bus or Coach (includes minibus); Taxi or private hire; Personal powered transporter; Other or unknown (agricultural, mobility scooter, other, horse, tram, unknown, missing) |
| Road User Group | Casualty Type Name (24 values) | Car occupant; Pedestrian; Motorcycle rider or passenger; Cyclist; Van or goods vehicle occupant; Bus, coach or minibus occupant; Taxi or private hire car occupant; Personal powered transporter; Other or unknown |

Reason: 23 and 24 categories were too many to read on a dashboard.

## 3. Table calculations and reference lines

| Sheet | Feature | Detail |
|---|---|---|
| Severity by Weather | Percent of Total, computed using collision_severity | Each bar adds to 100% |
| Severity by Speed Limit | Percent of Total, computed using collision_severity | Each bar adds to 100% |
| Casualty Age by Severity | Reference line, aggregation Total | Overall rate 22.0%. The Average aggregation gives 23.2%, which is wrong because it averages five rates. |

## 4. Filters and exclusions (sheet level only)

| Sheet | Filter | Reason |
|---|---|---|
| Police Force Ranking | Set "Top 5 Forces", ranked by Selected Measure | Top 5 total 25,805 of 79,557 fatal and serious collisions |
| Light x Road Surface | Excludes light "Missing" and road surface "Missing" and "Unknown" | The Missing x Missing cell has 8 collisions, and the other Missing and Unknown cells (4% to 21%) hide the pattern among real surfaces |
| Casualty Age by Severity | Excludes casualty age "Missing" (8,219 casualties) | Not a real age group, and its low rate would stretch the scale |

KPIs and all other charts keep every record.

## 5. Validation

| Check | Expected | Result |
|---|---|---|
| Collisions | 306,710 | Matches |
| Vehicles | 557,277 | Matches |
| Casualties | 389,132 | Matches |
| Fatal collisions | 4,477 | Matches |
| Severity split | 4,477 + 72,196 + 230,037 = 306,710 | Matches |
| 100% stacked bars | 100% per bar | Matches |


## Day 4 calculations

### National Fatal and Serious Rate (FIXED LOD)
Formula: { FIXED : [Fatal and Serious Rate] }
Purpose: national benchmark shown in the Police Force Ranking tooltip.
Check: 25.94% on every row, matching the KPI.
Note: FIXED ignores normal dimension filters (e.g. Police Force Name), so the benchmark stays the same when forces are filtered. Year, Collision Severity and Urban or Rural are context filters on this sheet, so the benchmark follows them.

### Select Measure (parameter)
Type: String list. Values: Total Collisions, Fatal Collisions, Fatal and Serious Collisions.
Purpose: lets users switch the measure (functional requirement 4).

### Selected Measure
Formula:
CASE [Select Measure]
WHEN "Total Collisions" THEN [Total Collisions]
WHEN "Fatal Collisions" THEN [Fatal Collisions]
WHEN "Fatal and Serious Collisions" THEN [Fatal and Serious Collisions]
END
Used in: Police Force Ranking (bars, label, Top 5 set, title) and Monthly trend.
Check: Monthly trend with Total Collisions adds up to 306,710.

### Year-on-Year Change % (table calculation)
Calculation: Percent Difference on Total Collisions, computed by YEAR(date).
Purpose: KPI 6, collisions compared with the previous year.
Check: 2025 vs 2024 = +0.6%; 2025 confirmed as a full year (36 months).

### Percent of Total on Vehicle Type (table calculation)
Calculation: Percent of Total, computed down Vehicle Group.
Check: Car = 68.0% of vehicles involved.

## Day 8 calculations

### Casualties in Collision (INCLUDE LOD)
Formula: { INCLUDE [collision_index] : COUNTD([casualty_reference]) }
Used in: Police Force Ranking tooltip, as an average.
Purpose: average casualties per collision for each police force.
Expected check: Metropolitan Police 1.14, Police Scotland 1.36 (all filters on All).

### All Severity Collisions (EXCLUDE LOD)
Formula: { EXCLUDE [collision_severity] : COUNTD([collision_index]) }
Used in: Severity by Weather tooltip, as an attribute.
Purpose: total collisions in a weather type across all severities.
Expected check: Fine, no high winds = 245,035.
