# Pipeline Experiments

This directory contains isolated technical experiments performed while developing the Retail Orders Pipeline.

These experiments are separate from the main production pipeline.

## Planned Experiments

### 1. Retry and Failure Handling
- Simulated temporary failures.
- Retry attempts.
- Maximum retry limits.
- Recovery demonstrations.
- `run_stage()` experimentation.

### 2. Schema Evolution
- Adding new columns.
- Delta schema changes.
- Schema compatibility testing.

### 3. MERGE and Deduplication
- Duplicate record testing.
- Insert-only MERGE behavior.
- Idempotency testing.

## Guidelines

- Keep experiments independent.
- Do not overwrite main pipeline tables during experiments.
- Document the purpose and outcome of each experiment.
- Move code into the main pipeline only after it is verified.
