# Real-Time Loyalty Data Pipeline using Google Cloud Pub/Sub, Dataflow, and BigQuery

This project implements a real-time customer loyalty data pipeline on Google Cloud. It generates mock customer loyalty records, publishes them to a Google Cloud Pub/Sub topic, transforms and enriches the streaming data, and stores the processed output in a BigQuery table for analytics and reporting.

## Project Architecture

```text
Mock Customer Loyalty Data
        |
        v
+-----------------------------+
| Python Data Generator       |
| mock_data_to_pubsub.py      |
| Generates fake customer     |
| loyalty records             |
+-----------------------------+
        |
        v
+-----------------------------+
| Google Cloud Pub/Sub        |
| Topic: loyality_data        |
| Streams JSON messages       |
+-----------------------------+
        |
        v
+-----------------------------+
| Transformation Layer        |
| transform_udf.py            |
| Cleans, validates, and      |
| enriches records            |
+-----------------------------+
        |
        v
+-----------------------------+
| Google BigQuery             |
| loyalty_dwh.loyality_processed |
| Stores processed loyalty    |
| customer records            |
+-----------------------------+
        |
        v
+-----------------------------+
| Analytics / Reporting       |
| SQL Queries / Dashboards    |
| Customer loyalty insights   |
+-----------------------------+
```

## End-to-End Workflow

1. The Python script `mock_data_to_pubsub.py` generates mock customer loyalty records.
2. Each record is converted into JSON format.
3. The JSON messages are published to a Google Cloud Pub/Sub topic named `loyality_data`.
4. The transformation logic in `transform_udf.py` cleans, validates, and enriches each record.
5. The transformed records are loaded into the BigQuery table `loyalty_dwh.loyality_processed`.
6. The processed BigQuery table can be used for analytics, dashboards, customer segmentation, and reporting.

## Files in This Project

| File | Purpose |
|---|---|
| `mock_data_to_pubsub.py` | Generates mock customer loyalty data and publishes it to Pub/Sub |
| `transform_udf.py` | Cleans, validates, and enriches incoming customer records |
| `bigquery_create_table.sql` | Creates the BigQuery destination table for processed loyalty data |

## Data Flow

```text
Python Mock Data Generator → Pub/Sub Topic → Transformation UDF → BigQuery Table → Analytics
```

## Generated Input Fields

The mock data generator creates customer loyalty records with the following fields:

| Field | Description |
|---|---|
| `row_key` | Unique record identifier |
| `name` | Randomly generated customer name |
| `age` | Customer age |
| `email` | Customer email address |
| `join_date` | Date when the customer joined |
| `last_login` | Most recent login timestamp |
| `loyalty_points` | Customer loyalty points |
| `account_balance` | Customer account balance |
| `is_active` | Customer account status |
| `inserted_at` | Record insertion timestamp |
| `updated_at` | Record update timestamp |

## Transformation Logic

The transformation function performs the following operations:

- Parses incoming JSON records
- Standardizes customer names using title case
- Converts email addresses to lowercase
- Ensures `is_active` is stored as a boolean value
- Adds a new `loyalty_status` field
- Assigns `Platinum` status when loyalty points are greater than 500
- Assigns `Standard` status when loyalty points are 500 or below
- Converts timestamps into ISO format
- Handles missing or invalid timestamps using default values
- Calculates `account_age_days` from the customer join date
- Applies default values for missing numeric fields

## BigQuery Destination Table

The processed data is stored in the following BigQuery table:

```text
loyalty_dwh.loyality_processed
```

The table contains the following schema:

| Column | Type |
|---|---|
| `row_key` | STRING |
| `name` | STRING |
| `age` | INT64 |
| `email` | STRING |
| `join_date` | DATE |
| `last_login` | TIMESTAMP |
| `loyalty_points` | INT64 |
| `account_balance` | FLOAT64 |
| `is_active` | BOOL |
| `inserted_at` | TIMESTAMP |
| `updated_at` | TIMESTAMP |
| `loyalty_status` | STRING |
| `account_age_days` | INT64 |

## Technology Stack

- Python
- Google Cloud Pub/Sub
- Google BigQuery
- Google Cloud Dataflow or streaming transformation layer
- SQL
- JSON

## Business Use Case

This pipeline simulates how a company can process customer loyalty data in real time. The processed data can help business teams analyze customer engagement, loyalty tiers, account activity, and customer value.

Possible use cases include:

- Customer loyalty analytics
- Active vs inactive customer analysis
- Loyalty tier segmentation
- Customer lifetime tracking
- Account balance analysis
- Real-time customer event processing
- Dashboard and reporting workflows

## How to Run the Project

### 1. Create the BigQuery Table

Run the SQL file in BigQuery:

```sql
CREATE TABLE `loyalty_dwh.loyality_processed` (
  row_key STRING,
  name STRING,
  age INT64,
  email STRING,
  join_date DATE,
  last_login TIMESTAMP,
  loyalty_points INT64,
  account_balance FLOAT64,
  is_active BOOL,
  inserted_at TIMESTAMP,
  updated_at TIMESTAMP,
  loyalty_status STRING,
  account_age_days INT64
);
```

### 2. Create a Pub/Sub Topic

Create a Pub/Sub topic named:

```text
loyality_data
```

### 3. Install Required Python Package

```bash
pip install google-cloud-pubsub
```

### 4. Authenticate with Google Cloud

```bash
gcloud auth application-default login
```

Set your active project:

```bash
gcloud config set project mythic-aloe-457912-d5
```

### 5. Publish Mock Data to Pub/Sub

Run:

```bash
python mock_data_to_pubsub.py
```

The script generates 20 mock customer records and publishes them to the Pub/Sub topic.

### 6. Transform and Load Data

Use the transformation logic in `transform_udf.py` as part of your streaming transformation layer. The transformation cleans the incoming JSON records, enriches them with loyalty status and account age, and prepares them for loading into BigQuery.

## Example Output Record

```json
{
  "row_key": "unique-id",
  "name": "Johnsmith",
  "age": 35,
  "email": "abcde@example.com",
  "join_date": "2022-05-10",
  "last_login": "2026-05-06 12:30:00",
  "loyalty_points": 750,
  "account_balance": 5400.75,
  "is_active": true,
  "inserted_at": "2026-05-06T12:30:00",
  "updated_at": "1970-01-01T00:00:00",
  "loyalty_status": "Platinum",
  "account_age_days": 1457
}
```

## Project Summary

This project demonstrates a real-time data engineering pipeline using Google Cloud services. It shows how customer loyalty data can be generated, streamed through Pub/Sub, transformed using Python logic, and stored in BigQuery for analytics and reporting.
