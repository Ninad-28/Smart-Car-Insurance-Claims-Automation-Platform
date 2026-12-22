# Smart Claims Automation Platform

An end-to-end **Databricks Lakehouse** solution that automates car insurance claims processing by unifying multi-source data, applying AI-driven computer vision for damage assessment, and enforcing automated business rules.

---

## Overview

This project implements a **Medallion Architecture** (`Landing` → `Bronze` → `Silver` → `Gold`) within Unity Catalog (`smart_claims_dev`) to ingest and process batch, streaming, and unstructured image data from **SQL Server**, **AWS Kinesis**, and **Amazon S3**.

It combines:
- A fine-tuned **Computer Vision model (ResNet)** to classify car accident damage severity.
- A **SQL-based Rules Engine** to cross-reference ML predictions, policy limits, and telematics speed for automated claim approvals.
- A custom **Databricks App** (Streamlit + Lakebase) featuring a customer-facing claim submission portal and an internal admin investigation dashboard.

---

## Architecture Highlights

| Layer | Technologies & Implementation |
| :--- | :--- |
| **Ingestion** | • **Lakeflow Connect:** Incremental CDC (inserts, updates, deletes) from SQL Server (claims, policies, customers).<br>• **AWS Kinesis Data Streams:** Real-time ingestion and JSON parsing of vehicle telematics data using Unity Catalog service credentials.<br>• **AutoLoader (`cloudFiles`):** Incremental ingestion of accident images and CSV metadata from Amazon S3 with schema evolution (`rescue`) and automated file archiving (`cleanSource`). |
| **Processing** | • **Lakeflow Declarative Pipelines:** Unified batch and stream processing across Bronze, Silver, and Gold layers.<br>• **Data Quality Checks:** Built-in expectations (`expect_all_or_drop`) to validate keys, standardize dates, and drop invalid records.<br>• **Orchestration:** Scheduled end-to-end workflows using **Lakeflow Jobs**. |
| **Machine Learning** | • **Fine-tuned ResNet Model:** Trained using PyTorch and Hugging Face on resized accident images (224×224).<br>• **MLflow & Unity Catalog:** Full experiment tracking, model registration (`claims_damage_level` with `prod` alias), Spark UDF batch inference, and a **Real-time Model Serving Endpoint**. |
| **Consumption** | • **Databricks Apps:** Interactive **Streamlit** web portal backed by **Lakebase (PostgreSQL)** synced tables for low-latency OLTP access.<br>• **AI/BI SQL Dashboards:** Operational reporting on claim volumes and severity distributions.<br>• **Databricks Genie:** Natural language text-to-SQL interface for self-service analytics. |

---

## Key Features

* **Automated Claims Review:** Cross-references ML-predicted damage severity against customer self-assessment, validates policy coverage limits/dates, and checks vehicle speed from telematics to either auto-approve payouts or flag claims for manual review.
* **Unified Data Lakehouse:** Single source of truth linking customers, policies, claims, telematics, and accident imagery with end-to-end Unity Catalog lineage.
* **Real-Time & Batch Processing:** Seamlessly handles continuous streaming telematics alongside scheduled CDC and batch image ingestion.
* **Dual-Mode Interactive Portal:**
  * *Customer Mode:* Upload accident images, get real-time severity inference, submit claim details, and receive instant automated decisions.
  * *Admin Mode:* Filter submitted claims, inspect rule check outcomes, compare uploaded photos against ML predictions, and investigate flagged cases.

---

## Tech Stack

* **Core Platform:** Databricks, Unity Catalog, Delta Lake, Lakeflow Jobs
* **Ingestion & ETL:** Lakeflow Connect, Lakeflow Declarative Pipelines, AutoLoader, AWS Kinesis, Amazon S3, SQL Server
* **Machine Learning:** PyTorch, Hugging Face, MLflow, Databricks Model Serving
* **Apps & Analytics:** Databricks Apps, Lakebase (PostgreSQL), Streamlit, Databricks AI/BI Dashboards, Databricks Genie
* **Languages:** Python (PySpark), SQL

---

## Project Structure

```text
├── ingestion/          # Lakeflow Connect (SQL Server), Kinesis streaming, and AutoLoader (S3) pipelines
├── transformation/     # Bronze → Silver → Gold declarative pipelines & data quality expectations
├── ml/                 # Image preprocessing, ResNet fine-tuning, MLflow tracking, and inference notebooks
├── rules/              # SQL-based rules engine for automated claim approval/flagging
└── app/                # Databricks App source code (Streamlit UI + Lakebase integration)