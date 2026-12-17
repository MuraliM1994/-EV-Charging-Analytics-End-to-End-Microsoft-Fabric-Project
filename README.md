
# ⚡ EV Charging Analytics | End-to-End Microsoft Fabric Project

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-Data%20Engineering-blueviolet)
![SQL Server](https://img.shields.io/badge/Source-SQL%20Server-red)
![Power BI](https://img.shields.io/badge/Visualization-Power%20BI-yellow)
![Architecture](https://img.shields.io/badge/Architecture-Medallion-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This project demonstrates an end-to-end **EV (Electric Vehicle) Charging Analytics Solution** built using Microsoft Fabric and Power BI.

The solution integrates data from SQL Server, processes it through the Medallion Architecture (Bronze, Silver, and Gold), develops business-ready analytical datasets, and delivers interactive Power BI dashboards.

The project covers the complete data lifecycle, from source data ingestion and transformation to analytical modeling, DAX calculations, dashboard development, and automated pipeline scheduling.

The primary objective is to provide business insights into EV charging revenue, energy consumption, charging station performance, charger reliability, downtime, and operational efficiency.

## 🎯 Business Objectives

- Analyze revenue and energy consumption trends across EV charging stations.
- Monitor charging sessions and station performance.
- Understand revenue contribution across membership categories.
- Identify charging stations with higher failure rates.
- Monitor charger downtime and Mean Time to Repair (MTTR).
- Analyze repair costs and charger health.
- Build an automated and scalable analytics workflow using Microsoft Fabric.

## 🏗️ Solution Architecture

The project follows the **Medallion Architecture** to organize data into three logical layers.

```text
                  SQL SERVER
                      |
                      |
              DATA INGESTION
                      |
                      v
              MICROSOFT FABRIC
                      |
              +-------+-------+
              |               |
              v               |
         BRONZE LAYER         |
        (Raw Data)            |
              |               |
              v               |
         SILVER LAYER         |
     (Clean & Transform)      |
              |               |
              v               |
          GOLD LAYER          |
    (Business-Ready Data)     |
              |               |
              v               |
       DATA MODELING           |
              |               |
              v               |
         DAX MEASURES          |
              |               |
              v               |
       POWER BI REPORTS        |
              |               |
              v               |
      BUSINESS INSIGHTS        |
                              |
       FABRIC DATA PIPELINE ---+
       SCHEDULED REFRESH
```

### 🥉 1. Bronze Layer – Raw Data

- Ingested source data from SQL Server into Microsoft Fabric Lakehouse.
- Maintained the raw data layer.
- Established the initial landing zone for downstream processing.

### 🥈 2. Silver Layer – Data Cleansing & Transformation

- Performed data cleansing and transformation.
- Standardized data for analytical processing.
- Prepared structured and consistent datasets for business analysis.

### 🥇 3. Gold Layer – Business-Ready Data

- Prepared curated datasets for reporting.
- Organized data to support analytical requirements.
- Used the Gold layer as the foundation for Power BI reporting and business insights.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| SQL Server | Source database |
| Microsoft Fabric | Unified analytics platform |
| Fabric Lakehouse | Data storage |
| Medallion Architecture | Data organization |
| Fabric Data Pipelines | Data ingestion and orchestration |
| Data Transformation | Data cleansing and preparation |
| Power BI | Dashboard development |
| DAX | Business calculations and KPIs |
| Scheduled Refresh | Automated data updates |

## 📊 Dashboard Modules

The Power BI solution consists of two major analytical pages.

<img width="1354" height="767" alt="image" src="https://github.com/user-attachments/assets/f6d3e01e-0abf-487d-8ad7-afca7f4be4ab" />

### 1. EV Charging Overview

Provides a business-level view of charging operations and revenue performance.

**Key Performance Indicators:**
- Total Revenue
- Total Energy Consumption
- Total Charging Sessions
- Revenue Year-over-Year Growth

**Visualizations:**
- Monthly Revenue Trends
- Top 10 Revenue-Generating Charging Stations
- Revenue by Membership Category
- Peak vs Off-Peak Revenue Analysis

**Interactive Filters:**
- Date
- Year
- Operator
- City

<img width="1356" height="760" alt="image" src="https://github.com/user-attachments/assets/f6c8b972-3d2c-4b7a-9ecf-4258e5af8ead" />

### 2. Charger Performance Analysis

Focuses on operational efficiency and charger reliability.

**Key Performance Indicators:**
- Total Charges
- Failure Percentage
- Mean Time to Repair (MTTR)
- Total Downtime Hours

**Visualizations:**
- Top 10 Stations by Failure Rate
- Average Session Duration vs Total Revenue
- Charger Health Metrics
- Repair Cost Analysis
- Charger Type Performance

**Charger Categories:**
- AC Level 2
- DC Fast
- DC Ultra Fast

## 📈 Key Business Metrics

The following values are from the dashboard snapshot for the period January 2024 to September 2025.

| Business Metric | Dashboard Value |
|---|---:|
| Total Revenue | 47.95K |
| Total Energy Consumption | 121.67K |
| Total Charging Sessions | 5,000 |
| Revenue YOY Growth | 130.99% |
| Total Charges | 159 |
| Charger Failure Rate | 2.6% |
| MTTR | 30.43 |
| Total Downtime Hours | 10.65K |

### Charger Health Breakdown

| Charger Type | Total Sessions | Total Energy | Failure Rate |
|---|---:|---:|---:|
| AC Level 2 | 2,561 | 61,726.97 | 3.0% |
| DC Fast | 1,550 | 37,062.05 | 2.6% |
| DC Ultra Fast | 889 | 22,884.87 | 1.1% |
| **Total** | **5,000** | **121,673.89** | **2.6%** |

## 🧮 Data Modeling & DAX

Developed DAX measures to calculate business KPIs and support interactive reporting.

Key analytical calculations include:

- Total Revenue
- Total Energy
- Total Sessions
- Revenue YOY %
- Total Charges
- Failure %
- MTTR
- Downtime Hours
- Average Session Duration
- Repair Cost

The DAX calculations enable dynamic analysis based on report filters and business dimensions.

## 🔄 Pipeline Orchestration & Automation

Implemented Microsoft Fabric Data Pipelines to manage the end-to-end data processing workflow.

Key activities:

- Configured data ingestion from SQL Server.
- Integrated the Lakehouse processing workflow.
- Orchestrated the data processing stages.
- Configured scheduled pipeline execution.
- Enabled automated data updates for reporting.

This reduces manual intervention and supports a repeatable data refresh process.

## 📂 Suggested Repository Structure

```text
EV-Charging-Analytics/
│
├── README.md
│
├── Architecture/
│   └── medallion_architecture.png
│
├── Dashboard/
│   ├── EV_Charging_Overview.png
│   └── Charger_Performance.png
│
├── SQL/
│   ├── source_queries.sql
│   └── data_validation.sql
│
├── Microsoft-Fabric/
│   ├── Bronze/
│   ├── Silver/
│   ├── Gold/
│   └── Pipelines/
│
├── DAX/
│   └── dax_measures.md
│
└── Documentation/
    └── project_documentation.md
```

*Note: This is a suggested repository structure. Add the actual exported notebooks, pipeline definitions, SQL scripts, and report files as available.*

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Implementing end-to-end data engineering workflows.
- Working with Microsoft Fabric Lakehouse.
- Understanding and implementing Medallion Architecture.
- Integrating SQL Server with Microsoft Fabric.
- Performing data cleansing and transformation.
- Developing analytical data models.
- Writing DAX measures for business KPIs.
- Building interactive Power BI dashboards.
- Creating data pipelines and configuring scheduled execution.
- Converting raw data into meaningful business insights.

## 🚀 Project Outcome

Successfully developed an end-to-end EV Charging Analytics solution that connects data engineering and business intelligence using Microsoft Fabric.

The solution demonstrates how organizations can leverage a modern Lakehouse architecture to transform operational data into actionable insights for revenue analysis, charging station performance, and operational monitoring.

## 👨‍💻 Author

**Murali**

Data Analytics | Power BI | SQL | Microsoft Fabric | Data Engineering

Passionate about building end-to-end data solutions and transforming raw data into meaningful business insights.

📌 **Let's Connect!**

Feel free to explore this project, share your feedback, and connect with me to discuss Microsoft Fabric, Data Engineering, and Power BI.

---

⭐ If you find this project useful, consider giving this repository a star!

#MicrosoftFabric #PowerBI #DataEngineering #SQLServer #Lakehouse #MedallionArchitecture #DAX #DataAnalytics
