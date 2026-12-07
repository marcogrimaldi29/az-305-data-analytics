---
layout: default
title: "06 — Azure IoT"
nav_order: 7
description: "Deep dive into Azure IoT — IoT Hub capabilities, protocols, device twins, Basic vs Standard tiers, message routing, Device Provisioning Service, IoT Central (retiring), IoT Edge, Azure IoT Operations, security, and common exam scenarios."
permalink: /06-azure-iot/
mermaid: true
---

# 📡 Azure IoT
{: .no_toc }

**Device connectivity, management, and telemetry ingestion at scale**
{: .fs-5 .fw-300 }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure IoT is a suite of services for connecting, monitoring, and managing IoT devices at scale, then routing device telemetry into analytics and action pipelines. The two main IoT platform services are:

- **Azure IoT Hub** — PaaS service for bidirectional device communication, routing, and management. Full developer control.
- **Azure IoT Central** — SaaS fully managed IoT application platform. Code-free device management and dashboards. **Retiring:** no new applications since **September 23, 2026**; existing apps run until **September 20, 2029**.

Additional supporting services include **Azure IoT Operations** (Arc-enabled edge data plane, GA), **Device Provisioning Service (DPS)**, **Azure Digital Twins**, **Azure Sphere** (OS-level device security), and **Azure IoT Edge** (local compute on devices).

```mermaid
flowchart LR
    subgraph Devices["IoT Devices & Edge"]
        D1["Device A\n(MQTT / AMQP / HTTPS)"]
        D2["Device B"]
        EDGE["IoT Edge Device\n(local modules)"]
    end
    subgraph Platform["Azure IoT Platform"]
        DPS["Device Provisioning\nService (DPS)"]
        HUB["Azure IoT Hub\n(device registry + routing)"]
        CENT["Azure IoT Central\n(SaaS platform)"]
    end
    subgraph Downstream["Downstream Processing"]
        EH["Event Hubs\n(built-in endpoint)"]
        SA["Stream Analytics"]
        FUNC["Azure Functions"]
        SB["Service Bus"]
        BLOB["Blob Storage"]
        ADX["Azure Data Explorer"]
    end
    D1 & D2 -->|register| DPS --> HUB
    EDGE --> HUB
    HUB --> EH
    HUB --> SA
    HUB --> FUNC
    HUB --> SB
    HUB --> BLOB
    CENT -.->|built on| HUB
```

---

## Azure IoT Hub

IoT Hub is a **fully managed PaaS service** that acts as a central message hub for bidirectional communication between an IoT application and its devices at scale.

### Core Capabilities

| Capability | Detail |
|------------|--------|
| **Device-to-Cloud (D2C)** | Devices send telemetry, file uploads, and reported property updates |
| **Cloud-to-Device (C2D)** | Back-end sends commands, desired property updates, direct methods |
| **Device Twin** | JSON document storing device metadata (reported + desired properties + tags) |
| **Direct Methods** | Synchronous RPC-style invocation of device-side functions |
| **File Upload** | Devices upload large files to Azure Blob Storage via IoT Hub-issued SAS tokens |
| **Device Registry** | Stores device identity and credentials for up to millions of devices |
| **Message Routing** | Route messages to different endpoints based on message body or properties |

### Protocols Supported

| Protocol | Notes |
|----------|-------|
| **MQTT** | Default IoT protocol; port 8883 (TLS) |
| **MQTT over WebSockets** | Port 443 |
| **AMQP** | Port 5671 |
| **AMQP over WebSockets** | Port 443 |
| **HTTPS** | Request-response only; no server-push |

> ⚠️ **Exam Caveat:** Devices behind firewalls that only allow outbound **port 443** should use **MQTT over WebSockets** or **AMQP over WebSockets** — not bare MQTT (port 8883).

### Device Twin

A JSON document in the cloud that represents the **desired state** (set by the back-end) and **reported state** (sent by the device), plus read-only **tags** (set by the back-end, invisible to the device).

```json
{
  "deviceId": "sensor-001",
  "tags": { "location": "Building-A", "floor": 3 },
  "properties": {
    "desired": { "telemetryInterval": 30 },
    "reported": { "telemetryInterval": 30, "firmware": "2.1.0" }
  }
}
```

> ⚠️ **Exam Caveat — Twin vs Direct Method vs C2D:**
> - **Device Twin desired properties** → persistent configuration changes (device picks up when it reconnects)
> - **Direct Methods** → immediate synchronous command (device must be online)
> - **Cloud-to-Device messages** → one-way commands with at-least-once delivery, no response

---

## IoT Hub Tiers

| Tier | Max Messages/Day (per unit) | Max Devices | Features |
|------|-----------------|-------------|---------|
| **Free** | 8,000 | 500 | Dev/test only; **cannot be upgraded** to a paid tier |
| **Basic (B1–B3)** | 400K – 300M | Unlimited | D2C telemetry, per-device identity, message routing + enrichments, Event Grid integration, **file upload**, DPS |
| **Standard (S1–S3)** | 400K – 300M | Unlimited | Everything in Basic **+ C2D messages, device & module twins, direct methods, IoT Edge, IoT Plug and Play, jobs** |

> ⚠️ **Exam Caveat — Basic vs Standard Tier:**
> - **Basic tier**: one-way, device-to-cloud. No Cloud-to-Device commands, **no device twins**, no Direct Methods, **no IoT Edge**. File upload *is* included.
> - **Standard tier**: Full bidirectional capabilities.
> - If the scenario requires **sending commands to devices**, **device state (twins)**, or **IoT Edge**, the answer is **Standard tier**.

### Units Scaling

Each tier supports multiple units (e.g., S1 × 10 = 4 million messages/day). Units scale linearly — you cannot mix tiers after creation.

> ⚠️ **Exam Caveat — Tier Upgrade:** You can upgrade from Basic to Standard, or scale up units, **without recreating** the IoT Hub (partition count stays the same). You **cannot downgrade** from Standard to Basic, and a **Free** hub cannot be upgraded at all.

---

## Message Routing

IoT Hub **Message Routing** sends incoming device messages to different endpoints based on filter conditions:

| Endpoint Type | Notes |
|--------------|-------|
| **Built-in (Event Hubs-compatible endpoint)** | Default; receives messages that match no route while the **fallback route** is enabled |
| **Azure Event Hubs** | Custom Event Hub namespace |
| **Azure Service Bus Queue/Topic** | For command-and-control patterns |
| **Azure Storage (Blob / ADLS Gen2)** | Archive telemetry directly |
| **Azure Cosmos DB** | Direct device-to-Cosmos write |
| **Microsoft Fabric Eventstreams** | Stream into Fabric Real-Time Intelligence |

Limits: up to **10 custom endpoints** and **100 routes** per paid hub.

Routing rules use a SQL-like condition on message properties or body:

```sql
temperatureAlert = true AND deviceType = 'sensor'
```

> ⚠️ **Exam Caveat — Routing vs Event Grid:** IoT Hub message routing **pushes** messages to a fixed set of endpoint types (IoT Hub needs write access to each endpoint); endpoints don't poll. It is designed for **telemetry**. For dynamic event-driven reactions (e.g., trigger a function when a device connects/disconnects), use **IoT Hub + Azure Event Grid** (IoT Hub publishes lifecycle events to Event Grid).

---

## Device Provisioning Service (DPS)

DPS enables **zero-touch, just-in-time provisioning** of devices to the right IoT Hub without manual registration, supporting factory-floor device enrollment at scale.

| Feature | Detail |
|---------|--------|
| **Attestation mechanisms** | X.509 certificates, TPM, Symmetric key |
| **Enrollment types** | Individual enrollment (one device) or Enrollment Group (many devices with shared certificate) |
| **Load balancing** | Can distribute devices across multiple IoT Hubs by weight or location |
| **Linked IoT Hubs** | One DPS can provision to multiple IoT Hubs |

> ⚠️ **Exam Caveat:** DPS is the answer for **large-scale device deployment** where devices must self-register at boot without pre-configuration. If the scenario mentions "zero-touch provisioning" or "factory enrollment", DPS is the right service.

---

## Azure IoT Central

IoT Central is a **fully managed, SaaS IoT application platform** that reduces the time to build, manage, and connect IoT solutions — without requiring IoT expertise.

> 🛑 **Retirement notice:** Microsoft announced on **September 23, 2026** that Azure IoT Central is "evolving". **New applications can no longer be created** from that date. Existing applications keep working until **September 20, 2029**. Microsoft recommends **IoT Hub + Device Provisioning Service + Microsoft Fabric** (plus **Azure Device Registry** where applicable) for new solutions. ([Learn](https://learn.microsoft.com/azure/iot-central/core/iot-central-evolution))

| Aspect | IoT Hub | IoT Central |
|--------|---------|-------------|
| **Type** | PaaS — developer-controlled | SaaS — managed application |
| **Device templates** | Manual SDK integration | ✅ Visual device templates |
| **Dashboards** | Build with external tools | ✅ Built-in dashboards |
| **Rules & actions** | Build with Stream Analytics / Functions | ✅ Built-in no-code rules |
| **Extensibility** | Full | Via data export + webhooks |
| **Customisation** | Full | Limited |
| **Best for** | Custom enterprise IoT solutions | Rapid deployment, non-dev teams |

> ⚠️ **Exam Caveat — IoT Central vs IoT Hub:** Older exam items answer "fastest time to production", "no custom code", or "operations team manages devices" with **IoT Central**. Because IoT Central no longer accepts new applications, a **new design** should use **IoT Hub + DPS**, with **Microsoft Fabric** (Real-Time Intelligence, dashboards) for analytics and visualization. If the scenario requires custom processing, full protocol control, or deep integration, the answer is **IoT Hub**.

---

## Azure IoT Edge

IoT Edge runs Azure services and custom logic **directly on IoT devices** as containerised modules, enabling local processing before sending data to the cloud.

| Feature | Detail |
|---------|--------|
| **Runtime** | Containerised modules (Docker-compatible) on the device |
| **Supported modules** | Stream Analytics, Functions, custom containers, AI models |
| **Connectivity** | Edge device appears as a single device to IoT Hub; leaf devices connect through it |
| **Offline capability** | ✅ Local processing continues if cloud connectivity is lost |
| **Use cases** | Local ML inference, data filtering before cloud ingestion, latency-sensitive control |
| **Tier requirement** | IoT Hub **Standard** |

### Azure IoT Operations

**Azure IoT Operations** (GA) is a unified data plane for the edge that runs on **Azure Arc-enabled Kubernetes**. It includes an MQTT broker, connectors (e.g., OPC UA) and data flows that send industrial data to Event Hubs or Microsoft Fabric. Think of it for **industrial / OT scenarios at the edge** managed through Azure Arc. IoT Edge is the classic per-device container runtime.

---

## Security

| Feature | Detail |
|---------|--------|
| **Per-device credentials** | SAS tokens or X.509 certificates per device |
| **Shared Access Policies** | Namespace-level SAS policies (e.g., `iothubowner`, `service`, `device`) |
| **Private Endpoints** | ✅ IoT Hub supports private endpoints for VNet isolation |
| **IP filtering** | Restrict inbound connections to specific IP ranges |
| **Defender for IoT** | Agentless and agent-based threat detection for OT/IoT devices |
| **TLS enforcement** | TLS 1.2 minimum |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Devices send telemetry only, no C2D needed, lowest cost | **IoT Hub Basic** tier |
| Send commands to devices, query device state | **IoT Hub Standard** tier |
| Device behind firewall — only port 443 allowed | **MQTT over WebSockets** |
| Set persistent configuration on a device | **Device Twin desired properties** |
| Immediate synchronous command to an online device | **Direct Method** |
| Zero-touch factory provisioning across multiple IoT Hubs | **Device Provisioning Service (DPS)** |
| No-code IoT solution, business user manages devices | **Azure IoT Central** for existing apps only (retiring) — new designs: **IoT Hub + DPS + Microsoft Fabric** |
| Upload large files from devices on the cheapest tier | **IoT Hub Basic** (file upload is included) |
| Industrial edge data plane on Arc-enabled Kubernetes | **Azure IoT Operations** |
| Local ML inference on device, offline resilience | **Azure IoT Edge** |
| Route temperature alerts to Service Bus, archive all to Blob | **IoT Hub Message Routing** (multiple endpoints) |
| React to device connect/disconnect events | **IoT Hub + Event Grid** (lifecycle events) |
| OT/industrial network device security monitoring | **Microsoft Defender for IoT** |

---

[← 05 — Azure Databricks](/az-305-data-analytics/05-azure-databricks/) | [07 — Feature Comparison →](/az-305-data-analytics/07-feature-comparison/)