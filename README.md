# 🛒 Retail Lakehouse Pipeline

An end-to-end retail sales data pipeline built with **Apache Spark 3.5.1** and **Docker**, following the **Medallion Architecture** (Bronze → Silver → Gold).

---

## 🏗️ Architecture
Raw CSV
↓
Bronze Layer  →  Raw data ingested as-is (all StringType)
↓
Silver Layer  →  Cleaned, cast, validated
↓
Gold Layer    →  Aggregated business metrics
---

## 📁 Project Structure

```
retail-lakehouse-pipeline/
├── app/
│   ├── retail_bronze.py        # Ingest raw CSV → Bronze parquet
│   ├── retail_silver.py        # Clean & cast → Silver parquet
│   └── retail_gold.py          # Aggregate → Gold parquet
├── data/
│   └── raw/                    # Generated locally (not in GitHub)
├── generate_raw_data.py        # Generates 1M synthetic dirty records
├── docker-compose.yml          # Spark cluster (1 master + 2 workers)
└── README.md
```
---

## ⚙️ Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| Apache Spark | 3.5.1 | Distributed data processing |
| PySpark | 3.5.1 | Python Spark API |
| Docker | latest | Containerized Spark cluster |
| Docker Compose | latest | Multi-container orchestration |
| Python | 3.8 | Data generation scripts |
| Parquet | — | Columnar storage format |

---

## 🚀 Getting Started

### Prerequisites
- Docker Desktop installed and running
- Python 3.8+
- Git

### 1 — Clone the repository
```bash
git clone https://github.com/shashikant-dofe/retail-lakehouse-pipeline.git
cd retail-lakehouse-pipeline
```

### 2 — Generate synthetic data
```bash
python generate_raw_data.py
```
Generates `data/raw/retail_sales_raw.csv` with **1 million records** containing intentional dirty data.

### 3 — Start the Spark cluster
```bash
docker compose up -d
```

### 4 — Launch PySpark shell
```bash
docker exec -it spark-master /opt/spark/bin/pyspark --master spark://spark-master:7077
```

### 5 — Run the pipeline
```python
# Inside PySpark shell
exec(open("/opt/spark-app/retail_bronze.py").read())
exec(open("/opt/spark-app/retail_silver.py").read())
exec(open("/opt/spark-app/retail_gold.py").read())
```

---

## 🔍 Monitoring

| URL | Description |
|---|---|
| http://localhost:8080 | Spark Master UI |
| http://localhost:8081 | Worker 1 UI |
| http://localhost:8082 | Worker 2 UI |
| http://localhost:4041 | Active Job UI |

---

## 🧹 Data Quality (Silver Layer)

| Check | Action |
|---|---|
| Duplicate `transaction_id` | Drop duplicates |
| `ship_date` before `order_date` | Set to NULL |
| `quantity` ≤ 0 | Filter out |
| `unit_price` ≤ 0 | Set to NULL |
| `discount_pct` outside 0–100 | Set to NULL |
| `customer_age` outside 15–100 | Set to NULL |
| `gender` not M/F | Standardize or NULL |
| `payment_type` not Card/UPI/COD | Set to NULL |

---

## 📊 Gold Layer Outputs

| Table | Description |
|---|---|
| `daily_sales_metrics` | Revenue, orders, avg order value per day |
| `product_category_performance` | Revenue and units sold per category |
| `city_revenue_metrics` | Revenue and order count per city/state |

---

## 🛑 Stopping the Cluster
```bash
docker compose down
```
