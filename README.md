# 📊 Database Health Monitoring and Analytics Platform

> **Centralized Multi-Engine Database Observability & Analytics Solution**  
> Built using **Azure Data Factory**, **ADLS Gen2**, **Microsoft Fabric (Lakehouse + Data Warehouse)**, **OneLake Shortcuts**, and **Power BI**—unifying telemetry across **Oracle**, **MySQL**, **PostgreSQL**, and **SQL Server** into a single canonical model and unified DBA monitoring dashboard.

---

## 🛠️ Tech Stack Used

| Layer | Technologies & Architecture Components |
| :--- | :--- |
| **Source Databases** | **Oracle**, **MySQL**, **PostgreSQL**, **Microsoft SQL Server** (Multi-Environment Instances) |
| **Data Ingestion** | Azure Data Factory (ADF) — Metadata-Driven Telemetry Pipelines |
| **Data Lake Landing** | Azure Data Lake Storage (ADLS) Gen2 (**CSV** Format) |
| **Zero-Copy Integration** | Microsoft Fabric **OneLake Shortcuts** (Virtualization without Data Duplication) |
| **Medallion Processing** | **Microsoft Fabric Lakehouse** (Bronze & Silver — Delta Lake, PySpark, Canonical Data Model) |
| **Enterprise Serving** | **Microsoft Fabric Data Warehouse** (Gold Layer — Star Schema Fact & Dimension Tables) |
| **Semantic & BI Layer** | **Power BI Semantic Model** (Relationships & DAX KPIs) + Unified DBA Dashboard |

---

## 📌 1. Problem Statement

Managing enterprise databases across multiple platforms creates major operational blind spots for Database Administration (DBA) teams:

* **Fragmented Multi-Engine Environments:** Critical production databases run across **four separate relational engines**—**Oracle**, **MySQL**, **PostgreSQL**, and **SQL Server**—spread across different servers and environments.
* **No Single Pane of Glass:** DBAs must switch between engine-specific tools and scripts to check CPU pressure, memory bottlenecks, slow queries, blocking locks, and replication health.
* **Inconsistent Telemetry Schemas:** Each database engine exposes performance metrics using different system views, naming conventions, and measurement units, making cross-platform comparison and centralized alerting difficult.

---

## 🎯 2. Project Objectives

This platform delivers a **single, centralized observability lakehouse and warehouse** where DBAs monitor every database instance in one place:

1. **Automate Multi-Engine Collection:** Extract database health telemetry from **Oracle**, **MySQL**, **PostgreSQL**, and **SQL Server** using **Azure Data Factory** into **ADLS Gen2 (CSV)**.
2. **Eliminate Data Duplication:** Connect ADLS Gen2 directly to **Microsoft Fabric** using **OneLake Shortcuts** to maintain a single copy of raw files.
3. **Standardize via Canonical Model:** Normalize heterogeneous engine metrics into one unified schema inside the **Fabric Silver Lakehouse**.
4. **Enforce Warehouse-Grade Gold Layer:** Serve structured **Star Schema** tables and standardized **KPIs** from a **Fabric Data Warehouse** to a **Power BI Semantic Model** for real-time DBA decision-making.

---

## 🏗️ 3. End-to-End Architecture

This solution implements a hybrid **Fabric Lakehouse + Fabric Data Warehouse** Medallion architecture powered by zero-copy **OneLake Shortcuts**:

```mermaid
flowchart LR
    subgraph SRC["1. Source Database Engines"]
        direction TB
        DB1[("🔴 Oracle DB\n(V$SYSSTAT / AWR)")]
        DB2[("🐬 MySQL\n(Performance Schema)")]
        DB3[("🐘 PostgreSQL\n(pg_stat_* Views)")]
        DB4[("🟦 SQL Server\n(DMVs & Perf Counters)")]
    end

    subgraph ADF["2. Telemetry Ingestion (ADF)"]
        direction TB
        CFG["📋 Instance Metadata\n(Host, Engine, Schedule)"]
        subgraph PIPE["⚙️ Metadata-Driven Pipeline"]
            direction LR
            A1["🔍 Lookup\nActive DBs"] --> A2["🔁 ForEach\nEngine Loop"] --> A3["📥 Copy Data\nExtract Metrics"]
        end
    end

    subgraph ADLS["3. Raw Landing (ADLS Gen2)"]
        direction TB
        CSV["📄 ADLS Gen2 Storage\n• Raw Telemetry Files (.csv)\n• /engine/instance/YYYY/MM/DD/\n• Single Source of Truth"]
    end

    subgraph FAB["4. Microsoft Fabric (Hybrid Medallion Architecture)"]
        direction TB
        SC["🔗 OneLake Shortcuts\nZero-Copy Virtual Link (No Data Duplication)"]
        subgraph MED["Medallion Storage & Compute"]
            direction LR
            BRZ["🟫 Bronze Layer\n(Fabric Lakehouse)\n• Raw Delta Tables\n• Schema-on-Read\n• Full Audit History"]
            SLV["🥈 Silver Layer\n(Fabric Lakehouse)\n• Canonical Data Model\n• 4 Engines → 1 Schema\n• Unit Normalization & QA"]
            GLD["🥇 Gold Layer\n(Fabric Data Warehouse)\n• Strict Star Schema\n• dim_db_instance, dim_date\n• fact_db_health_metrics"]
        end
    end

    subgraph BI["5. Semantic & DBA Reporting"]
        direction TB
        SEM["🧩 Power BI Semantic Model\n• Star Schema Relationships\n• DAX Health & SLA Measures"]
        DASH["📊 Unified DBA Dashboard\n• Cross-Engine Health Overview\n• Bottleneck & Alert Drilldown"]
    end

    DB1 & DB2 & DB3 & DB4 --> PIPE
    CFG -.-> PIPE
    A3 -->|"Store Raw CSV"| CSV
    CSV -.->|"Virtual Shortcut"| SC
    SC --> BRZ
    BRZ -->|"PySpark Transform"| SLV
    SLV -->|"Curated Warehouse Load"| GLD
    GLD --> SEM
    SEM --> DASH

    classDef srcNode fill:#ffffff,stroke:#475569,stroke-width:1.5px,color:#0f172a
    classDef cfgNode fill:#ffffff,stroke:#2563eb,stroke-width:1.5px,color:#0f172a
    classDef actNode fill:#dbeafe,stroke:#1d4ed8,stroke-width:1.5px,color:#1e3a8a
    classDef adlsNode fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,color:#0c4a6e
    classDef scNode fill:#dcfce7,stroke:#15803d,stroke-width:1.5px,color:#14532d
    classDef brzNode fill:#fef3c7,stroke:#b45309,stroke-width:1.5px,color:#78350f
    classDef slvNode fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#0f172a
    classDef gldNode fill:#fef9c3,stroke:#ca8a04,stroke-width:1.5px,color:#713f12
    classDef biNode fill:#ffffff,stroke:#7c3aed,stroke-width:1.5px,color:#0f172a

    class DB1,DB2,DB3,DB4 srcNode
    class CFG cfgNode
    class A1,A2,A3 actNode
    class CSV adlsNode
    class SC scNode
    class BRZ brzNode
    class SLV slvNode
    class GLD gldNode
    class SEM,DASH biNode

    style SRC fill:#f8fafc,stroke:#475569,stroke-width:2px,color:#0f172a
    style ADF fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style PIPE fill:#ffffff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    style ADLS fill:#f0f9ff,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    style FAB fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b
    style MED fill:#f0fdf4,stroke:#10b981,stroke-width:1px,color:#064e3b
    style BI fill:#faf5ff,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

---

## ⚙️ 4. How the Pipeline Works (Step-by-Step)

### Step 1: Multi-Engine Telemetry Ingestion (Azure Data Factory → ADLS Gen2)
* **Metadata-Driven Extraction:** An **Azure Data Factory (ADF)** pipeline reads active database connection metadata (`Lookup`), iterates across all registered instances (`ForEach`), and extracts system health metrics (`Copy Data`) from **Oracle**, **MySQL**, **PostgreSQL**, and **SQL Server**.
* **Raw CSV Landing:** Extracted telemetry files are written to **Azure Data Lake Storage (ADLS) Gen2** in partitioned **CSV** folders (`/source_engine/instance_name/YYYY/MM/DD/`) for lightweight ingestion and easy inspection.

---

### Step 2: Zero-Copy Integration via OneLake Shortcuts
* **Why OneLake Shortcuts:** Instead of duplicating raw CSV files from ADLS Gen2 into Microsoft Fabric storage, **OneLake Shortcuts** create a virtual pointer directly to the ADLS Gen2 containers.
* **Key Benefit:** Maintains a **single copy of data**, reduces storage costs, eliminates sync latency, and allows Fabric engines to read ADLS Gen2 files natively as if they resided inside OneLake.

---

### Step 3: Hybrid Medallion Architecture (Fabric Lakehouse + Fabric Data Warehouse)
This project intentionally combines **Fabric Lakehouse** (for flexible engineering transformations) and **Fabric Data Warehouse** (for structured relational BI serving):

| Medallion Layer | Fabric Item Type | Storage Format | Role & Engineering Responsibility |
| :--- | :--- | :--- | :--- |
| **🟫 Bronze Layer** | **Fabric Lakehouse** | Delta Lake | Ingests raw CSV telemetry via OneLake shortcuts and persists it in **Delta format** without transformation for immutable auditing. |
| **🥈 Silver Layer** | **Fabric Lakehouse** | Delta Lake | Applies PySpark transformations to map **Oracle, MySQL, PostgreSQL, and SQL Server** into a **Canonical Data Model**, standardizing units, timestamps, and data quality. |
| **🥇 Gold Layer** | **Fabric Data Warehouse** | Warehouse Tables | Enforces a strict relational **Star Schema** (`Fact` and `Dimension` tables) with pre-aggregated **KPIs** optimized for T-SQL and BI querying. |

---

### Step 4: Canonical Data Model (Cross-Engine Normalization)
In the **Silver Layer**, engine-specific system metrics are standardized into unified canonical attributes so all four database platforms can be analyzed side by side:

| Canonical Metric | Oracle Source | SQL Server Source | MySQL Source | PostgreSQL Source |
| :--- | :--- | :--- | :--- | :--- |
| `cpu_utilization_pct` | `V$SYSMETRIC` (`Host CPU Utilization`) | `sys.dm_os_ring_buffers` | `performance_schema` / OS host | `pg_stat_activity` / host telemetry |
| `buffer_cache_hit_pct` | `V$SYSSTAT` (Physical vs. Logical Reads) | `Buffer cache hit ratio` counter | `Innodb_buffer_pool_reads` ratio | `pg_stat_database` (`blks_hit` ratio) |
| `active_sessions` | `V$SESSION` (`STATUS = 'ACTIVE'`) | `sys.dm_exec_sessions` | `Threads_running` | `pg_stat_activity` (`state = 'active'`) |
| `disk_io_latency_ms` | `V$FILESTAT` (`READTIM` / `WRITETIM`) \vert{} `sys.dm_io_virtual_file_stats` \vert{} `file_summary_by_instance` \vert{} `pg_stat_io` / storage latency \vert{} \vert{} `lock_wait_time_ms` \vert{} `V$SYSTEM_EVENT` (`enq:` waits) | `LCK_M_*` wait stats | `Innodb_row_lock_time` | `pg_locks` / wait events |

---

### Step 5: Power BI Semantic Model & Unified DBA Dashboard
* **Semantic Model:** Built directly on the **Gold Data Warehouse**, defining clean one-to-many relationships between dimensions (`dim_db_instance`, `dim_engine`, `dim_environment`, `dim_date`) and fact tables (`fact_db_health_metrics`, `fact_query_performance`) alongside reusable DAX KPI measures.
* **Unified DBA Dashboard:** Gives DBAs a single operational view to filter by database engine, environment (Prod/UAT), or instance, spot threshold breaches early, and drill down into root-cause resource bottlenecks.

---

## 📈 5. Core Database Health KPIs & Industry-Standard Thresholds

The platform tracks **10 essential database observability KPIs** across infrastructure utilization and query workload health. *(Note: Typical enterprise alert thresholds below represent standard OLTP/mixed-workload baselines and may vary depending on instance sizing and workload tier.)*

| # | KPI Name | What It Measures | Typical Warning Threshold | Typical Critical Threshold | Operational Impact for DBAs |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **CPU Utilization (%)** | Percentage of total vCPU capacity consumed by database processes | `> 75%` sustained (5–10 min) | `> 90%` sustained | Signals query concurrency spikes, missing indexes, or under-provisioned compute |
| **2** | **Memory & Buffer Cache Hit Ratio (%)** | RAM pressure and percentage of data reads served from memory vs. disk | Memory `> 80%` or Cache Hit `< 95%` | Memory `> 92%` or Cache Hit `< 90%` | Low cache hit ratios force expensive physical disk reads and degrade query latency |
| **3** | **Disk I/O Latency (ms)** | Average read/write response time from underlying storage volumes | `> 10 ms` average latency | `> 20 ms` average latency | Identifies storage bottlenecks, heavy tempdb/sort spills, or unindexed full-table scans |
| **4** | **Active Connections (% of Max)** | Current active client sessions relative to `max_connections` limit | `> 75%` of max limit | `> 90%` of max limit | Prevents connection pool exhaustion and application outage errors |
| **5** | **Query Latency (P95 / P99)** | 95th and 99th percentile query execution times vs. historical baseline | `> 2x` rolling 7-day P95 baseline | `> 3x` P95 baseline or P99 SLA breach | Captures tail-latency degradation hidden by simple average response times |
| **6** | **Transaction Throughput (TPS)** | Committed transactions and queries executed per second | `±30%` deviation from normal baseline | `> 50%` sudden drop or saturation | Detects application traffic surges or sudden database stalls/hangs |
| **7** | **Slow Query Count** | Count of queries exceeding defined execution duration SLAs (e.g., `> 2s`) | `> 10` slow queries/min | `> 50` slow queries/min | Pinpoints poorly tuned SQL statements consuming disproportionate resources |
| **8** | **Query Error / Failure Rate (%)** | Percentage of failed, aborted, or timed-out SQL executions | `> 1%` of total executions | `> 5%` of total executions | Surfaces syntax regressions, permission failures, deadlocks, or timeout cascades |
| **9** | **Lock Wait Time & Deadlocks** | Time sessions spend blocked on row/table locks and deadlock frequency | Avg lock wait `> 500 ms` or `> 2` deadlocks/hr | Lock wait `> 2,000 ms` or blocking `> 30s` | Highlights transaction contention and long-running uncommitted transactions |
| **10** | **Replication Lag (Seconds)** | Synchronization delay between primary database and read replicas / DR | `> 15 seconds` behind primary | `> 60 seconds` behind primary | Protects high-availability failover readiness (RPO) and prevents stale read queries |

---

## 👤 Author

**Venkatesh C M**  
*Data Engineer | Microsoft Fabric • Azure Data Factory • Azure Databricks • PySpark • SQL • Power BI*  
📍 Bengaluru, Karnataka, India  
🔗 [LinkedIn](https://www.linkedin.com/in/venkatesh-c-m-348314290) | 💻 [GitHub](https://github.com/VENKY-365) | 📧 `venkateshcm108@gmail.com`
