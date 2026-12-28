# MetroMart – Project Output

## Workflow Diagram

This folder contains the visual representation of the proposed end-to-end workflow for the MetroMart AWS Cloud Data Engineering project.

### Workflow File

**File Name:** `MetroMart_Project_Workflow.png`

The workflow diagram illustrates how data moves through different stages of the proposed AWS data engineering pipeline.

### Workflow Stages

1. **Data Sources** – Collects orders, payments, inventory, delivery and customer data.
2. **Data Ingestion** – Receives batch CSV files and simulated streaming events.
3. **Amazon S3 Data Lake** – Organises data into Raw, Quarantine and Curated zones.
4. **Data Processing** – Uses AWS Glue and PySpark for cleaning, validation, deduplication and transformation.
5. **Data Catalog** – Uses AWS Glue Data Catalog to maintain dataset schemas and metadata.
6. **Data Analytics** – Uses Amazon Athena to execute SQL queries on curated datasets.
7. **Business Reports** – Supports sales, payment, inventory and delivery analysis.

### Monitoring and Orchestration

- **Amazon CloudWatch:** Monitors pipeline execution, errors and processing metrics.
- **AWS Step Functions:** Coordinates workflow stages and supports failure recovery.

### Purpose

The workflow diagram provides a clear overview of the proposed data pipeline, showing how raw business data is transformed into structured, analytics-ready information.

### Project Status

The diagram represents the proposed architecture and workflow during the documentation phase. Actual AWS execution and deployment evidence will be added after implementation.

---

**Project:** MetroMart – AWS Serverless Data Lake

**Hackathon:** Day 07 – Cloud Data Engineering
