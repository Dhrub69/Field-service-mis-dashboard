# Field Service MIS, TAT & Escalation Dashboard (Excel)

An interactive Excel MIS dashboard tracking **650 simulated consumer-appliance service calls** (BLDC Ceiling Fans, Mixer Grinders, Water Purifiers, and Smart Locks) across **4 Zones, 12 Cities, and 12 Authorized Service Partners (ASPs)**.

## Dashboard Preview
<img width="1092" height="780" alt="WhatsApp Image 2026-12-04 at 05 59 01" src="https://github.com/user-attachments/assets/ad34abb0-8623-40a3-b97b-483ca8316176" />


## Automated Formula Sheet & Conditional Formatting
<img width="1600" height="740" alt="WhatsApp Image 2026-12-04 at 06 01 05" src="https://github.com/user-attachments/assets/5ca72ecc-eca3-4f81-a8e0-e6fa592cea40" />


## Key Features Built
- **Automated Spare-Part Lookups & SLA Targets:** Used `VLOOKUP` and `IF` formulas to join each service call with `Spare_Parts_Master` for unit cost and part-specific SLA targets.
- **TAT, SLA Breach & Ageing Buckets:** Calculated Turnaround Time (`Closed - Logged`) and pending call age, flagging SLA breaches (`TAT > SLA Target`) and grouping open tickets into `0-2`, `3-5`, `6-10`, and `10+` day buckets using Conditional Formatting.
- **Dynamic MIS Analysis & Executive Summary:** Built `COUNTIFS` and `AVERAGEIFS` summary tables powering 5 live KPI cards, 3 charts, and a 1-page Weekly Zonal Review Summary.

## Key Insights Uncovered
- **Overall Metrics:** 650 total calls | 524 closed | 126 pending backlog | 29.7% SLA breach rate | 2.7 days average closure TAT.
- **Underperforming ASPs:** EastTech Care Kolkata (54.5% breach) and SwiftFix Services Delhi (47.3% breach) account for 29% of all national breaches.
- **Backlog & Repeat Drivers:** 47 pending calls have aged beyond 5 days (mainly awaiting spare parts), while BLDC Fan PCB and Remote issues drive 50% of repeat complaints.

## Files Included
- `Field_Service_MIS_Dashboard.xlsx` — Complete 4-tab Excel workbook (`Dashboard`, `MIS_Analysis`, `Service_Calls_Raw`, `Spare_Parts_Master`).
