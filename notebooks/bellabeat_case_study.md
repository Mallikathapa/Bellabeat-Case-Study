
# Bellabeat Wellness Analytics
## A Data-Driven Marketing Case Study


### Project Overview
Business task: Analyze Fitbit smart-device usage data to identify when users are most physically active, examine variations in daily and weekly activity patterns, and translate these insights into informed marketing recommendations for Bellabeat.

Proposed product focus: Bellabeat's wellness app, as a potential vehicle for content and activity challenges. This is a strategic choice for recommendations, not a feature or capability confirmed by the data.

---

## 1. ASK — Business Understanding

### Business Problem
1. At what times of day are users most physically active?
2. Does activity vary between weekdays and weekends?
3. Are activity habits consistent across users?

The analysis answers Questions 1 and 2 and compares the overall peaks of two measures. Question 3 remains partially unanswered: including every participant in an hourly average does not establish whether individual users have similar peak hours. A participant-level variation analysis would be required to answer this question directly.

### Stakeholders
Urška Sršen (Co-founder and Chief Creative Officer), Bellabeat executive team, and marketing analytics team.

### Decision context
Understanding activity routines can help Bellabeat generate ideas for wellness-content themes and engagement experiments. The study does not observe ad impressions, clicks, purchases, or app-notification responses; consequently, peak physical activity should not be treated as the proven optimal advertising time.

---

## 2. PREPARE — Data Understanding

### Data Sources
| Data source | Purpose |
|---|---|
| `hourlySteps_merged.csv` | Primary hourly step-count analysis |
| `hourlyIntensities_merged.csv` | Supporting activity-intensity analysis |
| `dailyActivity_merged.csv` | Examined as a supporting source; not merged into hourly data |

The historical data covers April 12–May 12, 2016, with 22,099 hourly records from 33 Fitbit participants. Initial hourly-step checks found no missing values, exact duplicate rows, invalid timestamps, or repeated participant-hour records. Hourly steps ranged from 0 to 10,554.

### Data decisions: 
Zero-step observations were retained to avoid overstating activity, although some may reflect device non-wear. Participants contributed 88–736 hourly records, so the analysis uses participant-weighted averages to limit the influence of uneven recording coverage. Hourly steps and intensity had matching participant-hour keys.

---

## 3. PROCESS — Data Cleaning and Transformation

Hourly steps and intensity were merged one-to-one on Id and ActivityHour. Timestamps were converted to datetime, then Hour, DayOfWeek, and Date were derived. Validation confirmed 22,099 rows, 8 columns, no missing values, no duplicate participant-hour keys, and all 24 hours represented.

The analysis-ready file was saved as data/processed/hourly_activity_clean.csv

---

## 4. ANALYZE — Key Findings
Method: For each clock hour, first calculate each participant's average across their recorded dates, then average those participant-level means. This gives participants equal weight within each hour. Observation-weighted means were also checked for the overall peak.

### Finding 1: Overall Activity Patterns
| Clock hour | Participant-weighted mean hourly steps |
|---|---:|
| **6 PM** | **591.98** |
| 7 PM | 565.62 |
| 12 PM | 539.19 |
| 1 PM | 533.89 |
| 5 PM | 525.60 |

The lowest observed overall participant-weighted mean was 3 AM (7.03 steps). The observation-weighted calculation also identified 6 PM as the peak (599.17 steps), supporting the stability of the peak-hour identification under these two weighting choices.

Interpretation: Early evening is a pronounced recorded activity period, while overnight activity is low. This is a descriptive pattern rather than evidence of exercise purpose or advertisement receptiveness.

### Finding 2: Weekday vs. Weekend Activity
| Day type | Peak hour | Participant-weighted mean hourly steps | Participant coverage |
|---|---|---:|---:|
| **Weekday** | **6 PM** | **629.76** | 33 |
| **Weekend** | **1 PM** | **645.90** | 32 |

The five highest weekend hours cluster from 10 AM to 2 PM, while higher weekday activity includes late afternoon and evening. The unequal participant counts and observational nature of the data should be considered when comparing these groups. This is a descriptive comparison; no statistical significance test was performed.

Interpretation: Messaging built around evening routines on weekdays and daytime movement on weekends is worth testing, but the dataset cannot verify why the patterns occur.

### Finding 3: Activity Intensity
| Clock hour | Participant-weighted mean `AverageIntensity` |
|---|---:|
| **6 PM** | **0.358** |
| 7 PM | 0.348 |
| 5 PM | 0.347 |
| 12 PM | 0.326 |
| 1 PM | 0.309 |

Both step counts and the device-recorded AverageIntensity measure share the same overall peak hour, 6 PM. These values are Fitbit-derived intensity scores, not percentages. Matching peak times do not by themselves establish correlation across all hours or users.

The observation-weighted analysis also peaked at 6 PM (599.17 steps), supporting the peak-hour result across the two weighting approaches. The intensity score is a Fitbit-derived measure, not a percentage; matching peaks do not establish a statistical correlation. Differences shown are descriptive, not causal or proven statistically significant.
---

## 5. SHARE — Visualizations and Insights

### Overall Hourly Activity
![Overall Fitbit Hourly Activity](../visualizations/overall_hourly_activity.png)


Insight: The highest average step count occurs at 6 PM, following elevated daytime activity

### Weekday vs. Weekend Activity
![Weekday and Weekend Activity Comparison](../visualizations/weekday_weekend_activity.png)

Insight: Weekdays peak at 6 PM, while weekends peak at 1 PM. These patterns suggest different wellness-content themes, not proven best times to deliver ads.

### Executive implication
The dataset suggests when physical activity occurs, not when audiences respond to promotions. Marketing strategy should therefore use these results to generate campaign concepts and experiments, rather than immediately committing paid advertising spend to particular hours.
---

## 6. ACT — Business Recommendations

| Recommendation | Evidence | Proposed pilot | How to evaluate |
|---|---|---|---|
| **1. Evening movement campaign** | Overall and weekday steps peak at **6 PM**; overall intensity also peaks at **6 PM** | Pilot after-work walking/wellness content and, where supported, an opt-in evening movement challenge | Content engagement, opt-ins, challenge completion and downstream conversion |
| **2. Weekend daytime challenge** | Weekend peak occurs at **1 PM**, rather than the weekday 6 PM peak | Test a weekend walking or movement theme with optional participation and audience-appropriate creative | Challenge participation, repeat engagement, app retention |
| **3. Experiment with scheduling and messaging** | Activity patterns vary by day type, but activity does not measure advertising response | Run a controlled comparison of routine-informed messaging/schedules versus a standard campaign, using actual customer engagement data | Click-through rate, conversion rate, cost per acquisition, opt-out rate |

---

## 7. Limitations and Future Research

This analysis is based on a small sample of 33 Fitbit users from 2016, so the findings may not fully represent current Bellabeat customers. Some participants also recorded less data than others, and zero-step records may reflect either inactivity or times when the device was not worn. Additionally, the weekday analysis included 33 participants, while the weekend analysis included 32.

Since the dataset does not include advertising or customer engagement data, we cannot determine the best time to run marketing campaigns based on activity patterns alone.

For future research, I would explore how activity patterns differ across individual users and use actual Bellabeat customer data to test whether the proposed marketing strategies are effective.

---

## 8. Conclusion

After analyzing 22,099 hourly activity records, I found that users were most active around 6 PM, with both average steps and activity intensity reaching their highest levels at that hour. I also observed that activity patterns differed between weekdays and weekends, with weekday activity peaking in the evening and weekend activity peaking earlier in the afternoon.

These findings suggest opportunities for Bellabeat to develop wellness campaigns focused on evening routines and weekend activities. However, the effectiveness of these campaigns would need to be tested using actual customer engagement data.

Overall, this project helped me understand how to move from raw data to meaningful business insights by cleaning and validating data, analyzing activity patterns in Python, creating visualizations, and developing recommendations based on the findings.