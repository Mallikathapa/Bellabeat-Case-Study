# Bellabeat Wellness Analytics

A Python case study exploring when Fitbit users are most active and how those patterns could inform wellness campaigns for Bellabeat.

## Key findings

| Activity pattern | Peak time | Average steps in that hour |
| --- | --- | ---: |
| Overall | 6 PM | 592 |
| Weekdays | 6 PM | 630 |
| Weekends | 1 PM | 646 |

Fitbit's average activity intensity also peaked at **6 PM**. Weekend activity was concentrated earlier in the day, with the five highest-activity hours falling between **10 AM and 2 PM**.

## Recommendations for Bellabeat

- **Weekdays:** Pilot after-work walking content or an opt-in evening movement challenge. Track opt-ins and challenge completion.
- **Weekends:** Try a daytime walking challenge. Track participation and repeat engagement.
- **Campaign testing:** Compare activity-informed messaging and schedules with a standard campaign. Use actual click-through and conversion data to assess performance.

## Data and methodology

I analyzed **22,099 hourly records from 33 Fitbit participants** covering April 12 to May 12, 2016. I joined hourly step and intensity data on participant ID and timestamp, validated the merged records, and compared activity by hour and day type. I calculated each participant's average first so that participants with more records carried the same weight as others within each hour. An observation-weighted check also identified 6 PM as the overall step-count peak.

**Tools:** Python and Jupyter Notebook  
**Primary input files:** `hourlySteps_merged.csv` and `hourlyIntensities_merged.csv`

## Explore the project

[Analysis notebook](notebooks/)

### Overall hourly activity

![Average Fitbit steps by hour, with an overall peak at 6 PM](visualizations/overall_hourly_activity.png)

### Weekday vs. weekend activity

![Average Fitbit steps by hour, comparing weekdays and weekends](visualizations/weekday_weekend_activity.png)

## Limitations

The sample is small and reflects Fitbit usage in 2016. Recording coverage varied, and some zero-step records may reflect device non-wear. The weekday and weekend comparison is descriptive, and campaign timing recommendations should be tested with Bellabeat engagement data.
