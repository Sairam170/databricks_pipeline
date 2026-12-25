# Pipeline Notebooks

This directory contains the main implementation of the Retail Orders Pipeline.

Planned notebook organization:

1. `01_bronze_ingestion` — Source ingestion into Bronze.
2. `02_silver_transformations` — Cleaning and transformations.
3. `03_gold_aggregations` — Product revenue calculations.
4. `04_data_quality` — Data quality validation.
5. `05_reconciliation` — Silver–Gold reconciliation.
6. `06_audit_logging` — Audit logging and execution tracking.

Only verified main pipeline code belongs here.

Experimental and debugging code belongs in the experiments directory.
