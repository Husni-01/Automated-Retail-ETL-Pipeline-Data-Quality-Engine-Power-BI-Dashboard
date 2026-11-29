# Automated Retail ETL Pipeline, Data Quality Engine & Power BI Dashboard

An end-to-end, idempotent retail data engineering pipeline that ingests daily point-of-sale (POS) transaction files into an immutable **Bronze** archive, isolates anomalies through a rule-based **Python Data Quality Engine**, loads curated records into a **PostgreSQL Star Schema**, and surfaces business KPIs alongside pipeline health metrics in **Power BI**.

---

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
