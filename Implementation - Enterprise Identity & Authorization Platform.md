Enterprise Identity & Authorization Platform
Implementation blueprint: React + Java + TrinoHub + Trino + Apache Polaris + OPA + LDAP + GCP GCS

Target deployment: GCP GKE
 Centralized identity
 External authorization

Your selected architecture will use:
- Keycloak federated with Enterprise LDAP for employee authentication.
- OPA as the central authorization decision engine.
- React and Java as your primary enterprise portal.
- Existing TrinoHub integrated through OIDC, without replacing its Python backend.
- Trino's OPA access-control plugin for SQL authorization.
- Polaris external OIDC authentication and external OPA authorization.
- GCP Workload Identity Federation for GCS access.
I will design this as a production-oriented architecture, with Docker Compose for local integration testing and GKE for deployment.

One important implementation principle: centralized policy management does not mean every component has to use the same authorization protocol. We will define a common enterprise authorization model and create adapters for Java, Trino, Polaris and TrinoHub.
1. Target architecture
Enterprise Identity Source
Active Directory / LDAP
Employee ID · Password · Department · Groups

LDAP federation

Identity Provider
Keycloak
OIDC · OAuth 2.0 · SSO · JWT · Token Exchange

OIDC authentication

React Portal

OIDC + PKCE


Java API

JWT Resource Server


TrinoHub

Existing Python application


Trino

OAuth2 / JWT



Authorization decisions

Central Policy Decision Point
OPA Cluster
Rego · RBAC · ABAC · Policy Bundles

Allow / Deny

Java API

Business authorization


Trino

SQL / data authorization


Polaris

Catalog authorization


TrinoHub

UI / management RBAC



Data Access & Storage
Trino + Polaris + GCS
Iceberg · Catalog · Namespace · Table · Object storage


GKE deployment boundaries
I recommend these Kubernetes namespaces:
Namespace	Components
identity	Keycloak
authorization	OPA, policy bundle distribution
portal	React, Java API
query	Trino coordinator and workers
catalog	Polaris
trinohub	Existing TrinoHub
data-services	Iceberg maintenance services, if needed
Supporting infrastructure:
- Cloud SQL for PostgreSQL: Keycloak, Polaris and application databases, with separate databases and credentials.
- GCS: Iceberg warehouse.
- Secret Manager: database credentials, OIDC client secrets and signing-related secrets.
- GKE Workload Identity: workload-to-GCP authentication.
- Internal load balancers or private service networking for internal components.
Do not expose OPA, Polaris administration endpoints, Trino internal ports or PostgreSQL publicly.
2. Identity architecture and LDAP integration
2.1 Keycloak configuration
Deploy Keycloak in the identity namespace.

Create one realm:
Realm: enterprise
Issuer:
https://sso.example.com/realms/enterprise


Connect to Enterprise Active Directory through User Federation.

Example LDAP settings:
Setting	Value
Vendor	Active Directory
Connection URL	ldaps://ad.example.com:636
Bind DN	CN=svc-keycloak,OU=Service Accounts,DC=example,DC=com
Users DN	OU=Employees,DC=example,DC=com
Username attribute	sAMAccountName
UUID attribute	objectGUID
User object class	user
SSL	LDAPS
Edit mode	READ_ONLY
Use a dedicated LDAP bind account with read-only directory permissions. Configure certificate validation and an approved trust chain.

Configure LDAP group mapping, preferably using AD security groups.

Example:
CN=DP-Platform-Admin,OU=Groups,...
CN=DP-Data-Engineer,OU=Groups,...
CN=DP-Data-Analyst,OU=Groups,...
CN=DP-Data-Consumer,OU=Groups,...


Avoid creating a separate set of employee accounts in Keycloak.
2.2 Keycloak client configuration
Create the following OIDC clients.
Client ID	Client type	Flow
react-portal	Public or BFF-based confidential	Authorization Code
java-api	Resource server	JWT validation
trino	Confidential	Authorization Code
trinohub	Confidential	Authorization Code
polaris	Confidential	OIDC validation
Recommended configuration:
Realm: enterprise

Access token lifespan: 5 minutes
SSO session idle: 30 minutes
SSO session max: 8 hours

PKCE: S256
Client authentication: enabled for confidential clients
Standard flow: enabled where browser login is required
Direct access grants: disabled


These are starting values, not universal requirements.
2.3 Standard JWT claims
Create a protocol mapper to provide normalized group claims.

Example token:
{
  "iss": "https://sso.example.com/realms/enterprise",
  "sub": "7c2a-user-uuid",
  "preferred_username": "employee10001",
  "email": "employee@example.com",
  "groups": [
    "dp-platform-admin",
    "dp-data-analyst",
    "finance-analyst"
  ],
  "department": "finance",
  "aud": ["java-api"],
  "exp": 1798380000
}


Use sub as the immutable user identity. Use the employee ID as the business username.

Important: Configure audience mapping separately for each application. Do not assume the aud claim will automatically contain every client ID.
3. Centralized role model
I recommend three layers of roles.
1. Enterprise roles: sourced from AD.
2. Platform roles: mapped and managed in Keycloak.
3. Resource permissions: evaluated by OPA.
3.1 Enterprise roles
enterprise
│
├── dp-platform-admin
│
├── dp-platform-operator
│
├── dp-data-engineer
│
├── dp-data-analyst
│
└── dp-data-consumer


Department attributes:
department = finance
department = marketing
department = sales
department = engineering


3.2 Permission matrix
Permission	Admin	Operator	Engineer	Analyst	Consumer
Manage users	✓				
Manage clusters	✓	✓			
Create catalog	✓	✓	✓		
Create schema	✓	✓	✓		
Create table	✓	✓	✓		
SELECT data	✓	✓	✓	✓	✓
INSERT data	✓	✓	✓		
DELETE data	✓	✓	✓		
View query history	✓	✓	Own	Own	Own
This is the enterprise policy baseline. Specific dataset permissions will further restrict these privileges.
3.3 Data-level permissions
Example:
Resource	Department	Analyst	Consumer
finance.transactions	Finance	SELECT	SELECT
finance.payments	Finance	SELECT	Deny
marketing.campaigns	Marketing	SELECT	SELECT
sales.orders	Sales	SELECT	SELECT
A finance analyst should not automatically access marketing data just because both users have the same general dp-data-analyst role.

That is where ABAC becomes useful.
4. Token flows: how all components communicate
There are four distinct flows to implement.
Flow A: React → Java
I recommend a Backend-for-Frontend (BFF) pattern for your enterprise portal.
1. Employee opens React portal.
2. Java BFF redirects the browser to Keycloak.
3. Keycloak authenticates against AD.
4. Keycloak returns authorization code to Java callback.
5. Java exchanges code for tokens.
6. Java creates a secure server-side session.
7. React calls Java using an HttpOnly, Secure, SameSite session cookie.
8. Java validates session and asks OPA for authorization.

This avoids storing access tokens in browser local storage.

For the BFF:
Browser
  |
  | Secure session cookie
  v
Java BFF
  |
  | OIDC tokens
  v
Keycloak


Use CSRF protection on cookie-authenticated state-changing requests.

If you prefer a pure SPA, use Authorization Code + PKCE and keep access tokens in memory rather than persistent browser storage.
Flow B: TrinoHub → Keycloak
Your existing TrinoHub should remain an independent OIDC client.
Browser
   |
   v
TrinoHub
   |
   | Authorization Code Flow
   v
Keycloak
   |
   | ID Token
   v
TrinoHub
   |
   v
TrinoHub user session


Configure:
Issuer:
https://sso.example.com/realms/enterprise

Client ID:
trinohub

Redirect URI:
https://trinohub.example.com/api/auth/oidc/callback


TrinoHub uses a confidential OIDC client and validates the ID token, issuer, audience, expiry and nonce.

Important: TrinoHub's own RBAC remains in place. Its documented permissions include MANAGE_USERS, MANAGE_CLUSTERS, MANAGE_CATALOGS, MANAGE_SECURITY and data-access grants. It does not automatically delegate those decisions to your central OPA.

For your existing installation:
1. Enable OIDC from TrinoHub Settings.
2. Configure Keycloak issuer, client ID and secret.
3. Configure callback URI.
4. Test user provisioning and group-to-role mapping.
5. Restrict self-registration and local password login according to enterprise policy.
6. Keep its management roles aligned with your enterprise role definitions.
References: TrinoHub SSO and TrinoHub roles and privileges.
Flow C: Trino → OPA
Employee
   |
   v
Trino OAuth2 authentication
   |
   v
Trino coordinator
   |
   | User identity + groups
   v
OPA
   |
   | Allow / Deny
   v
Trino query execution


Trino's OPA plugin evaluates the identity in its authorization request.

The OPA input contains:
{
  "context": {
    "identity": {
      "user": "employee10001",
      "groups": [
        "dp-data-analyst",
        "finance-analyst"
      ]
    }
  },
  "action": {
    "operation": "SelectFromColumns",
    "resource": {
      "table": "transactions"
    }
  }
}


This is a simplified illustration of the request structure. Implement against the actual Trino plugin schema for your pinned release.
Flow D: Polaris → OPA
This is the most important integration for your external authorization requirement.
Trino / Iceberg Client
       |
       | Bearer Token
       v
Apache Polaris
       |
       | Authenticate JWT with Keycloak
       |
       | Extract actor / roles / resource / operation
       v
OPA
       |
       | Rego decision
       v
Apache Polaris
       |
       | Enforce allow / deny
       v
Catalog operation


Use the fully external principal model:
polaris.authentication.type=external

polaris.authentication.credential-mode=external

polaris.authorization.type=opa


This is important because Polaris's default internal authorizer relies on principals and grants in its metastore. Fully external principals do not need Polaris metastore principal provisioning.

The official Apache Polaris documentation provides a direct Keycloak + OPA example.

See Polaris fully external principals guide.

Critical distinction about Trino identity propagation

With the normal open-source Trino Iceberg REST catalog configuration, Trino can use a shared OAuth2 client credential to authenticate to Polaris. This means Polaris may see the Trino service identity rather than the individual SQL user.

Therefore:
- Trino OPA is responsible for per-employee SQL permissions.
- Polaris OPA is responsible for catalog operations using the identity actually presented to Polaris.
- Direct Iceberg clients can authenticate with individual Keycloak-issued tokens.
- Do not claim end-user Polaris authorization is achieved merely because Trino itself uses employee OAuth2.
This distinction needs explicit testing before production. Trino's connector token configuration and Trino's inbound user authentication are separate mechanisms.
5. OPA implementation
Deploy OPA as a dedicated authorization service.

I recommend:
- Three OPA replicas for production.
- OPA decision API available only internally.
- Policies distributed using signed OPA bundles.
- Git as the policy source of truth.
- Decision logs sent to centralized logging.
- Deny by default.
- No authorization bypass when OPA is unavailable.
5.1 OPA project structure
authorization/
│
├── policies/
│   ├── common/
│   │   ├── identity.rego
│   │   └── roles.rego
│   │
│   ├── java/
│   │   └── api.rego
│   │
│   ├── trino/
│   │   └── access.rego
│   │
│   └── polaris/
│       └── access.rego
│
├── data/
│   └── resource-classification.json
│
├── tests/
│   ├── api_test.rego
│   ├── trino_test.rego
│   └── polaris_test.rego
│
└── bundle/
    └── .manifest


5.2 Common role definitions
policies/common/roles.rego
package common.roles

import rego.v1

is_admin if {
    "dp-platform-admin" in input.subject.groups
}

is_operator if {
    "dp-platform-operator" in input.subject.groups
}

is_engineer if {
    "dp-data-engineer" in input.subject.groups
}

is_analyst if {
    "dp-data-analyst" in input.subject.groups
}

is_consumer if {
    "dp-data-consumer" in input.subject.groups
}

can_manage_platform if {
    is_admin
}

can_manage_cluster if {
    is_admin
}

can_create_table if {
    is_admin
}

can_create_table if {
    is_engineer
}


This is a common policy model. Each service adapter must construct input.subject from its own authenticated request context.
5.3 Java API authorization
policies/java/api.rego
package java.api

import rego.v1

default allow := false

allow if {
    input.subject.authenticated == true
    input.action == "catalog:read"
    some role in input.subject.groups
    role in {
        "dp-platform-admin",
        "dp-data-engineer",
        "dp-data-analyst",
        "dp-data-consumer"
    }
}

allow if {
    input.subject.authenticated == true
    input.action == "catalog:create"
    "dp-platform-admin" in input.subject.groups
}

allow if {
    input.subject.authenticated == true
    input.action == "cluster:manage"
    "dp-platform-admin" in input.subject.groups
}

allow if {
    input.subject.authenticated == true
    input.action == "cluster:manage"
    "dp-platform-operator" in input.subject.groups
}


Java sends:
{
  "subject": {
    "id": "7c2a-user-uuid",
    "username": "employee10001",
    "authenticated": true,
    "groups": [
      "dp-data-analyst"
    ]
  },
  "action": "catalog:read",
  "resource": {
    "catalog": "finance"
  }
}


OPA endpoint:
POST /v1/data/java/api/allow


Expected response:
{
  "result": true
}


5.4 Trino authorization policies
policies/trino/access.rego

This adapter follows Trino's actual OPA input convention.
package trino

import rego.v1

default allow := false

is_admin if {
    "dp-platform-admin" in
        input.context.identity.groups
}

is_finance_analyst if {
    "finance-analyst" in
        input.context.identity.groups
}

is_marketing_analyst if {
    "marketing-analyst" in
        input.context.identity.groups
}

allow if {
    is_admin
}

allow if {
    input.action.operation == "SelectFromColumns"

    is_finance_analyst

    input.action.resource.table == "transactions"

    input.action.resource.schema == "finance"

    input.action.resource.catalog == "polaris"
}

allow if {
    input.action.operation == "SelectFromColumns"

    is_marketing_analyst

    input.action.resource.table == "campaigns"

    input.action.resource.schema == "marketing"

    input.action.resource.catalog == "polaris"
}


This illustrates the authorization model. Before deployment, inspect real Trino OPA requests and test the exact resource fields, operation names, and catalog/schema operations.

Also implement explicit policies for:
- CreateTable
- InsertIntoTable
- DeleteFromTable
- DropTable
- CreateSchema
- DropSchema
- SetTableProperties
- Column restrictions
- View creation and access
- Procedures and administrative operations
Do not accidentally allow a write operation because only SELECT was tested.
5.5 Polaris authorization policies
policies/polaris/access.rego

Polaris has its own OPA request structure, so it needs a separate adapter.

Its documented request includes:
- input.actor
- input.action
- input.resource
Example:
package polaris.authz

import rego.v1

default allow := false

is_admin if {
    "service_admin" in input.actor.roles
}

allow if {
    is_admin
}

allow if {
    "finance-analyst" in input.actor.roles

    input.action == "LIST_CATALOGS"
}

allow if {
    "finance-analyst" in input.actor.roles

    input.action == "LIST_NAMESPACES"
}

allow if {
    "finance-analyst" in input.actor.roles

    input.action == "LIST_TABLES"
}

allow if {
    "finance-analyst" in input.actor.roles

    input.action == "LOAD_TABLE"

    some target in input.resource.targets

    some parent in target.parents

    parent.type == "CATALOG"

    parent.name == "finance"
}


This is an illustrative starting policy, not a complete production policy. In particular, the actual resource target hierarchy must be checked against your Polaris release.

You should also explicitly decide which roles can perform:
- Catalog creation and deletion.
- Namespace creation and deletion.
- Table creation and deletion.
- Table metadata updates.
- Read delegation.
- Write delegation.
- Storage credential vending.
Never grant all Polaris operations to every authenticated user.

Polaris's OPA integration is documented as a preview feature in the 1.9.1 documentation. I would use it in a controlled integration environment first, then promote it only after testing and accepting the compatibility risk.

References: Polaris OPA configuration and Polaris Rego example.
5.6 Test policies
Example:

tests/trino_test.rego
package trino

import rego.v1

test_finance_analyst_can_read_transactions if {
    allow with input as {
        "context": {
            "identity": {
                "user": "employee10001",
                "groups": ["finance-analyst"]
            }
        },
        "action": {
            "operation": "SelectFromColumns",
            "resource": {
                "catalog": "polaris",
                "schema": "finance",
                "table": "transactions"
            }
        }
    }
}

test_finance_analyst_cannot_read_marketing if {
    not allow with input as {
        "context": {
            "identity": {
                "user": "employee10001",
                "groups": ["finance-analyst"]
            }
        },
        "action": {
            "operation": "SelectFromColumns",
            "resource": {
                "catalog": "polaris",
                "schema": "marketing",
                "table": "campaigns"
            }
        }
    }
}


Run:
opa test policies/ tests/ -v


In production, use CI to reject a policy bundle if tests fail.
6. Java backend implementation
Your Java backend is the enterprise authorization enforcement point for REST APIs.

I recommend Spring Boot 3.x, Spring Security 6.x and Java 21, with versions pinned and tested together.
6.1 Maven dependencies
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-client</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

</dependencies>


6.2 Spring Security configuration
For a Java resource server accepting Keycloak access tokens:

application.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://sso.example.com/realms/enterprise
          audiences:
            - java-api


The audience check is important. A valid token issued for another application should not automatically be accepted by Java.

SecurityConfig.java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health")
                    .permitAll()
                .anyRequest()
                    .authenticated()
            )
            .oauth2ResourceServer(oauth -> oauth
                .jwt(Customizer.withDefaults())
            )
            .build();
    }
}


For a BFF, configure OAuth2 Login and session management instead of exposing the Java API solely as a bearer-token resource server. The resource-server configuration above applies to the API's bearer-token deployment mode.
6.3 OPA authorization service
@Service
public class OpaAuthorizationService {

    private final WebClient webClient;

    public OpaAuthorizationService(
            WebClient.Builder builder,
            @Value("${opa.url}") String opaUrl) {

        this.webClient = builder
            .baseUrl(opaUrl)
            .build();
    }

    public boolean authorize(Object input) {

        Map response = webClient.post()
            .uri("/v1/data/java/api/allow")
            .bodyValue(Map.of("input", input))
            .retrieve()
            .bodyToMono(Map.class)
            .block(Duration.ofSeconds(2));

        return response != null
            && Boolean.TRUE.equals(response.get("result"));
    }
}


Production requirements:
- Set a strict timeout.
- Fail closed if OPA cannot be reached.
- Record policy decision IDs where available.
- Add circuit breaking and metrics.
- Never interpret a missing OPA result as permission granted.
- Protect OPA's HTTP endpoint with private networking and workload authentication.
6.4 API usage
@RestController
@RequestMapping("/api/catalogs")
public class CatalogController {

    private final OpaAuthorizationService opa;

    public CatalogController(
            OpaAuthorizationService opa) {
        this.opa = opa;
    }

    @GetMapping
    public ResponseEntity<?> list(
            JwtAuthenticationToken authentication) {

        Map<String, Object> input = Map.of(
            "subject", Map.of(
                "id", authentication.getToken()
                    .getSubject(),
                "username", authentication.getName(),
                "authenticated", true,
                "groups", authentication.getToken()
                    .getClaimAsStringList("groups")
            ),
            "action", "catalog:read",
            "resource", Map.of()
        );

        if (!opa.authorize(input)) {
            return ResponseEntity.status(403).build();
        }

        return ResponseEntity.ok(List.of());
    }
}


In a real application, extract the OPA request construction into a reusable authorization component rather than building maps in controllers.
7. Trino implementation
7.1 Coordinator authentication
Use OAuth2 authentication with Keycloak.

etc/config.properties
coordinator=true
node-scheduler.include-coordinator=false

http-server.https.enabled=true
http-server.https.port=8443

http-server.authentication.type=oauth2

http-server.authentication.oauth2.issuer=https://sso.example.com/realms/enterprise

http-server.authentication.oauth2.client-id=trino

http-server.authentication.oauth2.client-secret=${ENV:TRINO_OIDC_CLIENT_SECRET}

http-server.authentication.oauth2.oidc.use-userinfo-endpoint=false

web-ui.authentication.type=oauth2

internal-communication.shared-secret=${ENV:TRINO_INTERNAL_SHARED_SECRET}

access-control.config-files=etc/access-control.properties


Configure the coordinator with a valid TLS certificate. Workers need not expose user-facing OAuth authentication endpoints, but internal Trino communication must be secured.

The OAuth2 flow supports browser authorization and client credentials. See Trino OAuth2 documentation.
7.2 OPA access-control plugin
etc/access-control.properties
access-control.name=opa

opa.policy.uri=http://opa.authorization.svc.cluster.local:8181/v1/data/trino/allow


Use a private ClusterIP service, not an internet-facing OPA endpoint.
7.3 Polaris Iceberg catalog
etc/catalog/polaris.properties

For an initial shared service identity:
connector.name=iceberg

iceberg.catalog.type=rest

iceberg.rest-catalog.uri=https://polaris.example.com/api/catalog

iceberg.rest-catalog.warehouse=finance

iceberg.rest-catalog.security=OAUTH2

iceberg.rest-catalog.oauth2.credential=${ENV:POLARIS_CLIENT_ID}:${ENV:POLARIS_CLIENT_SECRET}

iceberg.rest-catalog.oauth2.server-uri=https://sso.example.com/realms/enterprise/protocol/openid-connect/token

iceberg.rest-catalog.oauth2.scope=PRINCIPAL_ROLE:ALL

iceberg.rest-catalog.http-headers=Polaris-Realm:POLARIS


This is a service-to-service identity pattern. The client credentials must correspond to a Polaris-compatible Keycloak client and role mapping.

Do not use PRINCIPAL_ROLE:ALL for an ordinary employee token. It is appropriate only for a specifically authorized service principal.

For a user-specific Polaris OPA decision, the token must represent the actual user, and your client path must support passing that user token through. Do not assume standard open-source Trino does this.
7.4 Trino groups
Configure group claims so the OPA plugin sees the expected groups.

Example:
{
  "user": "employee10001",
  "groups": [
    "finance-analyst"
  ]
}


Test with actual SQL clients, not just the Trino Web UI.

Test cases:
SHOW CATALOGS;

SHOW SCHEMAS FROM polaris;

SHOW TABLES FROM polaris.finance;

SELECT * FROM polaris.finance.transactions;

SELECT * FROM polaris.marketing.campaigns;


Expected results:
Test	Finance analyst
List finance schema	Allow
Read finance transactions	Allow
Read marketing campaigns	Deny
Create catalog	Deny
Delete catalog	Deny
These tests must also verify that denied metadata operations cannot reveal protected resources.
8. Polaris implementation
8.1 External authentication and authorization
Use the official Polaris Helm chart.

Polaris 1.9.1 documents the following settings.

polaris-application.yaml
polaris:
  authentication:
    type: external
    credential-mode: external

  authorization:
    type: opa
    opa:
      policy-uri: http://opa.authorization.svc.cluster.local:8181/v1/data/polaris/authz
      http:
        timeout: PT2S


The exact chart value mapping must be verified against the pinned Helm chart version. The corresponding application properties are:
polaris.authentication.type=external

polaris.authentication.credential-mode=external

polaris.authorization.type=opa

polaris.authorization.opa.policy-uri=http://opa.authorization.svc.cluster.local:8181/v1/data/polaris/authz

polaris.authorization.opa.http.timeout=PT2S


For external OIDC authentication, configure the Quarkus OIDC tenant and Keycloak client:
quarkus.oidc.tenant-enabled=true

quarkus.oidc.auth-server-url=https://sso.example.com/realms/enterprise

quarkus.oidc.client-id=polaris

quarkus.oidc.application-type=service


The client credentials and any additional required OIDC settings must be supplied according to the selected Polaris Helm chart and release.

Do not use the Polaris internal token endpoint for this fully external model. Keycloak is the token issuer.
8.2 Important token configuration
Create a Polaris client role mapping in Keycloak.

Example:
Client: polaris

Roles:
  service_admin
  finance_reader
  finance_writer
  marketing_reader


Polaris's documented fully external example maps client roles from the token's:
{
  "resource_access": {
    "polaris": {
      "roles": [
        "finance_reader"
      ]
    }
  }
}


The role mapper must be configured so Polaris exposes the expected roles in input.actor.roles.

For your production deployment, map enterprise AD groups into these Polaris client roles using Keycloak role mappings.

This is preferable to letting each application independently interpret arbitrary LDAP group names.
8.3 Version and stability warning
Production validation required
Polaris external OPA authorization is marked as a preview feature in the 1.9.1 documentation.

My recommendation:
- Pin the exact Polaris image and Helm chart version.
- Run authorization integration tests on every upgrade.
- Do not upgrade Polaris automatically.
- Keep a tested rollback image.
- Test every catalog and table operation.
- Have an alternative authorization plan if preview-feature behavior changes.
References: Polaris external PDP and Polaris OPA configuration.
9. GCP GCS security integration
This part should use GCP-native workload identity rather than employee JWTs.
9.1 GKE Workload Identity
Create separate Kubernetes service accounts:
query/trino
catalog/polaris
portal/java-api


Associate each with an appropriately scoped GCP identity.

For example:
gcloud container clusters update dp-cluster \
  --location asia-northeast1 \
  --workload-pool=PROJECT_ID.svc.id.goog


Create a dedicated GCP service account for Trino:
gcloud iam service-accounts create trino-gcs \
  --project=PROJECT_ID


Bind the Kubernetes service account:
gcloud iam service-accounts add-iam-policy-binding \
  trino-gcs@PROJECT_ID.iam.gserviceaccount.com \
  --role=roles/iam.workloadIdentityUser \
  --member="serviceAccount:PROJECT_ID.svc.id.goog[query/trino]"


Annotate the Kubernetes service account:
kubectl annotate serviceaccount trino \
  -n query \
  iam.gke.io/gcp-service-account=trino-gcs@PROJECT_ID.iam.gserviceaccount.com


Grant GCS read permission to the bucket:
gcloud storage buckets add-iam-policy-binding \
  gs://company-lakehouse \
  --member="serviceAccount:trino-gcs@PROJECT_ID.iam.gserviceaccount.com" \
  --role=roles/storage.objectViewer


For write access, assign the necessary object creation and update permissions separately. Consider separate buckets or prefixes for different workloads.
9.2 Trino GCS configuration
For a Trino version supporting the native GCS filesystem:
connector.name=iceberg

iceberg.catalog.type=rest

iceberg.rest-catalog.uri=https://polaris.example.com/api/catalog

iceberg.rest-catalog.warehouse=finance

fs.gcs.enabled=true

gcs.auth-type=APPLICATION_DEFAULT


The GKE workload identity provides application default credentials.

However, this only works if the selected Polaris warehouse and Iceberg REST catalog integration support GCS storage and the required credential-vending mechanism.

The standard Trino configuration for GCS is documented in Trino REST catalog and GCS configuration.
9.3 Storage authorization boundary
An important distinction:
OPA:
  Can employee query finance.transactions?

GCP IAM:
  Can the Trino workload read the underlying GCS objects?


If every query runs under one Trino workload identity, GCS does not automatically know which employee initiated that query.

Therefore, OPA must prevent unauthorized queries before Trino reads data.

If you need true per-employee storage isolation, design separate storage identities or scoped credential vending rather than assuming the shared workload identity provides it.
10. Docker Compose local development environment
I recommend using Docker Compose as an integration laboratory before deploying to GKE.

The local environment should contain:
Keycloak
8080
Identity


PostgreSQL
5432
Persistence


OPA
8181
Authorization


Trino
8080*
Query engine


Polaris
8182
Iceberg catalog


TrinoHub
Existing
Management UI



*Use a different host port for Trino to avoid conflict with Keycloak.
10.1 Directory structure
enterprise-platform/
│
├── docker-compose.yml
│
├── keycloak/
│   └── realm-enterprise.json
│
├── postgres/
│   └── init-databases.sh
│
├── opa/
│   ├── config.yaml
│   └── policies/
│       ├── common/
│       ├── java/
│       ├── trino/
│       └── polaris/
│
├── trino/
│   ├── config.properties
│   ├── access-control.properties
│   └── catalog/
│       └── polaris.properties
│
├── polaris/
│   └── application.properties
│
└── .env


10.2 Environment variables
.env
POSTGRES_PASSWORD=local-dev-password

KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=local-admin-password

TRINO_OIDC_CLIENT_SECRET=local-trino-secret

POLARIS_CLIENT_ID=trino-service
POLARIS_CLIENT_SECRET=local-polaris-secret

POLARIS_IMAGE=your-built-polaris-image:1.9.1
TRINOHUB_IMAGE=your-existing-trinohub-image:local


These are development credentials only. Never use them in production.
10.3 Docker Compose
docker-compose.yml

services:

  postgres:
    image: postgres:17
    container_name: platform-postgres
    environment:
      POSTGRES_USER: platform
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: platform
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./postgres/init-databases.sh:/docker-entrypoint-initdb.d/init.sh:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U platform"]
      interval: 10s
      timeout: 5s
      retries: 10

  keycloak:
    image: quay.io/keycloak/keycloak:26.2
    command: start-dev --import-realm
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KEYCLOAK_ADMIN}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: platform
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_HTTP_ENABLED: "true"
      KC_HOSTNAME: localhost
    ports:
      - "8080:8080"
    volumes:
      - ./keycloak:/opt/keycloak/data/import:ro
    depends_on:
      postgres:
        condition: service_healthy

  opa:
    image: openpolicyagent/opa:1.4.2
    command:
      - run
      - --server
      - --addr=0.0.0.0:8181
      - --config-file=/config/config.yaml
      - /policies
    ports:
      - "8181:8181"
    volumes:
      - ./opa/config.yaml:/config/config.yaml:ro
      - ./opa/policies:/policies:ro

  polaris:
    image: ${POLARIS_IMAGE}
    ports:
      - "8182:8181"
    volumes:
      - ./polaris/application.properties:/deployments/config/application.properties:ro
    depends_on:
      - postgres
      - keycloak
      - opa

  trino:
    image: trinodb/trino:484
    ports:
      - "8081:8080"
    volumes:
      - ./trino/config.properties:/etc/trino/config.properties:ro
      - ./trino/access-control.properties:/etc/trino/access-control.properties:ro
      - ./trino/catalog:/etc/trino/catalog:ro
    depends_on:
      - opa
      - polaris

  trinohub:
    image: ${TRINOHUB_IMAGE}
    ports:
      - "8082:8080"
    depends_on:
      - keycloak
      - trino

volumes:
  postgres-data:



Important integration notes about this Compose file:
- POLARIS_IMAGE must be a Polaris image built or obtained for your selected release, with the matching external OIDC and OPA configuration.
- TRINOHUB_IMAGE must be the image and port configuration from your existing TrinoHub installation. Its actual container startup command and port may differ.
- The PostgreSQL initialization script must create the keycloak and polaris databases and grant ownership to their respective database users. The simplified Compose example uses one development account; use separate credentials in a real environment.
- The Polaris configuration mount path and chart/container configuration must be checked against the chosen image.
- The example uses HTTP and Keycloak development mode. It is not production-secure.
- Keycloak's local hostname and redirect URLs need to match the local OIDC configuration.
For Polaris, the most reliable starting point is the official Keycloak + OPA example. It contains a working integration example and Compose deployment. Adapt it to your own PostgreSQL and identity configuration instead of inventing Polaris-specific container startup settings.
10.4 OPA configuration
opa/config.yaml
services: {}

decision_logs:
  console: true

bundles: {}

status:
  console: true

default_decision: /system/main


For the initial development environment, mount the policy directory directly.

For production, replace the local policy mount with signed policy bundles distributed from an approved bundle service.
10.5 Trino local configuration
trino/config.properties
coordinator=true
node-scheduler.include-coordinator=true

http-server.http.port=8080

http-server.authentication.type=oauth2

http-server.authentication.oauth2.issuer=http://keycloak:8080/realms/enterprise

http-server.authentication.oauth2.client-id=trino

http-server.authentication.oauth2.client-secret=${ENV:TRINO_OIDC_CLIENT_SECRET}

http-server.authentication.oauth2.oidc.use-userinfo-endpoint=false

access-control.config-files=etc/access-control.properties


This is a local HTTP integration-test configuration only. Trino OAuth2 authentication for production requires HTTPS and appropriate shared-secret configuration.

trino/access-control.properties
access-control.name=opa

opa.policy.uri=http://opa:8181/v1/data/trino/allow


trino/catalog/polaris.properties
connector.name=iceberg

iceberg.catalog.type=rest

iceberg.rest-catalog.uri=http://polaris:8181/api/catalog

iceberg.rest-catalog.warehouse=finance

iceberg.rest-catalog.security=OAUTH2

iceberg.rest-catalog.oauth2.credential=${ENV:POLARIS_CLIENT_ID}:${ENV:POLARIS_CLIENT_SECRET}

iceberg.rest-catalog.oauth2.server-uri=http://keycloak:8080/realms/enterprise/protocol/openid-connect/token

iceberg.rest-catalog.oauth2.scope=PRINCIPAL_ROLE:ALL

iceberg.rest-catalog.http-headers=Polaris-Realm:POLARIS


For local testing, this is a service-principal integration. Make sure the Keycloak client, Polaris role mapping and realm are configured accordingly.

Also verify that the Polaris realm and catalog warehouse exist before testing SQL.
10.6 Start the environment
docker compose up -d


Check services:
docker compose ps


Test OPA:
curl http://localhost:8181/health


Test Keycloak:
curl http://localhost:8080/realms/enterprise/.well-known/openid-configuration


Test Trino:
curl http://localhost:8081/v1/info


Test Polaris:
curl http://localhost:8182/q/health


The Polaris health endpoint depends on the selected Quarkus deployment configuration.
11. GKE production deployment
Now we move from the local lab to production.

I recommend GCP asia-northeast1 as an example region, not a fixed requirement.
11.1 Infrastructure architecture
Google Cloud Platform
VPC / Private Network

GKE Cluster
Identity

Keycloak


Authorization

OPA replicas


Portal

React + Java


Query

Trino coordinator/workers


Catalog

Polaris replicas


TrinoHub

Existing deployment




Cloud SQL

PostgreSQL persistence


Secret Manager

Credentials and secrets


GCS

Iceberg warehouse


Cloud Logging

Audit and monitoring




11.2 Create GKE cluster
Example:
gcloud container clusters create dp-cluster \
  --project=PROJECT_ID \
  --region=asia-northeast1 \
  --release-channel=regular \
  --num-nodes=3 \
  --machine-type=e2-standard-4 \
  --workload-pool=PROJECT_ID.svc.id.goog \
  --enable-ip-alias


For production, also configure:
- Private nodes and appropriate control-plane access.
- Separate node pools for Trino workloads.
- Autoscaling.
- Regional availability.
- Network policies.
- Persistent storage where needed.
Trino workers should use their own autoscaling policy. Avoid putting every workload on the same node pool.
11.3 Create namespaces
kubectl create namespace identity
kubectl create namespace authorization
kubectl create namespace portal
kubectl create namespace query
kubectl create namespace catalog
kubectl create namespace trinohub


11.4 Deploy Keycloak
Use a production Keycloak deployment with Cloud SQL PostgreSQL.

Recommended:
Keycloak
  - 2 or more replicas
  - Cloud SQL PostgreSQL
  - TLS ingress
  - LDAP federation
  - Persistent database
  - Secret Manager credentials


Keycloak should be deployed behind a stable HTTPS endpoint:
https://sso.example.com


Configure:
- LDAP federation.
- Client registrations.
- Group mappers.
- Role mappings.
- Token lifetimes.
- Client secrets.
- Redirect URIs.
Avoid public LDAP access. Connect GKE to your enterprise directory using private connectivity such as VPN or Cloud Interconnect.
11.5 Deploy OPA
For production, use three replicas:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: opa
  namespace: authorization
spec:
  replicas: 3
  selector:
    matchLabels:
      app: opa
  template:
    metadata:
      labels:
        app: opa
    spec:
      containers:
        - name: opa
          image: openpolicyagent/opa:1.4.2
          args:
            - run
            - --server
            - --addr=0.0.0.0:8181
            - --config-file=/config/config.yaml
          ports:
            - containerPort: 8181
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: "1"
              memory: 1Gi


Create an internal service:
apiVersion: v1
kind: Service
metadata:
  name: opa
  namespace: authorization
spec:
  type: ClusterIP
  selector:
    app: opa
  ports:
    - name: http
      port: 8181
      targetPort: 8181


The production OPA configuration needs a bundle source, readiness and liveness probes, and decision-log delivery. Mount the configuration and trust material using ConfigMaps and Secret Manager integration.

For resilience, OPA's replicas should have independently loaded, validated policies and the same signed bundle revision.
11.6 Deploy Polaris
Use the official Helm repository:
helm repo add polaris \
  https://downloads.apache.org/polaris/helm-chart

helm repo update


Install:
helm install polaris polaris/polaris \
  --namespace catalog \
  --create-namespace \
  --values polaris-values.yaml


Your production values must include:
- PostgreSQL metastore.
- External OIDC configuration.
- External credential mode.
- OPA external authorizer.
- TLS.
- Secret references.
- GCS warehouse configuration.
- Resource requests and limits.
- Multiple replicas, if supported by your pinned chart configuration.
The actual polaris-values.yaml must follow the exact versioned chart schema. Do not copy application property names directly into Helm values without verifying the chart's mappings.

Use the Polaris production Helm deployment and Polaris external authentication configuration as the deployment references.
11.7 Deploy Trino
Use the official Trino Helm chart or a controlled Kubernetes deployment.

Coordinator:
1 replica
Dedicated node pool
TLS
OAuth2
OPA access control
Persistent configuration


Workers:
Multiple replicas
Autoscaling
GCS workload identity
Internal-only network


The Trino coordinator should use the internal OPA service:
http://opa.authorization.svc.cluster.local:8181


And Polaris:
https://polaris.example.com/api/catalog


Store the catalog service credentials in Secret Manager. Never place plaintext secrets in Git or ConfigMaps.
11.8 Deploy React and Java
Recommended deployment:
Internet / Corporate Network
          |
          v
Cloud Load Balancer
          |
          v
Ingress / Gateway
          |
     +----+----+
     |         |
     v         v
   React     Java BFF
              |
              +---- Keycloak
              |
              +---- OPA
              |
              +---- Trino
              |
              +---- Polaris


React can be served by a CDN or containerized Nginx.

Java should run in multiple replicas with:
- Readiness and liveness probes.
- OPA timeout configuration.
- JWT issuer and audience validation.
- Session security.
- Distributed session storage if using server-side sessions across replicas.
11.9 Integrate existing TrinoHub
Do not rebuild TrinoHub unless necessary.

Configure its OIDC provider in the existing Settings interface.

Deploy it in the trinohub namespace, preferably using its existing supported deployment model.

Verify:
1. OIDC authentication works.
2. LDAP employee identity maps to the correct TrinoHub user.
3. Management privileges are correctly assigned.
4. The correct Trino cluster is configured.
5. Query identity is not silently replaced by a shared account.
6. The Trino OPA plugin still enforces SQL permissions.
12. End-to-end integration test plan
I would not consider the system complete until all these tests pass.
12.1 Authentication tests
Test	Expected result
Login with AD employee ID	Success
Incorrect AD password	Rejected
Disabled AD employee	Rejected
Employee accesses React	SSO success
Employee accesses TrinoHub	SSO success
Employee accesses Trino	OAuth2 success
Invalid JWT	HTTP 401
Wrong JWT audience	HTTP 401
Expired token	HTTP 401
12.2 Authorization tests
Create three test users:
alice:
  dp-platform-admin

bob:
  finance-analyst

charlie:
  marketing-analyst


Expected authorization results
Operation	Alice	Bob	Charlie
Manage catalog	Allow	Deny	Deny
Read finance	Allow	Allow	Deny
Read marketing	Allow	Deny	Allow
Create table	Allow	Deny	Deny
Delete catalog	Allow	Deny	Deny
12.3 Failure and security tests
Also test:
- OPA unavailable: protected operations fail closed.
- OPA returns malformed response: fail closed.
- Keycloak unavailable: new authentication fails safely.
- LDAP unavailable: existing sessions follow your defined session policy.
- Employee removed from AD group: permissions are revoked within the agreed propagation window.
- TrinoHub local administrator account cannot bypass enterprise data-access controls.
- Direct Polaris API access cannot bypass OPA.
- GCS cannot be accessed using an unauthorized workload identity.
- A user cannot query unauthorized data through a different Trino client.
For group revocation, consider token lifetime, Keycloak session revocation and policy refresh. A five-minute JWT does not by itself guarantee immediate revocation.
13. Production monitoring and auditing
I recommend collecting authorization events from every enforcement point.
Component	Audit information
Keycloak	Login, logout, failed login, token events
Java	API authorization decisions
OPA	Policy decision logs
Trino	Query ID, user, query and authorization outcome
Polaris	Catalog operations and authorization outcomes
TrinoHub	Management operations and query history
GCP	GCS access and IAM audit logs
Recommended monitoring stack:
- Prometheus
- Grafana
- Google Cloud Logging
- Google Cloud Monitoring
Example OPA audit event:
{
  "user": "employee10001",
  "action": "SELECT",
  "resource": "finance.transactions",
  "decision": "ALLOW",
  "policy": "trino.access",
  "timestamp": "2026-12-27T10:00:00Z"
}


Be careful not to log bearer tokens, passwords, client secrets or sensitive SQL literals.
Authorization availability
OPA becomes a critical dependency.

For production:
- Three or more replicas.
- Pod anti-affinity across nodes.
- Resource limits and autoscaling.
- Readiness checks.
- Policy bundle validation.
- Policy revision monitoring.
- Network restrictions.
- Fail-closed authorization.
A policy bundle update should be atomic and tested before deployment.
14. Recommended implementation order
This is the order I would actually follow to avoid debugging six systems simultaneously.
1. Milestone 1 – Identity
   
   Deploy Keycloak and connect AD.
   
   Deliverable: Employee ID/password login and JWT.
2. Milestone 2 – Java authorization
   
   Implement Spring Security and OPA.
   
   Deliverable: React users can access permitted APIs only.
3. Milestone 3 – Trino authorization
   
   Configure OAuth2 and OPA access control.
   
   Deliverable: Different employees see different datasets.
4. Milestone 4 – Polaris
   
   Enable external Keycloak authentication and external OPA authorization.
   
   Deliverable: Polaris operations are authorized by OPA.
5. Milestone 5 – TrinoHub
   
   Integrate the existing installation using OIDC.
   
   Deliverable: Enterprise SSO without replacing the Python backend.
6. Milestone 6 – GCS
   
   Configure Workload Identity and GCS permissions.
   
   Deliverable: Trino reads and writes Iceberg data securely.
7. Milestone 7 – GKE production
   
   Deploy high availability, monitoring, audit and security controls.
   
   Deliverable: Production-ready platform.
15. Final design decisions and important limitations
Before implementation, I want to highlight four areas that deserve special attention.
Area	Design decision	Risk / limitation
Identity	Keycloak + AD	LDAP availability and group synchronization
Authorization	OPA	Each component requires its own input adapter
Polaris	External OIDC + OPA	OPA integration is preview in 1.9.1
Trino → Polaris	Service identity initially	Per-user token forwarding is not automatic in OSS Trino
GCS	GKE Workload Identity	Workload identity is not employee-level authorization
TrinoHub	Existing OIDC integration	Native RBAC remains separate from OPA
My strongest recommendation: build the identity and authorization platform first, then integrate the data platform.

Do not try to make TrinoHub, Trino and Polaris all independently interpret AD groups and maintain separate business rules. Normalize identities and policies centrally, and keep enforcement at each service boundary.
16. Official technical references
These are the key implementation documents I would use as the engineering team's reference set.
Identity and enterprise SSO
- Keycloak documentation
- Keycloak administration guide
Authorization
- OPA documentation
- Trino OPA access control
- Polaris OPA integration
Catalog and query
- Polaris + Keycloak + OPA
- Polaris + Trino
- Trino OAuth2 authentication
- TrinoHub SSO
GCP infrastructure
- GKE Workload Identity Federation
- Configure workload identity
- GCS IAM

17. What I would build first
I would turn this design into a small, independently testable repository:
enterprise-auth-platform/
│
├── infrastructure/
│   ├── docker-compose/
│   └── gke/
│
├── identity/
│   ├── keycloak/
│   ├── realm-config/
│   └── ldap-mappers/
│
├── authorization/
│   ├── opa/
│   ├── policies/
│   └── tests/
│
├── backend/
│   └── java-spring-security/
│
├── frontend/
│   └── react-oidc/
│
├── integrations/
│   ├── trino/
│   ├── polaris/
│   ├── trinohub/
│   └── gcp-gcs/
│
└── docs/
    ├── architecture.md
    ├── token-flows.md
    ├── authorization-model.md
    └── deployment.md


The first runnable vertical slice should be:
First implementation target
AD → Keycloak → React → Java → OPA

Once this works, add Trino, then Polaris, then TrinoHub and GCS.

This gives you a working enterprise identity foundation before introducing the more complicated data-platform authorization integrations.