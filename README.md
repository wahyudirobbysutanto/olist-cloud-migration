# Olist Cloud Migration (PostgreSQL → Google BigQuery)

This repository documents the cloud migration of the Olist E-Commerce data pipeline from a local PostgreSQL database to **Google BigQuery**. 

## Why This Project?
Moving from local to cloud requires more than just changing connection strings. This project focuses on production-grade cloud data engineering:
- **Cloud Ingestion:** Loading 9 raw CSV files (1.5M+ rows) directly into BigQuery datasets.
- **Cost Optimization:** Implementing Table Partitioning and Clustering to drastically reduce query costs.
- **dbt-bigquery:** Adapting transformation logic, snapshots (SCD2), and incremental models to BigQuery's SQL dialect.
- **CI/CD:** Automated syntax validation on every Pull Request using GitHub Actions.

## Stack
- **Cloud Provider:** Google Cloud Platform (GCP)
- **Data Warehouse:** Google BigQuery
- **Transformation:** dbt-core + dbt-bigquery
- **Language:** Python 3.10 (Pandas, google-cloud-bigquery)
- **CI/CD:** GitHub Actions

## Project Structure
```text
olist-cloud-migration/
├── dbt_project/
│   ├── models/
│   │   ├── staging/    # 1:1 with sources, materialized as Views
│   │   └── marts/      # Star schema (dim_*, fact_*), materialized as Tables
│   ├── snapshots/      # SCD Type 2 historical tracking
│   └── dbt_project.yml
├── data/               # Local only, gitignored (download from Kaggle)
├── .github/workflows/  # CI/CD (dbt parse validation)
├── ingest_to_bq.py     # Python script to load CSVs into BigQuery
├── requirements.txt
└── README.md
```

## How to Run

### 1. Prerequisites
- Google Cloud Project with BigQuery enabled.
- Service Account JSON key with `BigQuery Admin` role.
- Place the key in `credentials/gcp-key.json`.

### 2. Cloud Ingestion
Upload the raw CSVs from the Olist dataset to BigQuery:
```bash
python -m venv venv
# Windows: .\venv\Scripts\activate
pip install -r requirements.txt
python ingest_to_bq.py
```

### 3. dbt Transformation
Configure your `~/.dbt/profiles.yml` to connect to BigQuery, then run:
```bash
cd dbt_project
dbt deps
dbt build
```

---

## Design Decisions & Cloud Architectures

### 1. Cost Optimization: Partitioning & Clustering
The `fact_orders` table (112,650 rows) is configured with:
- **Partitioning:** By `order_purchase_timestamp` (Day granularity). This ensures queries filtering by date only scan the relevant days, reducing data scanned and lowering BigQuery costs.
- **Clustering:** By `customer_id` and `product_id`. This sorts the data within each partition, speeding up JOINs and GROUP BY operations.
*(Code implementation can be found in `models/marts/fact_orders.sql`)*

### 2. SCD Type 2 in BigQuery
Historical tracking (Snapshots) is implemented for Products, Customers, and Sellers. 
To prevent fan-out during Fact table joins, we use **Point-in-Time Joins** in BigQuery:
```sql
INNER JOIN dim_products p ON oi.product_id = p.product_id
    AND o.order_purchase_timestamp >= p.dbt_valid_from 
    AND (o.order_purchase_timestamp < p.dbt_valid_to OR p.dbt_valid_to IS NULL)
```

### 3. BigQuery Sandbox Limitations (Notes)
- **60-Day Partition Expiration:** Google BigQuery Sandbox enforces a mandatory 60-day partition expiration. Because the Olist dataset is historical (2016-2018), loading partitioned data into the Sandbox instantly drops the rows. *Workaround: For this demo, the partition feature was temporarily disabled during the final data load. In a production environment with billing enabled, expiration would be set to NULL.*
- **DML Restrictions:** The Sandbox blocks `UPDATE` and `MERGE` statements. To simulate historical timestamps in snapshots, the `updated_at` config was used.

### 4. CI/CD Version Pinning
- `dbt-bigquery` is pinned to `1.8.0` in the CI/CD pipeline. This avoids dependency on the `dbt-core-experimental-parser` (which currently causes GitHub Actions timeout errors) while still supporting modern dbt test syntax.

## License
MIT — see [LICENSE](LICENSE).

## Author
**Wahyudi Robby Sutanto** — Analytics Engineer
- LinkedIn: [LinkedIn](https://www.linkedin.com/in/wahyudirs/)
- Portfolio: [Olist Local Pipeline](https://github.com/wahyudirobbysutanto/olist-analytics-engineering)
