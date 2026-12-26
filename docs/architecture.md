# Retail Orders Pipeline — Architecture

## 1. Project Overview

The `retail_orders_pipeline` is a learning project built using Databricks, Apache Spark and Delta Lake.

The objective is to build an end-to-end data engineering pipeline that ingests retail order data, validates and transforms it, performs incremental loading, generates business-level aggregations, and maintains audit information.

## 2. Technology Stack

- **Platform:** Databricks
- **Processing engine:** Apache Spark / PySpark
- **Storage format:** Delta Lake
- **Language:** Python
- **Source format:** CSV
- **Data warehouse layers:** Bronze, Silver and Gold

## 3. High-Level Architecture

```text
          Source CSV Data
                 |
                 v
        01. BRONZE LAYER
        Raw ingested data
                 |
                 v
        02. SILVER LAYER
        Data quality checks
        Validated records
                 |
                 v
        03. INCREMENTAL LOADING
        New batch simulation
        Delta MERGE
        Duplicate checks
                 |
                 v
        04. GOLD LAYER
        Completed orders
        Revenue calculations
        Product-level aggregation
                 |
                 v
        05. RECONCILIATION
        Silver vs Gold validation
        Record-level tracing

        06. AUDIT LOGGING
        Execution history
        Success / failure status
        Processing duration
```

## 4. Data Source

The source data is stored in a Databricks Volume:

`/Volumes/workspace/default/retail_orders_source/orders_v2`

The original dataset contains:
- 100,000 records
- 12 columns
- Order dates ranging from January 2026 to June 2026

## 5. Data Processing Layers

### Bronze Layer

**Table:** `workspace.default.bronze_orders_v2`

Responsibilities:
- Read the source CSV data.
- Preserve the ingested records.
- Store the data in Delta format.

Original Bronze record count: 100,000.

### Silver Layer

**Table:** `workspace.default.silver_orders_v2`

Responsibilities:
- Validate order IDs.
- Check quantity and unit price.
- Validate discount values.
- Remove invalid records.

The original validated dataset contained 100,000 records.

After the incremental loading demonstration, Silver contains 105,000 records.

### Incremental Loading

The incremental loading exercise demonstrates:
- Creating a simulated new batch of 5,000 records.
- Checking for overlapping order IDs.
- Using Delta Lake MERGE.
- Inserting records that do not already exist.
- Running the same MERGE again to demonstrate idempotency.

**Learning note:** The additional batch was generated from existing Silver records with modified order IDs. It is simulated data, not a genuine new source delivery.

### Gold Layer

**Table:** `workspace.default.gold_product_revenue_v2`

Responsibilities:
- Filter Completed orders.
- Calculate gross revenue.
- Calculate discount amounts.
- Calculate net revenue.
- Aggregate metrics by product.

Gold contains 20 product-level records.

### Reconciliation and Record Tracing

The pipeline validates that independently calculated Silver metrics match the saved Gold results.

It also demonstrates tracing an individual order from Bronze and Silver into its contribution to Gold revenue.

## 6. Audit Logging

**Table:** `workspace.default.retail_pipeline_audit_v2`

The audit table records information such as:
- Batch ID
- Pipeline name
- Processing stage
- Execution status
- Records processed
- Error message
- Processing timestamps
- Execution duration
- Attempt number

Manual audit record creation and append operations have been demonstrated.

Automatic integration of audit logging into every pipeline stage is still pending.

## 7. Notebook Organization

| Notebook | Responsibility |
|---|---|
| 01_bronze_ingestion | Source ingestion and Bronze |
| 02_data_quality_and_silver | Validation and Silver |
| 03_incremental_loading | Incremental batch and MERGE |
| 04_gold_aggregations | Revenue calculations and Gold |
| 05_reconciliation_and_record_tracing | Validation and record tracing |
| 06_audit_logging | Audit record creation and verification |

## 8. Experimental Work

Separate experiments are maintained for:

- Deduplication and CDC
- Schema evolution
- Error handling
- Retry and recovery

These experiments are kept separate from the main pipeline notebooks.

## 9. Current Limitations and Future Improvements

The project currently demonstrates the core ETL and several reliability concepts.

Future improvements include:

- Automatic audit logging integration.
- Production-style orchestration.
- Monitoring and alerting.
- Automated retry and recovery integration.
- Change Data Feed and CDC.
- Slowly Changing Dimensions (SCD).
- Spark performance optimization.
- Partitioning, broadcast joins and caching.
- Query plan and Spark UI analysis.


