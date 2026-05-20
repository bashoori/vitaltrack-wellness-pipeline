# VitalTrack Wellness Pipeline

Real-time health data aggregation and analytics pipeline. Demonstrates time-series data handling, streaming architecture, and healthcare data integration.

## Overview

Wearables (Fitbit, Apple Watch, Oura) generate continuous streams of health data—heart rate, sleep, activity, stress. A wellness platform needs to aggregate this data, detect anomalies, and generate insights in near-real-time.

**Key Topics**
- Time-series data (irregular sampling, missing values, gaps)
- Real-time data ingestion and aggregation
- Health data standards (HL7 FHIR concepts)
- Windowing and time-based calculations
- Anomaly detection (heart rate, sleep quality)
- Privacy and data retention (HIPAA considerations)

## The Problem

A wellness app collects health data from multiple wearable devices:
- **Heart rate data**: 1 reading per minute (1,440 per day) from multiple devices
- **Sleep data**: 1 record per sleep session (sleep stage, duration, quality score)
- **Activity data**: step count, distance, calories burned (hourly or per activity)
- **Stress levels**: inferred from heart rate variability

**Business Questions:**
- Is user's average resting heart rate improving?
- How's their sleep quality trending?
- Are they meeting activity goals?
- Detect anomalies (heart rate spike, sleep disruption)?

**Technical Challenges:**
- Data arrives at irregular intervals (not synchronized)
- Gaps (user didn't wear device, data sync failed)
- Multiple sources with different schemas
- Need real-time insights (not batch overnight)
- Must handle sensitive health data (encryption, access control)

## Architecture

### Data Sources
1. **Wearable APIs** (Fitbit, Apple HealthKit, Oura) — push or pull health data
2. **User Events** (app events, manual entries) — context for health data
3. **Health Records** (optional EHR integration) — clinical context

### Processing Pipeline

**Ingestion Layer**
- Consume from wearable APIs (async, batched)
- Normalize into standard schema
- Preserve device timestamps + sync times

**Staging Layer**
- Deduplicate readings (same data pushed multiple times)
- Fill gaps (linear interpolation for missing readings)
- Detect outliers (impossibly high/low values)
- Flatten nested JSON (wearable APIs are complex)

**Analytics Layer**
- Calculate rolling averages (7-day, 30-day trends)
- Compute time-window statistics (daily, weekly summaries)
- Generate health scores (composite: HR + sleep + activity)
- Detect anomalies (Z-score, threshold-based)

**Output**
- **Daily summaries**: Avg HR, sleep quality, activity, stress (one row per user per day)
- **Health alerts**: Anomalies, trend changes, milestone achievements
- **Time-series data**: Raw or aggregated for dashboards

### Example: Heart Rate Aggregation

```sql
-- 7-day rolling average of resting heart rate
SELECT
    user_id,
    date,
    ROUND(AVG(resting_hr) OVER (
        PARTITION BY user_id
        ORDER BY date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ), 1) AS resting_hr_7day_avg
FROM heart_rate_daily
WHERE date >= DATE_SUB(NOW(), INTERVAL 90 DAY)
```

## Key Design Decisions

### 1. Time-Series Foundation
Health data is fundamentally time-series:
- Events at specific timestamps
- Trends over days/weeks/months
- Seasonality (better sleep in winter, higher activity in summer)

Tools: TimescaleDB (PostgreSQL extension), InfluxDB, or Clickhouse for time-series queries.

### 2. Windowing and Aggregation
Health insights emerge from aggregated time windows, not individual readings.
- **Minute**: raw readings
- **Hour**: averages (are they active?)
- **Day**: summaries (daily goal progress)
- **Week/Month**: trends (improving?)

### 3. Anomaly Detection
Spikes need context:
- A heart rate of 120 is normal during exercise, abnormal at rest
- Missed sleep data ≠ poor sleep (might be device sync issue)

Use statistical methods (Z-score, IQR) with domain context.

### 4. Data Retention & Privacy
Health data is sensitive (HIPAA if in US):
- Encrypt at rest and in transit
- Limit access (only authorized users see their own data)
- Retain only as long as necessary (auto-delete old readings)
- Audit access (who viewed what, when)

## Project Structure

```
vitaltrack-wellness-pipeline/
├── python/
│   ├── dag_logic.py            # Airflow DAG definition
│   └── flatten_json.py         # Data normalization
├── sql/
│   └── heart_rate_window.sql   # Time-window aggregations
├── Readme.md
├── vitaltrack_cloud_integration.md
└── requirements.txt
```

## Running It

### Local Development
```bash
pip install -r requirements.txt
python python/flatten_json.py < raw_wearable_data.json
python python/dag_logic.py --date 2026-05-20
```

### Production (Airflow + Cloud)
```python
# DAG runs daily, pulling latest wearable data
from airflow import DAG
from airflow.operators.python import PythonOperator

dag = DAG('vitaltrack_wellness', schedule_interval='0 3 * * *')  # 3 AM daily

task_ingest = PythonOperator(
    task_id='ingest_wearable_data',
    python_callable=fetch_from_wearable_apis
)

task_normalize = PythonOperator(
    task_id='normalize_schema',
    python_callable=flatten_and_validate
)

task_aggregate = PythonOperator(
    task_id='compute_daily_summary',
    python_callable=calculate_rolling_averages
)

task_detect_anomalies = PythonOperator(
    task_id='detect_anomalies',
    python_callable=flag_health_alerts
)

task_ingest >> task_normalize >> task_aggregate >> task_detect_anomalies
```

## Sample Outputs

### Daily Health Summary
| user_id | date | resting_hr | hr_7day_avg | sleep_hours | sleep_quality | steps | hr_zone_time | anomalies |
|---|---|---|---|---|---|---|---|---|
| U123 | 2026-05-20 | 62 | 61.3 | 7.2 | 85 | 8,200 | 15 min | None |
| U124 | 2026-05-20 | 58 | 59.1 | 6.1 | 72 | 3,400 | 8 min | Low sleep |

### Health Alerts
- **Trend Alert**: U123's resting HR increased 5 bpm over 2 weeks (stress/illness?)
- **Anomaly Alert**: U124's sleep dropped from 7h to 4h (health event?)
- **Milestone**: U125 achieved 7-day average activity goal 5 days in a row

## What This Demonstrates

**Time-Series Thinking**
- Understood temporal data structure (irregular sampling, gaps, trends)
- Used appropriate aggregation windows (minute → hour → day)
- Detected anomalies in context (normal vs. abnormal varies by situation)

**Health Data Skills**
- Normalized multiple wearable formats
- Handled sensitive health data responsibly
- Integrated disparate health data sources

**Analytics Design**
- Translated raw data into actionable insights
- Built both alerts (anomalies) and summaries (trends)
- Designed for user engagement (streaks, milestones)

## What I'd Do Differently

1. **Real-time streaming** (Kafka) instead of batch (Airflow)
   - Health events detected immediately, not 24h later
   - Alerts sent in real-time, not daily digest

2. **Predictive modeling**
   - Forecast sleep quality based on stress/activity
   - Predict health events (infection, fatigue) from patterns

3. **Personalized baselines**
   - "Normal" varies by person (athlete vs. sedentary)
   - Learn individual patterns, alert on deviation

4. **Privacy-first architecture**
   - Client-side encryption (data never unencrypted on servers)
   - Differential privacy (aggregate insights without exposing individuals)

5. **FHIR compliance**
   - Integrate with EHRs using FHIR standard
   - Enable interoperability with healthcare systems

## Production Considerations

**Reliability:**
- Retries on API failures (wearables are flaky)
- Backfill missing data (reprocess when sync completes)
- Validation gates (reject obviously wrong values)

**Performance:**
- Index on (user_id, date) for fast retrieval
- Partition by month (old data rarely queried)
- Aggregate at ingest (don't store 1,000s of raw readings)

**Privacy:**
- Encrypt PII (name, email) separately from health data
- Audit logs (who accessed what)
- Data retention policy (auto-delete after 1 year)

## Next Steps

- Migrate to real-time streaming (Kafka + Spark)
- Add predictive models (fatigue, illness prediction)
- Build user-facing insights dashboard
- Integrate with healthcare providers (FHIR)
- Implement privacy-preserving analytics (differential privacy)

---

**The point:** Health data is complex—irregular, gappy, sensitive. This pipeline shows how to handle real-world temporal data, build actionable insights, and respect user privacy. That's production-grade health data engineering.
