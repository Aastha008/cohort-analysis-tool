# Cohort Analysis Tool

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/dailyprojectfactory/cohort-analysis-tool)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

A high-performance, self-hosted data analytics platform built to automate user retention, churn rate analysis, and customer lifetime value (LTV / ARPU) tracking. 

The **Cohort Analysis Tool** eliminates the overhead of manually writing complex SQL window functions across raw transactional event logs. By pairing **DuckDB's** in-memory analytical query engine with **Plotly** and **Streamlit**, this project enables growth, product, and data teams to ingest raw datasets, apply granular slice-and-dice filters, compute retention matrices in milliseconds, and export reproducible analytical SQL.

---

## Problem Statement & Target Audience

### The Problem
Calculating user cohort retention and cumulative revenue metrics (e.g., ARPU, CAC payback, LTV) requires multi-stage SQL windowing, date truncations, and dynamic pivots over raw event tables. 

Writing and maintaining these queries manually presents significant challenges:
* **Error-Prone Analytics:** Slight logic shifts in date truncation or activity definition invalidate cohort matrices across reports.
* **Performance Bottlenecks:** Execution on traditional transactional databases (e.g., PostgreSQL, MySQL) scales poorly over millions of raw event rows.
* **Non-Interactive Reporting:** Static CSV outputs and static charts fail to empower business stakeholders to dynamically adjust cohort groupings, segment by acquisition channels, or toggle between daily, weekly, and monthly intervals.

### Target Audience
* **Product Managers & Growth Lead:** Seeking rapid visibility into user retention curves, onboarding drop-offs, and product-market fit metrics.
* **Data Analysts & Engineers:** Wanting an automated engine that handles raw event ingestion while exposing the exact underlying standard SQL for further warehouse integration.
* **SaaS & E-Commerce Founders:** Looking for a self-hosted, privacy-first alternative to third-party product analytics platforms.

---

## Key Features

- **Automated Data Ingestion & Normalization:** Ingests raw event, invoice, and subscription datasets in standard CSV or columnar Parquet formats with automated schema validation and cleaning.
- **Flexible Cohort Aggregation Engine:** Aggregates activity across customizable time intervals (Daily, Weekly, Monthly) and groups metrics by signup period, plan type, marketing channel, or custom properties.
- **Interactive Matrix Visualizations:** Generates dynamic Plotly heatmaps and trend lines for **Retention Percentage**, **Churn Rate**, and **Cumulative Average Revenue Per User (ARPU)**.
- **DuckDB SQL Query Exporter:** Inspect and export the exact optimized SQL query used to execute each matrix computation, making auditing and migration to BigQuery, Snowflake, or Databricks effortless.
- **Dual API & Dashboard Interfaces:** Interact via a rich Streamlit UI or integrate directly into internal data pipelines using the RESTful FastAPI backend.

---

## Architecture & System Design

The tool follows a modular architecture separating data ingestion, domain validation, analytical processing, and rendering.

```
                  +-----------------------------------+
                  |  Raw Event Data (CSV / Parquet)   |
                  +-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
| Ingestion & Schema Normalization (src/ingestion.py & src/models.py)   |
| - File format verification                                           |
| - Pydantic type validation & schema alignment                         |
+-----------------------------------------------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|                 DuckDB Analytical Engine (src/core.py)                 |
| - In-memory columnar processing                                       |
| - Automated dynamic SQL generation (Date Trunc, Pivots, Windowing)    |
| - Matrix calculations: Retention %, Churn %, Cumulative ARPU          |
+-----------------------------------------------------------------------+
                                    |
                 +------------------+------------------+
                 |                                     |
                 v                                     v
+----------------------------------+ +----------------------------------+
| Dynamic Visualizer (Plotly)      | | SQL Query Exporter               |
| - Heatmaps & ARPU Line Charts    | | - Raw SQL preview & download     |
+----------------------------------+ +----------------------------------+
                 |                                     |
                 +------------------+------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
| Interface Tier                                                        |
| - Streamlit Dashboard (src/main.py)                                   |
| - RESTful API Server (src/api.py)                                     |
+-----------------------------------------------------------------------+
```

### Module Responsibilities

| Module | Architectural Purpose |
| :--- | :--- |
| `src/models.py` | Defines Pydantic schemas for cohort query parameters, input dataset specifications, analytical response matrices, and SQL export payloads. |
| `src/ingestion.py` | Handles input file verification, missing data imputation, timestamp standardization, and bulk loading into DuckDB tables. |
| `src/core.py` | The analytical engine responsible for constructing and executing high-performance SQL query templates against DuckDB. |
| `src/visualization.py` | Transforms raw calculated matrix tables into interactive Plotly heatmaps and retention line charts. |
| `src/api.py` | FastAPI server exposing programmatic HTTP endpoints for headless cohort calculation and metadata retrieval. |
| `src/main.py` | Streamlit interactive web client integrating file upload UI, metric filtering, heatmaps, and SQL debugging panels. |

---

## Technology Stack

* **Core Language:** Python 3.10+
* **Query Engine:** [DuckDB](https://duckdb.org/) (High-performance analytical vector processor)
* **Data Manipulation:** Pandas, NumPy
* **Data Schemas & Validation:** Pydantic v2
* **Visualization:** Plotly
* **Web UI Framework:** Streamlit
* **REST API Framework:** FastAPI / Uvicorn
* **Testing & Quality:** pytest, coverage

---

## Installation & Virtual Environment Setup

### Prerequisites
* Python 3.10 or higher installed on your local system.
* Git installed.

### Step-by-Step Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dailyprojectfactory/cohort-analysis-tool.git
   cd cohort-analysis-tool
   ```

2. **Create and activate a virtual environment:**
   * **Linux/macOS:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   * **Windows:**
     ```cmd
     python -m venv venv
     .\venv\Scripts\activate
     ```

3. **Upgrade pip and install dependencies:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## Environment Variables Configuration

Create a `.env` file in the project root directory by copying the example environment file:

```bash
cp .env.example .env
```

### Supported Configuration Keys

| Variable Name | Default Value | Description |
| :--- | :--- | :--- |
| `APP_HOST` | `127.0.0.1` | Binding host address for the FastAPI server |
| `APP_PORT` | `8000` | Port for the FastAPI backend service |
| `DUCKDB_DATABASE_PATH` | `:memory:` | Path to DuckDB file (use `:memory:` for in-memory operation) |
| `MAX_UPLOAD_SIZE_MB` | `200` | Maximum allowed file upload size in Megabytes |
| `DEFAULT_TIME_GRAIN` | `monthly` | Default aggregation interval (`daily`, `weekly`, `monthly`) |
| `LOG_LEVEL` | `INFO` | Logging output level (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |

---

## Usage

### 1. Launching the Interactive Streamlit Web UI

Run the Streamlit application entry point:

```bash
streamlit run src/main.py
```

Navigating to `http://localhost:8501` will present the dashboard where you can:
1. Upload a transaction/event CSV or Parquet file containing `user_id`, `timestamp`, and optional `revenue` columns.
2. Select time aggregation grain (Daily, Weekly, Monthly) and slice by specific dimensions (e.g., plan type, channel).
3. View rendered heatmaps for Retention %, Churn Rate %, and Cumulative ARPU.
4. Open the **SQL Exporter** accordion to inspect and copy the native DuckDB SQL.

### 2. Running the REST API Server

To serve the analytical engine programmatically over HTTP, start the FastAPI service:

```bash
uvicorn src.api:app --host 127.0.0.1 --port 8000 --reload
```

Interactive API documentation will be available at `http://127.0.0.1:8000/docs`.

### 3. Example API Endpoint Usage

#### Health Check
```bash
curl -X GET "http://127.0.0.1:8000/health"
```

#### Submit Cohort Analysis Request
```bash
curl -X POST "http://127.0.0.1:8000/api/v1/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "time_grain": "monthly",
    "metric": "retention",
    "start_date": "2023-01-01",
    "end_date": "2023-12-31",
    "group_by": "channel"
  }'
```

#### Example JSON Response
```json
{
  "status": "success",
  "data": {
    "cohort_grain": "monthly",
    "periods": [0, 1, 2, 3],
    "matrix": [
      {
        "cohort_group": "2023-01",
        "cohort_size": 1250,
        "values": [100.0, 42.4, 38.1, 35.6]
      },
      {
        "cohort_group": "2023-02",
        "cohort_size": 1400,
        "values": [100.0, 45.0, 40.2, null]
      }
    ]
  },
  "sql_query": "WITH user_first_event AS ( SELECT user_id, DATE_TRUNC('month', MIN(event_time)) AS cohort_month ... )"
}
```

---

## Automated Testing

The suite uses `pytest` for unit testing domain models, analytical queries, data transformation pipelines, and REST API endpoints.

### Run All Tests
```bash
pytest
```

### Run Specific Test Suites with Verbose Output
```bash
# Test analytical SQL generation and DuckDB core logic
pytest tests/test_core.py -v

# Test FastAPI HTTP endpoints and contracts
pytest tests/test_api.py -v
```

### Generate Coverage Report
```bash
pytest --cov=src --cov-report=term-missing
```

---

## Project Structure

```
cohort-analysis-tool/
│
├── .env.example             # Template environment variable configuration
├── .gitignore               # Standard Git ignore rules
├── requirements.txt         # Project runtime dependencies
│
├── src/                     # Application source code
│   ├── __init__.py          # Package initialization
│   ├── models.py            # Pydantic domain models & request/response contracts
│   ├── core.py              # Cohort engine & DuckDB SQL query generation logic
│   ├── api.py               # FastAPI web server and REST endpoints
│   └── main.py              # Streamlit client dashboard entry point
│
└── tests/                   # Automated test suite
    ├── __init__.py          # Test package initialization
    ├── test_core.py         # Unit tests for core analytical functions & DuckDB execution
    └── test_api.py          # Functional tests for REST API endpoints
```

---

## Roadmap & Future Enhancements

- [ ] **Predictive LTV Modeling:** Integrate baseline ML models (e.g., Buy 'Til You Die / BG-NBD models) to forecast future retention and lifetime value.
- [ ] **Native Warehouse Connectors:** Allow direct connection strings to Snowflake, BigQuery, PostgreSQL, and Amazon Redshift alongside local CSV/Parquet uploads.
- [ ] **Scheduled Automated Reports:** Send weekly PDF/HTML cohort summary snapshots directly to Slack channels or email distribution lists.
- [ ] **Cohort Comparison Mode:** Overlay retention curves side-by-side to assess the direct impact of product feature releases or pricing changes.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.