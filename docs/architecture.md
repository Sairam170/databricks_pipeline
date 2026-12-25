# Retail Orders Pipeline — Architecture

## 1. Overview

The Retail Orders Pipeline is an end-to-end data engineering solution built using Databricks, PySpark and Delta Lake.

It follows the Medallion Architecture, organizing data into Bronze, Silver and Gold layers.

## 2. Data Flow

Source Data → Bronze → Silver → Gold

## 3. Bronze Layer

**Table:** `workspace.default.bronze_orders_v2`

Purpose:
- Ingest source retail order records.
- Preserve the incoming dataset.
- Store data in Delta format.

## 4. Silver Layer

**Table:** `workspace.default.silver_orders_v2`

Purpose:
- Apply data cleaning and transformations.
- Validate records.
- Handle duplicate records.
- Support incremental data loading using Delta MERGE.

## 5. Gold Layer

**Table:** `workspace.default.gold_product_revenue_v2`

Purpose:
- Aggregate completed orders by product.
- Calculate units sold.
- Calculate gross revenue.
- Calculate discounts.
- Calculate net revenue.

## 6. Audit Layer

**Table:** `workspace.default.retail_pipeline_audit_v2`

Purpose:
- Record pipeline execution details.
- Track processing status.
- Capture errors.
- Record execution duration and attempt numbers.

## 7. Data Validation

The project includes:
- Null checks.
- Duplicate checks.
- Invalid record checks.
- Record count validation.
- Silver–Gold reconciliation.

## 8. Incremental Processing

Delta MERGE is used to insert new records without inserting duplicate order IDs.

An idempotency test was performed to verify that processing the same batch again does not create duplicate records.

## 9. Current Dataset

- Original records: 100,000
- Incremental records: 5,000
- Current Silver records: 105,000
- Unique order IDs: 105,000

## 10. Project Status

Core Bronze, Silver and Gold processing, incremental loading, deduplication and reconciliation have been implemented.

Final reliability validation and documentation are in progress.
