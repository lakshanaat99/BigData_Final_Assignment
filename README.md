Big Data Assignment 02 - Group 8
Project Overview
This project implements a scalable Bronze-Silver-Gold data architecture using PySpark and MongoDB. The pipeline handles data ingestion, cleaning, feature engineering, and storage for analytical purposes, following industry-grade data engineering practices.

Prerequisites & Environment
To ensure the notebook runs correctly, the following environment and tools are required:


Platform: Google Colab (Mandatory).


Spark Version: PySpark 3.5.1.


Database: MongoDB Atlas (Cloud).


Connector: Spark-MongoDB Connector.


Libraries: pyspark, pymongo, and dnspython.

Setup Instructions
1. MongoDB Configuration
Ensure you have a MongoDB Atlas cluster running.

The assignment requires storing credentials as environment variables; do not hard-code passwords or keys in the notebook cells.

2. File Uploads
Upload the source dataset (e.g., the retail CSV/JSON file) to your Google Colab environment or link it via Google Drive as specified in the Task 1 implementation.

Execution Steps
Follow these steps in order within the BigData_Assignment2 (1).ipynb notebook:


Environment Setup (Task 1): Run the first cells to install PySpark, PyMongo, and necessary dependencies.


Data Ingestion: Initialize the Spark Session and load the raw data into the Bronze Layer.

Data Quality & Cleaning (Task 2): Execute the cleaning scripts to handle null values and data inconsistencies. This step generates the Silver Layer.


Feature Engineering (Task 3): Run the transformation cells to create analytical features (e.g., unit price calculations, date formatting).

MongoDB Modeling (Task 4 & 5):

Map the cleaned data to the MongoDB schema.

The notebook will write the processed data into MongoDB collections.

Verify that indexes are created for performance optimization.


Analytics (Task 6): Execute the Spark SQL and MongoDB Aggregation Pipeline queries to generate business insights.


Bonus Task: If applicable, run the "Frequent Item Pair Analysis" cell at the end of the notebook to see the top bought-together items.

Project Structure

Task 1: Environment Setup & Data Ingestion.


Task 2: Data Quality Management.


Task 3: Feature Engineering.


Task 4 & 5: MongoDB Schema, Indexing, and Loading.


Task 6: Analytics & Insights.


Task 7: Performance Optimization.