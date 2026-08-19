# Power BI Data Modeling Project

## Overview

This project focuses on building a structured and scalable **Power BI data model** using a Star Schema approach.

The objective was to transform business data into separate **fact and dimension tables**, establish appropriate relationships, and create a clean model that can support reliable analysis and future Power BI reporting.

> **Note:** This project focuses primarily on **data preparation and data modeling** rather than dashboard visualization.

---

## Project Objectives

* Transform and organize business data into a structured model
* Separate transactional data from descriptive attributes
* Design a Star Schema
* Create fact and dimension tables
* Establish appropriate table relationships
* Define suitable cardinality and filter directions
* Create a dedicated Date dimension
* Organize measures separately
* Build a scalable model suitable for future reporting and analysis

---

## Data Model

The final model contains multiple fact tables and supporting dimension tables.

### Dimension Tables

* `dim_customer` — Customer-related attributes
* `dim_products` — Product-related attributes
* `dim_geo` — Geographic information
* `dim_campaign` — Campaign information
* `dim_order_flags` — Order status/flag information
* `dim_date` — Date dimension used for time-based analysis

### Fact Tables

* `fact_sales` — Sales transactions
* `fact_inventory` — Inventory-related data
* `fact_order_process` — Order processing information
* `fact_sales_targets` — Sales targets
* `fact_campaign_spend` — Campaign spending data
* `fact_promotion_coverage` — Promotion coverage information

### Supporting Objects

* `_measures` — Dedicated table for organizing DAX measures

---

## Data Modeling Approach

The model follows a **Star Schema-oriented design**, where business events are represented in fact tables and descriptive attributes are stored in dimension tables.

### Conceptual Structure

```text
                 dim_customer
                      │
                      │
dim_date ─────── fact_sales ─────── dim_products
                      │
                      │
                  dim_geo


              Other Business Processes

dim_date ───── fact_inventory
dim_date ───── fact_order_process
dim_date ───── fact_sales_targets
dim_campaign ─ fact_campaign_spend
dim_campaign ─ fact_promotion_coverage
```

The exact relationships and model structure can be viewed in the Power BI `.pbix` file.

---

## Key Modeling Concepts Practiced

### 1. Fact and Dimension Tables

Business processes were separated into fact tables while descriptive information was organized into reusable dimension tables.

### 2. Star Schema

The model was structured around fact tables with related dimensions to improve clarity, maintainability, and analytical usability.

### 3. Relationships

Relationships were established between appropriate keys across fact and dimension tables.

Key modeling considerations included:

* Relationship cardinality
* Primary and foreign key concepts
* Filter propagation
* Relationship direction
* Avoiding unnecessary relationships

### 4. Date Dimension

A dedicated `dim_date` table was included to provide a consistent foundation for time-based analysis across business processes.

### 5. Measure Organization

The `_measures` table was used to keep DAX measures organized separately from the underlying data tables.

---

## Power BI Skills Demonstrated

* Power BI Desktop
* Power Query
* Data transformation
* Data modeling
* Star Schema design
* Fact and dimension tables
* Relationships
* Cardinality
* Cross-filter direction
* Date dimension design
* DAX measures
* Model organization
* Data model optimization principles

---

## Screenshots

### Data Model

![Power BI Data Model](https://github.com/gunasampath-analyst/powerbi-data-modeling-project/blob/194e5ed3cbd8d0e6735ca70d558b2e490f2d42bb/Data%20Modeling.png)

### Power Query

![Power Query Transformations](https://github.com/gunasampath-analyst/powerbi-data-modeling-project/blob/194e5ed3cbd8d0e6735ca70d558b2e490f2d42bb/Power%20Query%20transformation.png)


---

## Tools & Technologies

| Tool             | Purpose                              |
| ---------------- | ------------------------------------ |
| Power BI Desktop | Data modeling and development        |
| Power Query      | Data preparation and transformation  |
| DAX              | Measures and analytical calculations |
| Star Schema      | Data model architecture              |

---

## Key Learning Outcomes

Through this project, I practiced how to move beyond working with a single flat table and build a structured analytical model.

The main focus was understanding how **fact tables, dimension tables, relationships, and a Date dimension work together** to create a scalable Power BI model.

This project also strengthened my understanding of how good data modeling provides the foundation for accurate DAX calculations and future dashboard development.

---

## Future Development

The current project intentionally focuses on the **data modeling layer**.

Future development could include:

* Business-focused DAX measures
* KPI development
* Interactive Power BI reports
* Drill-through analysis
* Advanced time intelligence
* Row-Level Security
* Power BI Service deployment

---

## Project Status

**Completed — Data Modeling Phase**

This repository represents the completed data modeling stage of the project. Visualization and dashboard development are outside the current project scope.
