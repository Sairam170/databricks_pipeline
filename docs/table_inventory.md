# Retail Orders Pipeline — Delta Table Inventory

## 1. Overview

This document maintains an inventory of Delta tables created during the `retail_orders_pipeline` project.

Tables are classified into:

- Main pipeline tables.
- Supporting and experimental tables.
- Legacy tables.

All tables listed below are in the `workspace.default` schema unless otherwise specified.

## 2. Main Pipeline Tables

These four tables form the main pipeline.

| Table | Layer | Purpose | Handling |
|---|---|---|---|
| bronze_orders_v2 | Bronze | Stores source CSV records | Main table — preserve |
| silver_orders_v2 | Silver | Stores validated and incrementally loaded records | Main table — preserve |
| gold_product_revenue_v2 | Gold | Stores product-level revenue aggregations | Main table — preserve |
| retail_pipeline_audit_v2 | Audit | Stores execution history and status | Main table — preserve |

### Current Record Counts

| Table | Expected record count |
|---|---:|
| bronze_orders_v2 | 100,000 |
| silver_orders_v2 | 105,000 |
| gold_product_revenue_v2 | 20 |
| retail_pipeline_audit_v2 | Historical audit records plus demonstration entries |

Note: Audit record counts increase as new executions and experiments are logged.

## 3. Experimental and Supporting Tables

These tables were created for isolated learning exercises.

| Table | Purpose | Handling |
|---|---|---|
| silver_merge_test_v2 | Testing Delta MERGE behavior | Experimental |
| schema_evolution_test_v2 | Testing schema changes | Experimental |
| bronze_orders_backup | Bronze backup experiment | Inspect before cleanup |
| bronze_orders_migration_stage | Migration experiment | Inspect before cleanup |
| etl_batch_audit | Earlier audit experiment | Inspect before cleanup |
| invalid_orders_df | Invalid-record testing | Inspect before cleanup |

These tables are not required for the main pipeline's normal execution.

## 4. Legacy Tables

The following tables belong to earlier versions of the project:

| Table | Purpose | Handling |
|---|---|---|
| bronze_orders | Earlier Bronze version | Legacy |
| silver_orders | Earlier Silver version | Legacy |
| gold_product_revenue | Earlier Gold version | Legacy |

Do not delete these tables without checking whether any older notebooks or experiments still reference them.

## 5. Safe Table Management Guidelines

1. Preserve all four main pipeline tables.
2. Do not overwrite the audit table casually.
3. Use separate tables for experiments.
4. Check table dependencies before deleting anything.
5. Keep experimental tables separate from the production-style pipeline.
6. Record any new table in this inventory.

## 6. Important Naming Convention

The `_v2` suffix identifies the current main pipeline version.

New experiments should use descriptive names so they can be distinguished from the main pipeline tables.

## 7. Future Improvements

- Review unused experimental tables.
- Identify dependencies between notebooks and tables.
- Establish a cleanup policy for disposable test tables.
- Introduce consistent table naming and environment separation.

