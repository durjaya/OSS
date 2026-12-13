Lakehouse Data Platform — Runnable Reference Implementation
I'll structure this as a deployable Java project, not just an architecture example.

The implementation will use:
- Spring Boot + Java 21 for your platform APIs.
- Apache Polaris as the authoritative Iceberg catalog.
- PostgreSQL for platform business metadata.
- Trino as the first SQL execution engine.
- AWS S3 / MinIO for Iceberg data storage.
- Docker Compose for local development.
- Kubernetes + AWS services as the production deployment path.
- REST + JDBC + Arrow Flight SQL as the external data-access strategy.
One important implementation decision: the platform will not implement its own Iceberg catalog. It will call Polaris APIs for catalog operations and use Iceberg Java APIs for metadata inspection. Trino will independently access Polaris through the Iceberg REST Catalog interface.

I'll also keep Dremio as an optional engine adapter rather than making the initial application dependent on Dremio-specific functionality.
1. Project architecture and implementation scope
Lakehouse Platform
Spring Boot Platform API

Catalog API · Metadata API · Query API · Engine API · Health API


Polaris Client

Catalog management


Trino Client

SQL execution


Iceberg Client

Schema / snapshots


Platform Repository

PostgreSQL




Polaris


Trino




Iceberg + Parquet + S3

AWS S3 in production · MinIO locally


The first runnable milestone will cover:
1. Create a catalog.
2. Create a namespace.
3. Create an Iceberg table.
4. Query the table through Trino.
5. Inspect schema and snapshots.
6. Retrieve query results through your platform REST API.
7. Connect external applications directly through Trino JDBC.
For production readiness, the project will also include tenant-aware API boundaries, health checks, configuration separation and deployment guidance. The initial Compose deployment is a single-node development environment, not an HA production cluster.
2. Download the project
lakehouse-platform-starter.zip

20 source/configuration files · Java 21 · Spring Boot · Docker Compose

Generated

Download the complete project⁠

Included
- Docker Compose and Dockerfile
- PostgreSQL schema
- Spring Boot REST controllers
- Polaris REST client
- Trino JDBC query implementation
- Polaris bootstrap script
- Trino Iceberg catalog configuration
- API testing scripts
- Deployment README

Project directory
lakehouse-platform/
├── docker-compose.yml
├── Dockerfile
├── pom.xml
├── .env.example
│
├── db/
│   └── schema.sql
│
├── trino/
│   └── etc/
│       ├── config.properties
│       ├── node.properties
│       ├── jvm.config
│       └── catalog/
│           └── lakehouse.properties
│
├── scripts/
│   ├── bootstrap-polaris.sh
│   └── test-api.sh
│
└── src/main/
    ├── java/io/example/lakehouse/
    │   ├── LakehouseApplication.java
    │   ├── config/
    │   ├── polaris/
    │   ├── query/
    │   └── api/
    │
    └── resources/
        └── application.yml


3. Docker Compose deployment
The local environment has the following services:
Container	Port	Purpose
PostgreSQL	5432	Platform database
RustFS	9000	S3-compatible storage
RustFS Console	9001	Object storage console
Polaris	8181	Iceberg catalog
Polaris Management	8182	Health/management
Trino	8080	SQL query engine
Platform API	8081	Your application

Step 1 – Prepare environment
unzip lakehouse-platform-starter.zip
cd lakehouse-platform

cp .env.example .env


For the local POC, the supplied credentials are development defaults. Change them before exposing any service outside your machine.
Step 2 – Start infrastructure
docker compose up -d postgres rustfs bucket-init polaris


Check:
docker compose ps


Check Polaris:
curl http://localhost:8182/q/health


Check RustFS:
curl http://localhost:9000/health


Open the RustFS console:

http://localhost:9001

The Compose configuration uses an in-memory Polaris metastore for simplicity. The PostgreSQL database in this deployment stores your platform metadata, not Polaris's own catalog persistence.

For persistent Polaris deployment, use its separate JDBC/PostgreSQL backend configuration. The official Polaris guides provide a dedicated PostgreSQL deployment example. 

Apache Polaris+1

Step 3 – Bootstrap Polaris
Run:
bash scripts/bootstrap-polaris.sh


The script performs:
1. Obtain a Polaris OAuth2 token.
2. Create the lakehouse catalog.
3. Configure its S3 storage location.
4. Create the trino_user service principal.
5. Create principal and catalog roles.
6. Grant catalog content-management privileges.
7. Print the generated Trino credentials.

Important
 Save the generated client ID and secret. Polaris returns the principal secret only when it is created.
Add the printed values to .env:
TRINO_CLIENT_ID=generated-client-id
TRINO_CLIENT_SECRET=generated-client-secret


Then start Trino:
docker compose up -d trino


If the Polaris image cannot be pulled, build the official image from the Apache Polaris source repository using its documented Gradle container-image build process. 

Apache Polaris

Step 4 – Start your application
docker compose up -d platform-api


Check:
curl http://localhost:8081/api/v1/health


Expected:
{
  "status": "UP",
  "service": "lakehouse-platform"
}


You now have the initial platform stack running.
4. PostgreSQL database design
The starter includes db/schema.sql.

It creates the following tables:
Table	Purpose
platform.tenant	Customer organizations
platform.project	Projects within tenants
platform.catalog_registry	Business catalog registry
platform.engine_registry	Registered query engines
platform.query_history	Query execution history
platform.audit_event	Management audit records

The key distinction is:
PostgreSQL
    |
    +-- Tenant information
    +-- Project information
    +-- Catalog business information
    +-- Engine registration
    +-- Query history
    +-- Audit information

Polaris
    |
    +-- Catalog definitions
    +-- Namespace definitions
    +-- Table registration
    +-- Catalog authorization


Do not store a second copy of Iceberg snapshots, manifests and schemas in PostgreSQL as the authoritative record.

You can maintain a searchable metadata index in PostgreSQL later, but it should be refreshed from the authoritative catalog and Iceberg metadata.
5. Spring Boot API implementation
The project implements three main API controllers.
CatalogController
File: api/CatalogController.java
Method	Endpoint	Implementation
GET	/api/v1/catalogs	List Polaris catalogs
POST	/api/v1/catalogs	Create Polaris catalog
GET	/api/v1/catalogs/{catalog}/namespaces	List namespaces
POST	/api/v1/catalogs/{catalog}/namespaces	Create namespace

Example:
curl -X POST \
  http://localhost:8081/api/v1/catalogs \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "lakehouse",
    "bucket": "lakehouse",
    "region": "us-east-1"
  }'


This calls Polaris's Management API.

The application obtains a Polaris OAuth2 token and then invokes the management endpoint.
QueryController
File: api/QueryController.java

The first version exposes:
POST /api/v1/query


Request:
{
  "sql": "SELECT * FROM lakehouse.demo.events"
}


The execution path is:
REST API
   |
   v
QueryController
   |
   v
TrinoQueryService
   |
   v
Trino JDBC Driver
   |
   v
Trino
   |
   v
Polaris + S3


The implementation currently returns column names, rows and a truncation indicator, with a maximum of 500 returned rows.

This is sufficient for initial integration testing. For a production query service, I would replace synchronous JDBC execution with a query lifecycle model:
SUBMITTED
    |
    v
QUEUED
    |
    v
RUNNING
    |
    +----> SUCCEEDED
    |
    +----> FAILED
    |
    +----> CANCELLED


This also makes it easier to support multiple query engines.
PolarisClient
File: polaris/PolarisClient.java

The client encapsulates:
- OAuth2 token acquisition.
- Catalog listing.
- Catalog creation.
- Namespace listing.
- Namespace creation.
I deliberately isolated this implementation from the REST controllers.

Later, you can replace the implementation or add a different catalog adapter without changing your public API.

6. Trino integration
This is the most important part of the initial data-access implementation.

The file:
trino/etc/catalog/lakehouse.properties


configures Trino to use Polaris as an Iceberg REST Catalog.

The essential properties are:
connector.name=iceberg

iceberg.catalog.type=rest

iceberg.rest-catalog.uri=http://polaris:8181/api/catalog

iceberg.rest-catalog.warehouse=lakehouse

iceberg.rest-catalog.security=OAUTH2

iceberg.rest-catalog.oauth2.credential=${ENV:TRINO_CLIENT_ID}:${ENV:TRINO_CLIENT_SECRET}

iceberg.rest-catalog.oauth2.scope=PRINCIPAL_ROLE:ALL

iceberg.rest-catalog.oauth2.server-uri=http://polaris:8181/api/catalog/v1/oauth/tokens

iceberg.rest-catalog.http-headers=Polaris-Realm: POLARIS

iceberg.rest-catalog.vended-credentials-enabled=false

fs.native-s3.enabled=true

s3.endpoint=http://rustfs:9000
s3.region=us-east-1
s3.path-style-access=true
s3.aws-access-key=rustfsadmin
s3.aws-secret-key=rustfsadmin123


For this local configuration:
- Polaris manages the catalog.
- Trino authenticates using its service principal.
- Trino accesses RustFS using local static S3 credentials.
- The Polaris catalog uses stsUnavailable=true.
- No AWS IAM role or credential vending is required.
The external REST Catalog integration and credential-vending behavior are documented in the official Polaris/Trino integration guide. 

Apache Polaris+1

Important: The local configuration deliberately disables vended credentials. Do not copy this security model into AWS production.
Test directly in Trino
Open:

http://localhost:8080

Or enter the container:
docker exec -it \
  $(docker ps -q --filter name=trino) trino


Create a namespace:
CREATE SCHEMA lakehouse.demo;


Create a table:
CREATE TABLE lakehouse.demo.events (
    event_id BIGINT,
    event_type VARCHAR,
    user_id BIGINT
);


Insert sample data:
INSERT INTO lakehouse.demo.events VALUES
    (1, 'page_view', 101),
    (2, 'click', 102),
    (3, 'purchase', 101);


Query:
SELECT
    event_type,
    COUNT(*) AS total
FROM lakehouse.demo.events
GROUP BY event_type
ORDER BY total DESC;


Inspect snapshots:
SELECT *
FROM lakehouse.demo.events$snapshots;


Inspect table history:
SELECT *
FROM lakehouse.demo.events$history;


These tests verify that Trino can use Polaris and access Iceberg data in the object store.
7. Test the platform REST APIs
Once Trino is running, you can perform the same operations through your platform.
Test 1 – List catalogs
curl http://localhost:8081/api/v1/catalogs


Test 2 – Create namespace
curl -X POST \
  http://localhost:8081/api/v1/catalogs/lakehouse/namespaces \
  -H 'Content-Type: application/json' \
  -d '{"namespace":"demo"}'


Test 3 – Create Iceberg table
curl -X POST \
  http://localhost:8081/api/v1/query \
  -H 'Content-Type: application/json' \
  -d '{"sql":"CREATE TABLE IF NOT EXISTS lakehouse.demo.events (event_id BIGINT, event_type VARCHAR, user_id BIGINT)"}'


Test 4 – Insert data
For easier shell quoting, use a request file:
cat > request.json <<'EOF'
{
  "sql": "INSERT INTO lakehouse.demo.events VALUES (10, 'page_view', 200), (11, 'purchase', 201)"
}
EOF

curl -X POST http://localhost:8081/api/v1/query \
  -H 'Content-Type: application/json' \
  -d @request.json


Test 5 – Query data
cat > request.json <<'EOF'
{
  "sql": "SELECT * FROM lakehouse.demo.events ORDER BY event_id"
}
EOF

curl -X POST http://localhost:8081/api/v1/query \
  -H 'Content-Type: application/json' \
  -d @request.json


Test 6 – Verify Iceberg snapshots
cat > request.json <<'EOF'
{
  "sql": "SELECT snapshot_id, committed_at, operation FROM lakehouse.demo.events$snapshots"
}
EOF

curl -X POST http://localhost:8081/api/v1/query \
  -H 'Content-Type: application/json' \
  -d @request.json


Expected integration result
You should be able to create an Iceberg table using your REST API, query it using Trino, and inspect its snapshots through SQL.

The underlying table data remains in object storage.
8. AWS and on-premises deployment
The same platform application should run in both environments. Only the infrastructure configuration should change.
Profile A – AWS
Production target
Amazon EKS

Spring Boot · Polaris · Trino · Spark · Flink


Amazon RDS

Platform DB / Polaris DB


Amazon S3

Iceberg warehouse



IAM Roles / STS

Scoped object-storage access



Profile B – On-premises
Enterprise deployment
Kubernetes / Docker

Spring Boot · Polaris · Trino · Spark


PostgreSQL

Metadata database


S3-compatible storage

MinIO / RustFS / Ceph





AWS-specific changes
For AWS, I recommend:
1. Replace RustFS with Amazon S3.
2. Configure Polaris with an IAM role and external ID.
3. Enable credential vending for compatible engines.
4. Use EKS workload identity / IAM Roles for Service Accounts.
5. Use RDS PostgreSQL for both platform and Polaris persistence, with separate databases or schemas and credentials.
6. Store secrets in AWS Secrets Manager.
Example Polaris S3 catalog configuration:
{
  "storageType": "S3",
  "allowedLocations": [
    "s3://company-data/warehouse/"
  ],
  "roleArn": "arn:aws:iam::123456789012:role/polaris-warehouse",
  "externalId": "lakehouse-production",
  "region": "us-east-1"
}


Unlike the local configuration, AWS should use IAM-based temporary credentials instead of static access keys.

See the Polaris AWS S3 configuration guide.
On-premises-specific changes
For on-premises deployments, use:
- MinIO, RustFS or Ceph for object storage.
- PostgreSQL with backup and replication.
- Kubernetes for service management.
- Private CA and TLS.
- Internal identity provider or Keycloak.
For storage systems that do not support AWS STS, use the appropriate static credential configuration and validate the credential delegation behavior for each engine.

9. What is implemented versus what comes next?
I want to distinguish the runnable integration baseline from a finished enterprise product.
Capability	Starter status
Spring Boot application	Implemented
PostgreSQL schema	Implemented
Polaris OAuth2 client	Implemented
Polaris catalog API	Implemented
Polaris namespace API	Implemented
Trino JDBC query	Implemented
Query REST endpoint	Implemented
Local Docker Compose	Provided
AWS production configuration	Deployment guidance
Persistent Polaris PostgreSQL backend	Next step
Keycloak / tenant authorization	Next step
Dremio adapter	Next step
Spark / Flink adapters	Next step
Arrow Flight SQL gateway	Next step
Snapshot / manifest Java inspection	Next step
Maintenance orchestration	Next step

Verification note: I generated the project files and checked the project structure and configuration, but I could not execute a Maven build or start the Docker stack in this environment. Treat this as a runnable reference starter requiring first-run integration validation, not as a tested production release.
10. My recommended next engineering steps
I would not add Spark, Flink, Dremio and complex governance immediately.

I would prioritize these three improvements:
Priority 1
Production-grade Polaris integration
- Persistent Polaris PostgreSQL backend.
- Separate service principals for platform and query engines.
- Catalog lifecycle and authorization.
- Robust metadata inspection using Iceberg Java APIs.


Priority 2
Multi-engine Query Gateway
- Common engine adapter interface.
- Trino implementation.
- Dremio implementation.
- Query routing and engine capabilities.
- Query lifecycle, cancellation and result pagination.
- Arrow Flight SQL through compatible engine endpoints.


Priority 3
Enterprise multi-tenancy
- Keycloak integration.
- Tenant-aware authorization.
- S3/IAM isolation.
- Audit and query metering.
- Separate compute pools.


One particularly important architectural recommendation
Keep the public APIs independent of the underlying engines.

For example, customers should always call:
POST /api/v1/query


They should not need to know whether the backend is Dremio, Trino or another engine.

Likewise, table metadata should always be accessed through:
GET /api/v1/tables/{tableId}/snapshots


The platform decides how to retrieve that information from Polaris and Iceberg.

This is what will make your platform a product in its own right, rather than simply a wrapper around Trino or Dremio.

My preferred next milestone is to turn this starter into a persistent, production-style Polaris + PostgreSQL + Trino project, then add Dremio as the second query engine.