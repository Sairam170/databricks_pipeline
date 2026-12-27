# Retail Orders Pipeline — Project Progress

## 1. Project Objective

Build an end-to-end retail data engineering pipeline using Databricks, PySpark and Delta Lake.

The project covers ETL development, data quality, incremental processing, reliability, reconciliation, audit logging and production-oriented engineering concepts.

## 2. Dataset Information

| Attribute | Details |
|---|---|
| Source | Retail orders CSV |
| Original records | 100,000 |
| Columns | 12 |
| Source date range | 2026-01-01 to 2026-06-30 |
| Original Silver records | 100,000 |
| Silver records after incremental demonstration | 105,000 |
| Gold records | 20 |

## 3. Main Pipeline Progress

| Notebook | Work completed | Status |
|---|---|---|
| 01_bronze_ingestion | CSV ingestion and Delta Bronze creation | Completed |
| 02_data_quality_and_silver | Null, duplicate and invalid-record checks; Silver creation | Completed |
| 03_incremental_loading | Simulated batch, overlap check, Delta MERGE and idempotency demonstration | Completed |
| 04_gold_aggregations | Completed-order filtering, revenue calculations and product aggregation | Completed |
| 05_reconciliation_and_record_tracing | Silver–Gold reconciliation and individual order tracing | Completed |
| 06_audit_logging | Audit schema inspection, manual record creation, append and verification | Completed |

## 4. Key Validation Results

### Data Quality
- Original source records: 100,000.
- Null values: 0.
- Duplicate order IDs: 0.
- Invalid records: 0.
- Original Silver records: 100,000.

### Incremental Loading
- Simulated additional records: 5,000.
- Final Silver records: 105,000.
- Unique order IDs: 105,000.
- Duplicate records after MERGE: 0.
- Repeated MERGE did not increase the record count.

**Important:** The 5,000 additional records were generated from existing Silver records with modified IDs. They are simulated records, not genuine new transactions.

### Gold Aggregation

Completed-order metrics:

| Metric | Value |
|---|---:|
| Units sold | 295,125 |
| Gross revenue | 3,209,125,000 |
| Total discount | 322,221,865 |
| Net revenue | 2,886,903,135 |

### Reconciliation
- Independently recalculated Silver metrics matched Gold metrics.
- Net revenue difference: 0.
- Individual order tracing demonstrated from Bronze to Silver and its contribution to Gold.

### Audit Logging
- Existing audit table inspected.
- Successful and failed execution records examined.
- One manual demonstration record appended and verified.
- Duplicate insertion caused by running append twice was identified and cleaned up.

**Limitation:** Audit logging is demonstrated manually. Automatic logging integrated into all pipeline stages is not yet implemented.

## 5. Main Delta Tables

| Table | Purpose |
|---|---|
| bronze_orders_v2 | Raw ingested data |
| silver_orders_v2 | Validated and incrementally loaded data |
| gold_product_revenue_v2 | Product-level revenue |
| retail_pipeline_audit_v2 | Pipeline execution history |

All main tables are in `workspace.default`.

## 6. Separate Experiments

- Deduplication and CDC
- Schema evolution
- Error handling
- Retry and recovery

These are learning experiments, not all integrated into the main pipeline.

## 7. Remaining Work

### Phase 3 — Production Engineering
- [ ] Automatic audit logging integration.
- [ ] Pipeline monitoring and logging.
- [ ] Orchestration.
- [ ] Automated retry and recovery integration.

### Phase 4 — Advanced Databricks
- [ ] Delta Time Travel.
- [ ] Change Data Feed.
- [ ] MERGE and CDC in a realistic source-arrival scenario.
- [ ] Slowly Changing Dimensions (SCD Type 1 and Type 2).
- [ ] Spark performance engineering.
- [ ] Partitioning and shuffle reduction.
- [ ] Broadcast joins.
- [ ] Caching and persistence.
- [ ] Data skew and file optimization.
- [ ] Query plans and Spark UI analysis.

### Phase 5 — Interview Preparation
- [ ] Explain the complete pipeline architecture.
- [ ] Explain design decisions and trade-offs.
- [ ] Practice PySpark and SQL interview questions.
- [ ] Prepare project-based interview scenarios.

## 8. Learning Approach

The project is being developed through small, practical steps.

Each exercise should explain:
1. What we are doing.
2. Why we are doing it.
3. What the code does.
4. What output we expect.
5. How to verify the result.

Avoid introducing advanced abstractions before the underlying concepts are understood.

## Spark Performance Engineering

**Status: Learning milestone completed**

Completed practical learning and experiments on:

- Spark transformations, actions, and lazy evaluation
- Physical execution plans and column pruning
- Partitions, repartitioning, and shuffles
- Broadcast hash joins and sort-merge joins
- Caching and persistence
- Data skew and salting
- Delta file sizing and compaction concepts
- Photon execution plan observations
- Practical optimization experiments and runtime comparisons

**Key experimental findings:**
- Column pruning reduced the columns read from 12 to 4 while preserving the revenue result.
- Unnecessary repartitioning increased average execution time from 0.473 to 0.615 seconds in our three-run experiment.
- Salting reduced the concentration of records associated with a hot key.

Detailed findings: `docs/spark_performance_engineering.md`

**Future learning:** Production-scale benchmarking and advanced Spark optimization.

