# COMP 3610 Assignment #1: NYC Taxi Analysis

**Author:** Denelle Mohammed  
**Student ID:** 816039297

## Project Overview

This project performs a comprehensive analysis of NYC Yellow Taxi trip data from January 2024. The analysis includes data ingestion, cleaning, feature engineering, SQL-based analytics, and interactive visualizations to explore taxi usage patterns across zones, times, and payment methods.

## Key Features

- **Data Ingestion:** Programmatic download of parquet and CSV files with validation checks
- **Data Cleaning:** Removal of invalid trips (null values, negative fares, invalid distances, time anomalies)
- **Feature Engineering:** Derived columns including trip duration, speed, hour of day, and day of week
- **SQL Analysis:** 5 analytical queries using DuckDB to answer key business questions
- **Visualizations:** 5 interactive charts (bar, line, histogram, heatmap) built with Plotly
- **Interactive Dashboard:** Streamlit app with lazy loading and real-time filtering for exploring taxi metrics by zone/time/date/payment type

## Project Structure

```
COMP3610_A1/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── assignment1.ipynb                  # Jupyter notebook with full analysis
├── app.py                             # Streamlit dashboard application
├── data/
    ├── raw/                          # Raw downloaded files
    │   ├── yellow_tripdata_2024-01.parquet
    │   └── taxi_zone_lookup.csv
    └── processed/                    # Cleaned parquet files
        ├── cleaned_taxi.parquet
        └── zones.parquet
```

## Requirements

- Python 3.9+
- pip (Python package manager)

## Installation

### 1. Clone or Navigate to Project Directory

```bash
cd COMP3610_A1
```

### 2. Create Virtual Environment (Recommended)

```bash
python3 -m venv venv
source venv/bin/activate  # On macOS/Linux
# or
venv\Scripts\activate     # On Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### Key Dependencies

- **polars** - Fast DataFrame manipulation
- **duckdb** - SQL query engine
- **plotly** - Interactive visualizations
- **streamlit** - Web dashboard framework
- **pandas** - Data manipulation (for Plotly compatibility)
- **requests** - HTTP library for downloading files

## Setup Instructions

### Step 1: Download Data

The notebook will automatically download the required files on first run:
- NYC Yellow Taxi trip data (January 2024) - ~450MB parquet file
- NYC Taxi zone lookup reference - CSV file

**Note:** Ensure you have ~1GB of free disk space for raw data.

### Step 2: Run the Jupyter Notebook

```bash
jupyter notebook assignment1.ipynb
```

The notebook is organized into 3 main parts:

1. **PART 1: Data Ingestion & Storage**
   - Downloads files programmatically
   - Validates data schema and integrity
   - Reports row count and initial exploration

2. **PART 2: Data Transformation & Analysis**
   - Cleans data (removes invalid trips)
   - Engineers 4 derived features
   - Runs 5 SQL analytical queries
   - Saves processed files

3. **PART 3: Visualization Dashboard**
   - Displays key metrics (total trips, revenue, avg fare, etc.)
   - Creates 5 interactive visualizations:
     - Top 10 pickup zones (bar chart)
     - Average fare by hour (line chart)
     - Trip distance distribution (histogram)
     - Payment type breakdown (bar chart)
     - Trip volume heatmap (day × hour)

### Step 3: Run the Streamlit Dashboard

```bash
streamlit run app.py
```
**Link to access dashboard: https://app-dashboard-5d3t6xjxl5xukitdij79hg.streamlit.app/**
The dashboard opens in your browser with a two-tab interface:

**Overview Tab:**
- Summary metrics and KPIs
- Interactive filtering by date range, pickup hour, and payment type
- Lazy-loaded dataset with real-time filtering

**Charts Tab:**
- Top 10 pickup zones (bar chart)
- Average fare by hour (line chart)
- Trip distance distribution (histogram)
- Payment type breakdown (bar chart)
- Trip volume heatmap (day × hour)

**Performance Optimization:**
- Lazy loading with `polars.scan_parquet()` prevents loading the entire dataset into memory
- Filters are applied to the full dataset (~2.87M rows), then only the filtered results (~300K row maximum) are processed for visualizations
- This approach enables smooth, responsive filtering even on systems with limited RAM

## Data Processing Summary

### Cleaning Statistics

- **Initial rows:** 2,964,624
- **Rows removed:** ~95,000 (3.2%)
  - Invalid distances: 60,430 rows
  - Invalid fares: 34,555 rows
  - Null values: 0 rows
  - Time anomalies: 112 rows
- **Final dataset:** 2,869,527 rows

### Derived Features

| Column | Description |
|--------|-------------|
| `trip_duration_minutes` | Time between pickup and dropoff |
| `trip_speed_mph` | Distance ÷ duration (handles zero division) |
| `pickup_hour` | Hour of day (0-23) |
| `pickup_day_of_week` | Day name (Monday-Sunday) |
| `pickup_zone` | Zone name from lookup table |
| `pickup_borough` | Borough name from lookup table |

## Key Findings

1. **Taxi Demand:** Concentrated in Midtown Center, Upper East Side, and airports
2. **Pricing Patterns:** Peak fares (~$27.50) at 5 AM; stable $17-$19 midday
3. **Payment Methods:** Credit cards dominate (80%), cash (15%), other (<5%)
4. **Trip Distance:** 80% of trips are under 10 miles (short urban journeys)
5. **Temporal Patterns:** Higher demand on weekdays during commute hours; weekend peaks mid-morning

## Visualization Color Scheme

All charts use the **Viridis** color scheme for consistency:
- Bar charts: Color gradient by trip count
- Line chart: Viridis blue (#31688e)
- Histogram: Viridis blue
- Heatmap: Full Viridis gradient

## Troubleshooting

### Issue: Data files fail to download

**Solution:** Check internet connection and disk space. Manually download from:
- Taxi data: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet
- Zone lookup: https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv

Save to `data/raw/` folder.

### Issue: Streamlit app won't start

**Solution:**
```bash
# Clear Streamlit cache
rm -rf ~/.streamlit/

# Try running again
streamlit run app.py
```

### Issue: Memory errors with large dataset

**Solution:** The app uses lazy loading to efficiently handle the ~2.87M row dataset. Filtered subsets are capped at 300,000 rows for stability on Streamlit Cloud. For local systems with 4GB+ RAM, the full filtered dataset will process without issues. If problems persist:
- Click "Load data" button to initialize lazy loading
- Use sidebar filters to narrow your query before visualizations load
- Close other applications to free up memory

## Files Description

- **assignment1.ipynb** - Main analysis notebook with all code, outputs, and interpretations
- **app.py** - Streamlit dashboard (Python script)
- **requirements.txt** - All pip dependencies with pinned versions
- **.github/copilot-instructions.md** - Guidance document for AI coding agents

## Notes

- All timestamps are in UTC
- Fare amounts are in USD
- Taxi zones correspond to NYC community districts
- Payment type codes: 1=Credit card, 2=Cash, 3=No charge, 4=Dispute, 5=Unknown

## AI Tools Used

- ChatGPT for code and deployment issue debugging

---

**Last Updated:** February 17, 2026  
**Status:** Complete
