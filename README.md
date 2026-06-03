**Cardio ETL Pipeline 🫀**

An end-to-end ETL (Extract, Transform, Load) pipeline built in Python that ingests a cardiovascular disease (CVD) dataset from a CSV file, cleans and transforms the data, and loads it into an Azure SQL Database using Azure Active Directory (AAD) authentication.

📋 Table of Contents

    Overview
    Architecture
    Project Structure
    Prerequisites
    Setup & Configuration
    Running the Pipeline
    Data Schema
    Cleaning Logic
    Pipeline Stages
    Troubleshooting


**Overview**

    This project processes a cardiovascular health dataset through a structured ETL pipeline:

**Extract** — Reads raw CVD data from a local CSV file.

**Transform** — Cleans, standardizes, imputes missing values, and computes a data quality score.

**Load** — Stores both the raw and cleaned data into separate Azure SQL tables for traceability.


**Architecture**
    
    CSV File (raw data)
    
            │
            ▼
    ┌───────────────┐
    │  DataLoader   │  Reads CSV → loads all columns as strings into CVD_Raw
    └───────┬───────┘
    
            │
            ▼
    ┌───────────────┐
    │  DataCleaner  │  Reads CVD_Raw (unprocessed) → cleans, transforms, scores
    └───────┬───────┘
    
            │
            ▼
    ┌───────────────┐
    │  DataStorage  │  Writes cleaned rows to CVD_Cleaned → marks raw rows processed
    └───────┬───────┘
    
            │
            ▼
    ┌──────────────────────┐
    │  StatisticsReporter  │  Queries both tables → prints summary stats
    └──────────────────────┘

All steps are orchestrated by the CVDPipeline class.

**Project Structure**

        ├── CARDIO_ETL_Project_.ipynb   # Main notebook containing the full pipeline
        └── README.md

Prerequisites

    Software
    RequirementVersionPython3.8+ODBC Driver for SQL Server17
    Python Packages
    !pip install pandas numpy sqlalchemy pyodbc
    Azure Requirements

    An Azure SQL Database (or access to one)
    An Azure account with at minimum the SQL Server Contributor or Contributor role on the database
    Azure Active Directory Interactive authentication enabled on the SQL server

**Setup & Configuration**

     **1. Configure Azure SQL connection**
      In the notebook, update the AZURE_CONFIG dictionary with your server and database details:
      pythonAZURE_CONFIG = {
          'server': 'your-server.database.windows.net',
          'database': 'your-database-name',
          'driver': 'ODBC Driver 17 for SQL Server'}

    **2. Set your CSV file path**
    Update CSV_FILE_PATH to point to your local dataset:
    pythonCSV_FILE_PATH = "path/to/your/CardioVascular dataset.csv"
    3. Authentication
    This pipeline uses Azure Active Directory Interactive authentication. When you run the pipeline, a browser window will open prompting you to log in with your Azure credentials. No passwords are stored in the code.

**Running the Pipeline**

      Open and run CARDIO_ETL_Project_.ipynb in Jupyter Notebook or JupyterLab.
      The pipeline is triggered at the bottom of the notebook:
      pythonpipeline = CVDPipeline(CONNECTION_STRING)
      pipeline.run(CSV_FILE_PATH)
      On success, you will see a statistics summary:
      ==================================================
       AZURE SQL DATABASE STATISTICS
      ==================================================
      Total Raw Records:     5000
      Processed Raw:         5000
      Total Cleaned:         4987
      Avg Quality Score:     98.72%
      ==================================================

**Data Schema**

    CVD_Raw table
    
    CVD_Cleaned table
    Stores cleaned, typed data ready for analysis:
    
    Cleaning Logic
    
    Pipeline Stages
