# MetroMart – AWS Serverless Data Lake Architecture

## 1. Overview

This document explains the proposed AWS architecture for the MetroMart Cloud Data Engineering Hackathon.

The solution is designed to collect batch and streaming data, store it in a data lake, process and validate records, and provide analytics-ready datasets for business reporting.

## 2. Architecture Diagram

[View Architecture Diagram (PDF)](MetroMart_AWS_Data_Lake_Architecture.pdf)

## 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores raw, quarantine and curated data |
| Amazon Kinesis | Handles streaming event ingestion |
| AWS Glue | Performs ETL and data transformation |
| AWS Glue Data Catalog | Maintains schemas and table metadata |
| Amazon Athena | Executes SQL queries on curated data |
| AWS IAM | Manages access permissions |
| AWS KMS | Supports data encryption |
| Amazon CloudWatch | Monitors errors and processing activities |
| AWS Step Functions | Coordinates workflow execution and retries |

## 4. End-to-End Architecture Flow

### Step 1: Data Sources
Data is generated from multiple MetroMart business systems:
- Orders
- Payments
- Inventory
- Delivery
- Customer information

### Step 2: Data Ingestion
- Amazon S3 receives batch CSV files.
- Amazon Kinesis or a stream simulator handles streaming events.

### Step 3: Data Lake Storage
Data is organised into three zones:

- **Raw Zone:** Stores original incoming data.
- **Quarantine Zone:** Stores invalid or rejected records.
- **Curated Zone:** Stores cleaned and transformed data.

### Step 4: Data Processing
AWS Glue with PySpark performs:
- Data cleaning
- Schema standardisation
- Data validation
- Duplicate removal
- Data transformation

Processed data is stored in compressed Parquet format.

### Step 5: Data Catalog
AWS Glue Data Catalog maintains dataset schemas, tables and partition information.

### Step 6: Analytics
Amazon Athena executes SQL queries on curated datasets to generate business insights.

### Step 7: Business Outcomes
The expected outputs include:
- Daily sales analysis
- Payment and order reconciliation
- Inventory movement reports
- Delivery status analysis
- Data quality and freshness reports

## 5. Security and Monitoring

- IAM controls access to AWS resources.
- KMS supports encryption.
- CloudWatch monitors processing status, failures and freshness.
- Step Functions coordinates processing stages and retries.

Sensitive customer email information is excluded from general analytics outputs.

## 6. Project Status

**Implementation status:** Architecture and workflow documentation.

AWS deployment was unavailable during the hackathon, so this document describes the proposed architecture and expected processing flow rather than claiming a completed AWS deployment.

## 7. Conclusion

The proposed MetroMart architecture provides a structured approach to batch and streaming data ingestion, data quality management, secure storage, incremental processing and business analytics using AWS services.
