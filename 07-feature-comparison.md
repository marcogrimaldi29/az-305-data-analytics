---
layout: default
title: "07 — Feature Comparison"
nav_order: 8
description: "The ultimate side-by-side feature comparison of Azure SQL, Data Factory, Stream Analytics, Synapse Analytics, Databricks, IoT Hub, and Microsoft Fabric — to ace those tricky AZ-305 scenario questions."
permalink: /07-feature-comparison/
mermaid: true
---

# 📊 Feature Comparison — All Services
{: .no_toc }

**The definitive side-by-side reference for AZ-305 data & analytics scenario questions**
{: .fs-5 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## The Big Picture — Architecture Layers

```mermaid
flowchart TD
    subgraph Ingest["Ingest Layer"]
        IOT["📡 IoT Hub\n(device telemetry)"]
        EH["Event Hubs\n(high-throughput streams)"]
        ADF_IN["🔀 ADF Copy\n(batch ingestion)"]
    end
    subgraph Process["Process Layer"]
        ASA["🔊 Stream Analytics\n(real-time SQL)"]
        ADB["🧱 Databricks\n(Spark, ML, streaming)"]
        ADF_P["🔀 ADF Data Flows\n(batch ETL)"]
    end
    subgraph Store["Store Layer"]
        ADLS["ADLS Gen2\n(data lake)"]
        SQL["🛢️ Azure SQL\n(relational)"]
        SYN["🏭 Synapse Dedicated\n(data warehouse)"]
        COSMOS["Cosmos DB\n(NoSQL)"]
    end
    subgraph Serve["Serve Layer"]
        SRVPOOL["🏭 Synapse Serverless\n(ad-hoc lake queries)"]
        PBI["Power BI\n(dashboards)"]
    end
    Ingest --> Process --> Store --> Serve
```

---

## SQL Deployment Options
{: #sql-deployment-options }

Use this table when a scenario involves a **relational database** requirement:

| Decision Factor | SQL Database | SQL Managed Instance | SQL Server on VM |
|----------------|-------------|---------------------|-----------------|
| Minimal management overhead | ✅ Best | ✅ Good | ❌ (you manage OS) |
| Near-100% SQL Server compatibility | ❌ (~94%) | ✅ | ✅ (100%) |
| SQL Server Agent required | ❌ | ✅ | ✅ |
| Cross-database queries (multi-DB) | ❌ | ✅ | ✅ |
| Full BI stack (SSRS, SSAS, SSIS) | ❌ | ❌ (hosts SSISDB for Azure-SSIS IR only) | ✅ |
| VNet-isolated by default | ❌ (opt-in) | ✅ (mandatory) | ✅ |
| Serverless / auto-pause | ✅ | ❌ | ❌ |
| DB size > 4 TB (managed) | ✅ (Hyperscale, up to 128 TB) | ✅ (GP up to 16 TB, Next-gen GP up to 32 TB, BC up to 16 TB on premium-series) | ✅ |
| Auto-tuning / auto-indexing | ✅ | Limited | ❌ |
| Provisioning speed | **Minutes** | **~30 min** (95% of new instances; up to ~4 h zone-redundant) | Minutes |
| Transparent failover (failover groups) | ✅ | ✅ | Manual (Always On AG) |
| Zone redundancy | ✅ (GP, BC/Premium, Hyperscale) | ✅ | ✅ (VMs across AZs) |
| Backup retention > 35 days | ✅ (LTR, up to 10 yr) | ✅ (LTR) | Manual |

---

## ETL & Data Integration
{: #etl--data-integration }

| Decision Factor | Azure Data Factory | Synapse Pipelines | Databricks |
|----------------|-------------------|-------------------|-----------|
| Best for | Enterprise-wide ETL, multi-platform | ETL within Synapse workspace | Complex transformations, ML, streaming ETL |
| Code-free option | ✅ (Mapping Data Flows) | ✅ (same) | ❌ (notebook-based) |
| SSIS lift-and-shift | ✅ (Azure-SSIS IR) | ❌ | ❌ |
| On-premises source | ✅ (Self-hosted IR) | ✅ (Self-hosted IR) | ✅ (VNet Injection) |
| Spark transformations | ✅ (via Databricks linked service or Data Flows) | ✅ (Notebook Activity) | ✅ Native |
| ML model training | ❌ | ❌ | ✅ (MLflow) |
| Delta Lake native | ❌ (can read/write) | ✅ (Spark pool) | ✅ Native |
| Streaming ETL | ❌ (batch) | ❌ (batch) | ✅ (Structured Streaming) |
| Data governance | Limited | Microsoft Purview | Unity Catalog |
| Serverless billing | ✅ (per activity run) | ✅ | ✅ Serverless compute (or job clusters that auto-terminate) |

---

## Real-Time Streaming
{: #real-time-streaming }

| Decision Factor | Stream Analytics | Databricks Streaming | Event Hubs (raw) |
|----------------|-----------------|---------------------|------------------|
| Query language | **SQL-like** (familiar) | PySpark / Scala | None (just ingestion) |
| Setup complexity | Low | Medium–High | Very low |
| Windowing support | ✅ (Tumbling, Hopping, Sliding, Session) | ✅ (Spark window functions) | ❌ |
| ML model scoring | Limited | ✅ (native MLflow models) | ❌ |
| Output to Power BI real-time | ✅ Direct output | ❌ | ❌ |
| Exactly-once processing | ✅ | ✅ (with checkpoints) | ❌ (at-least-once) |
| Geo-spatial queries | ✅ Native | ✅ (libraries) | ❌ |
| Scale unit | Streaming Units (**SU V2**, max 66 per job) | Cluster nodes / serverless | Throughput / Processing Units |
| Best for | SQL-savvy teams, IoT telemetry aggregation | ML-infused streaming, complex transformations | Pure ingestion buffer |

---

## Analytics Platform Selection

| Decision Factor | Synapse Dedicated SQL | Synapse Serverless SQL | Databricks | Microsoft Fabric |
|----------------|----------------------|----------------------|-----------|------------------|
| **Primary use** | BI/reporting on structured DW | Ad-hoc lake exploration | Data engineering, ML, streaming | End-to-end SaaS analytics (lakehouse, warehouse, real-time, Power BI) |
| **Billing** | Per DWU-hour (even when idle unless paused) | Per TB scanned | Per DBU-hour | Per capacity (F SKU, CU-seconds) + OneLake storage |
| **Best cost profile** | Regular, predictable query loads | Infrequent or exploratory queries | Batch jobs (job clusters / serverless) | Many workloads sharing one capacity |
| **Pause/resume** | ✅ | N/A (always on, no infra) | Auto-terminate clusters | ✅ (F SKU capacity) |
| **Concurrent queries** | High (MPP architecture) | Moderate | High (Spark parallelism) | High (scales with capacity) |
| **Unstructured / semi-structured data** | ❌ | ✅ (Parquet, JSON, CSV) | ✅ Native | ✅ (Lakehouse files) |
| **ML / AI workloads** | ❌ | ❌ | ✅ | ✅ (Data Science) |
| **Delta Lake ACID** | Limited | ✅ (read Delta) | ✅ Native (read + write) | ✅ Native — Delta is the default format in OneLake |
| **Writes data** | ✅ (is the warehouse) | Only exports via **CETAS** (no DML) | ✅ (`synapsesql` connector to Dedicated pool) | ✅ (Warehouse T-SQL DML, Spark) |
| **Strategic direction** | Supported; Microsoft steers new projects to Fabric | Supported; Microsoft steers new projects to Fabric | Active first-party service | **Microsoft's recommended platform for new analytics** |

---

## IoT Ingestion
{: #iot-ingestion }

| Decision Factor | IoT Hub (Standard) | IoT Hub (Basic) | IoT Central | Event Hubs |
|----------------|-------------------|----------------|-------------|------------|
| Device-to-Cloud messages | ✅ | ✅ | ✅ | ✅ (generic) |
| Cloud-to-Device commands | ✅ | ❌ | ✅ | ❌ |
| Device Twin / state | ✅ | ❌ | ✅ | ❌ |
| Direct Methods | ✅ | ❌ | ✅ | ❌ |
| Device management UI | ❌ (build it) | ❌ | ✅ Built-in | ❌ |
| Zero-touch provisioning (DPS) | ✅ | ✅ | ✅ | ❌ |
| Custom routing rules | ✅ | ✅ | Limited | ❌ |
| File upload | ✅ | ✅ | ✅ | ❌ |
| IoT Edge | ✅ | ❌ | ✅ | ❌ |
| Status | GA | GA | **Retiring** — no new apps since Sep 23, 2026; existing apps until Sep 20, 2029 | GA |
| Best for | Custom enterprise IoT | Telemetry-only, lowest cost | Existing SaaS IoT apps only | Non-IoT event streams |
| MQTT protocol | ✅ | ✅ | ✅ | ❌ (AMQP/Kafka) |

---

## SLA Summary

| Service / Tier | SLA |
|---------------|-----|
| SQL Database (base; zone-redundant BC/Premium higher; Hyperscale depends on HA replicas) | **99.99%** |
| SQL Managed Instance | **99.99%** |
| SQL Server on VM (single) | **99.9%** |
| SQL Server on VM (AZ, Always On AG) | **99.99%** |
| Azure Data Factory | **99.9%** (API requests; activity runs start within 4 min) |
| Azure Stream Analytics | **99.9%** |
| Synapse Analytics (all pools) | **99.9%** |
| Azure Databricks | **99.95%** |
| Azure IoT Hub (Standard + Basic) | **99.9%** |
| Azure IoT Central | **99.9%** |

> ⚠️ **Exam Caveat:** Azure SQL Database and SQL Managed Instance reach **99.99%** — the highest in this group (zone-redundant SQL Database Business Critical/Premium is higher still). Data Factory, Stream Analytics, Synapse and IoT Hub are at **99.9%**. Databricks sits at **99.95%**. SLAs change; verify against the [SLA for Online Services](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services).

---

## Security Feature Matrix

| Feature | Azure SQL | ADF | Stream Analytics | Synapse | Databricks | IoT Hub |
|---------|-----------|-----|-----------------|---------|------------|---------|
| **Managed Identity** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Private Endpoint** | ✅ | ✅ (managed VNet) | ✅ | ✅ | ✅ (Premium) | ✅ |
| **CMK encryption** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Entra ID auth** | ✅ | ✅ | ✅ | ✅ | ✅ (SCIM) | ✅ |
| **Row-level security** | ✅ (SQL + Synapse) | ❌ | ❌ | ✅ | ✅ (Unity Catalog) | ❌ |
| **Column-level security** | ✅ | ❌ | ❌ | ✅ | ✅ (Unity Catalog) | ❌ |
| **Dynamic Data Masking** | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| **VNet injection** | ✅ (MI native) | ✅ | ✅ (VNet integration, selected regions) | ✅ (managed VNet) | ✅ | ❌ |

---

## Pricing Model Summary

| Service | Billing Unit | Cost Optimisation |
|---------|-------------|-------------------|
| Azure SQL Database | vCore-hour or DTU-hour | Serverless auto-pause; Azure Hybrid Benefit |
| Azure SQL MI | vCore-hour | Azure Hybrid Benefit; General Purpose vs Business Critical |
| Azure Data Factory | Per activity run / DIU-hour | Stop Azure-SSIS IR when idle |
| Stream Analytics | Per Streaming Unit (SU V2)-hour | Scale SUs down during low-throughput periods |
| Synapse Dedicated | Per DWU-hour | Pause when not in use |
| Synapse Serverless | Per TB scanned | Use Parquet (columnar) to reduce scan volume |
| Databricks | Per DBU-hour | Job clusters or serverless over all-purpose; instance pools |
| Microsoft Fabric | Per capacity CU (F SKU) + OneLake storage | Pause capacity; right-size SKU; reserved capacity; mirroring compute is free |
| IoT Hub | Per message + unit-hour | Use Basic tier if C2D not needed |

---

[← 06 — Azure IoT Hub](/az-305-data-analytics/06-azure-iot/) | [08 — Exam Caveats & Cheatsheet →](/az-305-data-analytics/08-exam-caveats-cheatsheet/)