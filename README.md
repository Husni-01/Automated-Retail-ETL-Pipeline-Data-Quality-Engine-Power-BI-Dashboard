# Automated Retail ETL Pipeline, Data Quality Engine & Power BI Dashboard

An end-to-end, idempotent retail data engineering pipeline that ingests daily point-of-sale (POS) transaction files into an immutable **Bronze** archive, isolates anomalies through a rule-based **Python Data Quality Engine**, loads curated records into a **PostgreSQL Star Schema**, and surfaces business KPIs alongside pipeline health metrics in **Power BI**.

# retail-etl-quality-pipeline

An automated retail ETL pipeline, data quality engine, PostgreSQL star schema, and Power BI reporting solution designed for reliable daily sales ingestion and observability.

---

## Project Structure

```text
retail-etl-quality-pipeline/
├── config/
│   └── settings.py                 # Environment configuration & validation
├── data/
│   ├── landing/                    # Incoming POS drop folder
│   ├── raw/                        # Immutable Bronze layer (YYYY/MM/DD/)
│   └── quarantine/                 # Rejected records CSV archive
├── sql/
│   ├── ddl/
│   │   └── 01_schema.sql           # Star schema, constraints & audit tables
│   └── views/
│       └── 01_vw_retail_sales.sql  # Curated analytical view for Power BI
├── src/
│   ├── __init__.py
│   ├── extract.py                  # Bronze ingestion & SHA-256 verification
│   ├── quality_engine.py           # Schema, null, domain & dedup checks
│   ├── transform.py                # Standardization & monetary enrichment
│   ├── load.py                     # Transactional PostgreSQL upsert loader
│   └── pipeline.py                 # CLI orchestrator & structured logging
├── tests/
│   ├── test_quality_engine.py      # Edge-case & row-conservation unit tests
│   ├── test_transform.py           # Type casting & calculation tests
│   └── test_load_idempotency.py    # Duplicate-run idempotency tests
├── dashboard/
│   └── retail_analytics.pbix       # Power BI Desktop report
├── .env.example                    # Template for local environment variables
├── .gitignore
├── requirements.txt
└── README.md

## Table of Contents
- [Architecture Overview](#architecture-overview)
- [Key Engineering Features](#key-engineering-features)
- [Sample Batch Walkthrough](#sample-batch-walkthrough)
- [Project Structure](#project-structure)
- [Data Model (PostgreSQL Star Schema)](#data-model-postgresql-star-schema)
- [Data Quality & Failure Breakpoints](#data-quality--failure-breakpoints)
- [Setup & Installation](#setup--installation)
- [Running the Pipeline & Tests](#running-the-pipeline--tests)
- [Power BI Dashboard Overview](#power-bi-dashboard-overview)

---

## Architecture Overview

The pipeline follows a **Medallion-style architecture** (Bronze -> Silver -> Gold) with a **Dead-Letter / Quarantine pattern** so malformed records never crash batch execution or corrupt downstream revenue reports.

```mermaid
flowchart LR
    A[Landing Zone<br/>sales_YYYY_MM_DD.csv] --> B[Stage 1: Extract<br/>Immutable Bronze Archive<br/>SHA-256 Checksum]
    B --> C{Stage 2: Python<br/>Data Quality Engine}
    C -->|Valid Records| D[Stage 3: Transform<br/>Standardize & Enrich]
    C -->|Invalid Records| E[Quarantine Layer<br/>rejected_YYYY_MM_DD.csv<br/>+ quarantine_logs]
    D --> F[Stage 4: Idempotent Load<br/>PostgreSQL Star Schema<br/>+ pipeline_run_logs]
    E --> G[Stage 5: Power BI<br/>Engineering Health View]
    F --> H[Stage 5: Power BI<br/>Retail Executive KPIs]
