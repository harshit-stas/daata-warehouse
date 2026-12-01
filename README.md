# End-to-End SQL Server Data Warehouse Project

A practical data engineering project that builds a centralized SQL Server Data Warehouse by integrating ERP and CRM source systems using **Medallion Architecture (Bronze, Silver, Gold)** and **Kimball Dimensional Modelling (Star Schema)**.

The project demonstrates an end-to-end data warehousing workflow, covering source data ingestion, data cleansing, transformation, integration, dimensional modelling, and analytical SQL development.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Project Objectives](#project-objectives)
4. [Architecture](#architecture)
5. [Technology Stack](#technology-stack)
6. [Source Systems](#source-systems)
7. [Data Warehouse Layers](#data-warehouse-layers)
8. [Dimensional Modelling](#dimensional-modelling)
9. [Data Quality Framework](#data-quality-framework)
10. [Project Structure](#project-structure)
11. [Implementation Workflow](#implementation-workflow)
12. [Business Use Cases](#business-use-cases)
13. [Project Scope](#project-scope)
14. [Getting Started](#getting-started)
15. [Project Roadmap](#project-roadmap)
16. [Key Learning Outcomes](#key-learning-outcomes)

---

## 1. Project Overview

Organizations frequently maintain business information across multiple operational systems, resulting in fragmented data, inconsistent reporting, and difficulties in generating unified business insights.

This project addresses these challenges by developing a centralized analytical data warehouse using Microsoft SQL Server.

Data from two source systems:

- **ERP (Enterprise Resource Planning):** Provides operational information related to customers, products, and sales transactions.
- **CRM (Customer Relationship Management):** Provides customer profiles and additional customer-related information.

The source datasets are ingested, cleaned, standardized, and integrated through a three-layer Medallion Architecture.

The Gold layer follows Kimball Dimensional Modelling principles to create a Star Schema optimized for analytical queries and business reporting.

**Project Type:** Data Engineering / Data Warehousing

**Domain:** Enterprise Data Integration and Analytics

**Database Platform:** Microsoft SQL Server

**Architecture:** Medallion Architecture

**Modelling Methodology:** Kimball Dimensional Modelling

---

## 2. Business Problem

The organization maintains customer and transactional information across independent ERP and CRM systems.

These systems have different data structures, naming conventions, and data formats.

This creates several business challenges:

- Fragmented customer information across source systems.
- Duplicate and inconsistent customer records.
- Different data formats and naming conventions.
- Difficulty integrating customer and sales information.
- Lack of a centralized analytical data repository.
- Inconsistent business reporting.
- Increased manual effort in generating business insights.

### Proposed Solution

Develop a centralized SQL Server Data Warehouse that integrates ERP and CRM datasets into a standardized analytical environment.

The solution will:

1. Ingest raw source data.
2. Preserve source records in the Bronze layer.
3. Clean and integrate datasets in the Silver layer.
4. Develop Fact and Dimension tables in the Gold layer.
5. Enable analytical reporting through SQL queries.

---

## 3. Project Objectives

The primary objectives are:

- Design and implement a SQL Server Data Warehouse.
- Integrate data from ERP and CRM systems.
- Implement Bronze, Silver, and Gold processing layers.
- Develop SQL-based ETL/ELT transformations.
- Automate data loading using stored procedures.
- Implement data cleansing and validation.
- Resolve duplicate and inconsistent records.
- Develop a dimensional data model.
- Implement a Star Schema using Fact and Dimension tables.
- Write analytical SQL queries to answer business questions.
- Maintain project documentation and version control using Git.

---

## 4. Architecture

The project combines two complementary architectural concepts.

### A. Medallion Architecture – Data Processing

Defines how data moves through progressive stages of refinement.

**Bronze → Silver → Gold**

### B. Kimball Dimensional Modelling – Analytical Data Structure

Defines how refined data is organized for business analytics.

**Fact Tables + Dimension Tables → Star Schema**

### Overall Architecture

```text
                SOURCE SYSTEMS
                       |
             +---------+---------+
             |                   |
            ERP                 CRM
             |                   |
             +---------+---------+
                       |
                       v
              BRONZE LAYER
               Raw Data
                       |
                       v
              SILVER LAYER
         Cleaned & Integrated Data
                       |
                       v
               GOLD LAYER
          Kimball Dimensional Model
                       |
              +--------+--------+
              |                 |
          Dimensions         Facts
              |                 |
              +--------+--------+
                       |
                       v
                STAR SCHEMA
                       |
                       v
             ANALYTICAL SQL QUERIES
                       |
                       v
              BUSINESS REPORTING
```

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Relational database engine |
| SQL Server Management Studio (SSMS) | Database development and administration |
| T-SQL | Data transformation and analytical queries |
| Stored Procedures | Data loading and automation |
| CSV | Source data format |
| Git | Version control |
| GitHub | Project repository |
| Notion | Project planning and documentation |

---

## 6. Source Systems

The project integrates datasets from two operational systems.

### ERP System

Expected datasets:

| Dataset | Description |
|---|---|
| Customer | Customer master information |
| Product | Product details and attributes |
| Sales | Sales transaction information |

### CRM System

Expected datasets:

| Dataset | Description |
|---|---|
| Customer | Customer profiles |
| Customer Details | Additional customer attributes |

**Source Format:** CSV files.

The exact table structures, column definitions, and relationships will be finalized after source data profiling.

---

## 7. Data Warehouse Layers

### 7.1 Bronze Layer – Raw Data

**Objective:** Ingest and preserve source data with minimal transformation.

Responsibilities:

- Create raw database tables.
- Import ERP datasets.
- Import CRM datasets.
- Preserve original source structures.
- Maintain source-system identification.
- Record ingestion timestamps.
- Validate record counts.
- Automate ingestion using stored procedures.

Proposed tables:

```text
bronze.erp_customer
bronze.erp_product
bronze.erp_sales
bronze.crm_customer
```

### 7.2 Silver Layer – Cleaned and Integrated Data

**Objective:** Transform raw datasets into standardized and reliable business data.

Responsibilities:

- Remove duplicate records.
- Handle missing values.
- Standardize data formats.
- Normalize naming conventions.
- Validate data types.
- Resolve inconsistent customer records.
- Integrate ERP and CRM datasets.
- Apply business validation rules.

Proposed tables:

```text
silver.customer
silver.product
silver.sales
```

### 7.3 Gold Layer – Business-Ready Data

**Objective:** Develop analytical datasets using dimensional modelling.

Responsibilities:

- Create Fact tables.
- Create Dimension tables.
- Generate surrogate keys.
- Establish primary and foreign key relationships.
- Define fact table grain.
- Implement Star Schema.
- Prepare datasets for analytical SQL queries.

Proposed tables:

```text
gold.dim_customer
gold.dim_product
gold.dim_date
gold.fact_sales
```

---

## 8. Dimensional Modelling

The Gold layer follows **Kimball Dimensional Modelling** principles.

### Star Schema

The proposed model consists of one central Fact table connected to multiple Dimension tables.

### Dimension Tables

| Table | Purpose |
|---|---|
| dim_customer | Customer attributes |
| dim_product | Product attributes |
| dim_date | Calendar and time attributes |

### Fact Table

| Table | Purpose |
|---|---|
| fact_sales | Sales transactions and measurable business values |

### Fact Table Grain

One row in `fact_sales` represents one individual product line within a sales transaction.

### Proposed Measures

- Sales quantity
- Unit price
- Gross sales
- Discount
- Net sales

### Business Calculations

Gross Sales:

```sql
Quantity * Unit_Price
```

Net# SQL DataWarehouse Project
