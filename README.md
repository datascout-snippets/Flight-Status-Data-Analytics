# Flight Status & Air Traffic Analysis

Two-page Power BI dashboard analyzing U.S. domestic flight punctuality and airport traffic patterns.

## Objective
Airlines and airports both care about delays but look at the problem differently — airlines want to know *which carrier* and *which day* underperforms, while airports care about *when* traffic peaks. This project builds a page for each view.

## Tools
Power BI (map visuals, slicers, drill-through)

## Page 1: Flight Status Analysis
- On-Time vs Delayed vs Cancelled breakdown: 269K on-time (59%), 174K delayed (38%), 10K cancelled (2%)
- Same breakdown re-cut by day of week to check whether delays cluster on specific weekdays
- Average delay minutes tracked as a headline KPI
- Avg. delay by airline, split by year (2009–2011), covering 10 carriers including Delta, United, American, Southwest, and regional carriers (AirTran, Comair, Mesa, ExpressJet)
- Airline filter to isolate a single carrier's performance trend

## Page 2: Air Traffic Analysis
- Filters for Airport Origin (BWI, DCA, IAD), Day of Week, Month, and Airline
- Map visual pinning the selected airport
- Number of Flights by Departure Hour — a histogram showing traffic clearly peaks in the 06:00–08:00 morning window (~46K flights at 08:00), with a secondary peak around midday

## Key findings
- Roughly 4 in 10 flights in this dataset were delayed — cancellations are a small share (2%) compared to delays, so the operational problem is mostly about *lateness*, not *no-shows*
- Delay performance varies meaningfully by airline and by year, which the year slicer makes easy to isolate
- Airport traffic is heavily concentrated in the early-morning departure bank — relevant for staffing and gate-scheduling questions

## Files
- `flight_status_dashboard.pbix`
- Screenshots included in this folder
