# mutual-fund-data-pipeline
mutual-fund-bi-pipeline 
# Mutual Fund Data Analytics Pipeline

An end-to-end Data Engineering and Business Intelligence pipeline built to ingest, clean, structuralize, and load raw mutual fund market datasets into a localized relational SQLite Star Schema database. 

## 🎯 Task Objectives & Aims
* **Automated Data Cleaning:** Programmatically handle structural anomalies, map misaligned filenames, and standardize raw tracking files into structured data formats.
* **Relational Database Design (Star Schema):** Model and organize isolated dimensional attributes into clear Dimension (`dim_`) tables and dense transaction/metric Fact (`fact_`) tables connected via uniform foreign keys.
* **Transactional Verification:** Integrate automated database assertions to cross-verify row counts and data validation health immediately post-loading.
* **Business Intelligence Insights:** Formulate optimized SQL queries to query live relational tables, providing core strategic metrics on transaction types, total asset allocations, and regional transaction hotspots.

---

## 🏗️ Relational Database Schema Design

The centralized data core runs on **SQLite**, structuring the pipeline using an analytical **Star Schema** to enable rapid data retrieval:

### 🔹 Dimension Tables
* `dim_fund`: Scheme master records mapping unique AMFI identity codes.
* `dim_benchmark`: Benchmark index tracks.
* `dim_category`: Market asset class categorizations.
* `dim_industry`: Sector classification mapping.

### 🔸 Fact Tables
* `fact_transactions`: Granular investor execution logs storing values across localized currency components.
* `fact_nav`: Daily Net Asset Value fluctuation streams.
* `fact_performance`: Calculated trailing multi-year compound performance records.
* `fact_portfolio_holdings`: Allocation splits across distinct underlying security components.

---

## 🚀 Pipeline Flow & Execution Order

To test or spin up the data engine locally, execute the pipeline components sequentially from your terminal:

### Step 1: Ingest & Clean Raw Datasets
Reads raw data sources, drops target structural nulls, casts data formats, and outputs standard data formats to processed data structures.
```bash
python3 data_cleaning.py
Step 2: Establish Schema & Load Data Engine
python3 run_queries.py
Step 3: Run Business Intelligence Analytics
python3 run_queries.py
