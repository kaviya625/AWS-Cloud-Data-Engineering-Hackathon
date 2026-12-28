METROMART – AWS SERVERLESS DATA LAKE
DAY 07 – CLOUD DATA ENGINEERING HACKATHON

==================================================
1. PROJECT OVERVIEW
==================================================

MetroMart is a multi-city retail business that generates data from its website, mobile application, physical stores and delivery partners.

The project proposes an AWS-based Serverless Data Lake to collect, store, clean, transform and analyse batch and streaming data.

The main objective is to build a secure, scalable and reliable data engineering workflow.

==================================================
2. COMPLETE PROJECT WORKFLOW
==================================================

STEP 1 – DATA SOURCES

Collect synthetic data from different business sources.

Input datasets:
- orders_batch.csv
- payments_batch.csv
- inventory_events.csv
- delivery_events.csv
- customer_master.csv
- stream_events.json

STEP 2 – DATA INGESTION

Batch Ingestion:
- Receive daily CSV files.
- Use Amazon S3 for batch file landing.

Streaming Ingestion:
- Receive real-time order and payment events.
- Use Amazon Kinesis or a stream simulator.
- Preserve event IDs, event time and ingestion time.

STEP 3 – DATA LAKE STORAGE

Use Amazon S3 to organise data into three zones.

RAW ZONE:
- Store original incoming files.
- Preserve historical source data.
- Maintain ingestion information.

QUARANTINE ZONE:
- Store invalid and malformed records.
- Record rejection reasons.
- Separate records that fail validation.

CURATED ZONE:
- Store cleaned and validated records.
- Remove duplicates.
- Store analytics-ready data in Parquet format.

STEP 4 – DATA PROCESSING

Use AWS Glue and PySpark for ETL processing.

Processing activities:
- Clean missing and incorrect values.
- Standardise column names.
- Convert data types and timestamps.
- Validate mandatory fields.
- Check order and payment statuses.
- Identify duplicate records.
- Validate quantities and monetary values.
- Calculate gross amount and net amount.

Net Amount = (Quantity × Unit Price) - Discount

Separate valid and rejected records.

STEP 5 – DATA CATALOG

Use AWS Glue Data Catalog.

- Register curated datasets.
- Maintain table schemas.
- Store column information.
- Maintain partition information.

STEP 6 – DATA ANALYTICS

Use Amazon Athena to execute SQL queries.

Required analytics:
1. Daily net sales by channel and city.
2. Top 10 products by sales and quantity.
3. Payment and order reconciliation.
4. Inventory movement by product and location.
5. Delivery status ageing.
6. Data freshness and quality summary.

STEP 7 – SECURITY AND GOVERNANCE

Use AWS IAM, S3 bucket policies and KMS design.

- Control access to AWS resources.
- Restrict unauthorised access.
- Encrypt stored data.
- Protect sensitive customer information.
- Provide read-only access to analytics roles.
- Prevent analytics roles from writing to raw storage.

STEP 8 – MONITORING AND ORCHESTRATION

Amazon CloudWatch:
- Monitor processing status.
- Track errors and failures.
- Monitor execution duration.
- Track rejected records.
- Monitor data freshness.

AWS Step Functions:
- Coordinate workflow stages.
- Manage processing sequence.
- Support retries and failure handling.

STEP 9 – INCREMENTAL PROCESSING AND RECOVERY

- Maintain an ingestion ledger.
- Use watermarks for incremental processing.
- Identify duplicate files and events.
- Handle late-arriving events.
- Replay previously received batches safely.
- Recover from partial processing failures.
- Avoid double-counting business records.

STEP 10 – FINAL BUSINESS OUTPUTS

Generate the following expected business reports:

- Daily sales reports.
- Payment reconciliation reports.
- Inventory movement reports.
- Delivery performance reports.
- Data quality reports.
- Data freshness reports.

==================================================
3. END-TO-END DATA FLOW
==================================================

DATA SOURCES
      |
      v
DATA INGESTION
(Amazon S3 / Amazon Kinesis)
      |
      v
S3 DATA LAKE
      |
      |---- RAW ZONE
      |
      |---- QUARANTINE ZONE
      |
      |---- CURATED ZONE
      |
      v
DATA PROCESSING
(AWS Glue + PySpark)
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
FINAL REPORTS AND INSIGHTS

CROSS-CUTTING SERVICES:

IAM       - Access Management
KMS       - Encryption
CloudWatch - Monitoring
Step Functions - Workflow Orchestration

==================================================
4. TEAM WORK DIVISION – FOUR MEMBERS
==================================================

MEMBER 1 – ARCHITECTURE, S3 AND SECURITY

Responsibilities:
- Design overall architecture.
- Design S3 bucket structure.
- Define raw, quarantine and curated zones.
- Explain folder and partition structure.
- Document IAM permissions.
- Explain KMS encryption.
- Document security and governance.

Deliverables:
- Architecture diagram.
- S3 storage design.
- Security documentation.

--------------------------------------------------

MEMBER 2 – DATA INGESTION AND STREAMING

Responsibilities:
- Explain batch ingestion.
- Design CSV file ingestion.
- Explain Kinesis streaming.
- Handle event IDs and timestamps.
- Design ingestion ledger.
- Explain duplicate detection.
- Handle late-arriving events.

Deliverables:
- Batch ingestion workflow.
- Streaming ingestion workflow.
- Event handling documentation.

--------------------------------------------------

MEMBER 3 – ETL AND DATA QUALITY

Responsibilities:
- Explain AWS Glue and PySpark.
- Design data cleaning process.
- Standardise schemas and data types.
- Define validation rules.
- Implement or document deduplication.
- Calculate gross and net amounts.
- Separate valid and rejected records.
- Explain Parquet output.

Deliverables:
- ETL workflow.
- Data transformation documentation.
- Data quality rules.

--------------------------------------------------

MEMBER 4 – ANALYTICS, MONITORING AND INTEGRATION

Responsibilities:
- Explain Glue Data Catalog.
- Prepare Athena SQL queries.
- Design business analytics reports.
- Explain CloudWatch monitoring.
- Explain Step Functions orchestration.
- Coordinate all modules.
- Prepare final project report.

Deliverables:
- Athena query documentation.
- Expected analytics outputs.
- Monitoring documentation.
- Final project report.

==================================================
5. FAILURE TESTING SCENARIOS
==================================================

1. Duplicate Delivery:
   Upload the same source file twice and verify that business records are not duplicated.

2. Late Event:
   Introduce an older event and demonstrate the backfill strategy.

3. Schema Drift:
   Change a column name or data type and detect the change.

4. Partial Failure:
   Simulate failure after raw data landing and document safe recovery.

5. Permission Denial:
   Verify that analytics roles cannot perform unauthorised writes.

6. Bad Records:
   Introduce invalid dates, missing identifiers and negative quantities and document quarantine reasons.

==================================================
6. PROJECT STATUS
==================================================

AWS deployment was unavailable during the hackathon.

The current submission focuses on the proposed AWS architecture, technical workflow, service responsibilities, data processing logic, security design and expected outputs.

No live AWS deployment or execution results are claimed.

==================================================
7. EXPECTED PROJECT OUTCOME
==================================================

- Centralised data lake architecture.
- Batch and streaming ingestion design.
- Clean and validated datasets.
- Duplicate prevention.
- Incremental processing.
- Secure data management.
- Analytics-ready datasets.
- Business reporting.
- Monitoring and recovery design.

==================================================
END OF PROJECT WORKFLOW
==================================================
