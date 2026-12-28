# MetroMart – AWS Serverless Data Lake, Streaming Ingestion & Governance

## Cloud Data Engineering Hackathon – Day 07

**Project:** AWS Serverless Data Lake, Streaming Ingestion & Governance Challenge  
**Business Domain:** Retail and E-Commerce  
**Cloud Platform:** Amazon Web Services (AWS)  
**Project Type:** Cloud Data Engineering  
**Team Size:** 4 Members

---

## 1. Project Overview

MetroMart is a multi-city retail business that receives large amounts of data from different sources, including its website, mobile application, physical stores and delivery partners.

The business generates two major types of data:

- **Batch Data:** Orders, payments and customer information received as CSV files.
- **Streaming Data:** Inventory updates, delivery status changes and other operational events.

Managing these datasets separately can lead to delayed reports, duplicate records, inconsistent information and difficulties in tracking data quality.

To address these challenges, this project proposes an AWS-based serverless data lake architecture that collects, stores, processes, validates and prepares data for analytics.

The solution follows a structured data pipeline using Amazon S3, AWS Glue, PySpark, AWS Glue Data Catalog and Amazon Athena.

The architecture also includes security controls, monitoring, orchestration and failure-recovery mechanisms.

## 2. Project Objectives

The main objectives are:

1. Build a centralised cloud data lake using Amazon S3.
2. Support batch and simulated streaming data ingestion.
3. Preserve original raw data for auditing and recovery.
4. Clean, validate and transform datasets using AWS Glue and PySpark.
5. Identify and remove duplicate records.
6. Store analytics-ready data in Parquet format.
7. Register datasets using AWS Glue Data Catalog.
8. Query processed data using Amazon Athena.
9. Implement data-quality checks and failure handling.
10. Design secure access using IAM, bucket policies and encryption.
11. Monitor pipeline execution and data quality.

## 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores raw, quarantine and curated datasets |
| Amazon Kinesis / Stream Simulator | Handles simulated streaming events |
| AWS Glue | Performs ETL processing |
| PySpark | Cleans and transforms large datasets |
| AWS Glue Data Catalog | Maintains table and schema metadata |
| Amazon Athena | Runs SQL queries on curated data |
| AWS Step Functions / Glue Workflows | Coordinates pipeline stages |
| Amazon CloudWatch | Monitors pipeline execution and failures |
| AWS IAM | Controls user and service permissions |
| AWS KMS | Supports encryption key management |

## 4. System Architecture

The proposed architecture follows this data flow:

```text
        DATA SOURCES
              |
     +--------+---------+
     |                  |
  BATCH DATA        STREAM DATA
  CSV Files         JSON Events
     |                  |
     |             Kinesis /
     |           Stream Simulator
     |                  |
     +--------+---------+
              |
              v
       AMAZON S3 DATA LAKE
              |
      +-------+-------+
      |       |       |
     RAW  QUARANTINE CURATED
      |       ^       ^
      |       |       |
      +-------+-------+
              |
              v
        AWS GLUE ETL
          PySpark
              |
      Data Cleaning
      Data Validation
      Deduplication
      Transformation
              |
              v
       CURATED PARQUET
              |
              v
     GLUE DATA CATALOG
              |
              v
       AMAZON ATHENA
              |
              v
      SQL ANALYTICS
              |
              v
      BUSINESS REPORTS
```

**Cross-cutting services:**

- IAM: Access control and permissions.
- KMS: Encryption key management.
- CloudWatch: Monitoring, logs and alerts.
- Step Functions / Glue Workflows: Pipeline orchestration and recovery.

For the detailed architecture, refer to:

[`architecture/MetroMart_AWS_Data_Lake_Architecture.pdf`](architecture/MetroMart_AWS_Data_Lake_Architecture.pdf)

## 5. Data Sources

The project uses the following synthetic datasets:

| File Name | Description |
|---|---|
| orders_batch.csv | Customer order information |
| payments_batch.csv | Payment transaction details |
| inventory_events.csv | Inventory movement information |
| delivery_events.csv | Delivery status updates |
| customer_master.csv | Customer master information |
| stream_events.json | Simulated real-time business events |

The datasets represent different operational activities in the MetroMart retail business.

## 6. End-to-End Data Pipeline Workflow

### Step 1: Data Ingestion

Data is collected from multiple business sources.

- Batch datasets are received in CSV format.
- Streaming events are represented using JSON records.
- Kinesis or a stream simulator is used to represent event ingestion.

Every event should contain an event ID and event timestamp to support tracking and deduplication.

### Step 2: Raw Data Storage

Amazon S3 acts as the central data lake.

Data is organised into three logical zones:

- **Raw Zone:** Stores original incoming datasets.
- **Quarantine Zone:** Stores invalid or rejected records.
- **Curated Zone:** Stores validated and transformed datasets.

Original data is preserved so that it can be audited or reprocessed when required.

### Step 3: Data Processing and ETL

AWS Glue with PySpark performs the ETL process.

**ETL stands for:**

- Extract – Read data from the source.
- Transform – Clean, validate and modify the data.
- Load – Store processed data in the destination.

Processing activities include:

1. Reading incoming datasets.
2. Checking required columns.
3. Handling missing and invalid values.
4. Standardising date and timestamp formats.
5. Removing duplicate records.
6. Validating business rules.
7. Calculating sales values.
8. Separating rejected records.
9. Writing clean datasets in Parquet format.

**Business calculations:**

```text
Gross Amount = Quantity × Unit Price

Net Amount = Gross Amount - Discount
```

### Step 4: Data Quality Validation

The pipeline checks the quality of incoming data.

Example validation rules:

- Order ID must not be empty.
- Quantity must be valid.
- Unit price must not be negative.
- Event ID must be available.
- Date and timestamp formats must be valid.
- Duplicate records must be identified.
- Required columns must be present.

Invalid records are moved to the quarantine zone instead of being included in analytics.

### Step 5: Data Catalog

AWS Glue Data Catalog maintains metadata about processed datasets.

It stores information such as:

- Database names.
- Table names.
- Column names.
- Data types.
- Partition information.
- Dataset locations.

This allows analytics services to understand the structure of the data.

### Step 6: Data Analytics

Amazon Athena is used to query curated Parquet datasets using SQL.

The project aims to support the following business reports:

1. Daily net sales by city and sales channel.
2. Top 10 products based on sales and quantity.
3. Payment and order reconciliation.
4. Inventory movement analysis.
5. Delivery status and ageing analysis.
6. Data freshness and quality summary.

### Step 7: Monitoring and Orchestration

CloudWatch is planned for monitoring pipeline execution.

The monitoring design includes:

- Pipeline execution status.
- Processing duration.
- Failed job details.
- Number of rejected records.
- Data freshness.
- Error logs.

Step Functions or Glue Workflows can coordinate the pipeline stages and support retries and recovery.

## 7. Failure Handling and Recovery

The solution is designed to handle common data engineering failures.

| Failure Scenario | Expected Handling |
|---|---|
| Duplicate delivery | Identify duplicates using event IDs |
| Late-arriving events | Reprocess an appropriate time window |
| Schema drift | Detect unexpected schema changes |
| Partial failure | Retry failed processing stages |
| Permission denial | Record the error and check IAM permissions |
| Invalid records | Move rejected records to quarantine |

**Important design requirement:** Replaying the same input should not create duplicate business records. This is achieved through event identifiers, deduplication and an ingestion ledger.

## 8. Security and Governance

Security is an important part of the proposed architecture.

The solution follows the principle of least privilege.

- IAM roles provide controlled access to AWS services.
- S3 bucket policies restrict unauthorised access.
- KMS supports encryption key management.
- Raw data access is separated from analytics access.
- Customer email information should be masked in analytics datasets.
- Only authorised users should access curated datasets.
- Raw data should be preserved for auditing.

### Example Role Separation

| Role | Responsibility |
|---|---|
| Ingestion Role | Writes incoming data to the raw zone |
| ETL Role | Reads raw data and writes processed data |
| Analytics Role | Reads curated datasets and runs queries |
| Monitoring Role | Views execution logs and metrics |

## 9. Team Work Distribution

The project work is divided among four team members.

### Student 1 – S3 Data Lake and Security

Responsibilities:

- Design S3 bucket structure.
- Define raw, quarantine and curated zones.
- Plan bucket versioning and lifecycle policies.
- Design IAM roles and permissions.
- Document encryption and access control.

### Student 2 – Data Ingestion and Streaming

Responsibilities:

- Understand batch data ingestion.
- Design CSV ingestion into S3.
- Design simulated streaming ingestion.
- Define event IDs and event timestamps.
- Document duplicate-event handling.
- Design the ingestion ledger.

### Student 3 – ETL and Data Transformation

Responsibilities:

- Design AWS Glue ETL jobs.
- Use PySpark for data processing.
- Implement data cleaning and validation rules.
- Handle duplicate and invalid records.
- Calculate gross and net amounts.
- Prepare curated Parquet datasets.

### Student 4 – Data Catalog, Analytics and Monitoring

Responsibilities:

- Design Glue Data Catalog databases and tables.
- Prepare Athena SQL queries.
- Design business analytics reports.
- Document CloudWatch monitoring.
- Integrate the overall architecture.
- Coordinate final documentation.

## 10. Repository Structure

```text
AWS-Cloud-Data-Engineering-Hackathon/
│
├── README.md
│
├── architecture/
│   ├── README.md
│   └── MetroMart_AWS_Data_Lake_Architecture.pdf
│
├── output/
│   └── README.md
│
└── report/
    └── README.md
```

Additional folders can be added when implementation files become available:

```text
data/
├── raw/
├── quarantine/
└── curated/

scripts/
├── ingestion/
├── etl/
└── analytics/

tests/
└── failure_tests/
```

## 11. Expected Project Outcomes

The proposed solution aims to provide:

- A centralised S3-based data lake.
- Batch and simulated streaming ingestion.
- Structured data-processing workflows.
- Improved data quality and consistency.
- Duplicate detection and replay protection.
- Analytics-ready Parquet datasets.
- SQL-based business reporting through Athena.
- Better monitoring and failure visibility.
- Secure and controlled data access.
- A scalable foundation for future cloud data engineering applications.

## 12. Current Project Status

**Documentation and architecture design phase.**

The AWS environment was unavailable during the documentation activity. Therefore, this repository currently documents the proposed architecture, data flow, service responsibilities and implementation plan.

AWS deployment, ETL execution, Athena query results and failure-test evidence should be added only after they have actually been implemented and verified.

No deployment or execution results are claimed at this stage.

## 13. Conclusion

The MetroMart project demonstrates how AWS cloud services can be combined to design a modern data engineering pipeline.

By integrating Amazon S3, AWS Glue, PySpark, Glue Data Catalog and Amazon Athena, the proposed solution provides a structured approach to batch and streaming data ingestion, data transformation, governance and business analytics.

The architecture also considers monitoring, security, data quality and failure recovery, making it a practical foundation for a scalable retail data platform.

---

**Project:** MetroMart – AWS Serverless Data Lake  
**Hackathon:** Day 07 – Cloud Data Engineering  
**Repository:** [AWS-Cloud-Data-Engineering-Hackathon](https://github.com/kaviya625/AWS-Cloud-Data-Engineering-Hackathon)
