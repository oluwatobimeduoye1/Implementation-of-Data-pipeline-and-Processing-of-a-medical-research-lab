# XTD Research Labs — UK Carbon Intensity Data Pipeline

A data engineering case study built for **XTD Research Labs**, a scientific institution focused on environmental knowledge and sustainability. This project implements a complete ETL pipeline that extracts UK carbon intensity data from a public API, transforms it into daily aggregates, and loads it into a partitioned PostgreSQL data warehouse.

---

## Business Context

Environmental researchers at XTD Labs lacked a centralized, high-integrity repository for UK carbon intensity data. Without structured historical storage, the lab could not perform the deep-trend analysis needed to validate decarbonization policies or predict future energy grid requirements across the United Kingdom.

This pipeline closes that gap by providing a scalable, queryable warehouse of regional carbon and generation mix data.

---

## Project Objectives

- Enable continuous data collection for peer-reviewed environmental research
- Pinpoint carbon hotspots and identify successful green energy peaks by region
- Replace flat-file storage with a partitioned data warehouse capable of storing decades of regional metrics without performance loss
- Support longitudinal studies on UK energy transitions

---

## Pipeline Architecture

```
Carbon Intensity API
        │
        ▼
  Step 1 — Extract
  Python (Requests library)
  Fetch 30-minute interval data per UK region
        │
        ▼
  Step 2 — Transform
  Pandas
  Flatten nested JSON → aggregate to daily averages → round values
        │
        ▼
  Step 3 — Quality Validation
  Deduplication checks · Null value handling · Negative value checks
        │
        ▼
  Step 4 — Load
  PostgreSQL (partitioned tables)
  Structured warehouse for historical trend analysis
```

---

## Database Schema

### `dim_region`
A static lookup table providing a single source of truth for regional names, IDs, and electricity distribution network operators.

| Column | Description |
|---|---|
| region_id | Primary key |
| region_name | Name of the UK region |
| dno_region | Distribution Network Operator name |

### `fact_carbon_intensity`
A partitioned table storing daily average forecast values and qualitative index levels, optimized for fast historical trend analysis.

| Column | Description |
|---|---|
| date | Partition key (daily) |
| region_id | Foreign key to dim_region |
| forecast | Daily average carbon intensity forecast (gCO₂/kWh) |
| index | Qualitative intensity level (e.g. low, moderate, high) |

### `fact_generation_mix`
A wide-format table housing the daily averaged percentage breakdown of all fuel types used in electricity generation.

| Column | Description |
|---|---|
| date | Record date |
| region_id | Foreign key to dim_region |
| biomass, coal, imports, gas, nuclear, other, hydro, solar, wind | Daily average % share per fuel type |

---

## Tools & Technologies

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Data Extraction | `requests` library |
| Data Transformation | `pandas` |
| Database | PostgreSQL (with table partitioning) |
| Data Source | [Carbon Intensity API](https://api.carbonintensity.org.uk/) |

---

## Key Learning Outcomes

- Working with RESTful APIs using Python
- Flattening and processing nested JSON responses
- Data aggregation logic — transforming time-series data into daily metrics
- Data warehouse design and PostgreSQL table partitioning
- Data quality validation: deduplication, null handling, and negative value checks

---

## Specialization

**Domain:** Climate Change & Environmental Sustainability  
**Skills:** Data Pipeline Development · Relational Schema Design · Data Warehouse Development  

