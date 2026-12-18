# Preliminary Findings (Day 3)

Project: UK Road Collision Analysis, 2023 to 2025 (Tableau)
Status: preliminary. Figures come from the Day 3 worksheets. Each one must be checked again on the dashboards before it goes into the Tableau Story (Day 7).

## Headline figures

| Measure | Value |
|---|---|
| Collisions | 306,710 |
| Vehicles | 557,277 |
| Casualties | 389,132 |
| Fatal collisions | 4,477 (1.46%) |
| Serious collisions (reported) | 72,196 (23.5%) |
| Slight collisions (reported) | 230,037 (75.0%) |
| Fatal and Serious Rate (adjusted) | 25.94%, against 25.0% using unadjusted severity |
| Fatal casualties | 4,764 |
| Vehicles per collision | 1.82 |
| Casualties per collision | 1.27 |

## Findings

**1. Unlit roads at night are the most severe setting.**
On dry, wet and snowy surfaces, 36% to 38% of collisions on roads with no lighting at night are fatal or serious, against about 25% in daylight.
Evidence: Light x Road Surface. Dark, no lighting on a dry road is 38.20% (8,070 collisions), and daylight on a dry road is 25.48%.
Implication: road safety planners could prioritise unlit roads for lighting and speed measures.
Caution: this shows a pattern, not a cause. The data cannot separate lighting from other road features such as speed or rural location.

**2. Older casualties are the most likely to be fatally or seriously injured.**
32.1% of casualties aged 66 and over are fatal or serious, against 18.7% to 23.4% for the other known age groups. The overall rate is 22.0%.
Evidence: Casualty Age by Severity (dot plot with overall reference line).
Implication: safety campaigns and road design could target older road users.

**3. Car occupants have the most casualties, but pedestrians and motorcyclists are at higher risk.**
Car occupants account for 205,444 casualties (52.8%), but 15.6% of them are fatal or serious. For pedestrians it is 31.2% (58,417 casualties) and for motorcycle riders and passengers 35.0% (48,385 casualties).
Evidence: Road User Type (bar length is casualties, colour is fatal and serious rate).
Implication: counts alone would hide the risk to vulnerable road users.

**4. Almost half of fatal and serious collisions are in 10 police forces.**
The top 10 forces account for 38,712 of 79,557 fatal and serious collisions (48.7%). The Metropolitan Police has 10,894, Police Scotland 5,472 and West Yorkshire 3,633.
Evidence: Police Force Ranking.
Caution: these are counts. The data has no traffic or population figures, so it cannot show which areas are riskiest per head.

**5. Cars dominate involvement, and vulnerable vehicles add a large share.**
Cars make up 379,140 of 557,277 vehicles (68.0%). Motorcycles (52,034) and pedal cycles (48,050) together are 18.0%. Drivers aged 26 to 45 are the largest group (199,265 vehicles, 35.8%).
Evidence: Vehicle Type and Driver Age.
Caution: 15.6% of vehicles have a missing driver age.

**6. Collisions peak on weekday mornings.**
The heatmap's darkest cells are at 8am on weekdays (busiest cell: 4,613 collisions). Mid-afternoon on weekdays is also dark.
Evidence: Day Hour Heatmap.
To confirm: check the full 24-hour view before quoting a specific afternoon peak.

**7. No sustained rise or fall in monthly collisions.**
Monthly collisions stay between about 7K and 10K over the 36 months, with a high around June 2023 (about 9.7K) and a low in early 2025 (about 7.1K).
Evidence: Monthly trend.
To confirm: read the exact values from the tooltips, and confirm the direction with Year-on-Year Change on Day 4.

## To verify before the Story

- Severity by Speed Limit: the 60 and 70 mph bars look to have a larger fatal and serious share. Read the exact percentages.
- Severity by Weather: fog and high-wind conditions look worse, but those groups are small. Check the counts before using it.
- Light x Road Surface: the 40.00% cell (dark, lighting unknown, flood) is probably a small group. Check its count.

## Limitations to carry into the README

- Age groups are different widths (for example 16 to 25 covers 10 years and 26 to 45 covers 20), so bar heights show counts, not risk per age.
- Missing values: driver age 86,851 (15.6% of vehicles), casualty age 8,219 (2.1% of casualties), and some speed limits (shown as Unknown).
- Light x Road Surface and the casualty age dot plot exclude Missing and Unknown values (see the calculation register).
- Fatal and Serious Rate uses adjusted severity, but casualty severity is the reported value.
- Rankings are counts, not rates per head.
- Great Britain only, so the map has no Northern Ireland points.
- The data shows patterns, not causes, and excludes unreported collisions and contributory factors.
