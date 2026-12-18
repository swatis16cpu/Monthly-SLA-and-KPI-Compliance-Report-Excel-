# Monthly-SLA-and-KPI-Compliance-Report-(Excel)

A monthly SLA and KPI compliance report built in Excel. It tracks 8 contractual metrics against their targets, flags breaches automatically and shows compliance % by month.

> **Note:** All data in this project is **sample data** for a fictional client (Jan to Jun 2026). It is a portfolio project, not real client work.

![Summary sheet](images/summary.png)
<!-- Add a screenshot of the Summary sheet at images/summary.png -->

## Why I built this

Operations and governance teams report SLAs and KPIs against contract targets every month. I built this report to practice that workflow: define the metrics, record actuals, check them against targets, explain breaches and publish a clear summary.

## What's in the workbook

File: `SLA_KPI_Report_Sample.xlsx`

| Sheet | Purpose |
|---|---|
| **Summary** | Pick a month from the dropdown to see the headline, scorecard, breach comments, a month-by-metric grid and a compliance trend chart |
| **Monthly_Data** | One row per month and metric with the actual value, automatic Met/Breached status, variance vs target and a comment for breaches |
| **SLA_Definitions** | The 8 metrics with type, unit, target, direction (Min or Max) and how each is measured |
| **README** | How to use the workbook, colour legend and assumptions |

## Metrics tracked

| ID | Metric | Type | Target |
|---|---|---|---|
| M01 | Incident Response within SLA | SLA | at least 95% |
| M02 | Incident Resolution within SLA | SLA | at least 90% |
| M03 | System Availability | SLA | at least 99.5% |
| M04 | First Contact Resolution | KPI | at least 75% |
| M05 | Average Resolution Time | KPI | at most 8.0 hrs |
| M06 | Reports Delivered On Time | SLA | 100% |
| M07 | Customer Satisfaction (CSAT) | KPI | at least 4.2 / 5 |
| M08 | Change Success Rate | SLA | at least 95% |

Targets are sample assumptions. They can be changed in the blue cells on `SLA_Definitions`.

## How it works

- **Status rule:** A metric is *Met* if it reaches its target in its direction (Min = at or above target, Max = at or below target). Otherwise it is *Breached*.
- **Compliance %:** Metrics met divided by metrics measured in the month.
- **Overall compliance target:** 90% (an assumption, editable on the Summary sheet).
- **Breach comments:** Each breach on `Monthly_Data` has a short cause, which shows on the Summary scorecard for the selected month.

## Sample results

- January and June: all 8 metrics met (100% compliance).
- February: 3 breaches (62.5% compliance), the lowest month.
- Across the six months: 8 breaches in total.

## Excel skills shown

- `INDEX` and `MATCH` lookups for targets, directions and comments
- `SUMIFS` and `COUNTIFS` for the monthly grid and compliance counts
- `IFERROR` to keep the report free of errors when data is missing
- Dropdown data validation for the month selector and metric IDs
- Conditional formatting for Met/Breached status and breach highlighting
- A combined column and line chart (compliance % vs target)
- A helper key column for multi-criteria lookups

## How to use

1. Download `SLA_KPI_Report_Sample.xlsx` and open it in Excel.
2. On **Summary**, choose a month in the yellow cell (C4).
3. To add data, enter a Month, Metric ID, Actual and optional Comment on **Monthly_Data**, and copy the grey formula cells down.
4. To change targets, edit the blue cells on **SLA_Definitions**.

**Colour legend:** blue text = input, black text = formula, yellow fill = selector or key assumption.

## Possible next steps

- Automate the monthly refresh with Power Query or a macro
- Add an incident log sheet so the incident SLAs are calculated from raw ticket data
- Build the same report in Power BI

## Author

Swati Shinde | [LinkedIn](#) | [GitHub](#)
