# **Lakehouse Data Platform – Reference Architecture**

Given your requirements, I recommend building a **multi-engine, metadata-centric Lakehouse Data Platform**.

The central architectural principle is:

> Build your own Data Platform as the control plane. Use Apache Iceberg as the table format, Apache Polaris as the catalog, S3 as the storage layer, and integrate Dremio, Trino, Spark and Flink as independent execution engines.

This architecture supports both internal enterprise deployments and external multi-tenant SaaS customers.

It also avoids locking your platform into Dremio, Trino, or any particular compute engine.

## **1. Architecture objectives**

Your platform should provide five capabilities:

| Capability               | What it provides                                          |
| ------------------------ | --------------------------------------------------------- |
| Data Management          | Catalog, namespace, table, schema and snapshot management |
| Data Access              | SQL query, JDBC, REST API and Arrow Flight SQL            |
| Data Engineering         | Ingestion, transformation, compaction and maintenance     |
| Data Governance          | Identity, permissions, audit, lineage and data isolation  |
| Data Platform Operations | Monitoring, orchestration, billing and tenant management  |

I would divide the system into four architectural layers:

1. **Control Plane:** Your proprietary platform services.
2. **Metadata Plane:** Polaris and Iceberg metadata.
3. **Compute Plane:** Dremio, Trino, Spark and Flink.
4. **Storage Plane:** S3-compatible object storage.

This separation is particularly valuable when you eventually support different customers with different query engines and infrastructure.

## **2. Overall system architecture**

## **Data Platform**

Internal users · External customers · BI tools · Applications

Web Console

REST API

SDK / CLI

JDBC / SQL

## **1. Control Plane – Your Services**

**Tenant & Identity**

Organizations, users, RBAC

**Catalog Management**

Catalog, namespace, table

**Metadata Service**

Schema, snapshot, manifest

**Query Gateway**

Engine routing, SQL API

**Governance**

Policies, audit, lineage

**Job Orchestrator**

Ingestion, maintenance

**Engine Manager**

Engine registration, lifecycle

**Usage & Billing**

Quota, metering, cost

Iceberg REST API · Catalog API · Internal service APIs

## **2. Metadata Plane**

**Apache Polaris**

Catalog · Namespaces · Tables · Credentials

**Iceberg Metadata**

Schemas · Snapshots · Manifests

## **3. Compute Plane – Pluggable Engines**

**Dremio**

Interactive SQL · BI

**Trino**

Distributed SQL · Federation

**Apache Spark**

ETL · Batch processing

**Apache Flink**

Streaming · CDC

## **4. Storage Plane**

**Apache Iceberg + Parquet**

AWS S3 · S3-compatible object storage

An important design detail: the compute engines should use Polaris directly as their Iceberg catalog where supported. Your Control Plane manages catalog operations, but should not become a proxy for every metadata operation performed by every query engine.

## **3. Component responsibilities and technology choices**

I recommend a Java-centric control plane, with independent data-processing components.

### **3.1 Control Plane – services you develop**

These services are your actual product. They should remain independent of Dremio, Trino, Spark and Flink.

| Service            | Main responsibilities                      | Recommended technology |
| ------------------ | ------------------------------------------ | ---------------------- |
| API Gateway        | Routing, rate limiting, API authentication | Spring Cloud Gateway   |
| Tenant Service     | Organizations, projects, tenant isolation  | Spring Boot            |
| Identity Service   | Users, roles, permissions, OAuth2          | Keycloak               |
| Catalog Service    | Catalog and namespace lifecycle            | Spring Boot + Polaris  |
| Metadata Service   | Schema, snapshot, manifest inspection      | Iceberg Java API       |
| Query Gateway      | Query submission and engine routing        | Spring Boot            |
| Engine Manager     | Engine registration and health             | Spring Boot            |
| Job Service        | Maintenance and ingestion orchestration    | Spring Boot + Temporal |
| Governance Service | Access policies, audit, lineage            | Spring Boot            |
| Usage Service      | Query metering, quotas and billing         | Spring Boot            |

My preference is to begin with a modular monolith for the management services, then split independently scaling components into microservices when necessary.

There is no need to start with ten independently deployed Spring Boot applications.

### **3.2 Metadata Plane**

[Apache Polaris Becomes Top-Level Project | Christian Kleinerman posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/zwqrUC2v_yrX5Omq_rEdtO-LANGbXsQdpmKSNmNt5bT7BXM7POkqNnr8EW07dqFn-a-UO6GYtbu3N-yofDXFZpOV7Rb-jUCEbStCTTXNrMbBK-_8nBWAn8JCHHg2ubicfPOHr-DLrrrbSCrJye5BpuDaTHAfd_egtiB2JbfHpfU?purpose=inline)

**Apache Polaris**

The authoritative catalog service.

- Catalog and namespace management
- Iceberg table registration
- Table commit coordination
- Catalog authorization and credential vending

[Apache Iceberg Icon | Dashboard Icons](https://images.openai.com/static-rsc-4/KKxU2RyApH_xql380suh_-LbsHpxZdBVLSjeGNXJnOgFnN08XPzHUT2KAUq775vs4zPQj8NkvnZqoK8HAXnPTFU-3lLl9K9cADND0XnpZIkLVNBrg6g_kD6EghA_ez8zs1pfTLIr1e5CPUQakU5CbBIeYW2NqJus3on_ljqiZR4?purpose=inline)

**Apache Iceberg**

The open table format.

- Schema evolution
- Snapshot management
- Manifest management
- Time travel
- ACID transactions

One important design decision: **Polaris should be the source of truth for catalog state.**

Your Metadata Service should provide a convenient business API over Polaris and Iceberg, not create another competing metadata repository.

For example:

- Catalog and namespace state → Polaris.
- Table metadata and snapshots → Iceberg metadata.
- Business descriptions, tags and ownership → Your platform database.
- Physical files → S3.

For snapshot and manifest inspection, use the Iceberg Java API rather than trying to duplicate Iceberg metadata parsing.

### **3.3 Compute Plane**

I recommend supporting four engines, but not implementing all four simultaneously.

[Data, Analytics & AI with Dremio](https://images.openai.com/static-rsc-4/l8NarbZVf-DG8UWCxmUVoT9buwdkVbDWpQJ5LCqLdrX60hXyP7CvDVSoSWIHhDlwWQDwrQH1pC8a4TiHLfzENnv9sIa5Mx-aci2_qeEjZUSeFwjGh5Vek4Bj6NneE_kTUFYKQgF--rAD5sLqEfJbt-DGG9NJ60UQY4iuZSCeFN4?purpose=inline)

**Dremio**

Primary use: Interactive analytics, data virtualization, semantic views and BI.

Integration: Iceberg REST Catalog, JDBC, ODBC and Arrow Flight SQL.

[Trino | Databurst Data Engineering Wiki](https://images.openai.com/static-rsc-4/AsZ0MrYjckUBNGcagP0EGk37jkxwTKZnM6crt4TfS2hC-nNvnhlw3BKsL2c4GuYKEOGyCgbP2sriLok6IkuJ28i8LcOyJUQ1OvjT4jDQ_eA1fQhetKcviJL9-n2eEz46q8piabxesW_2RfoyChs3ngw_N4gXrtYRAAxmQnUwPhw?purpose=inline)

**Trino**

Primary use: General-purpose distributed SQL query engine.

Integration: Iceberg REST Catalog, JDBC and REST API.

I would make this your first production query engine.

[Apache Spark Architecture Explained](https://images.openai.com/static-rsc-4/Ld1ujnd0gwlrmHmfMddqGJT3iUmZm3HK6IK33JsUkpqhTv8T9KgDuQqOLTuuuVdIaHryf-i4yTgMcxgNT1eqiNzXq0lPnVwGV3Qy7zy0U9drLCcgu0ztvn2A0S2DVV_pyVlWV0SCrbHklN7mFoec3OGrNtDuNTCldS8RGkh3y3M?purpose=inline)

**Apache Spark**

Primary use: Large-scale batch processing, ETL, backfills, compaction and data transformation.

Integration: Iceberg Spark Catalog and Polaris REST Catalog.

[I had the honor of designing this Apache squirrel for an Apache product named Flink.](https://images.openai.com/static-rsc-4/H_dnOI45WeGfuZbJNO8CxqQcbNNM4UiInwrHtdq_XsbXM_ji6kB5fD2wO3s7ksp8E7REK688zfj3mx_JNYpZnJeO2vtAvOzuwHllWNxmCdJatFeE8i2rEFh9sRO65BOXnMXMSui3nK5wiTHUy1GXjxHGJg7HAHJvXXzR9GDItsg?purpose=inline)

**Apache Flink**

Primary use: Streaming ingestion, CDC and near-real-time processing.

Integration: Iceberg Flink connector and Polaris.

Why Trino first?

Because it provides a relatively straightforward way to expose distributed SQL over Iceberg without tying your initial product to Dremio licensing.

Polaris explicitly targets interoperability across Spark, Flink, Trino and Dremio.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+2



### **3.4 Storage Plane**

For your AWS deployment:

| Component        | Recommendation              |
| ---------------- | --------------------------- |
| Object storage   | AWS S3                      |
| Table format     | Apache Iceberg v2 initially |
| File format      | Parquet                     |
| Metadata catalog | Apache Polaris              |
| Control database | PostgreSQL                  |
| Cache            | Redis                       |
| Event messaging  | Kafka, when needed          |

Use Iceberg v2 initially to maximize interoperability across engines. Evaluate v3 later after validating the exact features and connector versions supported by all your engines.

## **4. API design – your platform's most important interface**

I would design your APIs around five domains.

Use REST/JSON for management APIs and native engine protocols for query execution.

Base URL:

```
https://api.example.com/v1
```

### **4.1 Catalog Management API**

This is the foundation of your platform.

| Method | Endpoint                    | Purpose               |
| ------ | --------------------------- | --------------------- |
| POST   | `/catalogs`                 | Create catalog        |
| GET    | `/catalogs`                 | List catalogs         |
| GET    | `/catalogs/{id}`            | Get catalog           |
| DELETE | `/catalogs/{id}`            | Delete catalog        |
| POST   | `/catalogs/{id}/namespaces` | Create namespace      |
| GET    | `/catalogs/{id}/namespaces` | List namespaces       |
| GET    | `/namespaces/{id}/tables`   | List tables           |
| POST   | `/namespaces/{id}/tables`   | Register/create table |
| DELETE | `/tables/{id}`              | Drop table            |

Example:

```
POST /v1/catalogs
Content-Type: application/json
```

```
{
  "name": "sales_catalog",
  "storage": {
    "type": "s3",
    "bucket": "company-data",
    "region": "us-east-1",
    "warehouse": "s3://company-data/warehouse/"
  },
  "catalogProvider": "polaris"
}
```

Your Catalog Service should:

1. Authenticate the caller.
2. Resolve the tenant.
3. Validate permissions and quotas.
4. Create the catalog in Polaris.
5. Save business metadata in PostgreSQL.
6. Return your platform's catalog ID.

Notice that your API uses a stable platform ID rather than exposing Polaris internal identifiers as the public contract.

### **4.2 Table Metadata API**

Your platform should provide metadata inspection without requiring users to understand Iceberg internals.

| Method | Endpoint                              | Purpose               |
| ------ | ------------------------------------- | --------------------- |
| GET    | `/tables/{id}`                        | Table information     |
| GET    | `/tables/{id}/schema`                 | Current schema        |
| GET    | `/tables/{id}/snapshots`              | Snapshot list         |
| GET    | `/tables/{id}/snapshots/{snapshotId}` | Snapshot details      |
| GET    | `/tables/{id}/manifests`              | Manifest list         |
| GET    | `/tables/{id}/partitions`             | Partition information |
| GET    | `/tables/{id}/history`                | Table history         |
| POST   | `/tables/{id}/expire-snapshots`       | Expire old snapshots  |
| POST   | `/tables/{id}/rewrite-data-files`     | Compact data files    |
| POST   | `/tables/{id}/remove-orphan-files`    | Clean orphan files    |

Example:

```
GET /v1/tables/table-123/snapshots
```

```
{
  "tableId": "table-123",
  "snapshots": [
    {
      "snapshotId": 123456789,
      "parentSnapshotId": 123456788,
      "timestamp": "2026-12-13T10:00:00Z",
      "operation": "append",
      "manifestList": "s3://company-data/metadata/snap-123.avro"
    }
  ]
}
```

For maintenance APIs, return a job ID rather than keeping the HTTP connection open.

### **4.3 Query API**

This is where you abstract multiple query engines.

| Method | Endpoint                | Purpose                |
| ------ | ----------------------- | ---------------------- |
| POST   | `/queries`              | Submit SQL             |
| GET    | `/queries/{id}`         | Query status           |
| GET    | `/queries/{id}/results` | Retrieve results       |
| DELETE | `/queries/{id}`         | Cancel query           |
| GET    | `/engines`              | List available engines |
| POST   | `/engines`              | Register engine        |
| GET    | `/engines/{id}/health`  | Engine health          |

Example:

```
POST /v1/queries
```

```
{
  "catalog": "sales_catalog",
  "engine": "trino",
  "sql": "SELECT COUNT(*) FROM sales.orders",
  "timeoutSeconds": 60,
  "resultFormat": "arrow"
}
```

Response:

```
{
  "queryId": "query-001",
  "engine": "trino",
  "status": "SUBMITTED"
}
```

I recommend supporting three engine-selection modes:

- `explicit`: Customer chooses Dremio, Trino, etc.
- `automatic`: Your Query Gateway selects an eligible engine.
- `workload`: Route based on workload type, SLA and resource availability.

Do not initially attempt to translate arbitrary SQL between engines. SQL dialects differ. Route the original SQL to a compatible engine and report engine-specific errors consistently.

### **4.4 Governance API**

| Endpoint        | Purpose              |
| --------------- | -------------------- |
| `/tenants`      | Tenant management    |
| `/users`        | User management      |
| `/roles`        | Role management      |
| `/permissions`  | Resource permissions |
| `/policies`     | Data access policies |
| `/audit-events` | Audit history        |
| `/lineage`      | Data lineage         |

An important distinction:

Polaris authorization and your platform's business authorization are related but not identical.

Your platform needs its own authorization layer for tenant ownership, projects, billing, APIs and business operations.

### **4.5 Job and Maintenance API**

| Endpoint                        | Purpose             |
| ------------------------------- | ------------------- |
| `/jobs`                         | List jobs           |
| `/jobs/{id}`                    | Job details         |
| `/jobs/{id}/cancel`             | Cancel job          |
| `/maintenance/compact`          | Start compaction    |
| `/maintenance/expire-snapshots` | Snapshot expiration |
| `/maintenance/orphan-files`     | Orphan file cleanup |

These operations should be asynchronous and observable.

## **5. Multi-engine integration architecture**

This is arguably the most important part of your architecture.

Your platform must avoid engine-specific dependencies in its core business logic.

I recommend using an adapter architecture.

**Query Gateway**

Common QueryRequest / QueryResponse interface

**Dremio Adapter**

JDBC / Flight SQL

**Trino Adapter**

Trino REST / JDBC

**Spark Adapter**

Spark Connect / Jobs API

**Flink Adapter**

SQL Gateway / Jobs API

Iceberg REST Catalog

**Apache Polaris**

One catalog interface for all compatible engines

**S3 + Iceberg**

### **Java interface design**

For your Spring Boot implementation:

```

public interface QueryEngineAdapter {

    String getEngineType();

    boolean isHealthy();

    QuerySubmission submit(QueryRequest request);

    QueryStatus getStatus(String queryId);

    QueryResult getResults(
        String queryId,
        int pageSize,
        String pageToken
    );

    void cancel(String queryId);
}

```

Each engine implements the same interface.

For example:

```
query/
├── QueryGateway.java
├── QueryRouter.java
├── QueryRequest.java
├── QueryResponse.java
├── adapter/
│   ├── QueryEngineAdapter.java
│   ├── DremioAdapter.java
│   ├── TrinoAdapter.java
│   ├── SparkAdapter.java
│   └── FlinkAdapter.java
└── model/
    ├── QueryStatus.java
    └── QueryResult.java
```

For Spark and Flink, the adapter should primarily submit and monitor jobs, rather than pretending that they behave exactly like interactive SQL engines.

### **Engine capability registry**

Not all engines support the same features.

Maintain a capability registry:

| Capability      | Dremio  | Trino  | Spark                      | Flink                 |
| --------------- | ------- | ------ | -------------------------- | --------------------- |
| Interactive SQL | Yes     | Yes    | Yes, with suitable service | Yes, with SQL Gateway |
| Batch ETL       | Limited | No     | Yes                        | Yes                   |
| Streaming       | No      | No     | Yes                        | Yes                   |
| Iceberg reads   | Yes     | Yes    | Yes                        | Yes                   |
| Iceberg writes  | Yes     | Yes    | Yes                        | Yes                   |
| BI connectivity | Strong  | Strong | Limited                    | Limited               |

These are broad architectural capabilities; actual support depends on connector and engine versions.

For example, your router should not send a streaming CDC workload to Trino merely because Trino is healthy.

## **6. Multi-tenancy design**

Because your target includes both internal enterprise users and external SaaS customers, multi-tenancy must be part of the initial design.

I recommend three isolation levels.

| Level   | Isolation                                            | Suitable for                    |
| ------- | ---------------------------------------------------- | ------------------------------- |
| Level 1 | Logical tenant isolation                             | Development and small customers |
| Level 2 | Separate catalog, namespace and IAM policies         | Standard enterprise customers   |
| Level 3 | Separate Polaris deployment, S3 boundary and compute | Large or regulated customers    |

### **Recommended tenant hierarchy**

```
Organization
  └── Project
       └── Catalog
            └── Namespace
                 └── Table
                      └── Snapshots
```

Example:

```
Organization: company_a
  Project: analytics
    Catalog: sales_catalog
      Namespace: sales
        orders
        customers
      Namespace: marketing
        campaigns

Organization: company_b
  Project: analytics
    Catalog: sales_catalog
      Namespace: sales
        orders
```

Although both customers can use the same catalog name, they must not share the same physical catalog identity or authorization boundary.

### **Physical storage isolation**

I would use:

```
s3://data-platform/
    tenant-a/
        project-analytics/
            warehouse/
    tenant-b/
        project-analytics/
            warehouse/
```

For larger customers:

```
s3://tenant-a-data/
s3://tenant-b-data/
```

Use separate IAM roles and bucket policies. Avoid relying exclusively on application-level checks to prevent cross-tenant S3 access.

### **Authentication and authorization**

Recommended approach:

- Keycloak: User identity and OAuth2/OIDC.
- Your platform: Tenant and business-level RBAC.
- Polaris: Catalog-level authorization and storage credential vending.
- S3 IAM: Physical storage access boundaries.
- Query engines: Engine-level authentication and execution policies.

A critical security requirement: query execution must use credentials scoped to the requesting tenant. Never give a shared engine a permanent, unrestricted S3 credential and assume the Query Gateway will enforce all isolation.

For high-isolation customers, consider separate compute deployments too.

## **7. Data lifecycle and operational workflows**

Your platform needs to manage the entire lifecycle of an Iceberg table.

I recommend defining five standard workflows.

### **Workflow A – Create a table**

PostgreSQLAWS S3PolarisData Platform APIUserPostgreSQLAWS S3PolarisData Platform APIUser#chatgpt-mermaid-\_r_2is\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_2is\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2is\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2is\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_2is\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2is\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_2is\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_2is\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_2is\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_2is\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_2is\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_2is\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2is\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2is\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;}#chatgpt-mermaid-\_r_2is\_ p{margin:0;}#chatgpt-mermaid-\_r_2is\_ .actor{stroke:rgb(31, 78, 148);fill:rgb(9, 23, 44);stroke-width:1;}#chatgpt-mermaid-\_r_2is\_ rect.actor.outer-path[data-look="neo"]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ rect.note[data-look="neo"]{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ text.actor>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2is\_ .actor-line{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2is\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r_2is\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2is\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2is\_ [id$="-arrowhead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2is\_ .sequenceNumber{fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_2is\_ [id$="-sequencenumber"]{fill:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2is\_ [id$="-crosshead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2is\_ .messageText{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2is\_ .labelBox{stroke:rgba(255, 255, 255, 0.15);fill:rgb(0, 0, 0);filter:none;}#chatgpt-mermaid-\_r_2is\_ .labelText,#chatgpt-mermaid-\_r_2is\_ .labelText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2is\_ .loopText,#chatgpt-mermaid-\_r_2is\_ .loopText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2is\_ .sectionTitle,#chatgpt-mermaid-\_r_2is\_ .sectionTitle>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2is\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(255, 255, 255, 0.15);fill:rgba(255, 255, 255, 0.15);}#chatgpt-mermaid-\_r_2is\_ .note{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_2is\_ .noteText,#chatgpt-mermaid-\_r_2is\_ .noteText>tspan{fill:rgb(237, 237, 237);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r_2is\_ .activation0{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_2is\_ .activation1{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_2is\_ .activation2{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_2is\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r_2is\_ .actorPopupMenuPanel{position:absolute;fill:rgb(9, 23, 44);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r_2is\_ .actor-man circle,#chatgpt-mermaid-\_r_2is\_ line{fill:rgb(9, 23, 44);stroke-width:2px;}#chatgpt-mermaid-\_r_2is\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_2is\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_2is\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_2is\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_2is\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_2is\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_2is\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2is\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;}Create tableValidate tenant and permissionsCreate table / namespaceManage Iceberg metadataTable metadataSave business metadataTable created

Important: table creation and PostgreSQL updates are not one distributed transaction. Use an idempotent workflow with an operation record, retries and reconciliation.

### **Workflow B – Query a table**

S3PolarisTrino/DremioRouterQuery GatewayUserS3PolarisTrino/DremioRouterQuery GatewayUser#chatgpt-mermaid-\_r_2it\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_2it\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2it\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_2it\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_2it\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_2it\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_2it\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_2it\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_2it\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_2it\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_2it\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_2it\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2it\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2it\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;font-size:16px;}#chatgpt-mermaid-\_r_2it\_ p{margin:0;}#chatgpt-mermaid-\_r_2it\_ .actor{stroke:rgb(31, 78, 148);fill:rgb(9, 23, 44);stroke-width:1;}#chatgpt-mermaid-\_r_2it\_ rect.actor.outer-path[data-look="neo"]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ rect.note[data-look="neo"]{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ text.actor>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2it\_ .actor-line{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_2it\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r_2it\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2it\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2it\_ [id$="-arrowhead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2it\_ .sequenceNumber{fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_2it\_ [id$="-sequencenumber"]{fill:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2it\_ [id$="-crosshead"] path{fill:rgb(154, 154, 154);stroke:rgb(154, 154, 154);}#chatgpt-mermaid-\_r_2it\_ .messageText{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2it\_ .labelBox{stroke:rgba(255, 255, 255, 0.15);fill:rgb(0, 0, 0);filter:none;}#chatgpt-mermaid-\_r_2it\_ .labelText,#chatgpt-mermaid-\_r_2it\_ .labelText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2it\_ .loopText,#chatgpt-mermaid-\_r_2it\_ .loopText>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2it\_ .sectionTitle,#chatgpt-mermaid-\_r_2it\_ .sectionTitle>tspan{fill:rgb(237, 237, 237);stroke:none;}#chatgpt-mermaid-\_r_2it\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(255, 255, 255, 0.15);fill:rgba(255, 255, 255, 0.15);}#chatgpt-mermaid-\_r_2it\_ .note{stroke:rgb(58, 132, 63);fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_2it\_ .noteText,#chatgpt-mermaid-\_r_2it\_ .noteText>tspan{fill:rgb(237, 237, 237);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r_2it\_ .activation0{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_2it\_ .activation1{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_2it\_ .activation2{fill:rgb(48, 48, 48);stroke:hsl(0, 0%, 8.8235294118%);}#chatgpt-mermaid-\_r_2it\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r_2it\_ .actorPopupMenuPanel{position:absolute;fill:rgb(9, 23, 44);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r_2it\_ .actor-man circle,#chatgpt-mermaid-\_r_2it\_ line{fill:rgb(9, 23, 44);stroke-width:2px;}#chatgpt-mermaid-\_r_2it\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_2it\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_2it\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_2it\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_2it\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_2it\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_2it\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_2it\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica,Apple Color Emoji,Arial,sans-serif,Segoe UI Emoji,Segoe UI Symbol;}Submit SQLAuthenticate and authorizeSelect engineSubmit SQLLoad Iceberg metadataTable metadata and credentialsRead Parquet filesDataQuery resultsResults

Your Query Gateway should also capture:

- Tenant ID
- User ID
- Engine ID
- Query ID
- Execution duration
- Bytes scanned
- Rows returned
- Query status
- Estimated or actual compute consumption

This information becomes the foundation for billing and performance analytics.

### **Workflow C – Schema evolution**

For example, a customer wants to add a column:

```
ALTER TABLE sales.orders
ADD COLUMN discount_amount DECIMAL(18,2);
```

The operation should be executed by an engine or Iceberg-compatible writer using the catalog's commit protocol.

Your platform then:

1. Detects the successful table change.
2. Reads the updated Iceberg schema.
3. Updates its business metadata index.
4. Records the schema version and audit event.
5. Notifies downstream consumers if necessary.

Do not independently edit Iceberg metadata JSON files.

### **Workflow D – Snapshot maintenance**

Your Job Service schedules maintenance:

```
Maintenance Scheduler
       |
       v
   Job Service
       |
       v
   Spark Adapter
       |
       v
   Iceberg Maintenance
       |
       +-- Rewrite data files
       +-- Expire snapshots
       +-- Remove orphan files
```

You can also implement maintenance using Iceberg's Java API or engine-native procedures.

Make sure orphan-file cleanup has an appropriate retention period and safety checks. Never run it concurrently with active writers without a safe coordination strategy.

### **Workflow E – Data ingestion**

I recommend:

```
Source Systems
     |
     v
Ingestion Service
     |
     +---- Batch ---> Spark
     |
     +---- CDC -----> Flink
                         |
                         v
                    Apache Polaris
                         |
                         v
                     Iceberg
                         |
                         v
                       S3
```

The ingestion layer should be independently replaceable. Your platform should manage ingestion jobs rather than implement every source connector itself.

## **8. Recommended technology stack**

Here is the stack I would choose for your first production-oriented implementation.

| Layer             | Technology                                 | Priority           |
| ----------------- | ------------------------------------------ | ------------------ |
| Backend           | Java 21 + Spring Boot 3.x                  | Essential          |
| API Gateway       | Spring Cloud Gateway                       | Essential          |
| Authentication    | Keycloak                                   | Essential          |
| Catalog           | Apache Polaris                             | Essential          |
| Table format      | Apache Iceberg                             | Essential          |
| Storage           | AWS S3                                     | Essential          |
| Database          | PostgreSQL                                 | Essential          |
| SQL engine        | Trino                                      | Essential          |
| SQL analytics     | Dremio                                     | Optional           |
| Batch processing  | Apache Spark                               | Phase 2            |
| Streaming         | Apache Flink                               | Phase 3            |
| Job orchestration | Temporal                                   | Phase 2            |
| Messaging         | Kafka                                      | Phase 2            |
| Cache             | Redis                                      | Optional initially |
| Monitoring        | Prometheus + Grafana                       | Essential          |
| Logging           | OpenTelemetry + Loki                       | Recommended        |
| Deployment        | Docker Compose initially, Kubernetes later | Essential          |

### **Why Java + Spring Boot?**

It makes sense for your platform because:

- Polaris and Iceberg have Java ecosystems.
- You can use Iceberg Java APIs for metadata inspection.
- Spring Boot provides mature REST, security and dependency-injection support.
- Your engine adapters can be developed independently.
- You can eventually expose selected services through MCP.

One architectural warning: don't use PostgreSQL as a second Iceberg catalog.

PostgreSQL stores your platform's business metadata, while Polaris stores catalog state and coordinates Iceberg table operations.

A possible PostgreSQL schema:

```
platform_db
│
├── tenants
├── projects
├── catalogs
├── resources
├── users
├── roles
├── permissions
├── engines
├── engine_capabilities
├── query_history
├── jobs
├── audit_events
└── billing_records
```

For large-scale query history and usage metrics, eventually move analytical event storage out of your transactional PostgreSQL database.

## **9. Deployment architecture**

I would use two deployment profiles.

**Profile A – Development / POC**

Start here

**Docker Compose**

```
docker-compose
├── platform-api
├── platform-worker
├── keycloak
├── postgres
├── polaris
├── trino
├── dremio (optional)
├── minio (local testing)
└── prometheus
```

Use MinIO for local S3-compatible testing; use AWS S3 for cloud integration tests.

**Profile B – Production**

Target architecture

**AWS + Kubernetes**

```
AWS
├── EKS
│   ├── API Gateway
│   ├── Platform Services
│   ├── Polaris
│   ├── Trino Coordinator
│   ├── Trino Workers
│   ├── Spark Jobs
│   └── Flink Jobs
│
├── RDS PostgreSQL
├── S3 Data Lake
├── MSK / Kafka
├── ElastiCache
└── CloudWatch / Prometheus
```

For production, separate control-plane availability from compute-plane availability. A temporary Trino outage should not prevent users from managing catalogs or inspecting metadata.

Also avoid deploying every customer's compute engine inside the same Kubernetes namespace with unrestricted access to every S3 bucket.

## **10. Important Dremio integration decision**

Since you've already deployed Dremio Community Edition 26.0.5, I would not make Dremio a mandatory dependency.

There is an important compatibility distinction:

- Apache Polaris lists Dremio OSS among engines supporting its REST catalog ecosystem.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

  GitHub

- Dremio's current edition matrix marks the external Iceberg REST Catalog connector unavailable in Community 26.0+, but available in Enterprise 26.1.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://docs.dremio.com\&sz=32)

  Dremio Documentation



This means you should verify the exact Dremio build and connector capabilities before designing around this integration.

My proposed strategy:

| Environment              | Query engine                    |
| ------------------------ | ------------------------------- |
| Local development        | Trino                           |
| First production release | Trino                           |
| Enterprise analytics     | Dremio Enterprise, if justified |
| Batch processing         | Spark                           |
| Streaming                | Flink                           |

You can still evaluate Dremio Community as an independent analytics engine, but don't make it your only way to access Polaris-managed tables.

Relevant documentation:

- [Apache Polaris](https://polaris.apache.org/?utm_source=chatgpt.com)
- [Iceberg REST Catalog specification](https://iceberg.apache.org/rest-catalog-spec/?utm_source=chatgpt.com)
- [Polaris + Trino integration](https://polaris.apache.org/guides/trino/?utm_source=chatgpt.com)
- [Dremio edition comparison](https://docs.dremio.com/editions/?utm_source=chatgpt.com)
- [Dremio Iceberg REST Catalog integration](https://docs.dremio.com/current/data-sources/lakehouse-catalogs/iceberg-rest-catalog/?utm_source=chatgpt.com)

## **11. Implementation roadmap**

I would divide development into four phases, with each phase delivering something independently usable.

1. **Phase 1 – Lakehouse Foundation**

   Highest priority

   Estimated effort: 3–4 weeks for an initial working implementation.

   Build:
   - Spring Boot platform backend.
   - PostgreSQL business metadata database.
   - Polaris catalog integration.
   - S3 storage integration.
   - Catalog, namespace and table APIs.
   - Schema and snapshot inspection APIs.

   Acceptance criteria:
   - Create catalog through your API.
   - Create Iceberg tables.
   - Read metadata from Polaris.
   - Verify table data in S3.
   - Independently inspect the same tables using Iceberg Java APIs.
2. **Phase 2 – SQL Query Platform**

   Estimated effort: 2–3 weeks.

   Build:
   - Trino integration.
   - Query Gateway.
   - Query Engine Adapter interface.
   - SQL submission and result retrieval.
   - Query history and audit logging.
   - Dremio adapter prototype.

   Acceptance criteria:
   - Query the same Iceberg table using Trino and Dremio where compatible.
   - No data duplication between engines.
   - Query engine can be replaced without changing the public API.
3. **Phase 3 – Data Engineering**

   Estimated effort: 3–5 weeks.

   Build:
   - Spark integration.
   - Flink integration.
   - Ingestion job management.
   - Table compaction.
   - Snapshot expiration.
   - Orphan file cleanup.
   - Job monitoring and retry.

   Acceptance criteria:
   - Ingest data into Iceberg.
   - Query ingested data using Trino.
   - Run maintenance without breaking active readers.
4. **Phase 4 – Enterprise Platform**

   Estimated effort: 4–6 weeks.

   Build:
   - Multi-tenant management.
   - Keycloak integration.
   - RBAC and resource policies.
   - Audit and lineage.
   - Usage metering.
   - Web management console.
   - Kubernetes deployment.

   Acceptance criteria:
   - Two tenants cannot access each other's data.
   - Different engines can access authorized catalogs.
   - Resource usage can be tracked by tenant.

These are planning estimates for a focused initial team, not guaranteed delivery dates. Production hardening, security validation and operational testing will add work.

## **12. The architecture I would actually build**

Here is my final recommendation, including what I would develop myself and what I would reuse.

| Capability               | Build or integrate? | Choice               |
| ------------------------ | ------------------- | -------------------- |
| Platform management APIs | Build               | Spring Boot          |
| Tenant management        | Build               | Spring Boot          |
| Business metadata        | Build               | PostgreSQL           |
| Iceberg catalog          | Integrate           | Polaris              |
| Table format             | Reuse               | Iceberg              |
| Object storage           | Reuse               | AWS S3               |
| SQL query                | Integrate           | Trino                |
| Interactive analytics    | Integrate           | Dremio               |
| Batch processing         | Integrate           | Spark                |
| Streaming                | Integrate           | Flink                |
| Authentication           | Integrate           | Keycloak             |
| Job orchestration        | Integrate           | Temporal             |
| Monitoring               | Integrate           | Prometheus / Grafana |

The most important principle is to own the **platform APIs, business metadata model, tenant isolation, governance and orchestration**, while reusing established open-source engines.

This is where your product can differentiate itself, rather than spending years building another SQL engine.

## **13. Suggested project structure**

I would organize the initial Java repository like this:

```

lakehouse-platform/
│
├── platform-api/
│   ├── controller/
│   ├── dto/
│   └── security/
│
├── platform-core/
│   ├── tenant/
│   ├── catalog/
│   ├── metadata/
│   ├── governance/
│   └── audit/
│
├── platform-integration/
│   ├── polaris/
│   ├── iceberg/
│   ├── storage/
│   └── identity/
│
├── platform-query/
│   ├── gateway/
│   ├── router/
│   └── adapter/
│       ├── trino/
│       ├── dremio/
│       ├── spark/
│       └── flink/
│
├── platform-jobs/
│   ├── ingestion/
│   ├── maintenance/
│   └── orchestration/
│
├── platform-governance/
│
├── platform-worker/
│
├── deployment/
│   ├── docker/
│   ├── kubernetes/
│   └── aws/
│
├── integration-tests/
│
└── docker-compose.yml

```

## **14. Three decisions before implementation**

There are three architectural details worth settling before writing the project.

**1. Deployment model**

AWS cloud only

On-premises only

Both – cloud and on-premises

**2. Metadata management strategy**

Polaris as the only Iceberg catalog

Develop our own Iceberg catalog implementation

Polaris initially, support other catalogs later

**3. Data access interface**

REST APIs only

SQL interface only

Both REST APIs and SQL/JDBC/Flight SQL

Finalize architecture and generate implementation

My default choices would be **both deployment models, Polaris as the initial catalog with future catalog extensibility, and both REST and SQL interfaces**.

That gives you a platform that can start as a relatively small Docker Compose project and evolve into a genuine enterprise Lakehouse Data Platform without a fundamental architectural redesign.