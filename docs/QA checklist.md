# QA checklist and issue log

## KPI validation
Checked independently with Python (pandas) on the nine source CSV files, 2023 to 2025.

| KPI | Source value | Dashboard value | Result |
|---|---|---|---|
| Total Collisions | 306,710 | 306.7K | Pass |
| Total Casualties | 389,132 | 389.1K | Pass |
| Fatal Collisions | 4,477 | 4.5K | Pass |
| Fatal and Serious Rate (adjusted) | 25.94% | 25.94% | Pass |
| Collisions vs previous year (2025 vs 2024) | +0.6% | +0.6% | Pass |
| Total Vehicles | 557,277 | 557.3K | Pass |
| Vehicles per Collision | 1.82 | 1.82 | Pass |
| Fatal Casualties | 4,764 | 4.8K | Pass |
| Casualties per Collision | 1.27 | 1.27 | Pass |

## Functional tests
| # | Test | Expected | Result |
|---|---|---|---|
| 1 | Year = 2023 | Total Collisions 104.3K, rate 25.10% | Pass |
| 2 | Year = 2024 | Total Collisions 100.9K, rate 25.95%, YoY stays +0.6% | Pass |
| 3 | Severity = Fatal, Year = All | Total Collisions 4.5K, rate 100% | Pass |
| 4 | Police Force and Urban or Rural filters | Charts and KPIs update on all pages | Pass |
| 5 | Change Select Measure | Trend and police ranking values and titles change | Pass |
| 6 | Click a police bar, then click again | Overview filters, then resets | Pass |
| 7 | Drill trend up to year and back to month | Levels change correctly | Pass |
| 8 | Hover a casualty age bar | Matching dot highlights | Pass |
| 9 | Six navigation buttons | Each opens the correct page | Pass |
| 10 | Tooltips on every chart | Readable text, no errors | Pass |
| 11 | Unknown and missing values | Labelled clearly, no null badges on dashboards | Pass |

## Issue log
| # | Issue | Correction | Status |
|---|---|---|---|
| 1 | Collision map points overlapped and were unreadable | Map removed; police force ranking answers business question 3 | Closed |
| 2 | Clicking a police force did not filter the Overview | Filter action recreated | Closed |
