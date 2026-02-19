# Big Data Pipeline: Bronze-Silver-Gold Architecture
### (CCS3309) Big Data Assignment 02 - Group 8

This repository contains a scalable data engineering pipeline implemented using **PySpark** and **MongoDB Atlas**. The project follows the Bronze-Silver-Gold architecture to transform raw retail data into analytics-ready insights.

## Project Overview
The pipeline automates the following stages:
* **Bronze:** Raw data ingestion into Spark.
* **Silver:** Data cleaning, handling nulls, and type casting.
* **Gold:** Feature engineering and business-level aggregations stored in MongoDB.

## Tech Stack
* **Language:** Python
* **Framework:** PySpark (3.5.1)
* **Database:** MongoDB Atlas (NoSQL)
* **Environment:** Google Colab
* **Connector:** `mongo-spark-connector`

---

## Execution Steps

To replicate the results or run the pipeline, follow these steps exactly:

### 1. Prerequisites
* Ensure you have a **MongoDB Atlas** account and a cluster created.
* Create a database.

### 2. Environment Configuration
The project follows security best practices, **Secure storage of credentials**.
1.  Open the notebook in **Google Colab**.
2.  Click on the **Secrets** (key icon) on the left sidebar.
3.  Add a secret named `MONGO_URI` and paste your MongoDB connection string (e.g., `mongodb+srv://<username>:<password>@cluster.mongodb.net/`).
4.  Enable **"Notebook access"** for this secret.

### 3. Running the Pipeline
Run the cells in the notebook sequentially:

1.  **Task 1: Setup & Ingestion:** Installs `pyspark`, `pymongo`, and `dnspython`. Initializes the Spark Session with the required MongoDB connector jars and loads the raw dataset.
2.  **Task 2: Data Quality:** Executes cleaning scripts to handle missing values and removes invalid records. This generates the **Silver Layer**.
3.  **Task 3: Feature Engineering:** Creates analytical features such as `TotalPrice` and date-based transformations.
4.  **Task 4 & 5: MongoDB Modeling & Indexing:** Maps the data to the MongoDB schema and writes it to your Atlas cluster. This step also creates **indexes** to optimize query performance.
5.  **Task 6: Analytics:** Executes Spark SQL and MongoDB Aggregation Pipelines to generate business insights (e.g., Top Products, Monthly Revenue).
6.  **Task 7: Performance Optimization:** To perform Partitioning strategies, Caching and persistenc and Broadcast Join (Shuffle Reduction).
7.  **Bonus Task:** Run the final section for **Frequent Item Pair Analysis** to identify market basket patterns.


### Team Members
* 23ug1-0136 Ravindi Ayodya
* 23ug1-0033 Chalani Kavinya
* cit-23-02-0333 Malmi Chamudini
* 22uf1-0309 Tharindu Lakshan




