# Project Overview

## Introduction

This project demonstrates an end-to-end Data Engineering Pipeline built using Azure Databricks, Azure Data Lake Storage Gen2 (ADLS Gen2), Unity Catalog, and PySpark following the Medallion Architecture (Bronze → Silver → Gold).

The pipeline ingests earthquake data from an external source, processes it through multiple layers, and stores curated datasets for analytics and reporting.

The project also showcases:

- Azure Databricks Job Orchestration
- Unity Catalog External Locations
- ADLS Gen2 Storage Integration
- PySpark-based Data Processing
- Automated Workflow Execution
- Medallion Architecture

---

## Problem Statement

Organizations often need to ingest raw data from external systems and transform it into clean, analytics-ready datasets.

This project demonstrates how modern cloud data platforms can be used to:

- Ingest raw data
- Store data efficiently
- Clean and transform datasets
- Build reliable pipelines
- Orchestrate workflows automatically

using Azure Databricks and Azure Storage.

---

## Architecture

The project follows the Medallion Architecture:

Raw Data Source

↓

Bronze Layer

↓

Silver Layer

↓

Gold Layer

Bronze stores raw data.

Silver stores cleaned and transformed data.

Gold stores curated datasets ready for reporting and analytics.

---

## Technologies Used

| Technology                   | Purpose                |
| ---------------------------- | ---------------------- |
| Azure Databricks             | Data Processing        |
| PySpark                      | Data Transformation    |
| Azure Data Lake Storage Gen2 | Data Storage           |
| Unity Catalog                | Data Governance        |
| Databricks Jobs              | Workflow Orchestration |
| Python                       | Data Processing        |
| REST API                     | Data Source            |

---

## Workflow

1. Extract earthquake data from source.
2. Store raw records in Bronze container.
3. Clean and transform data in Silver layer.
4. Generate curated datasets in Gold layer.
5. Orchestrate the workflow using Databricks Jobs.
6. Monitor and schedule executions.

---

## Key Features

- End-to-End Data Pipeline
- Medallion Architecture
- Automated Job Scheduling
- Unity Catalog Integration
- External Locations
- ADLS Gen2 Storage
- PySpark Transformations
- Scalable Cloud Architecture

---

## Future Improvements

- Delta Lake Integration
- Delta Live Tables (DLT)
- CI/CD with GitHub Actions
- Azure Data Factory Integration
- Power BI Dashboard
- Data Quality Monitoring
