# Sales Data Pipeline – Medallion Architecture

This project implements a simple data pipeline using a **Bronze → Silver → Gold** (Medallion) architecture in Databricks.

## Overview

The pipeline ingests raw sales-related data from multiple sources, cleans and transforms it, then produces analytics-ready datasets for reporting and modeling.

---

## Layers

### Bronze Layer
**Purpose:**  
Load raw data exactly as received from source systems with minimal or no transformation.

**Notebook:**
- `bronze` – Handles ingestion of all raw datasets.

---

### Silver Layer
**Purpose:**  
Clean, standardize, and transform individual datasets.  
Each notebook processes a specific domain/source independently.

**Notebooks:**
- `silver_cust_az` – Customer address data cleaning
- `silver_cust_info` – Customer information transformation
- `silver_loc` – Location data preparation
- `silver_prd_info` – Product information cleanup
- `silver_product` – Product dataset transformation
- `silver_sales` – Sales transactions cleaning and enrichment

These tasks run **in parallel** after Bronze completes.

---

### Gold Layer
**Purpose:**  
Create business-ready, aggregated, and modeled datasets for analytics and reporting.

**Notebooks:**
- `gold_customers` – Customer dimension/model
- `gold_products` – Product dimension/model
- `gold_facts` – Sales fact table and metrics

Gold tasks depend only on the relevant Silver outputs.

---

## Job Flow

## Job Flow

Bronze
├── Silver (parallel tasks)
│ ├── Customer notebooks → Gold Customers
│ ├── Product notebooks → Gold Products
│ └── Sales notebook → Gold Facts


---

## Key Characteristics

- Parallel processing in Silver for performance
- Domain-based Gold models
- Clear dependency structure
- Scalable and easy to maintain

---

## Goal

Provide clean, reliable, and analytics-ready sales data for dashboards, reporting, and downstream data science use cases.
Th