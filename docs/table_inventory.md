# Retail Orders Pipeline — Table Inventory

## 1. Main Pipeline Tables

These four tables belong to the actual retail orders pipeline.

| Table | Layer | Purpose |
|---|---|---|
| bronze_orders_v2 | Bronze | Stores ingested source records |
| silver_orders_v2 | Silver | Stores cleaned and processed records |
| gold_product_revenue_v2 | Gold | Stores product-level revenue aggregations |
| retail_pipeline_audit_v2 | Audit | Tracks pipeline execution and errors |

All tables are in `workspace.default`.

## 2. Experimental and Test Tables

These tables were created during individual learning exercises and technical experiments.

| Table | Purpose |
|---|---|
| bronze_orders | Earlier Bronze practice |
| silver_orders | Earlier Silver practice |
| gold_product_revenue | Earlier Gold practice |
| bronze_orders_backup | Backup experiment |
| bronze_orders_migration_stage | Migration experiment |
| etl_batch_audit | Audit practice |
| invalid_orders_df | Data quality testing |
| schema_evolution_test_v2 | Schema evolution experiment |
| silver_merge_test_v2 | MERGE experiment |

## 3. Important Rules

- The four main pipeline tables are the primary project tables.
- Experimental tables are not dependencies of the main pipeline.
- Do not delete experimental tables without checking their contents and dependencies.
- New experiments should be kept separate from the main pipeline.

## 4. Current Main Table Metrics

| Table | Established record count |
|---|---:|
| bronze_orders_v2 | 100,000 |
| silver_orders_v2 | 105,000 |
| gold_product_revenue_v2 | 20 |
| retail_pipeline_audit_v2 | 21 at last recorded inspection |

Counts may change as additional pipeline runs and audit tests are performed.

## 5. Maintenance

Update this inventory whenever a main pipeline table is added, removed or renamed.
