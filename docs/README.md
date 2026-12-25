# Retail Orders Data Engineering Pipeline

An end-to-end data engineering project built using **Databricks, PySpark and Delta Lake**.

## Project Overview

This project demonstrates how retail order data is processed through a Medallion Architecture.

### Architecture

Source Data → Bronze → Silver → Gold

## Technologies

- Databricks
- Apache Spark
- PySpark
- Delta Lake
- SQL
- Git and GitHub

## Pipeline Components

- Source data ingestion
- Bronze layer ingestion
- Silver transformations and data cleaning
- Gold product revenue aggregations
- Data quality validation
- Incremental loading and Delta MERGE
- Deduplication
- Silver–Gold reconciliation
- Audit logging and execution tracking

## Project Status

Currently in progress. Core pipeline implementation and reconciliation are completed. Final reliability validation and documentation are underway.

## Repository Structure

- `notebooks/` — Main pipeline implementation
- `experiments/` — Isolated technical experiments
- `docs/` — Architecture and project documentation

## Learning Objective

Build practical data engineering skills through an end-to-end Databricks project, with an emphasis on understanding each pipeline stage and its reliability.
