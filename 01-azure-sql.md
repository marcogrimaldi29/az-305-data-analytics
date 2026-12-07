---
layout: default
title: "01 — Azure SQL"
nav_order: 2
description: "Deep dive into Azure SQL Database, Managed Instance, and SQL Server on VM — deployment options, service and compute tiers, scalability, HA, geo-replication, backup, security, migration scenarios, and exam caveats."
permalink: /01-azure-sql/
mermaid: true
---

# 🛢️ Azure SQL
{: .no_toc }

**The Azure relational database family — Database, Managed Instance, and SQL on VM**
{: .fs-5 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

**Azure SQL** is an umbrella term for Microsoft's family of SQL Server-compatible, cloud relational database services. The three deployment options differ in how much management responsibility you retain versus delegate to Azure:

```mermaid
flowchart LR
    subgraph PaaS["PaaS — Azure Managed"]
        DB["🛢️ Azure SQL Database\n(single DB or elastic pool)\nHighest abstraction\nAuto-patching, auto-backups"]
        MI["🏢 Azure SQL Managed Instance\nNear-100% SQL Server compat\nVNet-injected, SQL Agent, CLR"]
    end
    subgraph IaaS["IaaS — Customer Managed"]
        VM["🖥️ SQL Server on Azure VM\nFull SQL Server on IaaS\nOS + SQL patching = you"]
    end
    Cloud["Azure Cloud"] --> PaaS
    Cloud --> IaaS
```

> ⚠️ **Exam Caveat — The Core Decision:** The exam frequently asks which deployment option fits a given migration or architecture scenario. The answer almost always depends on three things: **compatibility requirements**, **network isolation needs**, and **management overhead tolerance**.

---

## Deployment Options Compared
{: #deployment-options-compared }

| Feature | SQL Database | SQL Managed Instance | SQL Server on VM |
|---------|-------------|---------------------|-----------------|
| **Type** | PaaS | PaaS | IaaS |
| **SQL Server compatibility** | ~94% (some gaps) | ~99% (near-full) | 100% |
| **SQL Server Agent** | ❌ (use Elastic Jobs) | ✅ | ✅ |
| **CLR integration** | ❌ | ✅ | ✅ |
| **Linked Servers** | Limited | ✅ | ✅ |
| **Cross-database queries** | ❌ (elastic query) | ✅ | ✅ |
| **VNet injection** | ✅ (Private Endpoint) | ✅ (mandatory) | ✅ (VM in VNet) |
| **Microsoft Entra ID auth** | ✅ | ✅ | ✅ |
| **OS access** | ❌ | ❌ | ✅ |
| **Patching (OS + SQL)** | Automatic | Automatic | Customer |
| **SSRS / SSAS / SSIS** | ❌ | ❌ SSRS/SSAS (can host the **SSISDB** catalog for Azure-SSIS IR) | ✅ (full BI stack) |
| **Log shipping / mirroring** | ❌ | Limited | ✅ |
| **Auto-tuning** | ✅ | Limited | ❌ |
| **Serverless compute** | ✅ | ❌ | ❌ |
| **Hyperscale tier** | ✅ | ❌ | ❌ |
| **Typical deployment time** | Minutes | **~30 min** (95% of new instances); up to ~4 h zone-redundant | Minutes |

> ⚠️ **Exam Caveat — Managed Instance Provisioning:** The old "Managed Instance takes ~6 hours to deploy" rule is **outdated**. Microsoft now documents that **95% of new instances complete within 30 minutes** in every service tier (zone-redundant instances can take up to ~4 hours; an instance added to an existing instance pool takes under 10 minutes). SQL Database is still the fastest option, so if a scenario stresses "deploy in minutes" with no instance-scope features needed, **SQL Database** remains the best answer.

> 💡 SQL MI does **not** run SSRS. Use **Power BI paginated reports** (or SSRS on a VM, whose catalog databases MI can host).

---

## Service and Compute Tiers
{: #service-and-compute-tiers }

> 🎯 **Study guide objective:** *"Recommend a database service tier and compute tier."* Know that these are **two separate choices** in the vCore model.

### DTU-based Purchasing Model (legacy, simpler)

| Tier | Use Case | Max DB Size | Max DTUs |
|------|----------|-------------|----------|
| **Basic** | Dev/test, very low load | 2 GB | 5 |
| **Standard** | Moderate workloads | 1 TB | 3,000 |
| **Premium** | High IOPS, in-memory OLTP | 4 TB | 4,000 |

### vCore Service Tiers (recommended for production)

| Service Tier | Use Case | Highlights |
|------|----------|------------|
| **General Purpose** | Most workloads | Remote storage; provisioned up to **128 vCores**; max 4 TB |
| **Business Critical** | High IOPS, low latency | Local SSD, built-in readable secondary, In-Memory OLTP; max 4 TB |
| **Hyperscale** | Very large or fast-growing DBs | Up to **128 TB** (100 TB per DB inside a Hyperscale elastic pool); distributed page servers; fast backup/restore; HA + named replicas |

### vCore Compute Tiers

| Compute Tier | Available in | Behaviour |
|--------------|--------------|-----------|
| **Provisioned** | General Purpose, Business Critical, Hyperscale | Fixed vCores, billed per hour regardless of load |
| **Serverless** | **General Purpose and Hyperscale only** | Auto-scales vCores between min/max, billed per second of use; **auto-pause** (GA in General Purpose, preview in Hyperscale); General Purpose serverless up to 80 max vCores |

> ⚠️ **Exam Caveat — Business Critical vs General Purpose vs Serverless:**
> - **Business Critical:** Includes a **free readable secondary replica** (usable for reporting) and uses local SSD storage — it is the correct tier when the scenario mentions **low latency reads** or **in-memory OLTP**.
> - **Serverless is a compute tier, not a service tier.** It is not available in Business Critical or the DTU model. It can **auto-pause** after a configurable idle period, so it is NOT suitable for latency-sensitive applications that cannot tolerate the **cold start delay** on first connection after pause.

---

## Elastic Pools

An **Elastic Pool** is a shared compute and storage resource that multiple SQL Databases draw from. Ideal when databases have **unpredictable, variable, or complementary usage patterns** (e.g., a SaaS application with many tenant databases).

| Property | Detail |
|----------|--------|
| Billing | Per pool (eDTUs or vCores), not per database |
| Max databases per pool | 500 (Standard) / 100 (Premium) |
| Best fit | Many DBs with bursty, variable load |
| Avoid when | All DBs peak simultaneously |

---

## Scalability
{: #scalability }

> 🎯 **Study guide objective:** *"Recommend a solution for database scalability."*

| Pattern | How it scales | Typical scenario |
|---------|---------------|------------------|
| **Scale up / down** | Change service objective (vCores / DTUs); short reconnect at switchover | Predictable growth, seasonal peaks |
| **Serverless compute** | Automatic vCore scaling between min and max | Intermittent, unpredictable load |
| **Read scale-out** | Route `ApplicationIntent=ReadOnly` connections to the built-in readable replica (Premium / Business Critical) | Offload reporting from the primary at no extra cost |
| **Hyperscale replicas** | Up to 4 **HA replicas** plus **named replicas** for independent read scale-out | Large read-heavy workloads |
| **Elastic pools** | Share resources across many databases | Multi-tenant SaaS |
| **Horizontal sharding** | Split data across databases with **elastic database tools** (shard map manager, elastic query, Elastic Jobs) | Very large multi-tenant apps beyond a single DB |
| **Geo-replicas** | Readable secondaries in other regions | Global read workloads |

---

## High Availability
{: #high-availability }

### SQL Database HA Architecture

| Tier | HA Architecture | Zone redundancy |
|------|----------------|-----------------|
| **Basic / Standard (DTU)** | Remote storage + compute failover | ❌ |
| **General Purpose** | Remote storage + stateless compute failover | ✅ |
| **Premium / Business Critical** | Always On AG — 3–4 replicas on local SSD (+ free readable secondary) | ✅ |
| **Hyperscale** | Page servers + 0–4 HA replicas | ✅ (requires **≥ 1 HA replica**) |

> ⚠️ **Exam Caveat — Zone Redundancy:** To survive a **datacenter / availability-zone failure** inside a region, enable **zone redundancy** (General Purpose, Premium/Business Critical, Hyperscale — not Basic/Standard). Zone-redundant configurations carry a higher SLA than locally redundant ones. Zone-redundant HA has an RTO under 30 seconds with RPO 0. Zone redundancy protects against zone failures; **geo-replication / failover groups** protect against **regional** failure.

> 💡 SQL Database's base SLA is **99.99%**; zone-redundant Premium/Business Critical deployments are higher, and Hyperscale availability depends on the number of HA replicas. Check the current [SLA for Online Services](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services) for exact figures.

### SQL Managed Instance HA

| Configuration | SLA |
|--------------|-----|
| Single instance (General Purpose / Next-gen GP) | **99.99%** |
| Single instance (Business Critical) | **99.99%** + readable secondary |
| Instance pool | **99.99%** |

### SQL Server on VM HA

| Pattern | SLA |
|---------|-----|
| Single VM (Premium SSD) | **99.9%** |
| Availability Set (2+ VMs) | **99.95%** |
| Availability Zones (2+ VMs) | **99.99%** |
| Always On AG across AZs | **99.99%** |

> ⚠️ **Exam Caveat — VM SLA requires multiple instances:** A single SQL Server VM only achieves **99.9%** SLA. To reach 99.99%, you need Always On AG across **Availability Zones**. The exam tests whether you know a single VM is insufficient for high availability requirements.

---

## Geo-Replication & Business Continuity

> 🎯 **Study guide objectives:** *"Recommend a backup and recovery solution for databases"* and *"Recommend a high availability solution for relational data."*

### Active Geo-Replication (SQL Database only)

Creates up to **4 readable secondary replicas** in different regions. Secondaries are readable and can be used to offload read workloads. Failover is initiated by the customer or the application.

| Property | Detail |
|----------|--------|
| Available on | **All SQL Database service tiers** (Basic, Standard, Premium, General Purpose, Business Critical, Hyperscale) — primary and secondary must use the same service tier |
| Not available on | **SQL Managed Instance** (use failover groups instead) |
| Max secondaries | 4 per primary |
| Replication | Asynchronous |
| Failover | Customer / app-initiated; RTO typically < 60 s |
| Read scale-out | ✅ Secondaries are readable |

### Failover Groups

Wraps geo-replication with **listener endpoints** (read-write and read-only) that automatically redirect connections after failover. Available for both SQL Database and SQL Managed Instance.

| Property | Detail |
|----------|--------|
| Available on | SQL Database + SQL Managed Instance |
| Listener DNS | Single endpoint survives failover |
| Failover policy | **Customer-managed** (recommended) or **Microsoft-managed** |
| Microsoft-managed grace period | **≥ 1 hour** — Microsoft fails over all groups in the affected region at once |
| RTO (customer-managed failover) | Typically **< 60 seconds** |
| RPO | Seconds (asynchronous replication; Business Critical with geo-replication documents a 5 s RPO / 30 s RTO guarantee) |

> ⚠️ **Exam Caveat — Failover Groups vs Active Geo-Replication:** Failover groups provide a **single connection string** that survives regional failover — applications don't need to change endpoints. Active geo-replication requires the **application to reconnect** to the secondary endpoint. If the scenario says "transparent failover" or "no application changes required", the answer is **failover groups**. If it needs failover within minutes, use a **customer-managed** policy — a Microsoft-managed failover waits at least the 1-hour grace period.

### Point-in-Time Restore (PITR)

All Azure SQL tiers automatically back up and retain logs to support PITR.

| Tier | Default Retention | Max Retention |
|------|------------------|---------------|
| Basic | 7 days | 7 days |
| Standard / General Purpose | 7 days | **35 days** |
| Premium / Business Critical / Hyperscale | 7 days | **35 days** |

### Long-Term Retention (LTR)

Stores full backups in Azure Blob Storage for up to **10 years**. Configured separately from PITR.

### Geo-Restore & Backup Storage Redundancy

| Option | Detail |
|--------|--------|
| **Backup storage redundancy** | LRS, ZRS, or **GRS / RA-GRS** (default for most tiers) — choose at creation |
| **Geo-restore** | Restore the latest geo-replicated backup into **any region** — requires geo-redundant backup storage |
| **Geo-restore RTO / RPO** | Minutes to hours (SQL Database); MI documents ~12 h RTO / 1 h RPO |

> ⚠️ **Exam Caveat — Cheapest regional DR:** If the scenario accepts **hours** of downtime and data loss and wants the lowest cost, use **geo-restore** from geo-redundant backups. If it needs **seconds to minutes**, use **active geo-replication** or **failover groups**.

---

## Security
{: #security }

| Feature | SQL Database | Managed Instance | SQL on VM |
|---------|-------------|-----------------|-----------|
| **Microsoft Entra ID auth** | ✅ | ✅ | ✅ |
| **Always Encrypted (encryption in use; secure enclaves optional)** | ✅ | ✅ | ✅ |
| **Transparent Data Encryption (TDE, encryption-at-rest)** | ✅ (on by default) | ✅ (on by default) | Manual |
| **TLS (encryption-in-transit)** | ✅ | ✅ | ✅ |
| **Dynamic Data Masking (DDM)** | ✅ | ✅ | ✅ (SQL Server 2016+) |
| **Row-Level Security** | ✅ | ✅ | ✅ |
| **Threat protection** | ✅ Defender for Azure SQL | ✅ Defender for Azure SQL | ✅ Defender for SQL servers on machines |
| **Vulnerability Assessment** | ✅ | ✅ | ✅ (Defender for SQL servers on machines + SQL IaaS Agent extension) |
| **Private Endpoint** | ✅ | ✅ (VNet-native) | ✅ (VM in VNet) |
| **Customer-managed keys (CMK)** | ✅ | ✅ | ✅ |
| **Auditing to Log Analytics** | ✅ | ✅ | Manual |

---

## Migration Scenarios
{: #migration-scenarios }

> 🎯 **Study guide objective:** *"Recommend a solution for migrating databases."*

| Source | Recommended Target | Tool |
|--------|-------------------|------|
| Assess SQL Server estate before migrating | Any | **Azure Migrate** (discovery + SQL assessment / right-sizing) |
| SQL Server on-prem, minimal changes, **near-zero downtime** | SQL Managed Instance | **Managed Instance link** (online, distributed AG) |
| SQL Server on-prem → MI from backups (online or offline) | SQL Managed Instance | **Log Replay Service (LRS)** or native backup/restore from Blob |
| SQL Server on-prem → MI / SQL DB / SQL VM, managed migration service | Any Azure SQL target | **Azure Database Migration Service** (portal, PowerShell, CLI; or via SQL Server enabled by Azure Arc) |
| SQL Server on-prem, full compatibility / OS access | SQL Server on VM | Azure Migrate, backup/restore, or DMS |
| Greenfield cloud-native app | SQL Database | Azure Portal / ARM / Bicep |
| SQL Server + SSIS packages | SQL on VM or ADF (replace SSIS) | Azure Migrate + ADF **Azure-SSIS IR** |
| SQL Server + SQL Agent jobs | SQL Managed Instance | MI link / LRS / DMS |

> ⚠️ **Exam Caveat — Azure Data Studio is retired:** Azure Data Studio and its **Azure SQL migration extension were retired on February 28, 2026**. Don't pick them as the migration tool. For the lowest downtime to SQL MI, choose the **Managed Instance link**.

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Migrate on-prem SQL Server with SQL Agent jobs | **SQL Managed Instance** |
| Need full OS access to the SQL Server host | **SQL Server on VM** |
| Serverless, auto-pause for dev/test | **SQL Database — General Purpose, serverless compute tier** |
| DB size > 4 TB in a managed service | **SQL Database Hyperscale** (up to 128 TB) |
| Readable secondary included, no extra cost | **SQL Database Business Critical** (read scale-out) |
| Survive an availability-zone outage | **Zone-redundant** SQL Database / MI |
| Transparent regional failover, no app code change | **Failover groups** (customer-managed policy) |
| Backup retention > 35 days | **Long-Term Retention (LTR)** |
| Cheapest cross-region recovery, hours of RTO acceptable | **Geo-restore** (geo-redundant backup storage) |
| Many small tenant DBs, variable load | **Elastic Pool** |
| Needs SSRS, SSAS, full BI stack | **SQL Server on VM** |
| Fastest provisioning of a managed SQL service | **SQL Database** (minutes; MI typically ~30 min) |
| Near-zero-downtime migration to MI | **Managed Instance link** |

---

[← Back to Home](/az-305-data-analytics/) | [02 — Azure Data Factory →](/az-305-data-analytics/02-azure-data-factory/)

