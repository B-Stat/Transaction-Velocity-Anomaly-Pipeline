# Transaction-Velocity-Anomaly-Pipeline
Fintech transaction pipeline utilizing behavioral data segmentation to calculate account velocity and audit automated script anomalies.

### Project Scope: Behavioral Data Segmentation & Automated Script Risk Auditing

## Project Overview
This data pipeline processes high-volume payment ledgers to isolate automated account velocity and script-driven transaction bursts. By engineering conditional classification logic, the platform flags systematic processing signatures to assist fraud mitigation and risk management teams.

## Technical Implementation Details
The analysis structures anonymous transaction datasets by isolating high-velocity frequency vectors:
- **Velocity Tracking**: Aggregates records sharing exact sub-second or minute delta intervals (`time_delta`).
- **Risk Layering**: Utilizes conditional `CASE WHEN` algorithms to categorize transaction density thresholds into actionable compliance segments.

## Core Analytics Execution Engine
```sql
WITH user_behavior_profile AS (
    SELECT 
        Time AS time_delta,
        COUNT(*) AS requests_per_second,
        AVG(Amount) AS avg_purchase_value,
        SUM(Amount) AS total_financial_exposure
    FROM creditcard
    GROUP BY Time
)
SELECT 
    time_delta,
    requests_per_second,
    ROUND(avg_purchase_value, 2) AS avg_purchase_value,
    ROUND(total_financial_exposure, 2) AS total_financial_exposure,
    CASE 
        WHEN requests_per_second > 10 THEN 'CRITICAL RISK: Automated Script Signature'
        WHEN requests_per_second BETWEEN 5 AND 10 THEN 'MEDIUM RISK: High-Velocity Batch Activity'
        ELSE 'LOW RISK: Standard Human Consumer Behavior'
    END AS behavioral_risk_classification
FROM user_behavior_profile
ORDER BY requests_per_second DESC
LIMIT 10;
```

## 🖥️ Production Query Output Grid
*The screenshot below illustrates the execution output isolating active automated script signatures where request volume crosses our critical threshold (>10 requests/sec):*

<img width="969" height="217" alt="image" src="https://github.com/user-attachments/assets/31636968-94a4-4230-b3fd-c8fe28bd7049" />
