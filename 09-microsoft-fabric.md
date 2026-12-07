---
layout: default
title: "09 — Microsoft Fabric"
nav_order: 10
description: "Deep dive into Microsoft Fabric for AZ-305 — OneLake, capacities and F SKUs, workloads, shortcuts, mirroring (the Synapse Link successor), networking and governance, Fabric vs Synapse vs Databricks, and common exam scenarios."
permalink: /09-microsoft-fabric/
mermaid: true
---

# 🧵 Microsoft Fabric
{: .no_toc }

**SaaS analytics platform — one lake, one capacity, every analytics workload**
{: .fs-5 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Why Fabric Is in an AZ-305 Deep Dive

The AZ-305 study guide (skills measured as of April 17, 2026) doesn't name Fabric. But its **"Design data integration"** objectives — *recommend a solution for data integration* and *recommend a solution for data analysis* — now meet Fabric everywhere in Microsoft's guidance:

- **ADF docs** call Data Factory in Fabric *"the next generation of Azure Data Factory"* and document an upgrade path.
- **Synapse Link for Cosmos DB** is no longer supported for new projects. Microsoft recommends **Cosmos DB mirroring in Fabric** instead.
- **IoT Central** stopped accepting new applications on September 23, 2026. Microsoft's recommended replacement includes **IoT Hub + DPS + Fabric**.

> ⚠️ **Exam Caveat — Fabric as a distractor or as the answer:** Expect Fabric mostly in **new-design** scenarios ("unified SaaS analytics", "single copy of data for warehouse + BI + data science", "zero-ETL replication of an operational database"). For questions about **existing** Synapse / Databricks estates, PaaS-level network control, or SSIS lift-and-shift, the Azure PaaS services covered in pages 02–05 remain the expected answers.

---

## Product Overview

Microsoft Fabric is a **software-as-a-service (SaaS)** analytics platform. All workloads share one storage layer (**OneLake**) and one pool of compute (**capacity**), inside a single Microsoft Entra tenant.

```mermaid
flowchart TD
    subgraph Sources["Sources"]
        OPDB["Operational DBs\n(Azure SQL, SQL MI, Cosmos DB,\nSQL Server, Snowflake…)"]
        EXT["External storage\n(ADLS Gen2, Blob, S3, GCS, Dataverse)"]
        STR["Streams\n(Event Hubs, IoT Hub, Kafka)"]
    end
    subgraph Fabric["Microsoft Fabric (one capacity)"]
        DF["Data Factory\n(pipelines, Dataflow Gen2, copy job)"]
        DE["Data Engineering\n(Lakehouse, Spark notebooks)"]
        DW["Data Warehouse\n(T-SQL, full DML)"]
        RTI["Real-Time Intelligence\n(Eventstream, Eventhouse/KQL, Activator)"]
        DS["Data Science\n(ML models, experiments)"]
        DB["Databases\n(SQL database in Fabric)"]
        PBI["Power BI\n(Direct Lake)"]
        OL[("OneLake\n(Delta Parquet, one per tenant)")]
    end
    OPDB -->|Mirroring| OL
    EXT -->|Shortcuts| OL
    STR --> RTI
    DF & DE & DW & RTI & DS & DB --> OL
    OL --> PBI
```

---

## Core Concepts

| Concept | Detail |
|---------|--------|
| **Tenant** | One Fabric instance per Microsoft Entra tenant |
| **Capacity** | Dedicated pool of compute measured in **Capacity Units (CUs)**; every workload (Spark, SQL, pipelines, Power BI) draws from it |
| **F SKUs** | Purchased through **Azure**: from **F2** upwards (F2, F4 … F64 … F2048 and larger). Billed **per second** (1-minute minimum), no commitment, optional **reserved capacity**. **Pause/resume** and on-demand resizing are supported |
| **Workspace** | Container for items (lakehouses, warehouses, notebooks, pipelines…) assigned to a capacity |
| **Domain** | Groups workspaces by business area for delegated governance |
| **OneLake** | Single, tenant-wide data lake (ADLS Gen2-compatible APIs); **Delta Lake** is the default table format for every engine |
| **Direct Lake** | Power BI semantic models read Delta tables in OneLake directly — import-like performance without import refreshes |

> ⚠️ **Exam Caveat — F64 threshold:** Users with a free Fabric license can **view Power BI content** only on **F64 or larger** capacities. Below F64, every viewer needs a Pro or PPU license.

---

## Workloads

| Workload | Main items | Comparable Azure PaaS service |
|----------|-----------|-------------------------------|
| **Data Factory** | Pipelines, Dataflow Gen2 (Power Query), copy job, mirroring | Azure Data Factory / Synapse Pipelines |
| **Data Engineering** | Lakehouse, Spark notebooks, Spark job definitions | Synapse Spark pools / Databricks |
| **Data Warehouse** | Warehouse (full T-SQL DML), SQL analytics endpoint (read-only, auto-created for lakehouses and mirrored DBs) | Synapse dedicated / serverless SQL pools |
| **Real-Time Intelligence** | Eventstream, Eventhouse (KQL databases), Activator, Real-Time dashboards | Event Hubs + Stream Analytics + Azure Data Explorer |
| **Data Science** | ML models and experiments (MLflow), notebooks | Azure Machine Learning / Databricks ML |
| **Databases** | SQL database in Fabric (operational, auto-mirrored to OneLake) | Azure SQL Database |
| **Power BI** | Semantic models, reports, dashboards | Power BI Premium |

---

## Getting Data into OneLake

### Shortcuts — virtualize, don't copy

A **shortcut** is a pointer to data stored elsewhere. Engines read it as if it were local, and no data is copied.

| Shortcut target | Notes |
|-----------------|-------|
| **Internal OneLake** | Lakehouses, warehouses, KQL databases, mirrored databases, SQL databases, semantic models — across workspaces |
| **ADLS Gen2 / Azure Blob** | Read and write (ADLS Gen2) |
| **Amazon S3 / S3-compatible / Google Cloud Storage** | Read-only; reachable behind firewalls through the **on-premises data gateway** |
| **Dataverse, OneDrive/SharePoint, Iceberg tables** | Zero-copy access |

> ⚠️ **Exam Caveat:** Shortcuts are **not a DR or failover mechanism**. They break if the target moves, and cross-region access adds latency and egress cost.

### Mirroring — zero-ETL replication

**Database mirroring** continuously replicates an operational database into OneLake as analytics-ready **Delta tables** and auto-creates a read-only **SQL analytics endpoint**.

| Property | Detail |
|----------|--------|
| **Sources** | Azure SQL Database, **Azure SQL Managed Instance** (all vCore tiers), **SQL Server 2016+**, **Azure Cosmos DB**, Snowflake, PostgreSQL, Oracle, Google BigQuery, and others (plus *open mirroring* for partners) |
| **Metadata mirroring** | Syncs an external catalog (e.g., **Azure Databricks Unity Catalog**) and reads the data in place through shortcuts |
| **Cost** | Fabric compute used for **replication is free**; mirrored storage is free up to a limit tied to capacity size; querying consumes capacity CUs |
| **Private sources** | Use a **VNet data gateway** or **on-premises data gateway** (e.g., SQL MI behind a private endpoint) |
| **Cosmos DB prerequisite** | **Continuous backup** must be enabled on the account |

> ⚠️ **Exam Caveat — Mirroring vs Synapse Link:** Both give near-real-time analytics on operational data **without loading the source** (no RU consumption on Cosmos DB). For a **new design**, choose **Fabric mirroring**. Synapse Link for Cosmos DB is no longer supported for new projects, and Microsoft recommends mirroring over Synapse Link for SQL too.

### Data movement

When virtualization or mirroring doesn't fit, use **pipelines** (orchestration), **Dataflow Gen2** (low-code Power Query transforms), **copy job** (simple bulk/incremental copy) or **Eventstream** (streaming ingestion). On-premises sources connect through the **on-premises data gateway**, Fabric's counterpart to ADF's self-hosted IR.

---

## Security & Governance

| Feature | Detail |
|---------|--------|
| **Microsoft Entra ID** | All authentication; tenant = Entra tenant |
| **Workspace roles** | Admin, Member, Contributor, Viewer |
| **Item & data permissions** | Item sharing, OneLake data access roles, SQL granular permissions (object, row-level and column-level security, dynamic data masking) in warehouses |
| **Microsoft Purview** | Data catalog, lineage, sensitivity labels, DLP across Fabric items |
| **Network** | Tenant/workspace-level **Private Link**, **managed private endpoints** (outbound to private Azure sources), **trusted workspace access** to firewall-protected ADLS Gen2 |
| **Encryption** | Encrypted at rest by default; **customer-managed keys for workspaces** on F SKUs |

---

## Fabric vs Synapse vs Databricks
{: #fabric-vs-synapse-vs-databricks }

| Decision Factor | Microsoft Fabric | Azure Synapse Analytics | Azure Databricks |
|-----------------|------------------|-------------------------|------------------|
| **Service model** | SaaS | PaaS | PaaS (first-party) |
| **Storage** | OneLake (built-in, Delta) | Your ADLS Gen2 + dedicated pool storage | Your ADLS Gen2 (Delta) governed by Unity Catalog |
| **Billing** | Capacity (F SKU CUs) + OneLake storage | Per DWU-hour / per TB scanned / Spark vCore-hours | Per DBU (classic or serverless) |
| **Infra management** | None — no clusters or pools to size beyond the capacity | Pools to size, pause and scale | Clusters or serverless compute |
| **BI integration** | Native Power BI with **Direct Lake** | Power BI via SQL endpoints | Power BI via SQL warehouses / connectors |
| **Operational DB replication** | **Mirroring** (zero-ETL) | Synapse Link (Cosmos DB: not for new projects) | Ingestion / CDC pipelines (e.g., Auto Loader, Structured Streaming) |
| **Advanced data engineering / ML** | Good | Basic | **Best** (MLflow, Unity Catalog, Lakeflow) |
| **SSIS lift-and-shift** | Preview only (*Invoke SSIS Package* activity — no on-premises or private-endpoint sources) | Limited | ❌ → use **ADF Azure-SSIS IR** |
| **Microsoft direction** | **Recommended for new analytics projects** | Supported; new projects steered to Fabric | Strategic first-party Spark platform |

> ⚠️ **Exam Caveat — Choosing among the three:**
> - **"One SaaS platform for ingestion, lakehouse, warehouse, real-time analytics and BI, minimal infrastructure management"** → **Fabric**
> - **"Spark-heavy data engineering / ML with fine-grained cross-workspace governance"** → **Databricks + Unity Catalog** (and you can still surface the data in Fabric through mirrored Unity Catalog metadata)
> - **"Existing dedicated SQL pool warehouse; pause compute nightly"** → **Synapse dedicated SQL pool**

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Near-real-time analytics on Cosmos DB without consuming RUs (new design) | **Fabric mirroring for Cosmos DB** |
| Replicate Azure SQL Database / SQL MI into a lake for analytics with zero ETL | **Fabric mirroring** |
| Use data already in ADLS Gen2 / S3 without copying it | **OneLake shortcuts** |
| Single platform for lakehouse, warehouse, real-time and Power BI on one bill | **Microsoft Fabric** (F SKU capacity) |
| Power BI reports over lake data with no import refresh | **Direct Lake** semantic models |
| Free-license users must view Power BI content | Capacity **F64 or larger** |
| Stop paying for analytics compute outside business hours | **Pause** the F SKU capacity |
| Connect Fabric to an on-premises SQL Server | **On-premises data gateway** |
| Mirror a SQL MI that has no public endpoint | **VNet data gateway** (or on-premises gateway) + private endpoint |
| Real-time telemetry analytics with KQL and alerting in Fabric | **Eventstream → Eventhouse → Activator** |
| Lift-and-shift SSIS packages (production, on-premises sources) | **ADF + Azure-SSIS IR** — Fabric's *Invoke SSIS Package* activity is still in preview |

---

[← 08 — Exam Caveats & Cheatsheet](/az-305-data-analytics/08-exam-caveats-cheatsheet/) | [Back to Home →](/az-305-data-analytics/)
