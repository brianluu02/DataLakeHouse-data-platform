<<<<<<< HEAD
#Introduce
This project is designed to construct a data lakehouse. This data lakehouse will enable organizations to store, manage, and analyze large datasets in a cost-effective, secure, and scalable manner. The data lakehouse will provide a centralized repository for all data, allowing users to easily access and query the data with a unified interface.

Minio will provide distributed object storage to store the data, Delta Lake will provide ACID-compliant transactions for managing the data, Spark will enable distributed computing for analytics, Presto will provide fast SQL queries, and Hive Metastore will provide a unified catalog for the data. This data lakehouse will enable organizations to quickly and easily access and analyze valuable data, allowing them to make better data-driven decisions.

# DataLakeHouse DataFlatform 


### System Architecture
![image](https://github.com/user-attachments/assets/a0c1c69b-9734-4179-afcf-2e4d4a285e09)
### Data Quality
<img width="1383" height="791" alt="image" src="https://github.com/user-attachments/assets/200fe7cf-4d4c-4a8e-90eb-0527516089d8" />


###### 🥉 𝗕𝗿𝗼𝗻𝘇𝗲 𝗟𝗮𝘆𝗲𝗿: Đây là nơi đầu tiên tiếp nhận dữ liệu thô. Có thể coi đây như là môi trường tự nhiên của dữ liệu, chưa được chạm vào và xử lý.
###### 🥈 𝗦𝗶𝗹𝘃𝗲𝗿 𝗟𝗮𝘆𝗲𝗿: Sau khi trải qua quá trình clean, validation và schema systematization, dữ liệu sẽ được chuyển đến Lớp Bạc. Tại đây, dữ liệu được mài giũa và chuẩn bị sẵn sàng để Analysis, trở thành nguồn tài nguyên đáng tin cậy cho những hiểu biết sâu sắc hơn.
###### 🥇 𝗚𝗼𝗹𝗱 𝗟𝗮𝘆𝗲𝗿: Đây là giai đoạn tinh chế cuối cùng, nơi dữ liệu được aggregated, modeled, and tailored (điều chỉnh) để phù hợp với các kịch bản kinh doanh khác nhau. Trong Lớp Vàng, dữ liệu đạt được giá trị cao nhất, trở thành nguồn tài nguyên trực tiếp và thiết yếu cho strategic decision-making.
#### Lakehouse Architecture:
![image](https://github.com/user-attachments/assets/46b2fef0-b101-4fac-95b0-7fe959fb4c4c )
#### Prepare infrastructure
docker compose up -d
# 1.WorkFlow
1. We use docker to containerize the application and dagster to orchestrate assets (as defined in dagster's documentation).
2. I am using the Olist e-commerce dataset from Kaggle, importing it into a MySQL database to simulate a real database.
3. In the data lake, we store data following the Medalion architecture as follows:
Bronze Layer: Storing raw data.
Silver Layer: Storing cleansed and conformed data.
Gold Layer: Storing curated business-level tables.
# 2.Loading Strategy
![image](https://github.com/user-attachments/assets/757b6ef2-84bf-4590-a2f5-f41e1d8f13ac )
Trong lĩnh vực cơ sở dữ liệu, các thuật ngữ "append", "overwrite", và "upsert" đều liên quan đến cách thức xử lý dữ liệu khi thêm mới hoặc cập nhật dữ liệu trong một tập hợp đã tồn tại. Dưới đây là sự khác biệt chính giữa chúng:
=======
# DataLakeHouse

A **local, containerized data lakehouse** for ingesting relational data, processing it with **Apache Spark** and **Delta Lake**, storing it in **MinIO** (S3-compatible object storage), and orchestrating pipelines with **Dagster**. The stack includes **Hive Metastore**, a **Spark Thrift** SQL endpoint, **MLflow** for experiments, and **Metabase** for analytics dashboards—suitable for learning, demos, and small-team analytics workloads.

---

## Introduction

Modern analytics often needs both the flexibility of a data lake and the reliability of a warehouse. This project implements a **medallion architecture** (Bronze → Silver → Gold, with an extended staging/platinum path) on top of open components: raw and curated data land in **Parquet/Delta** on object storage, **Spark** handles distributed transforms, and **Dagster** provides asset lineage, scheduling, and observability.

The reference dataset is the **[Brazilian E-Commerce (Olist)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)** family of tables, loaded into **MySQL** to mimic an operational source system. Pipelines read from MySQL, write through lake layers in MinIO, and can feed BI (Metabase) and ML (MLflow).

---

## Key Features

| Area | What you get |
|------|----------------|
| **Orchestration** | Dagster assets, jobs, schedules, and asset checks; UI via Dagit |
| **Processing** | Spark 3.3.x cluster (master + worker), Delta Lake, PySpark |
| **Storage** | MinIO buckets, Parquet/Delta files, S3-compatible APIs |
| **Catalog** | Hive Metastore (MariaDB backend) for table metadata |
| **SQL access** | Spark Thrift Server (JDBC/Thrift port 10000) |
| **Source DB** | MySQL 8 for Olist-style transactional data |
| **MLOps** | MLflow server with MinIO artifact store and MySQL backend store |
| **BI** | Metabase backed by PostgreSQL |
| **Observability** | Spark UIs, Dagster run history, Metabase questions |

---

## Overall Architecture

Services communicate on a Docker bridge network (`data_network`). The ETL repository runs as a **gRPC code server** that Dagit loads via `workspace.yaml`.

```mermaid
flowchart TB
  subgraph sources["Sources"]
    MySQL[(MySQL — Olist)]
  end

  subgraph orchestration["Orchestration"]
    Dagit[Dagit UI]
    Daemon[Dagster daemon]
    ETL[ETL gRPC — etl_pipeline]
    PG[(PostgreSQL — Dagster / Metabase DB)]
  end

  subgraph compute["Compute & catalog"]
    SparkM[Spark Master]
    SparkW[Spark Worker]
    Thrift[Spark Thrift Server]
    Hive[Hive Metastore]
    Maria[(MariaDB — metastore)]
  end

  subgraph lake["Lake & artifacts"]
    MinIO[(MinIO)]
    MLflow[MLflow]
    MySQL_ml[(MySQL — MLflow store)]
  end

  subgraph bi["Analytics"]
    Metabase[Metabase]
  end

  MySQL --> ETL
  ETL --> SparkM
  SparkM --> SparkW
  ETL --> MinIO
  Thrift --> Hive
  Hive --> Maria
  Dagit --> ETL
  Dagit --> PG
  Daemon --> PG
  Metabase --> PG
  MLflow --> MinIO
  MLflow --> MySQL_ml
```

**Medallion-style data flow** (conceptual):

```mermaid
flowchart LR
  Bronze[Bronze — raw landing] --> Silver[Silver — cleaned / conformed]
  Silver --> Gold[Gold — curated / business]
  Gold --> Plat[Platinum / marts — optional]
```

**Loading strategies** (typical pattern): Bronze favors **append** (immutable history), Silver may **overwrite** full snapshots from Bronze, Gold may **upsert** or merge for slowly changing dimensions—exact modes depend on asset implementation in `etl_pipeline`.

---

## Installation

### Prerequisites

- **Docker** and **Docker Compose** (Compose V2: `docker compose`)
- **Git**
- Optional: **Python 3.9+** if you run Dagster or tests outside Docker

### Clone the repository

```bash
git clone <your-repo-url>
cd DataLakeHouse
```

### Environment file

Create a `.env` file at the project root (Compose and several services load it). See [Environment configuration](#environment-configuration) for required variables.

### Build and start infrastructure

```bash
docker compose build
docker compose up -d
```
>>>>>>> 85948f2 (fix bug)

First startup may take several minutes while images build and databases initialize.

<<<<<<< HEAD
Trong kiến trúc Data Lakehouse, có thể sử dụng các chiến lược khác nhau cho các lớp dữ liệu khác nhau như bạn đã nêu. Cụ thể:
![image](https://github.com/user-attachments/assets/e796ee53-d028-4e23-aef7-ad5c0891f75d)
=======
---
>>>>>>> 85948f2 (fix bug)

## Running the project

<<<<<<< HEAD
+ Lớp Bronze:
Thường là lớp chứa dữ liệu gốc, raw data, không làm thay đổi dữ liệu đã có.
Thường sử dụng chiến lược append để thêm dữ liệu mới vào mà không làm thay đổi dữ liệu hiện có.
+ Lớp Silver:
Lớp này thường đã trải qua quá trình tiền xử lý và làm sạch dữ liệu.
Có thể sử dụng chiến lược overwrite để cập nhật dữ liệu trong lớp Silver bằng dữ liệu đã được xử lý mới nhất từ lớp Bronze.
+ Lớp Gold:
Đây thường là lớp dữ liệu đã được xử lý hoàn chỉnh và được sử dụng cho mục đích phân tích và báo cáo.
Có thể sử dụng chiến lược upsert để cập nhật dữ liệu trong lớp Gold, kết hợp cả việc cập nhật dữ liệu đã tồn tại và thêm mới dữ liệu khi cần thiết.
=======
### 1. Start the stack

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

### 2. Main UIs and endpoints

| Service | URL / host:port | Notes |
|---------|-----------------|--------|
| **Dagster (Dagit)** | http://localhost:3001 | Pipeline UI, runs, schedules |
| **Metabase** | http://localhost:3000 | Connect Thrift/Postgres as needed |
| **MinIO Console** | http://localhost:9001 | Object browser (credentials from `.env`) |
| **Spark Master UI** | http://localhost:8081 | Cluster status |
| **Spark Worker UI** | http://localhost:8082 | Worker metrics |
| **MLflow** | http://localhost:7893 | Experiments & models |
| **MySQL (source)** | `localhost:3307` | Olist data (user/password in compose / `.env`) |
| **Spark Thrift** | `localhost:10000` | JDBC/Thrift clients |
| **Hive Metastore** | `localhost:9083` | Thrift API |

The **ETL code location** is served by the `etl_pipeline` container on port **4000** (gRPC); Dagit connects using `dagster_home/workspace.yaml`.

### 3. Load Olist data into MySQL (if not already loaded)

The `mysql` service mounts `./dataset` and `./load_dataset_into_mysql`. Use your existing scripts under `load_dataset_into_mysql` to import CSVs into the database name expected by the pipeline (see `MYSQL_DATABASES` in `.env`).
>>>>>>> 85948f2 (fix bug)

### 4. Run materializations

In **Dagit** (port 3001), materialize assets from Bronze upward, or trigger the configured job/schedule. Ensure Spark and MinIO are healthy before heavy runs.

### 5. Stop the stack

```bash
docker compose down
```

To remove named volumes as well (destructive):

```bash
docker compose down -v
```

---

## Environment configuration

Variables are consumed by **Docker Compose**, **Dagster** (`dagster_home/dagster.yaml`), and **ETL** (`etl_pipeline/etl_pipeline/__init__.py`). Keep secrets out of version control; commit only a **`.env.example`** with placeholders.

### Dagster PostgreSQL (`dagster_home/dagster.yaml`)

| Variable | Purpose |
|----------|---------|
| `DAGSTER_PG_HOSTNAME` | Postgres host (e.g. `de_psql`) |
| `DAGSTER_PG_USERNAME` | Database user |
| `DAGSTER_PG_PASSWORD` | Database password |
| `DAGSTER_PG_DB` | Database name |
| `DAGSTER_OVERALL_CONCURRENCY_LIMIT` | Max concurrent runs |

### ETL pipeline (MySQL, MinIO, Spark)

| Variable | Purpose |
|----------|---------|
| `MYSQL_HOST` | MySQL hostname (e.g. `mysql`) |
| `MYSQL_PORT` | Port (default `3306` inside network) |
| `MYSQL_DATABASES` | Source database name (e.g. Olist DB) |
| `MYSQL_ROOT_USER` / `MYSQL_ROOT_PASSWORD` | Credentials used by `MySQLIOManager` |
| `MINIO_ENDPOINT` | e.g. `minio:9000` (no `http://` in endpoint for many clients) |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | S3-compatible keys |
| `DATALAKE_BUCKET` | Target bucket for lake data |
| `SPARK_MASTER` | Optional override (default `spark://spark-master:7077`) |

### MinIO (container)

| Variable | Purpose |
|----------|---------|
| `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` | MinIO server credentials |

### Example `.env` skeleton (adjust for your environment)

```env
# MinIO
MINIO_ROOT_USER=minio
MINIO_ROOT_PASSWORD=your-secure-password
MINIO_ACCESS_KEY=minio
MINIO_SECRET_KEY=your-secure-password
MINIO_ENDPOINT=minio:9000
DATALAKE_BUCKET=lakehouse

# MySQL — Olist source
MYSQL_HOST=mysql
MYSQL_PORT=3306
MYSQL_DATABASES=olist
MYSQL_ROOT_USER=root
MYSQL_ROOT_PASSWORD=your-mysql-password

# Dagster Postgres
DAGSTER_PG_HOSTNAME=de_psql
DAGSTER_PG_USERNAME=admin
DAGSTER_PG_PASSWORD=your-postgres-password
DAGSTER_PG_DB=postgres
DAGSTER_OVERALL_CONCURRENCY_LIMIT=3
```

---

## Folder structure

High-level layout (excluding `venv`, caches, and large generated dirs):

```text
DataLakeHouse/
├── dagster_home/           # Dagster instance: dagster.yaml, workspace.yaml, logs
├── dataset/                # Olist CSV samples (reference data)
├── docker_image/           # Custom Dockerfiles (Spark, Dagster, MLflow, …)
├── etl_pipeline/           # Dagster package: assets, resources, jobs, tests
│   └── etl_pipeline/
│       ├── assets/         # Bronze, Silver, Gold, ML, notebooks, etc.
│       └── resources/      # MySQL, MinIO, Spark I/O managers
├── load_dataset_into_mysql/# Scripts to load CSVs into MySQL
├── docker-compose.yaml     # Full stack definition
├── pg_hba.conf             # Postgres host-based auth (mounted in de_psql)
└── README.md
```

---

## Contribution guidelines

1. **Issues first** — For larger changes, open an issue describing the problem or feature.
2. **Branches** — Use short-lived branches; keep commits focused and messages readable.
3. **Code style** — Match existing Python layout in `etl_pipeline`; run formatters/linters if configured locally.
4. **Tests** — Add or update tests under `etl_pipeline/etl_pipeline_tests` when behavior changes.
5. **Docker** — If you add services or env vars, update `docker-compose.yaml` and document variables in this README or `.env.example`.
6. **Secrets** — Never commit real `.env` files or credentials.

Pull requests should explain **what** changed and **why**, and note any new ports or migration steps.

---

## License

This repository does not ship a root `LICENSE` file by default. Before public use or distribution, add a license file (for example [MIT](https://opensource.org/licenses/MIT) or [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)) at the repository root and update this section accordingly.

---

## Roadmap

| Horizon | Ideas |
|---------|--------|
| **Near term** | Commit a `.env.example`; add a root `LICENSE`; smoke-test script for health endpoints |
| **Quality** | CI (lint + pytest on `etl_pipeline`), pre-commit hooks, pinned image tags |
| **Platform** | Optional **Trino/Presto** for interactive SQL; notebook service (Jupyter) on Spark |
| **Data** | dbt or Dagster-only dbt integration for Gold modeling; data contracts on Silver/Gold |
| **Ops** | Resource limits in Compose; backup notes for Postgres/MariaDB/MinIO volumes |

---

## Additional resources

- **Architecture diagrams** (legacy): see the [original project images](https://github.com/nguyenthanhhungDE/DataLakeHouse) on GitHub for system, quality layers, and lineage visuals.
- **Dagster**: [Documentation](https://docs.dagster.io/)
- **Delta Lake**: [Documentation](https://docs.delta.io/)

---

*Built as a capstone-style data engineering project—extend it for your own sources and governance rules.*
