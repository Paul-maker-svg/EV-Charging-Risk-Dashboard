# EV Charging Behavior & Financial Risk Dashboard

Interactive Excel dashboard analyzing EV charging behavior, charging efficiency, app engagement, infrastructure performance, and financial risk across 18,946 EV users.

## Dashboard Preview

![Dashboard Demo](dashboard_preview.gif)

## Project Objectives

- Analyze EV charging behavior across different user segments
- Investigate relationships between charging efficiency and financial risk
- Explore the impact of app engagement on charging efficiency
- Examine financial risk distribution across income levels
- Analyze charging infrastructure and operational efficiency

## Tools & Skills Used

- Microsoft Excel
- Power Query
- Data Cleaning
- Feature Engineering
- XLOOKUP / VLOOKUP
- SUMIFS / COUNTIFS
- PivotTables
- PivotCharts
- Slicers
- DAX Measures
- Dashboard Design
- Business Storytelling

## Key Features

- Interactive slicers for EV type, usage segment, and app engagement
- KPI cards showing total users, risk metrics, efficiency, and app usage
- Risk analysis by income level and app engagement
- Charging efficiency analysis using cost per km and km per charging session
- Clean dashboard layout with business insights

## Engineered Features

- Risk_Category
- Payment_Reliability
- App_Engagement
- Usage_Segment
- Efficiency_Group
- Cost_Per_Km
- Km_Per_Charging_Session

## Key Insights

- Moderate users represent the largest EV charging segment.
- Lower-income users show a higher proportion of default risk.
- High-risk users experience higher charging cost per kilometer.
- Low-risk users travel farther per charging session, indicating better charging efficiency.
- Higher app engagement appears associated with improved charging efficiency.
- Poor payment reliability strongly aligns with elevated financial risk.

## Dataset Information

- Rows: 18,946
- Columns: 17+
- Dataset type: Structured EV charging behavior and financial risk data
- Each row represents an individual EV user

## Files in This Repository

- `EV_Charging_Dashboard.xlsx` — final Excel dashboard
- `dashboard_preview.gif` — dashboard interaction preview
- `dashboard_screenshot.png` — static dashboard screenshot
- `README.md` — project documentation

## Limitations

- The dataset contains summarized user-level information, not transaction-level charging sessions.
- Income is provided as categories rather than exact salary values.
- Relationships identified in the dashboard show association, not causation.