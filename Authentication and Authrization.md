# **Centralized authentication and authorization architecture**

For your internal data platform, I recommend a **Keycloak + OPA centralized authorization architecture**, integrated with React, Spring Boot, Trino and Apache Polaris.

The objective is to have one place to define authorization policies, while every backend system independently enforces those policies.

Your target architecture will have these characteristics:

1. Users authenticate once through Keycloak.
2. React and Java use OIDC.
3. Trino authenticates users using JWT/OIDC and delegates authorization to OPA.
4. Polaris uses external identity and, where supported by your release, OPA as its external policy decision point.
5. Java delegates API authorization to OPA.
6. OPA is the central authorization decision engine.
7. No user should be able to bypass authorization by accessing Trino, Polaris or object storage directly.

## **1. Target architecture**

## **Internal Data Platform**

Single identity · Centralized policies · Distributed enforcement

**React Portal**

Login · Catalog UI · SQL UI

**Java API**

Spring Boot · API gateway logic

OIDC / OAuth 2.0

**Keycloak – Identity Provider**

Authentication authority

Users · Groups · SSO · MFA · JWT · JWKS

User identity / access tokens

**Trino**

JWT authentication

OPA access control

**Polaris**

OAuth authentication

External PDP integration

**OPA – Central Policy Decision Point**

Rego · RBAC · ABAC · Resource permissions

**Data resources**

Iceberg · S3/GCS · Catalogs · Schemas · Tables

### **Component responsibilities**

| Component   | Responsibility                                   |
| ----------- | ------------------------------------------------ |
| Keycloak    | Authentication and identity                      |
| React       | Login and user interface                         |
| Spring Boot | API security and OPA integration                 |
| OPA         | Central policy evaluation                        |
| Trino       | SQL execution and query-level enforcement        |
| Polaris     | Iceberg catalog management and enforcement       |
| S3/GCS      | Physical data storage and storage-level security |

**Important design choice:** OPA owns the authorization policy. Trino and Polaris are enforcement points, not independent sources of business permissions.

However, each enforcement point needs a compatible integration. A central policy engine does not automatically make every system enforce its decisions.

## **2. Identity and authorization model**

I suggest separating identity, organizational membership, platform roles and resource permissions.

### **2.1 Identity model**

Use Keycloak to manage:

```plaintext
Keycloak
  |
  +-- Users
  |     +-- alice
  |     +-- bob
  |     +-- charlie
  |
  +-- Groups
  |     +-- /engineering
  |     +-- /data-analysts
  |     +-- /data-engineers
  |     +-- /platform-admins
  |
  +-- Client roles
        +-- platform-admin
        +-- data-admin
        +-- data-engineer
        +-- data-analyst
        +-- viewer
```

I would use groups for organizational membership and roles for application permissions.

### **2.2 Authorization model**

Use RBAC combined with ABAC.

- RBAC: User has a platform role.
- ABAC: Authorization depends on resource attributes, ownership, environment and other conditions.

Example:

| Role           | Catalog | Schema    | Table          | Action                |
| -------------- | ------- | --------- | -------------- | --------------------- |
| platform-admin | All     | All       | All            | All                   |
| data-admin     | sales   | All       | All            | All                   |
| data-engineer  | sales   | analytics | All            | SELECT, CREATE, ALTER |
| data-analyst   | sales   | analytics | Granted tables | SELECT                |
| viewer         | sales   | public    | Granted tables | SELECT                |

A critical distinction: a role does not automatically imply access to every resource. The policy must evaluate both the role and the resource.

### **2.3 Canonical permission model**

I recommend defining permissions in terms of:

```plaintext
Subject:
  user
  groups
  roles

Resource:
  tenant
  catalog
  schema
  table
  column

Action:
  read
  create
  alter
  drop
  delete
  execute
  manage
```

For example:

```json
{
  "subject": {
    "user": "alice",
    "groups": ["data-analysts"],
    "roles": ["data-analyst"]
  },
  "resource": {
    "type": "table",
    "catalog": "sales",
    "schema": "analytics",
    "name": "orders"
  },
  "action": "read"
}
```

This becomes the common authorization vocabulary for Java, Trino and Polaris.

## **3. Authentication and identity propagation**

This is the most important part of the implementation.

You need to preserve the original user's identity throughout the request chain.

### **3.1 User login flow**

Use OIDC Authorization Code Flow with PKCE.

1. **User → React**

   User opens your data platform.
2. **React → Keycloak**

   Redirect to Keycloak login.
3. **Keycloak → React**

   Return authorization code; React exchanges it using PKCE.
4. **React → Java**

   Send access token to Spring Boot API.
5. **Java → OPA**

   Validate authorization against the user's identity and requested resource.
6. **Java → React**

   Return the authorized API response.

Example access token claims:

```json
{
  "iss": "http://keycloak:8080/realms/data-platform",
  "sub": "user-123",
  "preferred_username": "alice",
  "groups": [
    "data-analysts"
  ],
  "resource_access": {
    "data-platform": {
      "roles": [
        "data-analyst"
      ]
    }
  },
  "aud": ["data-platform-api"],
  "exp": 1800000000
}
```

Use a stable user identifier (`sub`) as the canonical identity. Treat usernames and group names as attributes, not permanent identifiers.

### **3.2 Identity propagation to Trino**

There are two possible approaches.

**Approach A – Direct OIDC login to Trino (recommended)**

```plaintext
User
 |
 v
Trino JDBC / Web UI
 |
 v
Keycloak OIDC
 |
 v
Trino Coordinator
 |
 v
OPA
```

The user authenticates directly with Keycloak. Trino derives the authenticated user identity and passes the username and groups to OPA.

This is preferable for direct JDBC and CLI connections.

**Approach B – Java executes Trino queries**

```plaintext
React
  |
  v
Java Backend
  |
  v
Trino JDBC
  |
  v
OPA
```

Java must preserve the user's identity when creating the Trino connection. Do not connect every user as `data_platform_service`.

A service account is suitable for background jobs, but it must have its own restricted identity and policy.

For interactive queries, use a delegated user token or a supported token-exchange/on-behalf-of design. Do not blindly forward the original token unless its audience, issuer and intended recipient are appropriate.

### **3.3 Identity propagation to Polaris**

The Polaris Keycloak + OPA integration is particularly useful here.

The current official Polaris guide describes a fully external principal architecture:

- Keycloak authenticates the user.
- Polaris accepts external identities.
- Polaris passes actor and action context to OPA.
- OPA makes the authorization decision.
- Polaris enforces the decision.

This can eliminate the need to pre-create every user in the Polaris metastore.

See the official [Polaris Keycloak + OPA guide](https://polaris.apache.org/guides/keycloak-opa/?utm_source=chatgpt.com).

**Important:** This fully external principal mode replaces Polaris's built-in authorizer for the configured realm. Do not enable both and assume that OPA automatically overrides native grants.

## **4. Keycloak implementation**

### **4.1 Create a realm**

Create a realm:

```plaintext
data-platform
```

Create these clients:

| Client                | Type         | Purpose                  |
| --------------------- | ------------ | ------------------------ |
| `data-platform-react` | Public       | React SPA, PKCE          |
| `data-platform-api`   | Confidential | Java API                 |
| `trino`               | Confidential | Trino OAuth client       |
| `polaris`             | Confidential | Polaris OIDC integration |

Recommended settings:

**React client**

- Client authentication: OFF
- Standard flow: ON
- Direct access grants: OFF
- PKCE: S256
- Valid redirect URIs: your React application URL

**Java client**

- Client authentication: ON
- Service accounts: enable only if required for background operations.
- Audience: `data-platform-api`

**Trino client**

- Client authentication: ON
- Standard flow: ON
- Valid redirect URI: `https://trino.example.com/oauth2/callback`

**Polaris client**

- Configure according to the Polaris external IdP example.
- Include the expected username and role claims.
- Use the same Keycloak realm.

### **4.2 Create client roles**

For `data-platform-api`, define:

```plaintext
platform-admin
data-admin
data-engineer
data-analyst
viewer
```

Map the roles to users or groups.

### **4.3 Add token claims**

Configure protocol mappers to provide:

```json
{
  "preferred_username": "alice",
  "groups": [
    "data-analysts"
  ],
  "resource_access": {
    "data-platform-api": {
      "roles": [
        "data-analyst"
      ]
    }
  }
}
```

Do not assume that all components automatically interpret the same claim structure. Explicitly configure claim mapping for each integration.

For implementation details, see [Keycloak documentation](https://www.keycloak.org/documentation?utm_source=chatgpt.com).

## **5. OPA implementation**

This is where we establish centralized authorization.

I recommend separating the policies into packages.

```plaintext
opa/
  config/
    config.yaml

  policies/
    common.rego
    java-api.rego
    trino.rego
    polaris.rego

  data/
    authorization.json
```

### **5.1 Central authorization data**

Create `data/authorization.json`:

```json
{
  "users": {
    "alice": {
      "roles": ["data-analyst"],
      "groups": ["data-analysts"]
    },
    "bob": {
      "roles": ["data-engineer"],
      "groups": ["data-engineers"]
    },
    "admin": {
      "roles": ["platform-admin"],
      "groups": ["platform-admins"]
    }
  },
  "permissions": {
    "data-analyst": [
      {
        "catalog": "sales",
        "schema": "analytics",
        "table": "orders",
        "actions": ["SELECT"]
      },
      {
        "catalog": "sales",
        "schema": "analytics",
        "table": "products",
        "actions": ["SELECT"]
      }
    ],
    "data-engineer": [
      {
        "catalog": "sales",
        "schema": "analytics",
        "table": "*",
        "actions": ["SELECT", "INSERT", "CREATE", "ALTER"]
      }
    ]
  }
}
```

This is an initial policy-data example, not a production user database.

In production, manage these assignments through an authorization administration API and publish versioned OPA bundles.

### **5.2 Common Rego policy**

Create `policies/common.rego`:

```rego
package common

import rego.v1

default is_admin := false

is_admin if {
    "platform-admin" in data.authorization.users[input.user].roles
}

user_roles := object.get(
    data.authorization.users,
    input.user,
    {"roles": []}
).roles
```

### **5.3 Java API authorization policy**

Create `policies/java-api.rego`:

```rego
package platform.api

import rego.v1

default allow := false

# Platform administrators
allow if {
    "platform-admin" in input.subject.roles
}

# Analysts can read catalog information
allow if {
    "data-analyst" in input.subject.roles
    input.action == "catalog:read"
}

# Engineers can manage schemas
allow if {
    "data-engineer" in input.subject.roles
    input.action in {
        "schema:read",
        "schema:create",
        "schema:update"
    }
}
```

The Java API will query:

```http
POST http://opa:8181/v1/data/platform/api/allow
```

Request:

```json
{
  "input": {
    "subject": {
      "user": "alice",
      "roles": ["data-analyst"]
    },
    "resource": {
      "type": "catalog",
      "name": "sales"
    },
    "action": "catalog:read"
  }
}
```

Response:

```json
{
  "result": true
}
```

### **5.4 Trino authorization policy**

This policy must follow Trino's actual OPA request schema, which is different from your Java API schema.

Trino sends:

```json
{
  "context": {
    "identity": {
      "user": "alice",
      "groups": []
    }
  },
  "action": {
    "operation": "SelectFromColumns",
    "resource": {
      "table": {
        "catalogName": "sales",
        "schemaName": "analytics",
        "tableName": "orders",
        "columns": ["order_id", "amount"]
      }
    }
  }
}
```

Create `policies/trino.rego`:

```rego
package trino

import rego.v1

default allow := false

user := object.get(
    data.authorization.users,
    input.context.identity.user,
    {"roles": []}
)

roles := user.roles

is_admin if {
    "platform-admin" in roles
}

is_analyst if {
    "data-analyst" in roles
}

is_engineer if {
    "data-engineer" in roles
}

table := input.action.resource.table

allow if {
    is_admin
}

# Analyst: read permitted sales tables
allow if {
    is_analyst
    input.action.operation == "SelectFromColumns"
    table.catalogName == "sales"
    table.schemaName == "analytics"
    table.tableName in {"orders", "products"}
}

# Engineer: access and modify analytics tables
allow if {
    is_engineer
    input.action.operation in {
        "SelectFromColumns",
        "InsertIntoTable",
        "CreateTable",
        "AddColumn",
        "RenameTable"
    }
    table.catalogName == "sales"
    table.schemaName == "analytics"
}
```

This is a starter policy. Before production, extend it to cover all Trino operations, including metadata discovery, views, procedures, grants, and other resource types. Explicitly handle `targetResource` for rename operations and test every SQL operation you intend to support.

Also, `CreateTable` and `InsertIntoTable` do not necessarily have the same request resource shape as `SelectFromColumns`. The example above demonstrates the authorization model, not a complete production policy.

**Very important:** Trino's OPA plugin expects a JSON response with a boolean `allow` field. It does not expect the Java API's generic `result` response.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://trino.io\&sz=32)

Trino 484 Documentation+1



### **5.5 Polaris authorization policy**

Polaris has its own external PDP request contract.

For fully external principals, the official guide uses:

```rego
package polaris.authz

import rego.v1

default allow := false

allow if {
    "service_admin" in input.actor.roles
}
```

For your actual implementation, use mapped Keycloak roles:

```rego
package polaris.authz

import rego.v1

default allow := false

is_admin if {
    "platform-admin" in input.actor.roles
}

is_engineer if {
    "data-engineer" in input.actor.roles
}

is_analyst if {
    "data-analyst" in input.actor.roles
}

# Administrative actions
allow if {
    is_admin
}

# Analysts can list and load data resources
allow if {
    is_analyst
    input.action in {
        "LIST_CATALOGS",
        "GET_CATALOG",
        "LIST_NAMESPACES",
        "LOAD_NAMESPACE_METADATA",
        "LIST_TABLES",
        "LOAD_TABLE",
        "LOAD_TABLE_WITH_READ_DELEGATION"
    }
}
```

This is intentionally a partial policy. Add engineer permissions using the exact Polaris action names and resource fields supported by your deployed release.

The Polaris example documents `input.actor.roles` and `input.action`, including the external role mapping.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://polaris.apache.org\&sz=32)

Apache Polaris+1



**Important:** Polaris uses a different OPA contract from Trino. Keep separate Rego packages and separate endpoint paths.

### **5.6 OPA configuration**

For local development, create `opa/config.yaml`:

```yaml
services: []

bundles: {}

decision_logs:
  console: true
```

For a simple development environment, you can mount the policies and data directly into OPA and use:

```bash
opa run \
  --server \
  --addr=0.0.0.0:8181 \
  --watch \
  /policies \
  /data
```

For production, use signed bundles, a controlled policy release pipeline, and decision logging.

## **6. Java Spring Boot implementation**

Your Java backend should be a Resource Server and a Policy Enforcement Point (PEP).

Recommended dependencies:

```xml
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
        <artifactId>spring-boot-starter-webflux</artifactId>
    </dependency>
</dependencies>
```

### **6.1 Spring Security configuration**

`application.yml`:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/data-platform
```

`SecurityConfig.java`:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth -> oauth
                .jwt(Customizer.withDefaults())
            )
            .build();
    }
}
```

For production, use HTTPS, configure the correct issuer and audience validation, and do not disable CSRF if you use cookie-based browser authentication.

### **6.2 OPA authorization service**

Create `OpaAuthorizationService.java`:

```java
@Service
public class OpaAuthorizationService {

    private final WebClient client;

    public OpaAuthorizationService(
            WebClient.Builder builder) {

        this.client = builder
            .baseUrl("http://opa:8181")
            .build();
    }

    public boolean authorize(
            String user,
            List<String> roles,
            String resource,
            String action) {

        Map<String, Object> input = Map.of(
            "subject", Map.of(
                "user", user,
                "roles", roles
            ),
            "resource", Map.of(
                "name", resource
            ),
            "action", action
        );

        Map<String, Object> response = client.post()
            .uri("/v1/data/platform/api/allow")
            .bodyValue(Map.of("input", input))
            .retrieve()
            .bodyToMono(new ParameterizedTypeReference<
                Map<String, Object>>() {})
            .block(Duration.ofSeconds(2));

        return response != null
            && Boolean.TRUE.equals(response.get("result"));
    }
}
```

Production code should handle timeouts, unavailable OPA, malformed responses and errors as denial. Do not allow a request just because OPA is unavailable.

### **6.3 Use it in your REST API**

```java
@RestController
@RequestMapping("/api/catalogs")
public class CatalogController {

    private final OpaAuthorizationService opa;

    public CatalogController(
            OpaAuthorizationService opa) {
        this.opa = opa;
    }

    @GetMapping
    public ResponseEntity<?> listCatalogs(
            JwtAuthenticationToken auth) {

        Jwt jwt = auth.getToken();

        String user = jwt.getSubject();

        List<String> roles = auth.getAuthorities()
            .stream()
            .map(GrantedAuthority::getAuthority)
            .toList();

        boolean allowed = opa.authorize(
            user,
            roles,
            "sales",
            "catalog:read"
        );

        if (!allowed) {
            return ResponseEntity.status(403).build();
        }

        return ResponseEntity.ok(
            List.of("sales")
        );
    }
}
```

One implementation refinement: map Keycloak client roles into Spring authorities with a custom JWT authority converter. The default Spring converter does not automatically understand the nested `resource_access` structure.

For API-level enforcement, I would eventually implement a reusable authorization annotation:

```java
@PreAuthorize("@authorization.canReadCatalog(authentication, #name)")
@GetMapping("/{name}")
public Catalog getCatalog(
    @PathVariable String name) {
    // ...
}
```

This avoids repeating OPA calls in every controller.

## **7. Trino configuration**

Trino provides a native OPA access-control plugin, so no custom Java plugin is required.

### **7.1 Authentication**

`etc/config.properties`:

```properties
coordinator=true
node-scheduler.include-coordinator=true

http-server.https.enabled=true
http-server.https.port=8443
http-server.https.keystore.path=/etc/trino/certs/trino-keystore.p12
http-server.https.keystore.key=changeit

http-server.authentication.type=oauth2

http-server.authentication.oauth2.issuer=https://id.example.com/realms/data-platform
http-server.authentication.oauth2.client-id=trino
http-server.authentication.oauth2.client-secret=${ENV:TRINO_CLIENT_SECRET}

http-server.authentication.oauth2.principal-field=preferred_username
http-server.authentication.oauth2.oidc.use-userinfo-endpoint=false

web-ui.authentication.type=oauth2

discovery.uri=https://trino.example.com:8443
```

The example assumes your Keycloak issuer is accessible to Trino and the TLS certificate is trusted.

For production:

- Use a real TLS certificate.
- Store the client secret in a secrets manager.
- Validate the issuer and audience.
- Configure the Trino callback URL in Keycloak.
- Configure the Trino internal communication security separately.

Trino's OAuth2 integration supports browser-based authorization code flow and machine-to-machine client credentials flow. It requires HTTPS.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://trino.io\&sz=32)

Trino 484 Documentation+1



### **7.2 Authorization**

Create `etc/access-control.properties`:

```properties
access-control.name=opa

opa.policy.uri=http://opa:8181/v1/data/trino/allow

opa.policy.row-filters-uri=http://opa:8181/v1/data/trino/rowFilters

opa.policy.column-masking-uri=http://opa:8181/v1/data/trino/columnMask

opa.log-requests=false
opa.log-responses=false
```

This gives you:

- Catalog authorization
- Schema authorization
- Table authorization
- Column authorization
- Row filtering
- Column masking

### **7.3 Identity mapping**

For this architecture, I recommend:

```plaintext
Keycloak username
       |
       v
Trino authenticated principal
       |
       v
OPA input.context.identity.user
       |
       v
OPA central user/role mapping
```

You do not need to make Trino independently maintain the master user-role database.

OPA can resolve the user through its authorization data or a versioned bundle.

This also avoids relying on Trino's `groups` field being automatically populated from a nested Keycloak JWT claim.

### **7.4 Row-level security example**

Suppose analysts can only see orders belonging to their department.

In `trino.rego`:

```rego
package trino

import rego.v1

rowFilters contains {
    "expression": "department = 'sales'"
} if {
    input.action.resource.table.catalogName == "sales"
    input.action.resource.table.schemaName == "analytics"
    input.action.resource.table.tableName == "orders"

    "data-analyst" in object.get(
        data.authorization.users[
            input.context.identity.user
        ],
        "roles",
        []
    )
}
```

Configure the row-filter URI as above.

This example assumes `department` is a valid column and that analysts share the same department. For user-specific row filtering, generate the expression from a trusted policy attribute, not from arbitrary client input.

## **8. Polaris configuration**

This is the most interesting part of your architecture.

Polaris already provides an official integration example combining:

- Keycloak external authentication
- External principals
- OPA external authorization

You can use this instead of developing a custom Polaris authorization plugin.

### **8.1 Polaris authentication settings**

The essential settings for the fully external principal model are:

```properties
polaris.authentication.type=external

polaris.authentication.credential-mode=external
```

The external IdP and OPA authorizer must also be configured.

These two settings alone are not sufficient to start Polaris.

In particular, the external authentication configuration, OIDC issuer, claim mapping, external authorizer implementation and OPA endpoint must match your Polaris version.

### **8.2 Polaris identity flow**

```plaintext
User
 |
 v
Keycloak
 |
 | Access Token
 v
Polaris REST API
 |
 | Extract actor and action
 v
OPA
 |
 | Allow / Deny
 v
Polaris
```

### **8.3 Polaris roles**

For Polaris, map Keycloak roles to the roles consumed by your Rego policy.

Example:

```json
{
  "resource_access": {
    "polaris": {
      "roles": [
        "data-analyst"
      ]
    }
  }
}
```

OPA receives the mapped roles through `input.actor.roles`.

### **8.4 Important operational distinction**

In external credential mode:

- Polaris's internal token endpoint is disabled for the realm.
- The user obtains a token from Keycloak.
- The external principal does not need to exist in the Polaris metastore.
- OPA replaces the built-in Polaris authorizer for that realm.

The Polaris guide explicitly documents these behaviors.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://polaris.apache.org\&sz=32)

Apache Polaris+1



Official implementation: [Polaris Keycloak + OPA guide](https://polaris.apache.org/guides/keycloak-opa/?utm_source=chatgpt.com).

## **9. Docker Compose implementation**

I recommend building this in two stages rather than inventing a Polaris container configuration that may not match your chosen Polaris release.

The official Polaris example already provides a tested starting point for the difficult Keycloak + Polaris + OPA integration.

### **9.1 Project structure**

```plaintext
data-platform-security/
│
├── docker-compose.yml
│
├── keycloak/
│   └── realm/
│       └── data-platform-realm.json
│
├── opa/
│   ├── policies/
│   │   ├── common.rego
│   │   ├── java-api.rego
│   │   ├── trino.rego
│   │   └── polaris.rego
│   └── data/
│       └── authorization.json
│
├── trino/
│   ├── etc/
│   │   ├── config.properties
│   │   ├── access-control.properties
│   │   └── jvm.config
│   └── certs/
│       └── trino-keystore.p12
│
└── java-api/
    └── ...
```

### **9.2 Docker Compose**

Here is the infrastructure Compose file for the shared Keycloak and OPA services, plus a Trino coordinator.

```yaml

services:
  keycloak-db:
    image: postgres:16
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${KC_DB_PASSWORD}
    volumes:
      - keycloak-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 5s
      timeout: 3s
      retries: 20

  keycloak:
    image: quay.io/keycloak/keycloak:26.2.5
    command: start-dev --import-realm
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://keycloak-db:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
    ports:
      - "8080:8080"
    volumes:
      - ./keycloak/realm:/opt/keycloak/data/import
    depends_on:
      keycloak-db:
        condition: service_healthy

  opa:
    image: openpolicyagent/opa:1.4.2
    command:
      - run
      - --server
      - --addr=0.0.0.0:8181
      - --watch
      - /policies
      - /data
    ports:
      - "8181:8181"
    volumes:
      - ./opa/policies:/policies:ro
      - ./opa/data:/data:ro

  trino:
    image: trinodb/trino:484
    ports:
      - "8443:8443"
    volumes:
      - ./trino/etc:/etc/trino:ro
      - ./trino/certs:/etc/trino/certs:ro
    environment:
      TRINO_CLIENT_SECRET: ${TRINO_CLIENT_SECRET}
    depends_on:
      - opa
      - keycloak

volumes:
  keycloak-db:

```

Create `.env`:

```dotenv
KC_DB_PASSWORD=change-this
KC_ADMIN_PASSWORD=change-this
TRINO_CLIENT_SECRET=change-this
```

Use strong secrets even in a shared development environment. Do not commit `.env` to Git.

**Important setup requirements for this Compose example:**

1. Import a realm containing the clients and claim mappers described earlier.
2. Generate a PKCS12 TLS keystore and configure the Trino certificate.
3. Configure a stable hostname and issuer URL reachable both from the browser and from the containers. Do not use `localhost` as the issuer inside a multi-container environment.
4. Set the Trino client secret in the corresponding Keycloak client.
5. Configure the realm issuer to match the `issuer` in Trino's configuration.
6. This is the authentication and Trino authorization starter stack. It does not yet start Polaris or the Java application.

### **9.3 Start the services**

```bash
docker compose up -d
```

Check:

```bash
docker compose ps
```

OPA health:

```bash
curl http://localhost:8181/health
```

Keycloak:

```plaintext
http://localhost:8080
```

Trino:

```plaintext
https://localhost:8443
```

The browser will need to trust your development certificate.

### **9.4 Add Polaris**

For Polaris, I recommend using its actual upstream example first.

```bash
git clone https://github.com/apache/polaris.git

cd polaris

./gradlew \
  :polaris-server:assemble \
  :polaris-server:quarkusAppPartsBuild \
  -Dquarkus.container-image.build=true
```

Then run the upstream Keycloak + OPA example:

```bash
docker compose \
  -f site/content/guides/keycloak-opa/docker-compose.yml \
  up
```

The exact Compose path and build command are documented in the current [Polaris integration guide](https://polaris.apache.org/guides/keycloak-opa/?utm_source=chatgpt.com).

For a unified deployment, merge the Polaris service and its PostgreSQL dependency into the shared Compose project, and point Polaris and Trino to the same OPA service. Also ensure they use the same Keycloak realm and compatible network DNS.

Do not run two independent OPA instances with separate policy data if you intend to have one centralized policy authority.

## **10. End-to-end authorization flows**

Let's put everything together.

### **Flow A: User accesses the React portal**

```plaintext
Alice
  |
  v
React
  |
  | OIDC Authorization Code + PKCE
  v
Keycloak
  |
  | JWT Access Token
  v
React
  |
  | Authorization: Bearer <token>
  v
Spring Boot
  |
  | Validate JWT
  | Extract subject and roles
  v
OPA
  |
  | Evaluate platform.api
  v
Allow / Deny
  |
  v
Spring Boot API
```

### **Flow B: User executes SQL in Trino**

```plaintext
Alice
  |
  v
Trino JDBC / SQL Client
  |
  | OAuth2 Authorization Code
  v
Keycloak
  |
  | Access Token
  v
Trino Coordinator
  |
  | Authenticate Alice
  | Evaluate SQL permissions
  v
OPA
  |
  | Evaluate platform.trino
  v
Allow / Deny
  |
  v
Trino executes SQL
  |
  v
Iceberg / Polaris / Object Storage
```

### **Flow C: User accesses Polaris directly**

```plaintext
Alice
  |
  v
React / Iceberg REST Client
  |
  | Keycloak Access Token
  v
Polaris
  |
  | External authentication
  | Build authorization context
  v
OPA
  |
  | Evaluate platform.polaris
  v
Allow / Deny
  |
  v
Polaris REST API
```

### **Important: Trino-to-Polaris identity**

There are actually two different authorization paths:

| Access path                                                | Identity seen by Polaris  |
| ---------------------------------------------------------- | ------------------------- |
| User directly calls Polaris                                | User's external principal |
| Trino connects to Polaris using shared catalog credentials | Trino's service principal |

This distinction matters.

For the second path, Trino's OPA authorization is responsible for enforcing the actual end-user permissions. Polaris authorizes the Trino service principal to perform the required catalog operations.

Do not assume that Polaris automatically receives the original SQL user's identity.

My recommendation:

- Trino OPA enforces end-user SQL permissions.
- Polaris OPA enforces catalog access for Trino's service identity and direct Polaris users.
- S3/GCS IAM protects the underlying physical storage.
- Do not expose unrestricted storage credentials to end users.

This avoids an identity propagation gap.

## **11. Authorization administration UI**

Since you already have React + Java, I would build an authorization management module into your portal.

Suggested menu:

```plaintext
Data Platform
  |
  +-- Dashboard
  |
  +-- Catalog Management
  |     +-- Catalogs
  |     +-- Schemas
  |     +-- Tables
  |
  +-- Security Management
        |
        +-- Users
        +-- Groups
        +-- Roles
        +-- Permissions
        +-- Policies
        +-- Authorization Audit
```

### **Suggested administration screens**

**1. Role management**

Example role assignment interface

**data-analyst**

Role

Permissions

Read catalog metadata

Read sales.analytics.orders

Read sales.analytics.products

**2. User assignment**

alice\@company.com

Active

Assigned role: data-analyst

**3. Resource permissions**

| Resource               | Permission |
| ---------------------- | ---------- |
| sales                  | Read       |
| sales.analytics.orders | Read       |
| finance.salary         | Denied     |

### **Backend APIs**

I would implement these APIs:

| API                              | Purpose             |
| -------------------------------- | ------------------- |
| `GET /api/security/users`        | List users          |
| `GET /api/security/roles`        | List roles          |
| `POST /api/security/roles`       | Create role         |
| `POST /api/security/assignments` | Assign role         |
| `GET /api/security/policies`     | List policies       |
| `POST /api/security/policies`    | Publish policy      |
| `GET /api/security/decisions`    | Authorization audit |

One design decision: keep user and group lifecycle in Keycloak, while your Java service manages resource-level permission assignments and publishes authorization data to OPA.

Don't let the React frontend edit Rego directly in production. Provide a controlled permission model, validate the generated policy data, and publish versioned bundles.

## **12. Testing strategy**

Before production, validate the following matrix.

Assume:

- Alice = data-analyst
- Bob = data-engineer
- Charlie = platform-admin

| Test                   | Alice | Bob    | Charlie |
| ---------------------- | ----- | ------ | ------- |
| Login through Keycloak | Allow | Allow  | Allow   |
| Read sales catalog     | Allow | Allow  | Allow   |
| Read sales orders      | Allow | Allow  | Allow   |
| Create sales table     | Deny  | Allow  | Allow   |
| Drop sales table       | Deny  | Deny\* | Allow   |
| Read finance salary    | Deny  | Deny   | Allow   |
| Access Java admin API  | Deny  | Deny   | Allow   |

*Assuming Bob has not been granted DROP permission.*

### **Test OPA directly**

```bash
curl -X POST \
  http://localhost:8181/v1/data/platform/api/allow \
  -H "Content-Type: application/json" \
  -d '{
    "input": {
      "subject": {
        "user": "alice",
        "roles": ["data-analyst"]
      },
      "resource": {
        "name": "sales"
      },
      "action": "catalog:read"
    }
  }'
```

Expected:

```json
{
  "result": true
}
```

### **Test Trino policy directly**

```bash
curl -X POST \
  http://localhost:8181/v1/data/trino/allow \
  -H "Content-Type: application/json" \
  -d '{
    "input": {
      "context": {
        "identity": {
          "user": "alice",
          "groups": []
        }
      },
      "action": {
        "operation": "SelectFromColumns",
        "resource": {
          "table": {
            "catalogName": "sales",
            "schemaName": "analytics",
            "tableName": "orders",
            "columns": ["order_id"]
          }
        }
      }
    }
  }'
```

Expected:

```json
{
  "result": {
    "allow": true
  }
}
```

The exact response shape above is what Trino's OPA integration expects: a boolean `allow` property inside the result object.

### **Test Polaris**

Use the Keycloak-issued token and access the management API:

```bash
curl \
  http://localhost:8181/api/management/v1/catalogs \
  -H "Authorization: Bearer $KEYCLOAK_TOKEN" \
  -H "Polaris-Realm: POLARIS"
```

Use a valid external principal and the role mappings configured in your Polaris realm.

## **13. Production considerations**

Before deployment, I would address these items.

| Area              | Recommendation                                      |
| ----------------- | --------------------------------------------------- |
| Token lifetime    | Short-lived access tokens                           |
| Token storage     | Prefer secure BFF cookies or memory-only SPA tokens |
| TLS               | Enforce HTTPS everywhere                            |
| OPA availability  | HA deployment, fail closed                          |
| Policy deployment | Versioned, signed bundles                           |
| Audit             | Record user, resource, action and decision          |
| Role management   | Centralize identity roles in Keycloak               |
| Policy changes    | Review and approval workflow                        |
| Storage           | Restrict direct S3/GCS access                       |
| Service accounts  | Separate identities and least privilege             |
| Cache             | Use short TTLs and account for revocation           |
| Network           | Only trusted internal services can call OPA         |

One particularly important point: OPA's REST API should not be publicly exposed. Only trusted PEPs should be able to query the policy decision endpoints.

Also, avoid logging complete JWTs or client secrets in authorization audit records.

## **14. Recommended implementation order**

I would implement the system in this order:

1.

   First

   **Keycloak + React + Java**

   Complete SSO, JWT validation, user identity and API authorization.

2. **OPA + Java**

   Implement the common authorization model and policy administration APIs.

3. **Trino + OPA**

   Add SQL-level authorization, row filtering and column masking.

4. **Polaris + Keycloak + OPA**

   Integrate the external principal and external PDP model.

5. **Unified security administration**

   Add role management, resource permissions, audit logs and policy publishing.

### **Official technical references**

These are the documentation pages I would use as implementation references:

| Component              | Documentation                                                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Keycloak               | [Keycloak](https://www.keycloak.org/documentation?utm_source=chatgpt.com)                                                              |
| OPA                    | [OPA documentation](https://www.openpolicyagent.org/docs?utm_source=chatgpt.com)                                                       |
| Rego                   | [Rego policy language](https://www.openpolicyagent.org/docs/policy-language?utm_source=chatgpt.com)                                    |
| Spring Security        | [JWT Resource Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html?utm_source=chatgpt.com) |
| Trino OAuth2           | [Trino OAuth2](https://trino.io/docs/current/security/oauth2.html?utm_source=chatgpt.com)                                              |
| Trino OPA              | [Trino OPA access control](https://trino.io/docs/current/security/opa-access-control.html?utm_source=chatgpt.com)                      |
| Polaris Keycloak + OPA | [Polaris integration example](https://polaris.apache.org/guides/keycloak-opa/?utm_source=chatgpt.com)                                  |

## **15. My final architectural recommendation**

# **Centralized IAM + Authorization**

Recommended architecture

**Keycloak**

Authentication authority

**OPA**

Authorization authority

**Policy enforcement**

- Spring Security + OPA
- Trino OPA plugin
- Polaris external PDP

  **User-facing platform**
- React portal
- Security administration
- Catalog management
- SQL query interface

  **Data layer**
- Apache Polaris
- Iceberg
- S3 / GCS

The most important architectural decision is that **Keycloak owns identity, OPA owns policy decisions, and each data service enforces those decisions at its own boundary.**

One qualification: the Compose examples above are a deployment starter, not yet a complete one-command production stack. The Trino certificate and Keycloak realm import must be supplied, and the Polaris service should initially use the upstream integration example rather than an invented generic Polaris image configuration.

For your platform, I would make the next engineering deliverable a single version-pinned Git repository containing the complete Compose deployment, Keycloak realm export, Spring Boot authorization module, Trino configuration, Polaris configuration and automated authorization tests.