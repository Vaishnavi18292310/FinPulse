
# FinPulse — Real-Time Financial Transaction & Merchant Behavior Monitoring

## Project Overview

FinPulse is an end-to-end data engineering project designed to ingest, process, and analyze financial transaction events using real-time streaming technologies.

The project focuses on monitoring merchant-level transaction behavior and identifying unusual activity patterns such as sudden transaction bursts, increased payment failures, and unusual refund trends.

## Project Objectives

- Generate and ingest financial transaction events.
- Build a real-time data ingestion pipeline using Apache Kafka.
- Process streaming data using PySpark Structured Streaming.
- Implement Bronze, Silver, and Gold layers using Delta Lake.
- Apply data validation and deduplication.
- Generate merchant-level monitoring metrics.
- Analyze transaction patterns using SQL.
- Build an interactive Power BI dashboard.

## Technology Stack

- Python
- Apache Kafka
- PySpark Structured Streaming
- Databricks
- Delta Lake
- SQL
- Docker
- Power BI
- Git and GitHub

## Data Source

**PaySim — Synthetic Financial Datasets for Fraud Detection**

- **Dataset:** [PaySim on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1)
- **Description:** A synthetic mobile-money transaction dataset designed to simulate financial transaction activity.
- **Usage in FinPulse:** Historical transactions will be used as the foundation for generating streaming events, supplemented by Python-generated synthetic events.

**Note:** PaySim contains simulated data, not actual customer banking records.

## Architecture

```mermaid
flowchart TD
    A["PaySim Historical Dataset"] --> B["Python Transaction Generator"]
    B --> C["Kafka Producer"]
    C --> D[("Apache Kafka Topic<br/>financial_transactions")]

    D --> E["PySpark Structured Streaming"]

    E --> F["Bronze Layer<br/>Raw Transactions"]
    F --> G["Silver Layer<br/>Cleaned & Validated Data"]
    G --> H["Gold Layer<br/>Merchant Analytics"]

    H --> I["SQL Analytics"]
    H --> J["Power BI Dashboard"]

    J --> K["Transaction Insights"]
    J --> L["Merchant Risk Monitoring"]

    subgraph Local["Local Environment - Docker"]
        B
        C
        D
    end

    subgraph Cloud["Databricks - Cloud Environment"]
        E
        F
        G
        H
        I
    end
    
