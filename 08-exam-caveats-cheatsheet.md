---
layout: default
title: "08 — Exam Caveats & Cheatsheet"
nav_order: 9
description: "Last-minute review — exam traps, decision trees, and must-memorise numbers."
permalink: /08-exam-caveats-cheatsheet/
mermaid: true
---

# 🎯 Exam Caveats & Quick-Reference Cheatsheet
{: .no_toc }

**Last-minute review — exam traps, decision trees, and must-memorise numbers**
{: .fs-5 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ⚠️ The Most Dangerous Exam Traps

### Trap 1 — Serverless is a compute tier, not a service tier
> ❌ "Choose the Serverless service tier with Business Critical features"
> ✅ **Service tiers** = General Purpose / Business Critical / Hyperscale. **Compute tiers** = provisioned / serverless. Serverless exists only in **General Purpose and Hyperscale**

The study guide asks you to *"recommend a database service tier and compute tier"* — two separate decisions. Also note that the old "SQL MI takes ~6 hours to provision" trap is **outdated**: 95% of new instances now deploy in about **30 minutes** (zone-redundant up to ~4 hours). SQL Database is still the fastest to provision.

---

### Trap 2 — SQL Database does NOT support SQL Server Agent
> ❌ "Migrate on-prem SQL Server with SQL Agent jobs to SQL Database"
> ✅ SQL Database does NOT support SQL Server Agent — use **SQL Managed Instance**

SQL Agent, CLR, cross-database queries, and linked servers are only available in SQL Managed Instance or SQL Server on VM.

---

### Trap 3 — Failover Groups vs Active Geo-Replication
> ❌ "Use Active Geo-Replication for transparent failover — no app changes"
> ✅ Active Geo-Replication requires the **app to reconnect** to the secondary. For transparent failover with a single connection string, use **failover groups**

Failover groups provide listener endpoints that survive regional failover. Prefer the **customer-managed** failover policy. A Microsoft-managed failover waits at least the **1-hour grace period** and fails over every group in the region at once.

---

### Trap 4 — SQL Server on VM single instance SLA is only 99.9%
> ❌ "Deploy a single SQL Server VM for a 99.99% SLA requirement"
> ✅ A single VM only achieves **99.9%** SLA. Reach 99.99% with **Always On AG across Availability Zones**

The exam tests whether you know a single VM is insufficient for high availability targets.

---

### Trap 5 — ADF Self-hosted IR vs Azure IR
> ❌ "Use Azure IR to connect to an on-premises SQL Server"
> ✅ On-premises or private-network sources require a **Self-hosted Integration Runtime**

Azure IR only handles cloud-to-cloud. Self-hosted IR is installed on a machine with network access to the on-premises source.

---

### Trap 6 — Azure-SSIS IR is billed even when idle
> ❌ "Leave Azure-SSIS IR running to reduce latency when packages run"
> ✅ Azure-SSIS IR **bills per vCore-hour while running** — start it before package execution, stop it after

Leaving it always-on significantly inflates cost. Use ADF triggers to start/stop the IR around SSIS execution windows.

---

### Trap 7 — ADF Tumbling Window vs Schedule Trigger
> ❌ "Use a schedule trigger for incremental loads with backfill and dependency"
> ✅ Only **Tumbling Window triggers** support dependency chaining, retry, and backfill guarantees

Schedule triggers fire at a point in time regardless of previous runs. Tumbling Window guarantees sequential, exactly-once processing of each time window.

---

### Trap 8 — Stream Analytics Windowing types
> The most common exam trap in this domain. Know the four types cold:
> - **Tumbling** → fixed, no overlap (e.g., "every 5 minutes")
> - **Hopping** → fixed window, advancing hop (e.g., "10-minute average every 1 minute")
> - **Sliding** → event-triggered, overlap (e.g., "within any 5-minute span")
> - **Session** → gap-based, variable size (e.g., "device active period")

---

### Trap 9 — Stream Analytics Reference Data is NOT live
> ❌ "Use Stream Analytics reference data for real-time device metadata lookups"
> ✅ Reference data is loaded from **Blob / ADLS Gen2 or Azure SQL Database** at job start and refreshed on a schedule — it is **not live**

For truly live lookup data, push the lookup into a stream input instead, or use an Azure Function output to call an external API.

---

### Trap 10 — Synapse Dedicated Pool bills even when paused (storage)
> ❌ "Pausing the Dedicated SQL Pool stops all costs"
> ✅ Pausing stops **compute billing**, but **storage continues to bill**

Storage is always billed. Cost optimisation means pausing compute during off-hours, not eliminating all charges.

---

### Trap 11 — Synapse Serverless SQL Pool is not an ingestion engine
> ❌ "Use Synapse Serverless SQL Pool to ingest and store data"
> ✅ Serverless SQL Pool has **no local tables or DML** — it queries external files in ADLS Gen2. It can only **export query results** to the lake with **CETAS**. Queries are capped at **30 minutes**

For ingesting or transforming data into the lake, use ADF Copy Activity, Spark Pool, or Synapse Pipelines.

---

### Trap 12 — Databricks All-Purpose vs Job Clusters
> ❌ "Use an all-purpose cluster for nightly batch ETL to save on setup time"
> ✅ All-purpose clusters are **more expensive per DBU** and stay running between jobs. Use **Job clusters** for production scheduled workloads

Job clusters are ephemeral — they start, run the job, then terminate. They use the **Jobs compute** DBU rate which is significantly cheaper.

---

### Trap 13 — Databricks Unity Catalog requires Premium
> ❌ "Set up Unity Catalog for data governance on a Standard-tier workspace"
> ✅ Unity Catalog, Lakeflow pipelines (formerly Delta Live Tables), serverless compute and column-level security all require **Databricks Premium**

The Standard tier is **end of life**: no new Standard workspaces since April 1, 2026, and existing ones are being auto-upgraded to Premium from October 1, 2026. Unity Catalog is **enabled automatically** on new workspaces.

---

### Trap 14 — IoT Hub Basic tier has no Cloud-to-Device
> ❌ "Use IoT Hub Basic to send firmware update commands to devices"
> ✅ Basic tier is **one-way (device-to-cloud)**. Cloud-to-Device messages, device twins, Direct Methods and IoT Edge all require **Standard tier**

If the scenario involves any form of back-end-to-device communication or state management, the answer is Standard. Basic *does* include message routing, Event Grid integration, **file upload** and DPS.

---

### Trap 15 — IoT Hub Message Routing vs Event Grid
> ❌ "Use IoT Hub message routing to react to device connect/disconnect events"
> ✅ Message routing handles **telemetry data**. Device lifecycle events (connect, disconnect, twin changes) are published to **Azure Event Grid**

IoT Hub publishes device lifecycle events to Event Grid — subscribe to Event Grid for reactive automation on device state changes.

---

### Trap 16 — DPS for zero-touch provisioning, not IoT Hub alone
> ❌ "Manually register each device in IoT Hub at the factory"
> ✅ For large-scale automated provisioning, use **Device Provisioning Service (DPS)**

DPS allows devices to self-register at first boot using certificates or TPM attestation, with no manual device registry entries.

---

### Trap 17 — IoT Central is retiring
> ❌ "Build a new no-code IoT solution on Azure IoT Central"
> ✅ IoT Central accepts **no new applications since September 23, 2026** (existing apps run until September 20, 2029). New designs use **IoT Hub + DPS + Microsoft Fabric**

Older practice questions may still expect IoT Central for "no-code / fastest time to value". Treat it as legacy for new architectures.

---

### Trap 18 — Synapse Link for Cosmos DB is not for new projects
> ❌ "Enable Synapse Link for a new Cosmos DB analytics design"
> ✅ Synapse Link for Cosmos DB is **no longer supported for new projects**. Use **Cosmos DB mirroring in Microsoft Fabric**

Both give you a columnar analytical copy that doesn't consume transactional RUs. Mirroring lands the data in OneLake as Delta tables.

---

### Trap 19 — Zone redundancy ≠ geo-replication
> ❌ "Use active geo-replication to survive a single availability-zone failure"
> ✅ **Zone redundancy** protects against a zone/datacenter failure in-region (RPO 0). **Geo-replication / failover groups** protect against a **regional** outage

Zone redundancy is available for General Purpose, Premium/Business Critical and Hyperscale (≥ 1 HA replica) — not Basic/Standard.

---

## 📋 Must-Memorise Numbers

### Azure SQL Limits

| Property | Value |
|----------|-------|
| SQL Database max DB size (Hyperscale) | **128 TB** (100 TB inside a Hyperscale elastic pool) |
| SQL Database max DB size (General Purpose / Business Critical) | **4 TB** |
| SQL Database General Purpose max vCores (provisioned / serverless) | **128 / 80** |
| SQL Managed Instance provisioning time | **~30 min** for 95% of new instances (zone-redundant up to ~4 h) |
| SQL MI max storage (GP / Next-gen GP / BC) | **16 TB / 32 TB / up to 16 TB** |
| PITR max retention | **35 days** |
| LTR max retention | **10 years** |
| Elastic Pool max databases (Standard) | **500** |
| Active Geo-Replication max secondaries | **4** |
| Geo-replication / customer-managed failover group RTO | **< 60 s** (typical) |
| Microsoft-managed failover group grace period | **≥ 1 hour** |
| Zone-redundant HA RTO / RPO | **< 30 s / 0** |

### Synapse Analytics Limits

| Property | Value |
|----------|-------|
| Dedicated SQL Pool max DWUs | **DW30000c** |
| Serverless SQL Pool max query duration | **30 minutes** |
| Synapse SLA | **99.9%** |

### Stream Analytics Limits

| Property | Value |
|----------|-------|
| Max Streaming Units per job | **66 SU V2** |
| Dedicated cluster size | **12–66 SU V2** |
| Compatibility level (recommended) | **1.2** |

### IoT Hub Limits

| Property | Value |
|----------|-------|
| Free tier max messages/day | **8,000** (Free hubs can't be upgraded) |
| Free tier max devices | **500** |
| S1/B1 max messages/day | **400,000** |
| S3/B3 max messages/day | **300,000,000** |
| Max message size | **256 KB** |
| Custom routing endpoints / routes | **10 / 100** |
| IoT Central — no new apps / end of service | **Sep 23, 2026 / Sep 20, 2029** |

---

## ⚡ Decision Tree — Choosing the Right Service

```mermaid
flowchart TD
    Start(["Start: What is the\nprimary requirement?"])

    Start --> A{"Relational database\nworkload?"}
    A -->|Yes| B{"Need SQL Agent,\nCLR, or full compat?"}
    B -->|Yes, OS access needed| VM["🖥 SQL Server on VM"]
    B -->|Yes, managed service OK| MI["🏢 SQL Managed Instance"]
    B -->|No| DB["🛢️ SQL Database"]

    A -->|No| C{"Real-time stream\nprocessing?"}
    C -->|SQL-savvy team,\nno ML| ASA["🔊 Stream Analytics"]
    C -->|ML + complex transforms| ADB_S["🧱 Databricks\n(Structured Streaming)"]

    C -->|No| D{"Big-data analytics\nor ML?"}
    D -->|Scheduled DW queries| SYN["🏭 Synapse Dedicated\nSQL Pool"]
    D -->|Ad-hoc lake queries| SRVL["🏭 Synapse Serverless\nSQL Pool"]
    D -->|ML / complex ETL| ADB["🧱 Databricks"]

    D -->|No| E{"ETL / data movement?"}
    E -->|SSIS lift-and-shift| ADF_SSIS["🔀 ADF + Azure-SSIS IR"]
    E -->|Cloud or on-prem batch ETL| ADF["🔀 Azure Data Factory"]
    E -->|Within Synapse workspace| SYNP["🏭 Synapse Pipelines"]

    E -->|Unified SaaS analytics| FAB["🧵 Microsoft Fabric\n(Data Factory, mirroring)"]

    E -->|No| F{"IoT devices?"}
    F -->|Commands, twins, IoT Edge| HUB["📡 IoT Hub Standard"]
    F -->|Telemetry only, no C2D| HUBB["📡 IoT Hub Basic"]
    F -->|No-code dashboards| CENT["📡 IoT Hub + DPS + Fabric\n(IoT Central is retiring)"]
```

---

## 🃏 Flash Card — One-Line Definitions

| Service | One-Line Definition |
|---------|-------------------|
| **SQL Database** | Fully managed PaaS relational DB; serverless compute tier (GP/Hyperscale), Hyperscale up to 128 TB |
| **SQL Managed Instance** | PaaS SQL Server with ~99% compat, VNet-injected; ~30 min to provision |
| **SQL Server on VM** | IaaS full SQL Server; 100% compat, OS access, you manage patching |
| **Azure Data Factory** | Serverless ETL/ELT orchestration; Self-hosted IR for on-prem, SSIS IR for lift-and-shift |
| **Stream Analytics** | Serverless real-time SQL on streams; best-in-class windowing, Power BI output |
| **Synapse Analytics** | Unified DW + Spark + pipelines; Dedicated = MPP warehouse, Serverless = pay-per-scan |
| **Databricks** | Spark-first analytics + ML platform; Delta Lake, Unity Catalog, MLflow, Lakeflow pipelines, serverless compute |
| **IoT Hub** | PaaS device broker; Standard = bidirectional, Basic = D2C only |
| **Microsoft Fabric** | SaaS analytics on one capacity; OneLake (Delta), mirroring, lakehouse, warehouse, real-time, Power BI |

---

## 🔑 Feature Lock-In Summary

| If the exam says… | The answer is… |
|------------------|---------------|
| SQL Agent jobs in a managed service | **SQL Managed Instance** |
| DB size > 4 TB, fully managed | **SQL Database Hyperscale** |
| Transparent failover, no app change | **Failover groups** |
| Survive an availability-zone failure | **Zone-redundant** SQL Database / MI |
| Cheapest cross-region DB recovery, hours of RTO OK | **Geo-restore** |
| Auto-scaling, auto-pausing DB compute | **Serverless compute tier** (General Purpose / Hyperscale) |
| Lowest-downtime SQL Server → SQL MI migration | **Managed Instance link** |
| Backup retention beyond 35 days | **Long-Term Retention (LTR)** |
| SSIS packages, no rewrite | **ADF + Azure-SSIS IR** |
| On-premises data source in ADF | **Self-hosted IR** |
| Incremental load with backfill guarantee | **ADF Tumbling Window trigger** |
| Real-time SQL aggregation every 5 min, no overlap | **Stream Analytics Tumbling Window** |
| Rolling 10-min average, recalculated every 1 min | **Stream Analytics Hopping Window** |
| Alert if 3 errors in any 5-min span | **Stream Analytics Sliding Window** |
| Ad-hoc queries on Parquet in ADLS, no provisioning | **Synapse Serverless SQL Pool** |
| Analytics on Cosmos DB without consuming RUs | **Fabric mirroring for Cosmos DB** (new designs); Synapse Link (existing only) |
| Nightly DW queries, pause overnight to save | **Synapse Dedicated SQL Pool** |
| ACID transactions on data lake | **Delta Lake (Databricks)** |
| Column-level security across Databricks workspaces | **Unity Catalog (Databricks Premium)** |
| SCD Type 2 in lakehouse | **Delta Lake MERGE INTO** |
| IoT device behind port-443-only firewall | **MQTT over WebSockets** |
| Send commands back to IoT devices | **IoT Hub Standard** |
| React to device connect/disconnect | **IoT Hub + Event Grid** |
| Zero-touch factory device provisioning | **Device Provisioning Service (DPS)** |
| No-code IoT platform, business user manages | **IoT Central** is retiring — new designs: **IoT Hub + DPS + Fabric** |
| Local ML inference on device | **Azure IoT Edge** |
| Real-time Power BI dashboard from IoT stream | **Stream Analytics → Power BI output** |
| Highest SLA with no special config | **Azure SQL Database / SQL MI (99.99%)** |
| One SaaS platform for lake, warehouse, real-time and BI | **Microsoft Fabric** |

---

## ✅ Final Exam Checklist

Before sitting the exam, verify you can answer these without hesitation:

- [ ] What are the three SQL deployment options and their key differentiators?
- [ ] What features does SQL Managed Instance have that SQL Database does not?
- [ ] What is the difference between a service tier and a compute tier? Where is serverless available?
- [ ] How do you scale reads (read scale-out, Hyperscale named replicas) and scale out (elastic pools, sharding)?
- [ ] What is the difference between failover groups and active geo-replication? Customer- vs Microsoft-managed policy?
- [ ] When do you pick zone redundancy vs geo-replication?
- [ ] What is the max PITR retention? What is LTR and when is it used? When is geo-restore enough?
- [ ] Which tool gives the lowest-downtime migration to SQL MI (and which tool is retired)?
- [ ] What Integration Runtime type connects to on-premises sources in ADF?
- [ ] How is Azure-SSIS IR billed, and what is the cost-saving pattern?
- [ ] What is the difference between a Tumbling and a Hopping window?
- [ ] What is the difference between a Sliding and a Session window?
- [ ] What does Synapse Serverless SQL Pool NOT support (hint: no tables/DML — only CETAS exports)?
- [ ] What is the cost difference between Synapse Dedicated and Serverless?
- [ ] What Databricks cluster type should be used for production batch jobs?
- [ ] What Databricks tier is required for Unity Catalog?
- [ ] What IoT Hub tier is required for Cloud-to-Device messages?
- [ ] What is Device Provisioning Service used for?
- [ ] How do you react to device lifecycle events in IoT Hub?
- [ ] What replaces IoT Central and Synapse Link for Cosmos DB in new designs?
- [ ] When is Microsoft Fabric the right answer vs Synapse vs Databricks?

---

[← 07 — Feature Comparison](/az-305-data-analytics/07-feature-comparison/) | [09 — Microsoft Fabric →](/az-305-data-analytics/09-microsoft-fabric/)