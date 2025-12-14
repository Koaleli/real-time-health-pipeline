# Real-Time Health Data Pipeline

This project demonstrates an end-to-end data engineering pipeline for
integrating facility-level EMR data and DHIS2-style aggregate health data
into a centralized analytics warehouse.

The pipeline is designed for low-resource health systems such as those
found in Lesotho and Eswatini.

---

## Problem Statement
Health data is often fragmented across multiple systems, leading to:
- Delayed reporting
- Poor data quality
- Manual Excel-based workflows
- Limited real-time visibility

---

## Solution Overview
This pipeline:
- Ingests EMR (CSV) and DHIS2-style (Excel) data
- Performs data validation and quality checks
- Loads data into a PostgreSQL data warehouse
- Produces analytics-ready datasets for dashboards and reporting

---

## Architecture
EMR CSV / DHIS2 Export  
→ Python ETL  
→ Data Quality Checks  
→ PostgreSQL Data Warehouse  
→ Analytics & Dashboards

---

## Tech Stack
- Python
- SQL
- PostgreSQL
- Docker
- Airflow / Cron (planned)
- Power BI / Superset (planned)

---

## Project Status
🚧 In progress – ingestion layer under development

---

## Author
Aspiring Data Engineer | Health Informatics
