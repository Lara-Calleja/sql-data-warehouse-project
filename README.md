# Modern Data Warehouse Implementation - PostgreSQL

A personal data engineering project implementing a modern data warehouse using PostgreSQL, based on the *Building a Modern Data Warehouse – Data Engineering Bootcamp by Baraa Khatib Salkini*.

This project demonstrates the development of an end-to-end data warehouse that integrates CRM and ERP source data into a structured analytical environment. It follows the Medallion Architecture, organizing data into Bronze, Silver, and Gold layers to support data ingestion, transformation, data quality management, and analytical reporting.

**An important aspect of this implementation**: 
The original bootcamp uses Microsoft SQL Server. I adapted the project to PostgreSQL, translating SQL Server-specific syntax, functions, data types, and procedural logic into PostgreSQL equivalents.

---
## Project Overview

### Business Context

Organizations often maintain customer, product, and sales information across separate operational systems. These fragmented data sources can make it difficult to maintain consistent reporting and generate reliable business insights.

This project addresses that challenge by consolidating data from two source systems (CRM and ERP) into a centralized data warehouse.

The resulting warehouse provides a structured foundation for analyzing:
- Customer behavior and purchasing patterns
- Product performance and sales distribution
- Sales trends and business performance

### Project Objectives

- Build a modern data warehouse using PostgreSQL.
- Integrate CRM and ERP data from CSV source files.
- Implement a multi-layer data architecture for organized data processing.
- Develop ETL workflows for data ingestion, cleansing, and transformation.
- Apply data quality checks to identify and resolve inconsistencies.
- Design analytical fact and dimension tables using dimensional modeling.
- Develop SQL-based analytical queries to support business reporting.

---
## Architecture
The project follows the Medallion Architecture, separating data processing into three logical layers.

### Bronze Layer – Raw Data
The Bronze layer stores source data in its original structure.

- Loads raw CRM and ERP CSV files into PostgreSQL.
- Preserves source-level data for downstream processing.
- Uses full-load ingestion with table truncation and reload procedures.

### Silver Layer – Cleansed and Standardized Data
The Silver layer contains transformed and validated data.

- Standardizes data formats and naming conventions.
- Handles missing values and data inconsistencies.
- Removes duplicate records and resolves conflicting customer records.
- Applies data cleansing and transformation rules.

### Gold Layer - Business-Ready Data
The Gold layer contains data structured for analytical consumption.

- Implements a dimensional data model.
- Organizes business entities into fact and dimension tables using STAR schema.
- Uses surrogate keys to establish relationships between dimensions and facts.
- Provides a foundation for analytical queries and reporting.

## Technology Stack
|Technology |Purpose |
|:---|:---|
|PostgreSQL |Relational database and data warehouse |
|SQL |Data Extraction, transformation, and analysis |
|Pl/pgSQL |Stored procedures and automated data loading |
|CSV |Source data ingestion |

## Data Engineering Concepts Applied
This project provided practical experience with:

- **Data Architecture**: Medallion Architecture and layered data processing.
- **ETL Development**: Extracting, loading, cleansing, and transforming data.
- **SQL Programming**: Joins, CTEs, window functions, aggregations, and subqueries.
- **Stored Procedures**: Implementing reusable database operations using PL/pgSQL.
- **Data Quality**: Identifying duplicates, handling missing values, and validating transformed records.
- **Dimensional Modeling**: Designing fact and dimension tables with surrogate keys.
- **Database Adaptation**: Translating SQL Server implementations into PostgreSQL-compatible solutions.

## Analytical Scope
The Gold layer supports SQL-based analysis across three business areas:

### Customer Behavior
- Customer distribution and purchasing activity.
- Customer-level sales analysis.

### Product Performance
- Product-level sales performance.
- Sales distribution across product categories.

### Sales Trends
- Sales performance over time.
- Revenue and order-level analysis.

---
## Project Scope and Limitations
- The warehouse uses the provided CRM and ERP CSV datasets.
- The implementation focuses on the latest available dataset.
- Historical tracking and Slowly Changing Dimensions (SCD) are outside the current project scope.
- The project is designed as an analytical warehouse rather than a transactional application.

---
## Implementation Notes
While following the original bootcamp's architecture and objectives, I independently adapted the SQL implementations to PostgreSQL. This required translating database-specific functions, data types, procedural SQL, and loading operations.

**Original Course**: [Building a Modern Data Warehouse – Data Engineering Bootcamp](https://www.udemy.com/course/building-a-modern-data-warehouse-data-engineering-bootcamp/)

**Instructor**: Baraa Khatib Salkini

---
## License

This project is licensed under the [MIT License](https://github.com/DataWithBaraa/sql-data-warehouse-project/blob/main/LICENSE). You are fee to use, modify, and share this project with proper attribution.

---
## About Me

Hi, I'm Lara!

I'm a data analyst expanding my expertise in data engineering analytics engineering, and business intelligence.

I enjoy working with data systems, building analytical solutions, and developing structured data workflows that turn raw data into reliable information for decision-making.

My current technical interests include PostgreSQL, SQL, data warehousing, ETL development and business intelligence.
