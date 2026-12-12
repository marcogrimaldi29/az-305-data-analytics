---
layout: home
title: AZ-305 Data & Analytics Services Deep Dive
nav_order: 1
description: "Deep dive study notes covering six Azure Data & Analytics services (plus Microsoft Fabric) tested in the AZ-305: Designing Microsoft Azure Infrastructure Solutions exam."
permalink: /
mermaid: true
---

# 🥽 AZ-305: Data & Analytics Services — Deep Dive
{: .no_toc }

**Study Notes & Exam Prep — 2026 Edition**
{: .fs-5 .fw-300 }

[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)
[![AZ-305 Main Notes](https://img.shields.io/badge/AZ--305-Main%20Notes-blue?logo=microsoftazure)](https://marcogrimaldi29.com/az-305-study-notes/)

[Start Studying →](/az-305-data-analytics/01-azure-sql/){: .btn .home-btn .home-btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/marcogrimaldi29/az-305-data-analytics){: .btn .home-btn .fs-5 .mb-4 .mb-md-0 }

> - 🎯 **Purpose:** Deep-dive study notes covering six Azure Data & Analytics services (plus Microsoft Fabric) tested in the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam.
> - 📅 **Version:** 2026 — aligned with the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305), *skills measured as of April 17, 2026*
> - ✍ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)
> - 🌐 **Published:** [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/)
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/) · [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/) · [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/)

---

## 🗺 What's in This Repository?

This companion repository to the [AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) zooms into **Azure Data & Analytics** — a cluster of services spanning relational databases, data integration, real-time stream processing, big-data warehousing, unified analytics, IoT ingestion, and the Microsoft Fabric SaaS analytics platform.

| File | Coverage | Open |
|------|----------|------|
| [🛢️ 01 — Azure SQL](01-azure-sql.md) | SQL Database, Managed Instance, SQL Server on VM — tiers, HA, Geo-replication, SKUs | [Read →](01-azure-sql.md){: .btn .home-btn aria-label="Read 01 — Azure SQL" } |
| [🔀 02 — Azure Data Factory](02-azure-data-factory.md) | Pipelines, datasets, linked services, IR types, triggers, monitoring | [Read →](02-azure-data-factory.md){: .btn .home-btn aria-label="Read 02 — Azure Data Factory" } |
| [🔊 03 — Azure Stream Analytics](03-azure-stream-analytics.md) | Streaming jobs, windowing, inputs/outputs, scaling, compatibility | [Read →](03-azure-stream-analytics.md){: .btn .home-btn aria-label="Read 03 — Azure Stream Analytics" } |
| [🏭 04 — Azure Synapse Analytics](04-azure-synapse-analytics.md) | Dedicated/serverless SQL pools, Spark pools, pipelines, Link, Studio | [Read →](04-azure-synapse-analytics.md){: .btn .home-btn aria-label="Read 04 — Azure Synapse Analytics" } |
| [🧱 05 — Azure Databricks](05-azure-databricks.md) | Workspaces, clusters, Delta Lake, Unity Catalog, SKUs, security | [Read →](05-azure-databricks.md){: .btn .home-btn aria-label="Read 05 — Azure Databricks" } |
| [📡 06 — Azure IoT](06-azure-iot.md) | IoT Hub, IoT Central, DPS, Device Twins, routing, tiers | [Read →](06-azure-iot.md){: .btn .home-btn aria-label="Read 06 — Azure IoT" } |
| [📊 07 — Feature Comparison](07-feature-comparison.md) | Side-by-side tables: ETL vs streaming, SQL options, analytics layers | [Read →](07-feature-comparison.md){: .btn .home-btn aria-label="Read 07 — Feature Comparison" } |
| [🎯 08 — Exam Caveats & Cheatsheet](08-exam-caveats-cheatsheet.md) | Decision trees, exam traps, quick-fire numbers, final checklist | [Read →](08-exam-caveats-cheatsheet.md){: .btn .home-btn aria-label="Read 08 — Exam Caveats & Cheatsheet" } |
| [🧵 09 — Microsoft Fabric](09-microsoft-fabric.md) | OneLake, capacities, mirroring, Fabric vs Synapse vs Databricks | [Read →](09-microsoft-fabric.md){: .btn .home-btn aria-label="Read 09 — Microsoft Fabric" } |

---

## 🔑 Why Data & Analytics Matters for AZ-305

Data services surface across **all four exam domains** of the study guide (skills measured as of April 17, 2026):

| Domain | Weight | Where data & analytics shows up |
|--------|--------|---------------------------------|
| **Design identity, governance, and monitoring solutions** | 25–30% | Routing diagnostic logs from data services, managed identities, Key Vault-backed secrets, governance with Unity Catalog / Microsoft Purview |
| **Design data storage solutions** | 20–25% | Relational storage (Azure SQL), service and compute tiers, scalability, data protection, **data integration and data analysis** (ADF, Synapse, Databricks, Stream Analytics, Fabric) |
| **Design business continuity solutions** | 15–20% | Backup and recovery for databases (PITR, LTR, geo-restore), HA for relational data (zone redundancy, failover groups) |
| **Design infrastructure solutions** | 30–35% | Event-driven and messaging architectures (IoT Hub, Stream Analytics), batch processing, **migrating databases** |

### 🧭 Skills Measured → Where to Study

| Study guide objective | Go to |
|-----------------------|-------|
| Recommend a solution for storing relational data | [01 — Azure SQL § Deployment Options](01-azure-sql.md#deployment-options-compared) |
| Recommend a database service tier and compute tier | [01 — Azure SQL § Service & Compute Tiers](01-azure-sql.md#service-and-compute-tiers) |
| Recommend a solution for database scalability | [01 — Azure SQL § Scalability](01-azure-sql.md#scalability) |
| Recommend a solution for data protection | [01 — Azure SQL § Security](01-azure-sql.md#security) |
| Recommend a solution for data integration | [02 — ADF](02-azure-data-factory.md) · [04 — Synapse](04-azure-synapse-analytics.md) · [05 — Databricks](05-azure-databricks.md) · [09 — Fabric](09-microsoft-fabric.md) · [07 § ETL](07-feature-comparison.md#etl--data-integration) |
| Recommend a solution for data analysis | [03 — Stream Analytics](03-azure-stream-analytics.md) · [04 — Synapse](04-azure-synapse-analytics.md) · [05 — Databricks](05-azure-databricks.md) · [09 — Fabric](09-microsoft-fabric.md) |
| Recommend a backup and recovery solution for databases | [01 — Azure SQL § Geo-Replication & Business Continuity](01-azure-sql.md#geo-replication--business-continuity) |
| Recommend a high availability solution for relational data | [01 — Azure SQL § High Availability](01-azure-sql.md#high-availability) |
| Recommend a messaging / event-driven architecture | [06 — Azure IoT](06-azure-iot.md) · [03 — Stream Analytics](03-azure-stream-analytics.md) |
| Recommend a solution for migrating databases | [01 — Azure SQL § Migration Scenarios](01-azure-sql.md#migration-scenarios) |
| Recommend a logging / monitoring solution | Monitoring sections in [02](02-azure-data-factory.md#monitoring--management) and [04](04-azure-synapse-analytics.md#monitoring) |

> ⚠️ The exam frequently presents **architecture scenarios** where multiple services overlap — knowing exactly when to use Stream Analytics vs Databricks vs Synapse, or SQL Database vs Managed Instance vs SQL on VM, is where marks are won or lost.

---

## ⚡ Quick Navigation

| I need to know… | Go to |
|-----------------|-------|
| SQL Database vs Managed Instance vs VM | [07 — Comparison § SQL Options](07-feature-comparison.md#sql-deployment-options) |
| ADF vs Synapse Pipelines vs Databricks for ETL | [07 — Comparison § ETL](07-feature-comparison.md#etl--data-integration) |
| Stream Analytics vs Event Hubs vs Databricks Streaming | [07 — Comparison § Streaming](07-feature-comparison.md#real-time-streaming) |
| IoT Hub vs IoT Central vs Event Hubs | [07 — Comparison § IoT](07-feature-comparison.md#iot-ingestion) |
| All exam traps in one place | [08 — Exam Caveats](08-exam-caveats-cheatsheet.md) |
| Azure SQL HA & SLA options | [01 — Azure SQL § High Availability](01-azure-sql.md#high-availability) |
| Synapse Dedicated vs Serverless SQL pools | [04 — Synapse § SQL Pools](04-azure-synapse-analytics.md#sql-pools) |
| Fabric vs Synapse vs Databricks | [09 — Fabric § Decision Table](09-microsoft-fabric.md#fabric-vs-synapse-vs-databricks) |

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

---

> *Not affiliated with or endorsed by Microsoft.*