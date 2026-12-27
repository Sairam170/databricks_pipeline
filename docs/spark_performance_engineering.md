# Spark Performance Engineering — Learning Milestone

## 1. Overview

This milestone focuses on understanding how Apache Spark executes DataFrame operations and how to identify opportunities for performance improvement.

All experiments were performed using the existing `workspace.default.silver_orders_v2` table from the Retail Orders Pipeline.

**Environment**
- Platform: Databricks
- Compute: Serverless with Photon
- Framework: PySpark DataFrame API
- Dataset: 105,000 Silver records

Experiments used temporary DataFrames. The original pipeline tables were not modified.

## 2. Topics Covered

| Topic | What was learned |
|---|---|
| Transformations and actions | Transformations build execution plans; actions trigger execution. |
| Lazy evaluation | Spark delays execution until an action is called. |
| Execution plans | Used `explain(True)` and `explain("formatted")` to inspect plans. |
| Column pruning | Selecting only required columns reduces the columns read from storage. |
| Partitions | Observed partition distribution and used `repartition()` and `coalesce()`. |
| Shuffles | Identified redistribution operations in physical plans. |
| Joins | Compared broadcast hash joins and sort-merge joins. |
| Caching | Explored `cache()` and `unpersist()`. |
| Data skew | Created a controlled skewed dataset and observed uneven partition distribution. |
| Salting | Split a hot key across multiple salt values to reduce skew. |
| File sizing | Inspected Delta table file counts and sizes using `DESCRIBE DETAIL`. |
| Photon | Observed Photon operators in physical execution plans. |

## 3. Experiment 1 — Column Pruning

**Objective:** Read only the columns required for a revenue calculation.

The baseline calculation read all 12 columns from the Silver table.

The optimized calculation explicitly selected only:
- `quantity`
- `unit_price`
- `discount`

The `order_status` column was also required for filtering.

**Physical plan observation**

| Version | Columns read |
|---|---:|
| Baseline | 12 |
| Optimized | 4 |

This reduced the number of columns read from 12 to 4, a reduction of approximately 66.7%.

**Correctness validation**

Both calculations returned the same total net revenue:

`2,886,903,135`

This matched the existing Gold reconciliation result.

**Conclusion:** Explicitly selecting required columns can reduce unnecessary data reading while preserving the result.

Note: The reduced column count was verified in the physical plan. A separate reliable runtime improvement was not established.

## 4. Experiment 2 — Unnecessary Repartitioning

**Objective:** Understand the impact of repartitioning before aggregation.

Two approaches were compared:

- Baseline: Filter completed orders and aggregate by product.
- Repartitioned: Filter completed orders, repartition by `customer_id`, then aggregate by product.

**Physical plan observation**

The repartitioned approach introduced an explicit shuffle by `customer_id`, followed by redistribution for aggregation by `product`.

The baseline plan did not show that additional explicit repartition operation.

**Correctness validation**

Both approaches returned identical results:
- 20 products
- 289,800 total units sold

**Execution-time observations**

Three runs were performed for each approach.

| Run | Baseline | Repartitioned |
|---|---:|---:|
| 1 | 0.557 sec | 0.576 sec |
| 2 | 0.429 sec | 0.652 sec |
| 3 | 0.434 sec | 0.615 sec |
| Average | 0.473 sec | 0.615 sec |

The repartitioned version was approximately 30% slower in these runs.

**Conclusion:** Repartitioning is not automatically an optimization. Repartitioning by a column that does not match the subsequent aggregation can introduce unnecessary data movement.

These are exploratory measurements on a small Serverless workload, not production-grade benchmarks.

## 5. Data Skew and Salting

A controlled dataset of 10,000 records was created:
- `CUSTOMER_A`: 9,000 records
- 1,000 other customers: one record each

Repartitioning by customer ID resulted in one partition containing 9,245 records, demonstrating severe skew.

Salting split `CUSTOMER_A` across four salt values.

Observed distribution:

| Salt | Records |
|---|---:|
| 0 | 2,309 |
| 1 | 2,231 |
| 2 | 2,273 |
| 3 | 2,187 |

The hot key was distributed more evenly, although the overall partition distribution was not perfectly balanced.

**Conclusion:** Salting can help distribute work associated with a heavily skewed key. Real join salting requires corresponding changes to the join logic, including replicating the smaller-side records across salt values.

## 6. Joins

Compared:
- Broadcast hash join
- Sort-merge join

Spark automatically selected a broadcast hash join for the tested small lookup datasets.

A sort-merge join was also forced using a merge hint.

Physical plans showed the expected differences:
- Broadcast joins distribute the smaller side to the larger side.
- Sort-merge joins involve redistribution and sorting of join keys.

No conclusive runtime benchmark between the join strategies was performed.

## 7. Caching and Persistence

Explored:
- `cache()`
- `is_cached`
- `unpersist()`

Verified that caching was enabled and could be removed.

The Serverless physical plan did not provide sufficient evidence to confirm a cache hit. Therefore, no performance improvement from caching is claimed.

## 8. Delta File Inspection

Used `DESCRIBE DETAIL` to inspect the main pipeline tables.

| Table | Files | Size |
|---|---:|---:|
| bronze_orders_v2 | 1 | 114,174 bytes |
| silver_orders_v2 | 2 | 133,992 bytes |
| gold_product_revenue_v2 | 1 | 2,902 bytes |

The current tables are small, so compaction was not necessary.

Learned the distinction between:
- `OPTIMIZE`: Combines small data files.
- `VACUUM`: Removes eligible obsolete files, subject to retention rules.

Neither operation was executed on the main pipeline tables.

## 9. Important Limitations

- Experiments used a relatively small dataset of 105,000 records.
- Runtime measurements were exploratory and used only three runs.
- Serverless scheduling, Photon, warm-up, and adaptive execution can influence timings.
- Spark UI and Query Profile details were not available in the user's environment during these exercises.
- Some execution-plan observations were based on initial plans; they do not establish every runtime decision.
- No production-scale performance benchmark was conducted.

## 10. Final Learning Outcome

Completed practical exercises covering Spark execution, physical plans, partitions, shuffles, joins, caching, skew, salting, file inspection, and basic optimization.

Two important lessons demonstrated through experiments:

1. Read only the columns required by the workload.
2. Avoid unnecessary repartitioning because additional shuffles can make a query slower.

**Milestone status: Learning exercises completed.**

Further advanced optimization and production-scale benchmarking remain future learning activities.
