# NYC Taxi Medallion Architecture — Microsoft Fabric

Data Engineering portfolio project built in Microsoft Fabric.

## Architecture
Landing Zone (OneLake) → Bronze → Silver → Gold → Direct Lake → Power BI

## Components
- Workspace: `Portfolio-Fabric-DE-Taxi`
- Lakehouse: `nyc_taxi_lakehouse`
- Bronze: `bronze_yellow_taxi_raw`
- Silver: `silver_yellow_taxi_clean`
- Gold: `gold_taxi_daily_summary`, `gold_taxi_zone_summary`
- Pipeline: `pl_nyc_taxi_medallion`
- Semantic Model: `sm_nyc_taxi_analytics`
- Report: `NYC_Taxi_Executive_Report`

## Data Quality (Silver Layer)
- Removed negative/zero fares
- Filtered null passenger counts
- Removed duplicates
- Fixed invalid timestamps
- Computed trip duration
- Assertion gate before Gold

## Screenshots
Screenshots in the `screenshots/` folder.