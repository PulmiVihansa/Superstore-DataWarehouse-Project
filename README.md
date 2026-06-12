![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-0078D4?style=for-the-badge)
![SSAS](https://img.shields.io/badge/SSAS-0078D4?style=for-the-badge)
![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

# Superstore Data Warehouse & Business Intelligence Solution

## Project Overview

This project demonstrates the end-to-end implementation of a Data Warehouse and Business Intelligence solution for a retail Superstore environment.

The solution integrates data from multiple source systems, performs ETL processing using SQL Server Integration Services (SSIS), implements a dimensional data warehouse using a Star Schema, develops an OLAP cube using SQL Server Analysis Services (SSAS), and delivers interactive business intelligence reports using Power BI.

The project follows a complete DWBI lifecycle, from data acquisition and transformation to multidimensional analysis and visualization.

---

## Key Technologies

- Microsoft SQL Server
- SQL Server Integration Services (SSIS)
- SQL Server Analysis Services (SSAS)
- Power BI
- Data Warehousing
- ETL Development
- OLAP Cube Design
- Star Schema Modeling
- Business Intelligence
- Data Modeling

---

## Project Architecture

Source Systems (CSV / TXT Files)
        │
        ▼
 Staging Database
        │
        ▼
 ETL Processing (SSIS)
        │
        ▼
 Superstore Data Warehouse
        │
        ▼
 SSAS Multidimensional Cube
        │
        ▼
 Power BI Dashboards & Reports

---

## Data Sources

### Customer Data
- customers.csv

Contains:
- Customer Information
- Customer Segments
- Geographic Information
- Regional Information

### Order Data
- orders.txt

Contains:
- Sales Transactions
- Product Information
- Shipping Information
- Profit Metrics
- Discount Information

---

## Data Warehouse Design

The Data Warehouse is implemented using a Star Schema architecture.

### Fact Table

- FactSales

### Dimension Tables

- DimCustomer
- DimProduct
- DimProductSubCategory
- DimProductCategory

The dimensional model supports efficient analytical querying and multidimensional reporting.

---

## ETL Development (SSIS)

The ETL pipeline was developed using SQL Server Integration Services (SSIS).

### SSIS Packages

#### Superstore_Load_Staging.dtsx

Loads source files into staging tables.

Features:
- CSV File Integration
- TXT File Integration
- Data Loading into Staging Area

#### Superstore_DW.dtsx

Loads data into dimensional tables and fact tables.

Features:
- Lookup Transformations
- Surrogate Key Resolution
- Derived Columns
- Fact Table Loading
- Dimension Table Loading

#### UpdateFactSales.dtsx

Updates accumulating snapshot attributes.

Features:
- Completion Time Updates
- Transaction Duration Calculation
- Fact Table Maintenance

#### DataProfiling.dtsx

Used for source data profiling and validation.

---

## Slowly Changing Dimension (SCD)

DimCustomer was implemented using:

### SCD Type 1

Features:

- Detect Existing Customers
- Update Changed Customer Records
- Insert New Customers
- Maintain Latest Customer Information

---

## Accumulating Snapshot Fact Table

The FactSales table was enhanced with accumulating snapshot functionality.

Additional Attributes:

- accm_txn_create_time
- accm_txn_complete_time
- txn_process_time_hours

This enables tracking of transaction lifecycle events and processing duration.

---

## SSAS Cube Implementation

An OLAP Cube was developed using SQL Server Analysis Services (SSAS).

### Dimensions

- Customer
- Product
- Product Category
- Product SubCategory

### Measures

- Sales
- Profit
- Quantity
- Discount

### Hierarchies

#### Customer Hierarchy

Country
→ State
→ City
→ Customer Name

#### Product Hierarchy

Category
→ Sub Category
→ Product Name

---

## OLAP Operations Demonstrated

The cube supports multidimensional analysis through:

### Roll-Up

Aggregate detailed data into summarized levels.

### Drill-Down

Navigate from summary data to detailed records.

### Slice

Filter data using a single dimension.

### Dice

Filter data using multiple dimensions.

### Pivot

Change data orientation for alternative analytical perspectives.

---

## Power BI Reports

### Matrix Analysis Report

Features:

- Customer Hierarchy Analysis
- Product Category Analysis
- Sales Performance Analysis

### Interactive Dashboard

Features:

- Cascading Filters
- Dynamic Visualizations
- KPI Monitoring

### Drill-Down Report

Features:

- Year → Quarter → Month Analysis
- Time-Based Performance Trends

### Drill-Through Report

Features:

- Product-Level Analysis
- Category-Based Navigation
- Detailed Performance Insights

---

## Business KPIs

Implemented DAX Measures:

```DAX
Total Sales = SUM(FactSales[Sales])

Total Profit = SUM(FactSales[Profit])

Total Quantity = SUM(FactSales[Quantity])
```

---

## Repository Structure

```text
DWBI-Superstore-DataWarehouse-Project
│
├── README.md
│
├── Reports
│   ├── Assignment1_Report.pdf
│   └── Assignment2_Report.pdf
│
├── Dataset
│   ├── customers.csv
│   ├── orders.txt
│   └── completion_data.csv
│
├── Database
│   ├── SuperstoreDW.sql
│   ├── StagingDB.sql
│   └── Tables.sql
│
├── SSIS-Packages
│   ├── DataProfiling.dtsx
│   ├── Superstore_Load_Staging.dtsx
│   ├── Superstore_DW.dtsx
│   └── UpdateFactSales.dtsx
│
├── CubeProject
│
├── PowerBIReports
│   ├── Dashboard.pbix
│   └── ExcelAnalysis.xlsx
│
├── Documentation
│   ├── Architecture-Diagram.png
│   ├── ERD.png
│   ├── Star-Schema.png
│   └── Cube-Design.png
│
└── Screenshots
    ├── Architecture
    ├── SSIS-Control-Flows
    ├── SSIS-Data-Flows
    ├── Cube-Implementation
    ├── OLAP-Operations
    └── PowerBI-Reports
```
