---
layout: default
title: "04 — Azure Synapse Analytics"
nav_order: 5
description: "Deep dive into Azure Synapse Analytics — dedicated and serverless SQL pools, Apache Spark pools, Synapse Pipelines vs ADF, Synapse Link and Fabric mirroring, security, monitoring, SLA, and common exam scenarios."
permalink: /04-azure-synapse-analytics/
mermaid: true
---

# 🏭 Azure Synapse Analytics
{: .no_toc }

**Unified analytics platform combining data warehousing, big-data, and data integration**
{: .fs-5 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Synapse Analytics is a **unified analytics platform** that brings together enterprise data warehousing, big-data processing, data integration (pipelines), and exploratory analytics into a single workspace — Synapse Studio.

It is Azure's **evolution of Azure SQL Data Warehouse (SQL DW)**, significantly extended with Apache Spark, serverless query, integrated pipelines, and direct links to operational databases.

> 💡 **Synapse vs Microsoft Fabric:** Synapse remains generally available and supported, but Microsoft now directs **new** analytics projects to **Microsoft Fabric** (OneLake, Fabric Data Warehouse, Fabric Spark, mirroring). Several Synapse features already point to Fabric replacements. For example, Synapse Link for Cosmos DB is no longer supported for new projects. See [09 — Microsoft Fabric](/az-305-data-analytics/09-microsoft-fabric/).

```mermaid
flowchart TD
    subgraph Studio["Synapse Studio (unified UI)"]
        direction LR
        PIPE["Synapse Pipelines\n(ETL / ADF-compatible)"]
        DED["Dedicated SQL Pool\n(MPP data warehouse)"]
        SRV["Serverless SQL Pool\n(query data lake on-demand)"]
        SPK["Apache Spark Pool\n(big-data + ML)"]
        LINK["Synapse Link\n(HTAP — live OLTP queries)"]
    end
    subgraph Storage["Data Layer"]
        ADLS2["ADLS Gen2\n(primary data lake)"]
        COSMOS["Cosmos DB\n(via Synapse Link)"]
        SQLDB["Azure SQL DB / SQL Server 2022\n(via Synapse Link)"]
    end
    Studio --> Storage
    EXT["External Tools\n(Power BI, Azure ML, Purview)"] --> Studio
```

---

## SQL Pools
{: #sql-pools }

### Dedicated SQL Pool (formerly SQL DW)

A **massively parallel processing (MPP) relational data warehouse** built for large-scale analytical queries over structured data.

| Property | Detail |
|----------|--------|
| Architecture | MPP — 1 control node + N compute nodes |
| Scale unit | **Data Warehouse Units (DWUs)** — DW100c to DW30000c |
| Storage | Columnar, compressed; separate from compute |
| Pause/resume | ✅ Compute can be paused (you pay for storage only) |
| Best for | Scheduled analytics, large structured datasets, complex SQL queries |
| Distribution | Hash, round-robin, or replicated per table |
| Max table size | Unlimited for columnstore tables |

> ⚠️ **Exam Caveat — Pause to Save Cost:** Dedicated SQL Pool compute can be **paused when not in use** — you continue paying only for storage. This is a key cost optimisation the exam tests. However, pausing means a **warm-up delay** when resuming — unsuitable for always-on BI tools.

> ⚠️ **Exam Caveat — Distribution Strategy:**
> - **Hash distribution** on a column: best for large fact tables — reduces data movement during joins
> - **Round-robin**: uniform distribution, best for staging tables
> - **Replicated**: small dimension tables copied to every compute node — eliminates shuffle for joins

### Serverless SQL Pool

An **on-demand query engine** that lets you query files in ADLS Gen2 (Parquet, CSV, JSON, Delta Lake, ORC) using standard T-SQL — with **no infrastructure to provision**.

| Property | Detail |
|----------|--------|
| Architecture | Pay-per-query (billed per TB of data processed) |
| No provisioning | ✅ Always on, no scale unit to configure |
| Best for | Ad-hoc exploration, data lake queries, building views over files |
| Supported formats | Parquet, CSV, JSON, Delta Lake, ORC |
| External tables | Can create external tables over ADLS files for BI tool connectivity |
| Max query duration | **30 minutes** (fixed limit) |
| Writing data | No tables or DML, but **CETAS** (`CREATE EXTERNAL TABLE AS SELECT`) can write query results to storage |

> ⚠️ **Exam Caveat — Dedicated vs Serverless SQL Pool:**
> - **Dedicated** = provisioned, billed by DWU-hour, best for **regular scheduled workloads with predictable query patterns**
> - **Serverless** = on-demand, billed per TB scanned, best for **ad-hoc, infrequent, or exploratory queries on the data lake**
> - Serverless has **no local storage, tables, or DML**. It queries external files, and can only **export** results to the lake via **CETAS**. It is not a data-ingestion engine.

---

## Apache Spark Pool

A **fully managed Spark cluster** within Synapse for big-data processing, data engineering, machine learning, and streaming.

| Property | Detail |
|----------|--------|
| Cluster management | ✅ Fully managed; auto-start and auto-stop |
| Languages | PySpark, Scala, SparkR, Spark SQL (**.NET for Apache Spark** is not supported on Spark 3.3+ runtimes) |
| Auto-scale | ✅ Scales nodes up/down based on workload |
| Auto-pause | ✅ Cluster pauses after configurable idle period |
| Delta Lake | ✅ Native support |
| Integration | Can write results to Dedicated SQL Pool via `spark.write.synapsesql()` |
| Node sizes | Small → XX-Large (memory-optimised options available) |

> ⚠️ **Exam Caveat — Spark Pool vs Dedicated SQL Pool:** Spark is better for **schema-on-read, unstructured/semi-structured data, ML, and complex transformations**. Dedicated SQL Pool is better for **structured, high-concurrency BI queries with strict SLAs**. Both can coexist in the same Synapse workspace.

---

## Synapse Pipelines

Functionally identical to **Azure Data Factory** (shared codebase). Synapse Pipelines are the native integration layer for orchestrating data movement and transformation within a Synapse workspace.

| Activity | Notes |
|----------|-------|
| Copy Activity | Moves data between sources and sinks |
| Data Flow | Visual Spark-based transformations (same as ADF Mapping Data Flows) |
| Notebook Activity | Triggers a Spark notebook |
| SQL Pool Activity | Runs a stored procedure or SQL script on Dedicated SQL Pool |

### Integration Runtime in Synapse Pipelines

Synapse Pipelines support the same **Azure IR** and **Self-hosted IR** types as ADF, with restrictions that are frequently tested:

| IR Type | Supported in Synapse Pipelines? | Notes |
|---------|--------------------------------|-------|
| **Azure IR** | ✅ Yes | Cloud-to-cloud movement and Data Flows; default IR |
| **Self-hosted IR** | ✅ Yes (limited) | On-premises / private network access; **cannot be shared** |
| **Azure-SSIS IR** | ⚠️ Limited | Learn pages disagree (the IR concepts page says not supported; the SSIS IR pages say supported with limitations). ADF is the fully featured home |

**Documented differences vs ADF** ([source](https://learn.microsoft.com/azure/synapse-analytics/data-integration/concepts-data-factory-differences)):

| Capability | Azure Data Factory | Synapse Pipelines |
|------------|-------------------|-------------------|
| Integration runtime sharing (across factories) | ✅ Supported | ❌ Not supported |
| Cross-region IR for Data Flows | ✅ Supported | ❌ Not supported |
| Power Query activity | ✅ Supported | ❌ Not supported |
| Global parameters | ✅ Supported | ❌ Not supported |
| ARM-template deployment of pipelines | ✅ Supported | ❌ Not supported |
| Monitoring of Spark jobs for Data Flows | ❌ Not supported | ✅ Supported |

> ⚠️ **Exam Caveat — Synapse Pipelines Limitations:** Although Synapse Pipelines and ADF share the same engine, the exam exploits the gaps:
> - **SSIS packages:** Pick **ADF + Azure-SSIS IR**. It is the documented, fully featured lift-and-shift path.
> - **No shared self-hosted IR:** In ADF, a single self-hosted IR node can be shared (linked) across multiple data factories, which reduces infrastructure costs. Synapse workspaces cannot share a self-hosted IR — each workspace must install and manage its own.
> - **No cross-region Data Flow IR:** ADF can execute Mapping Data Flows on an Azure IR in a different region. Synapse Pipelines cannot, which matters for data residency and latency scenarios.
> - **ADF-only authoring features:** Power Query activity, global parameters, and ARM-template deployment.

---

## Synapse Link

Synapse Link creates a **near-real-time analytical replica** of operational databases in Synapse — enabling HTAP (Hybrid Transactional/Analytical Processing) without impacting the source database's performance.

| Source | Status | Microsoft's current recommendation |
|--------|--------|------------------------------------|
| **Azure Cosmos DB** | **No longer supported for new projects** (deprecation announced March 2026; retirement planned March 2029) | **Azure Cosmos DB mirroring in Microsoft Fabric** (GA) |
| **Azure SQL Database** | Supported | Use **Fabric mirroring** instead of Synapse Link |
| **SQL Server 2022** | Supported | Use **Fabric mirroring** (SQL Server 2016+) instead of Synapse Link |

> ⚠️ **Exam Caveat — Analytics on operational data without impacting OLTP:** The design goal is unchanged: analytics on a **columnar replica** that does **not consume Cosmos DB RUs** or source compute. Older questions expect **Synapse Link for Cosmos DB** (analytical store). For **new designs**, Microsoft recommends **Fabric mirroring**, which replicates Cosmos DB, Azure SQL Database, SQL MI or SQL Server into **OneLake** as Delta tables. Fabric compute used for the replication itself is free. If both appear as options in a new-design scenario, prefer Fabric mirroring.

---

## Security

| Feature | Detail |
|---------|--------|
| **Workspace Managed Identity** | Used by Synapse to access ADLS Gen2 and other services |
| **Synapse RBAC** | Workspace-level roles: Synapse Administrator, SQL Administrator, Apache Spark Administrator, Synapse Contributor |
| **Column-level security** | Available on Dedicated SQL Pool |
| **Row-level security** | Available on Dedicated SQL Pool |
| **Dynamic Data Masking** | Available on Dedicated SQL Pool |
| **Private Endpoints** | Managed VNet + managed private endpoints for network isolation |
| **Entra ID auth** | ✅ For both Dedicated and Serverless SQL Pool |
| **CMK encryption** | ✅ Workspace encryption with customer-managed key |
| **Purview integration** | Data lineage and cataloguing via Microsoft Purview |

---

## Monitoring

| Tool | Purpose |
|------|---------|
| **Synapse Studio Monitor hub** | Pipeline runs, Spark job history, SQL requests, trigger runs |
| **Azure Monitor** | Metrics, diagnostic logs, alerts for Synapse workspace |
| **Log Analytics** | Query Synapse diagnostic logs for deep troubleshooting |
| **Dynamic Management Views (DMVs)** | T-SQL-based query monitoring for Dedicated SQL Pool |

---

## SLA

| Component | SLA |
|-----------|-----|
| Dedicated SQL Pool | **99.9%** |
| Serverless SQL Pool | **99.9%** |
| Apache Spark Pool | **99.9%** |
| Synapse Pipelines | **99.9%** |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Scheduled nightly ETL + data warehouse for BI | **Dedicated SQL Pool** + Synapse Pipelines |
| Ad-hoc queries on Parquet files in a data lake | **Serverless SQL Pool** (pay-per-TB) |
| Machine learning feature engineering on raw data | **Apache Spark Pool** |
| Reduce cost — warehouse only used 8h/day | **Pause Dedicated SQL Pool** outside business hours |
| Analytics on Cosmos DB without using RUs | **Fabric mirroring for Cosmos DB** (new designs); Synapse Link for Cosmos DB in existing deployments |
| Query data lake with Power BI, no provisioning | **Serverless SQL Pool** + external tables |
| Complex ETL with Spark transformations in Synapse | **Synapse Pipelines + Notebook Activity** |
| Row-level security on warehouse data | **Dedicated SQL Pool** row-level security |
| Unified platform for DW + Spark + pipelines | **Azure Synapse Analytics workspace** |
| Hash vs round-robin distribution on fact table | **Hash distribution** on the join key |
| Migrate on-premises SSIS packages — use Synapse or ADF? | **ADF** — the fully featured Azure-SSIS IR home |
| Ingest data from on-premises SQL Server into Synapse, IR shared across teams | **ADF** with shared self-hosted IR — Synapse Pipelines cannot share a self-hosted IR |
| Export serverless query results back to the lake as Parquet | **Serverless SQL Pool CETAS** |
| New greenfield lakehouse + warehouse + BI on one SaaS platform | **Microsoft Fabric** (see 09) |

---

[← 03 — Azure Stream Analytics](/az-305-data-analytics/03-azure-stream-analytics/) | [05 — Azure Databricks →](/az-305-data-analytics/05-azure-databricks/)