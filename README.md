# NHS Healthcare Data Platform


## Overview

An enterprise healthcare data platform designed to integrate healthcare data sources into a secure, scalable analytics platform using AWS and Snowflake.


## Business Objective

The objective of this platform is to enable healthcare organisations to analyse:

- Patient flow
- Hospital operations
- Waiting times
- Resource utilisation
- Healthcare costs


## Architecture

The platform follows a modern cloud data architecture:

Sources
↓
AWS Data Lake
↓
ETL Processing
↓
Snowflake Data Warehouse
↓
Analytics and AI


## Technology Stack

Programming:
- Python
- SQL


Cloud:
- AWS S3
- AWS Glue
- AWS Lambda


Processing:
- PySpark


Warehouse:
- Snowflake


Orchestration:
- Apache Airflow


Infrastructure:
- Terraform


DevOps:
- GitHub Actions


## Data Architecture

Medallion Architecture:

Bronze:
Raw healthcare data

Silver:
Cleaned validated data

Gold:
Business-ready analytics datasets


## Project Goals

Demonstrate enterprise-level data engineering capabilities including:

- Data ingestion
- Data transformation
- Data modelling
- Data quality
- Governance
- Security
- Cloud deployment