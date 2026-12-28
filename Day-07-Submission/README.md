# MetroMart – AWS Cloud Data Engineering Hackathon

## AWS Serverless Data Lake, Streaming Ingestion & Governance

<p align="center">
  <b>Day 07 – Cloud Data Engineering Hackathon</b>
</p>

---

## 1. Project Overview

MetroMart is a multi-city retail business that generates data through its website, mobile application, physical stores and delivery partners.

The business receives different types of data, including orders, payments, inventory updates, customer information and delivery events.

Managing these datasets separately can lead to delayed reporting, duplicate records, inconsistent information and difficulties in maintaining data quality.

This project proposes an **AWS-based Serverless Data Lake Architecture** to collect, store, process, validate and analyse business data through a structured cloud data engineering pipeline.

The solution combines batch ingestion and simulated streaming ingestion with AWS services such as Amazon S3, AWS Glue, PySpark, Glue Data Catalog and Amazon Athena.

PROJECT TEAM – WORK DISTRIBUTION

┌────────────────────────────────────────────┐
│ MEMBER 1 – S3 AND SECURITY                 │
│ • S3 Bucket and Data Lake Zones            │
│ • Raw, Quarantine and Curated Storage      │
│ • IAM Permissions and KMS Encryption       │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│ MEMBER 2 – DATA INGESTION                  │
│ • Batch Data Ingestion (CSV)               │
│ • Streaming Data Simulation (JSON)         │
│ • Kinesis / Stream Simulator               │
│ • Data Upload to Amazon S3                 │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│ MEMBER 3 – ETL PROCESSING                  │
│ • AWS Glue ETL Jobs                        │
│ • PySpark Data Processing                  │
│ • Data Cleaning and Validation             │
│ • Deduplication and Transformation         │
│ • Parquet Data Storage                     │
└────────────────────────────────────────────┘

┌────────────────────────────────────────────┐
│ MEMBER 4 – ANALYTICS AND MONITORING        │
│ • AWS Glue Data Catalog                    │
│ • Amazon Athena SQL Queries                │
│ • Business Analytics and Reporting         │
│ • CloudWatch Monitoring                    │
└────────────────────────────────────────────┘

## 2. Project Objectives

- Design a centralised cloud data lake using Amazon S3.
- Support batch and simulated streaming data ingestion.
- Maintain separate Raw, Quarantine and Curated data zones.
- Perform ETL processing using AWS Glue and PySpark.
- Clean, validate and standardise incoming datasets.
- Identify and handle duplicate records.
- Store processed datasets in Parquet format.
- Maintain metadata using AWS Glue Data Catalog.
- Perform SQL-based analytics using Amazon Athena.
- Design monitoring, security and failure-recovery mechanisms.

## 3. Proposed Architecture

The project follows a structured data pipeline.

```text
             DATA SOURCES
                   |
          +--------+--------+
          |                 |
       BATCH DATA       STREAM DATA
       CSV Files        JSON Events
          |                 |
          |          Kinesis / Simulator
          |                 |
          +--------+--------+
                   |
                   v
             AMAZON S3
              DATA LAKE
                   |
        +----------+----------+
        |          |          |
       RAW    QUARANTINE   CURATED
        |          ^          ^
        +----------|----------+
                   |
                   v
             AWS GLUE ETL
               PySpark
                   |
       Cleaning and Validation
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
          BUSINESS ANALYTICS
                   |
                   v
          REPORTS AND INSIGHTS

      Monitoring: CloudWatch
      Orchestration: Step Functions
      Security: IAM and KMS
```

For detailed architecture documentation, refer to:

- [Architecture Documentation](architecture/README.md)
- [Architecture Diagram (PDF)](architecture/MetroMart_AWS_Data_Lake_Architecture.pdf)

## 4. AWS Services and Technologies

| Technology | Purpose |
|---|---|
| Amazon S3 | Centralised data lake storage |
| Amazon Kinesis / Simulator | Simulated streaming ingestion |
| AWS Glue | ETL processing |
| PySpark | Data cleaning and transformation |
| AWS Glue Data Catalog | Schema and metadata management |
| Amazon Athena | SQL-based data analytics |
| AWS Step Functions / Glue Workflows | Pipeline orchestration |
| Amazon CloudWatch | Monitoring and logging |
| AWS IAM | Access control and permissions |
| AWS KMS | Encryption key management |

## 5. Input Datasets

The proposed pipeline uses the following synthetic datasets:

| Dataset | Description |
|---|---|
| `orders_batch.csv` | Customer order information |
| `payments_batch.csv` | Payment transaction details |
| `inventory_events.csv` | Inventory movement information |
| `delivery_events.csv` | Delivery status updates |
| `customer_master.csv` | Customer master information |
| `stream_events.json` | Simulated business event records |

These datasets represent the different operational activities of the MetroMart retail business.

## 6. End-to-End Workflow

### Step 1 – Data Ingestion

Collect business data from multiple sources.

- Batch data is received in CSV format.
- Event data is represented using JSON.
- Kinesis or a stream simulator represents streaming ingestion.

### Step 2 – Data Lake Storage

Amazon S3 is used as the central storage layer.

Three logical zones are maintained:

- **Raw Zone:** Stores original incoming data.
- **Quarantine Zone:** Stores invalid or rejected records.
- **Curated Zone:** Stores cleaned and validated datasets.

### Step 3 – ETL Processing

AWS Glue and PySpark perform the ETL process.

ETL includes:

1. Extracting source data.
2. Cleaning missing and invalid values.
3. Standardising formats.
4. Identifying duplicate records.
5. Validating business rules.
6. Transforming datasets.
7. Writing curated data in Parquet format.

### Step 4 – Business Calculations

The pipeline is designed to calculate sales values.

```text
Gross Amount = Quantity × Unit Price

Net Amount = Gross Amount - Discount
```

### Step 5 – Data Catalog

AWS Glue Data Catalog maintains dataset metadata, including:

- Database names.
- Table names.
- Column names.
- Data types.
- Partition information.

### Step 6 – Data Analytics

Amazon Athena is used to query curated datasets using SQL.

Planned business analytics include:

- Daily net sales by city and channel.
- Top 10 products by sales and quantity.
- Payment and order reconciliation.
- Inventory movement analysis.
- Delivery status and ageing analysis.
- Data freshness and quality summary.

### Step 7 – Monitoring and Orchestration

Amazon CloudWatch is planned for monitoring job status, errors, execution duration and data quality metrics.

AWS Step Functions or Glue Workflows can coordinate pipeline stages and recovery activities.

## 7. Data Quality and Failure Handling

The proposed solution considers the following scenarios:

| Failure Scenario | Handling Approach |
|---|---|
| Duplicate events | Event ID-based deduplication |
| Late-arriving events | Lookback and backfill processing |
| Schema drift | Schema validation |
| Partial failure | Retry and recovery mechanism |
| Permission denial | IAM permission validation |
| Invalid records | Quarantine storage |

An important design requirement is replay protection. Processing the same input again should not create duplicate business records.

## 8. Security and Governance

The architecture follows the principle of least privilege.

- IAM roles provide controlled service access.
- S3 bucket policies restrict unauthorised access.
- KMS supports encryption key management.
- Raw and curated data access are separated.
- Customer email information should be masked in analytics datasets.
- Audit metadata supports tracking and investigation.

## 9. Team Work Distribution

The project responsibilities are divided among four team members.

| Team Member | Responsibility | Work Description |
|---|---|---|
| Student 1 | S3 and Security | S3 zones, storage structure, IAM and encryption design |
| Student 2 | Data Ingestion | Batch ingestion, simulated streaming and event handling |
| Student 3 | ETL Processing | Glue, PySpark, data cleaning, validation and transformation |
| Student 4 | Analytics and Monitoring | Glue Catalog, Athena queries, reporting and monitoring |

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
│   ├── README.md
│   └── MetroMart_Project_Workflow.png
│
└── report/
    ├── README.md
    └── MetroMart_AWS_Cloud_Data_Engineering_Report.pdf
```

## 11. Project Documentation

Detailed project documentation is available in the following folders:

| Folder | Contents |
|---|---|
| `architecture/` | AWS architecture diagram and architecture explanation |
| `output/` | End-to-end project workflow diagram |
| `report/` | Detailed project report and technical documentation |

## 12. Expected Outcomes

The proposed solution aims to provide:

- Centralised cloud data storage.
- Batch and simulated streaming ingestion.
- Structured ETL processing.
- Improved data quality.
- Duplicate detection and replay protection.
- Analytics-ready Parquet datasets.
- SQL-based business reporting.
- Secure data access.
- Monitoring and failure-recovery design.

## 13. Current Project Status

**Status: Documentation and Architecture Design Phase**

The AWS environment was unavailable during the documentation activity. Therefore, this repository currently contains the proposed architecture, workflow, service descriptions and project report.

Actual AWS deployment, Glue job execution, Athena query results and failure-test evidence will be added after implementation and verification.

No unverified deployment or execution results are claimed.

## 14. Conclusion

The MetroMart project demonstrates how AWS cloud services can be combined to design a modern data engineering pipeline.

By integrating Amazon S3, AWS Glue, PySpark, Glue Data Catalog and Amazon Athena, the proposed architecture provides a structured approach to data ingestion, processing, governance and analytics.

The solution also considers data quality, security, monitoring and failure recovery, creating a foundation for a scalable retail data platform.

---

**Project Name:** MetroMart – AWS Serverless Data Lake

**Hackathon:** Day 07 – Cloud Data Engineering

**Domain:** Retail and E-Commerce

**Cloud Platform:** Amazon Web Services (AWS)
