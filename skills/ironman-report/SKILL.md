---
name: ironman-report
description: Use this skill when working on the Ironman Klagenfurt 2026 training analysis. Triggers include: running or updating the training report script, analyzing Strava workout data fetched from Cloudflare R2, interpreting coaching output (TSS, FTP zones, CSS, threshold pace/HR), modifying athlete config values, or adding new activities. Also use when the user asks about triathlon training load, performance metrics, or race readiness relative to the June 2026 race date.
---

# Ironman Report — Klagenfurt 2026 Training Analysis

## Project Overview

A Python script that fetches workout JSON files from Cloudflare R2 (via a Cloudflare Worker) and generates a coaching report with per-session metrics and training load analysis.

## Project Location

```
~/Development/scripts/IronmanReport/
├── ironman_report.py    # Main script — fetches data, computes metrics, writes outputs
├── ironman_report.txt   # Generated coaching report (full narrative)
└── ironman_report.csv   # Generated per-session data table
```

## Athlete Config (inside ironman_report.py)

```python
ATHLETE = {
    "ftp":            290,   # watts — cycling threshold power
    "css":            122,   # sec/100m — swim critical speed (1:22/100m)
    "threshold_pace": 278,   # sec/km — run threshold (4:38/km)
    "threshold_hr":   151,   # bpm
    "weight":         100,   # kg
    "age":            48,
}
RACE_DATE = datetime(2026, 6, 14, tzinfo=timezone.utc)
```

## Data Source

- Worker endpoint: `https://bitter-disk-62ad.moises-prat.workers.dev`
- Activity files are stored in Cloudflare R2 under `activities/{athlete_id}/{year}/{month}/{activity_id}.json`
- JSON schema: `{ schema_version, ingested_at, athlete_id, activity_id, activity: {...strava fields...}, streams: { watts, heartrate, ... } }`

## Running the Script

```bash
cd ~/Development/scripts/IronmanReport
pip install requests
python ironman_report.py
# Outputs: ironman_report.txt and ironman_report.csv
```

## Adding New Activities

Add the R2 file path to the `FILES` list in `ironman_report.py`:
```python
FILES = [
    "activities/11974450/YYYY/MM/activity_id.json",
    ...
]
```

## Key Metrics Computed

- **TSS** (Training Stress Score) per session
- **Power zones** relative to FTP (cycling)
- **Pace zones** relative to threshold pace (running)
- **HR zones** relative to threshold HR
- **CSS-based** swim analysis
- **Countdown to race** and cumulative training load trend
