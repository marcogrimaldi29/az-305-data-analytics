# 🥽 AZ-305: Data & Analytics Services — Deep Dive

### Study Notes Repository — 2026 Edition

[![GitHub Pages Live](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?logo=github)](https://marcogrimaldi29.com/az-305-data-analytics/)
[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)
[![AZ-305 Main Notes](https://img.shields.io/badge/AZ--305-Main%20Notes-blue?logo=microsoftazure)](https://marcogrimaldi29.com/az-305-study-notes/)

> - 🎯 **Purpose:** Deep-dive study notes covering six Azure Data & Analytics services (plus Microsoft Fabric) tested in the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam.
> - 📅 **Version:** 2026 — aligned with the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305), *skills measured as of April 17, 2026*
> - ✍ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)
> - 🌐 **Published:** [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/)
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/) · [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/) · [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/)

---

## 📋 Services Covered

| Service | Category | Key Use Case |
|---------|----------|--------------|
| 🛢️ **Azure SQL** | Relational Database | Managed relational databases — SQL Database, SQL Managed Instance — or SQL Server on a VM you manage |
| 🔀 **Azure Data Factory** | Data Integration / ETL | Code-free & code-first pipelines to move and transform data at scale |
| 🔊 **Azure Stream Analytics** | Real-time Stream Processing | SQL-based real-time queries on event streams |
| 🏭 **Azure Synapse Analytics** | Unified Analytics Platform | Data warehousing + big-data analytics in one workspace |
| 🧱 **Azure Databricks** | Apache Spark Analytics | Collaborative Spark-based data engineering, ML, and streaming |
| 📡 **Azure IoT** | IoT Platform | Device connectivity, management, routing, and telemetry ingestion |
| 🧵 **Microsoft Fabric** | SaaS Analytics Platform | OneLake, mirroring, lakehouse/warehouse, real-time intelligence and Power BI on one capacity |

---

## 🗂️ Repository Structure

```
az-305-data-analytics/
├── .github/                         ← Community files, accessibility statement, issue template, deploy workflow
├── README.md                        ← 📍 You are here
├── index.md                         ← Site home page
├── 01-azure-sql.md                  ← Azure SQL deep dive
├── 02-azure-data-factory.md         ← Azure Data Factory deep dive
├── 03-azure-stream-analytics.md     ← Azure Stream Analytics deep dive
├── 04-azure-synapse-analytics.md    ← Azure Synapse Analytics deep dive
├── 05-azure-databricks.md           ← Azure Databricks deep dive
├── 06-azure-iot.md                  ← Azure IoT deep dive
├── 07-feature-comparison.md         ← Side-by-side comparisons & decision tables
├── 08-exam-caveats-cheatsheet.md    ← Exam traps, decision tree, quick-fire facts
└── 09-microsoft-fabric.md           ← Microsoft Fabric deep dive (OneLake, mirroring, positioning)
```

---

## 📚 Official Learning Resources

| Resource | Link |
|----------|------|
| 📄 Official AZ-305 Exam Page | [AZ-305 Exam](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305/) |
| 📋 Skills Measured / Study Guide | [Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) |
| 🛢️ Azure SQL Docs | [Azure SQL overview](https://learn.microsoft.com/en-us/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview) |
| 🔀 Azure Data Factory Docs | [ADF overview](https://learn.microsoft.com/en-us/azure/data-factory/introduction) |
| 🔊 Azure Stream Analytics Docs | [Stream Analytics overview](https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-introduction) |
| 🏭 Synapse Analytics Docs | [Synapse overview](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is) |
| 🧱 Azure Databricks Docs | [Databricks on Azure](https://learn.microsoft.com/en-us/azure/databricks/introduction/) |
| 📡 Azure IoT Hub Docs | [IoT Hub overview](https://learn.microsoft.com/en-us/azure/iot-hub/iot-concepts-and-iot-hub) |
| 🧵 Microsoft Fabric Docs | [What is Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview) |
| 🧪 Free Practice Assessment | [Practice Assessment (AI Skills Navigator)](https://aka.ms/AZ305-PA) · [Legacy Learn assessment — no longer updated](https://aka.ms/AZ305-LearnPA) |

---

## ✅ Key Study Tips for Data & Analytics Questions

- 🎯 Know the **three SQL deployment options** and the exact feature gates between them
- 🔄 Know when to choose **ADF, Synapse Pipelines or Databricks** as the ETL tool
- 💰 Know **Synapse Serverless vs Dedicated** — the cost model difference is exam-critical
- 📐 Know **Stream Analytics windowing types** — Tumbling, Hopping, Sliding, Session
- ⚡ Understand the **IoT Hub tier limits** (Basic vs Standard) — and that **IoT Central is retiring** (no new apps since Sep 23, 2026)
- 🔐 Know **Databricks Unity Catalog** vs workspace-level security
- 🛢️ Distinguish SQL **service tiers** (General Purpose / Business Critical / Hyperscale) from **compute tiers** (provisioned / serverless)
- 🧵 Know where **Microsoft Fabric** (OneLake, mirroring) now replaces older patterns such as Synapse Link
- 📊 Memorise the **SLA values**, since availability scenarios depend on them:
  - SQL Database and SQL Managed Instance: 99.99%
  - SQL Server on VM: 99.9% for a single VM, 99.99% with an Always On availability group across Availability Zones
  - Azure Databricks: 99.95%
  - Data Factory, Stream Analytics, Synapse Analytics and IoT Hub: 99.9%

---

## 🌐 Published Website

This deep dive is hosted on **GitHub Pages** and published as a searchable website:

👉 **[🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/)**

The site includes full-text search, Mermaid diagram rendering, and mobile-friendly navigation.

It aims for WCAG 2.2 AA: the [accessibility statement](.github/ACCESSIBILITY.md) says what's in place, how it was checked and how to report a barrier.

These notes are a structured, exam-focused summary of the key data and analytics concepts and services, based on the skills measured in the official [Microsoft AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305).

I also maintain study notes for other Microsoft and Azure certifications, all listed on one landing page:

👉 **[🛬 Landing Page: Study Notes](https://marcogrimaldi29.com/study-notes/)**

---

## ✍ About the Author

These notes are maintained by **[Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)** — Cloud Consultant, Language Trainer & Lifelong Learner.

📍 **Find more content at [🏠 marcogrimaldi29.com](https://marcogrimaldi29.com)**

> The website is based on my own study notes and experience, and I update it continuously. If you have any feedback or suggestions, feel free to [reach out](https://marcogrimaldi29.com/contact/)! To report a mistake, see [🐞 Spotted a Mistake?](#-spotted-a-mistake) below.

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## 🐞 Spotted a Mistake?

Azure changes fast, so if something here is wrong or out of date, please [report an issue](https://github.com/marcogrimaldi29/az-305-data-analytics/issues). The [contributing guide](.github/CONTRIBUTING.md) explains what makes a report quick to fix and what's out of scope.

---

## 💚 Support

If these notes helped you prepare for AZ-305, there are a couple of ways to show it: ⭐ star this repo on GitHub so other candidates can find it, or 🤝 connect with me on LinkedIn.

<p>
  <a href="https://github.com/marcogrimaldi29/az-305-data-analytics"><img src="https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" /></a>
  <a href="https://www.linkedin.com/in/marco-grimaldi29/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyNSAweiIvPjwvc3ZnPg%3D%3D" alt="Connect on LinkedIn" /></a>
</p>

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*