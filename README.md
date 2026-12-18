# NYC Taxi Medallion Architecture — Microsoft Fabric + Frontend Integration

End-to-end Data Engineering project built in Microsoft Fabric using Medallion Architecture, Direct Lake, and Power BI, connected to a React frontend portal to demonstrate Full Stack analytics delivery.

## Architecture Flow

NYC TLC Yellow Taxi (Parquet) → OneLake `Files/raw/` → Bronze Delta → Silver Delta (cleaned) → Gold Delta (V-Order optimized) → Direct Lake Semantic Model → Power BI Report → React Frontend Portal.

## Fabric Components

- **Workspace:** `Portfolio-Fabric-DE-Taxi`
- **Lakehouse:** `nyc_taxi_lakehouse`
- **Landing Zone:** `Files/raw/yellow_tripdata_2026-01.parquet`
- **Bronze Table:** `bronze_yellow_taxi_raw` (raw data + ingestion audit columns)
- **Silver Table:** `silver_yellow_taxi_clean` (cleaned + enriched with `trip_duration_min`)
- **Gold Tables:** `gold_taxi_daily_summary`, `gold_taxi_zone_summary`
- **Pipeline:** `pl_nyc_taxi_medallion` (scheduled orchestration)
- **Semantic Model:** `sm_nyc_taxi_analytics` (Direct Lake)
- **Report:** `NYC_Taxi_Executive_Report`

## Data Quality (Silver Layer)

Handled real-world messy records using PySpark:
- Removed negative and zero fares
- Filtered null / zero passenger counts
- Constrained timestamps to Jan 2026
- Removed duplicate trips
- Computed trip duration in minutes
- Enforced assertion gate before writing to Gold

## Full Stack Frontend Integration

To show how Fabric data reaches end users, a React + Tailwind portal was built:
- **Dashboard View:** KPI cards + embedded Power BI report (`autoAuth` / Embed URL) displaying live Direct Lake visuals
- **Architecture View:** Explains the Landing → Bronze → Silver → Gold → Orchestration workflow for stakeholders

## How to Connect Frontend to Fabric

1. Create and save a report in Power BI / Fabric from the Direct Lake semantic model.
2. Copy the **Report ID** and construct the embed URL:
   `https://app.powerbi.com/reportEmbed?reportId=YOUR_REPORT_ID&autoAuth=true`
3. Add the URL to `.env.local`:
   ```env
   VITE_PBI_EMBED_URL=https://app.powerbi.com/reportEmbed?reportId=YOUR_REPORT_ID&autoAuth=true
   VITE_PBI_REPORT_ID=YOUR_REPORT_ID
   VITE_PBI_ACCESS_TOKEN=demo