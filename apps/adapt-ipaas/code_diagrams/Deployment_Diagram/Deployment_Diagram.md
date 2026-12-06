# C4 Deployment Diagram — ADAPT iPaaS

Based on the [C4 Model Deployment Diagram specification](https://c4model.com/diagrams/deployment), this document details how the **ADAPT iPaaS** software containers are mapped and allocated to physical and virtual infrastructure/environments.

The diagram is written in universal PlantUML package/component notation with explicit C4 styling to ensure 100% compatibility across all versions of PlantUML (local jars, remote servers, VS Code extensions) without relying on dynamic macros or external library dependencies.

---

## 🖼️ Rendered Diagram

![ADAPT iPaaS Deployment Diagram](./ADAPT_iPaaS_Deployment_Diagram.png)

---

## 📐 PlantUML Deployment Diagram

The PlantUML source file is located at:
[`code_diagrams/Deployment_Diagram/Deployment_Diagram.puml`](./Deployment_Diagram.puml)

```puml
@startuml ADAPT_iPaaS_Deployment_Diagram
skinparam roundcorner 8
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 12

' Forces clean 90-degree right-angle routing for all connection lines
skinparam linetype ortho

package "Deployment: Client Workstation / Browser [Windows / macOS / Linux]" as user_device {
    package "Web Browser [Chrome, Firefox, Safari, Edge]" as web_browser {
        rectangle "Single-Page Application\n[Next.js / React 19 Client]\n\nProvides administrative dashboards,\nreal-time metrics, and transaction views." as spa #1168BD;text:white
    }
}

package "Deployment: Host Application Server [On-Premise VM or Cloud Server]" as app_server {
    package "Node.js Runtime [Node.js v20+ / Next.js Server]" as node_runtime {
        rectangle "ADAPT iPaaS Application & API Engine\n[Next.js 16 App Router]\n\nHandles API routing (/api/ingest, /api/request),\nconsent checking, and webhook dispatching." as api_server #1168BD;text:white
    }
    
    package "Go Runtime Worker [Go 1.21+ Binary]" as go_runtime {
        rectangle "Go High-Performance Mapper\n[Go Service (go-mapper)]\n\nAlgorithmic schema transformer for\nHL7v2 and FHIR R4 fallback mappings." as go_mapper #1168BD;text:white
    }
}

package "Deployment: Cloud Managed Services [Supabase PaaS / AWS]" as supabase_cloud {
    package "PostgreSQL Database Cluster [PostgreSQL 15+]" as db_cluster {
        database "Transaction & Audit Database\n[Supabase PostgreSQL]\n\nPersists audit logs and staging\ntransaction states." as staging_db #2A6496;text:white
    }
}

package "Deployment: Local AI Inference Server [On-Premise GPU Node]" as local_ai_cluster {
    package "Ollama / vLLM Runtime [Linux GPU Server]" as local_ai_runtime {
        rectangle "Local LLM Engine\n[Llama 3 / Mistral Local Model]\n\nPerforms offline semantic translation and\nhealth schema bridging." as local_ai_api #2E7D32;text:white
    }
}

package "Deployment: Healthcare Facility A [Hospital Site LAN / DMZ]" as hospital_facility {
    package "iHOMIS Hospital Server [Windows / Linux Server]" as ihomis_server {
        rectangle "iHOMIS Plus / EMR System\n[Hospital Information System]\n\nSends HL7v2 records and\nconsumes ingested records via webhooks." as ihomis_app #2E7D32;text:white
    }
}

package "Deployment: Healthcare Facility B [Rural Health Unit / Clinic LAN]" as rhu_facility {
    package "WAH Clinic Server [On-Premises / Cloud Server]" as wah_server {
        rectangle "WAH Primary Care EHR System\n[Clinic EHR Application]\n\nSends FHIR R4 resources and\nreceives hospital updates via webhooks." as wah_app #2E7D32;text:white
    }
}

spa --> api_server : "Sends admin actions & reads metrics\n[HTTPS / JSON on Port 443/3000]"

ihomis_app --> api_server : "Ingests HL7v2 / Requests data\n[HTTPS / REST (POST /api/ingest)]"
wah_app --> api_server : "Ingests FHIR R4 / Requests data\n[HTTPS / REST (POST /api/ingest)]"

api_server --> ihomis_app : "Dispatches converted payloads to webhook\n[HTTPS / REST (POST /api/webhook)]"
api_server --> wah_app : "Dispatches converted payloads to webhook\n[HTTPS / REST (POST /api/webhook)]"

api_server --> staging_db : "Reads/writes transaction states\n[PostgreSQL Protocol / Supabase SDK]"

api_server --> local_ai_api : "Invokes local semantic LLM mapping\n[Local REST API / Ollama Port 11434]"

api_server --> go_mapper : "Executes syntactic fallback mapping\n[Local Inter-process / HTTP (localhost)]"

@enduml
```

---

## 🛠️ Mapping Table: Deployment Nodes to Containers

| Deployment Node | Technology / Infrastructure | Deployed Container | Purpose & Interactions |
| :--- | :--- | :--- | :--- |
| **Client Workstation / Browser** | Modern Web Browser (Edge/Chrome/Safari) | `Single-Page Application (SPA)` | Admin dashboard for health data transaction monitoring, logs, metrics, and consent review. |
| **Application Host Server** | Node.js Runtime Environment (Node.js 20+) | `ADAPT iPaaS Application & API Engine` | Executes Next.js 16 App Router handlers (`/api/ingest`, `/api/request`, `/api/metrics`, `/api/decline`, `/api/auth`). |
| **Application Host Server** | Go Runtime Environment (Go 1.21+) | `Go High-Performance Mapper` | Local standalone worker (`go-mapper/main.go`) executing high-throughput HL7 $\leftrightarrow$ FHIR algorithmic transformations. |
| **Supabase Cloud Services** | PostgreSQL 15+ Cluster | `Transaction & Audit Database` | Stores transaction logs across the bronze/silver/gold pipeline, quarantine states, and user sessions. |
| **Local AI Inference Server** | Ollama / vLLM Runtime (Linux GPU Node) | `Local LLM Engine` | On-premise local inference node (Ollama / Llama 3 / Mistral) for secure, offline semantic translation. |
| **Hospital Facility (iHOMIS)** | Hospital Network / Windows / Linux | `iHOMIS Plus / EMR System` | Hospital EMR triggering ingestion requests and receiving FHIR-to-HL7 transformed messages via webhook. |
| **Primary Care Facility (WAH)** | RHU Network / Clinic Server | `WAH Primary Care EHR System` | Clinic EHR posting FHIR R4 resources and consuming HL7-to-FHIR responses via webhook. |
