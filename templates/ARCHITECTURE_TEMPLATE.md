<!--
  ARCHITECTURE DOCUMENT TEMPLATE
  A lightweight blend of arc42 and the C4 model.

  How to use:
  1. Copy to docs/architecture.md in the project.
  2. Replace every {{placeholder}}. Search for "{{" to find any you missed.
  3. Delete sections that do not apply; say "Not applicable" where a reader might expect one.
  4. Prefer measurable statements ("p95 < 200 ms at 50 req/s") over adjectives ("fast").
  5. Rename the example nodes in the Mermaid diagrams. GitHub renders Mermaid natively.
-->

# {{System Name}}: Architecture

| | |
|---|---|
| **Status** | {{Draft / Reviewed / Current}} |
| **Owner** | {{Name or team}} |
| **Last updated** | {{YYYY-MM-DD}} |
| **Related** | {{Links to README, ADRs, API spec}} |

## 1. Context and Goals

### 1.1 Purpose

{{What the system does and the business outcome it supports, in two or three sentences.}}

### 1.2 Goals

| # | Goal | How we will know |
|---|---|---|
| G1 | {{e.g. Process orders reliably}} | {{e.g. No lost orders under broker restarts}} |
| G2 | {{goal}} | {{measure}} |

### 1.3 Non-goals

- {{Something deliberately out of scope, and why.}}

### 1.4 Stakeholders

| Role | Concern |
|---|---|
| {{e.g. Operations}} | {{e.g. Clear alerts and safe rollbacks}} |
| {{role}} | {{concern}} |

## 2. Quality Attributes

<!-- The handful of qualities that drive the design, as testable scenarios. -->

| Attribute | Scenario | Target |
|---|---|---|
| Performance | {{e.g. Place order under normal load}} | {{e.g. p95 < 200 ms at 50 req/s}} |
| Availability | {{e.g. One service instance fails}} | {{e.g. No user-visible errors; recovery < 30 s}} |
| Consistency | {{e.g. Payment succeeds but order update fails}} | {{e.g. Converges within 1 min via retry/outbox}} |
| Security | {{e.g. Expired token used}} | {{e.g. 401, logged, no data returned}} |
| Modifiability | {{e.g. Add a new payment provider}} | {{e.g. One new adapter, no core changes}} |

## 3. Constraints

| Type | Constraint | Consequence |
|---|---|---|
| Technical | {{e.g. Java 21, Spring Boot 3}} | {{consequence}} |
| Organisational | {{e.g. One team of four}} | {{e.g. Prefer a modular monolith over many services}} |
| Regulatory | {{e.g. Personal data must stay in-region}} | {{consequence}} |

## 4. System Context (C4 Level 1)

<!-- The system as one box: who uses it and what it talks to. -->

```mermaid
flowchart LR
    user([Customer]) -- places orders --> system[Order Platform]
    admin([Administrator]) -- manages catalogue --> system
    system -- charges cards --> psp[Payment Provider]
    system -- sends email --> mail[Email Service]
    idp[Identity Provider] -- issues tokens --> system
```

{{One paragraph on the main external dependencies and the trust boundaries.}}

## 5. Containers (C4 Level 2)

<!-- Deployable units: services, databases, brokers, frontends. -->

```mermaid
flowchart TB
    web[Web App] --> gw[API Gateway]
    gw --> order[Order Service]
    gw --> catalog[Catalogue Service]
    order --> orderDb[(Order DB)]
    catalog --> catalogDb[(Catalogue DB)]
    order -- OrderPlaced --> kafka[Kafka]
    kafka --> notify[Notification Service]
    catalog --> redis[(Redis cache)]
```

| Container | Responsibility | Technology | Owns data |
|---|---|---|---|
| {{Order Service}} | {{Order lifecycle}} | {{Spring Boot}} | {{orders, order_items}} |
| {{container}} | {{responsibility}} | {{technology}} | {{tables / topics}} |

## 6. Components (C4 Level 3, optional)

<!-- Only for containers whose internals are non-obvious. For onion architecture, show the domain at the centre and dependencies pointing inwards. -->

```mermaid
flowchart LR
    api[REST controllers] --> app[Application services]
    app --> domain[Domain model]
    infra[Persistence / messaging adapters] --> app
    infra --> domain
```

## 7. Key Flows

<!-- One sequence diagram per flow that matters: the happy path plus the most important failure path. -->

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as API Gateway
    participant O as Order Service
    participant P as Payment Service
    participant K as Kafka
    C->>G: POST /orders
    G->>O: forward (JWT validated)
    O->>P: authorise payment
    alt payment authorised
        P-->>O: 200 OK
        O->>K: publish OrderPlaced (via outbox)
        O-->>C: 201 Created
    else payment service unavailable
        P--xO: timeout
        O-->>C: 503 + retry-after (circuit open)
    end
```

{{Notes on the flow: timeouts, retries, idempotency keys.}}

## 8. Data

| Data | Owner | Store | Retention | Consistency |
|---|---|---|---|---|
| {{Orders}} | {{Order Service}} | {{PostgreSQL}} | {{7 years}} | {{Strong within service}} |
| {{Order read model}} | {{Reporting}} | {{OpenSearch}} | {{90 days}} | {{Eventual, < 5 s lag}} |

- **Schema migrations:** {{e.g. Flyway, forward-only, expand-then-contract for breaking changes}}.
- **Cross-service consistency:** {{e.g. Transactional outbox and idempotent consumers; no distributed transactions}}.

## 9. Integration and Messaging

| Topic / queue | Producer | Consumers | Key | Delivery | Failure handling |
|---|---|---|---|---|---|
| {{orders.placed.v1}} | {{Order Service}} | {{Notification, Reporting}} | {{orderId}} | {{At-least-once}} | {{3 retries, then DLT}} |

- **Schema evolution:** {{e.g. Versioned topics; backward-compatible changes only}}.
- **Idempotency:** {{e.g. Consumers de-duplicate on event id}}.
- **Ordering:** {{e.g. Per-order ordering via partition key}}.

## 10. Cross-Cutting Concerns

### Security

- **Authentication:** {{e.g. OAuth2 / OIDC via Okta or Keycloak; JWT validated at the gateway and in services}}.
- **Authorisation:** {{e.g. Scopes or roles per endpoint}}.
- **Secrets:** {{e.g. Environment variables or a secrets manager; never in the repository}}.
- **Data protection:** {{e.g. TLS everywhere; PII encrypted at rest}}.

### Resilience

- **Timeouts:** {{per dependency}}.
- **Retries:** {{policy and back-off; only for idempotent operations}}.
- **Circuit breakers and bulkheads:** {{where and with what thresholds}}.
- **Rate limiting:** {{where and per what key}}.

### Observability

- **Logs:** {{structured JSON, correlation id propagated}}.
- **Metrics:** {{RED metrics per endpoint, consumer lag}}.
- **Tracing:** {{OpenTelemetry, sampling rate}}.
- **Alerts:** {{what pages someone, and the runbook link}}.

### Configuration

{{e.g. Spring profiles per environment; Spring Cloud Config or environment variables; feature flags.}}

## 11. Deployment

```mermaid
flowchart LR
    subgraph cloud[Cloud account / cluster]
        lb[Load balancer] --> svc1[Service pods x N]
        svc1 --> rds[(Managed database)]
        svc1 --> msk[Managed Kafka]
    end
    ci[CI/CD pipeline] -- deploys --> cloud
```

| Environment | Purpose | Notes |
|---|---|---|
| {{dev}} | {{Local / shared development}} | {{Docker Compose}} |
| {{staging}} | {{Pre-production verification}} | {{notes}} |
| {{production}} | {{Live traffic}} | {{notes}} |

**Release and rollback:** {{e.g. Blue/green; database migrations run before the deploy and stay backward compatible}}.

## 12. Architecture Decisions

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-001](adr/001-{{slug}}.md) | {{e.g. Use a modular monolith first}} | {{Accepted}} | {{YYYY-MM-DD}} |
| [ADR-002](adr/002-{{slug}}.md) | {{title}} | {{status}} | {{date}} |

<details>
<summary>ADR template</summary>

```markdown
# ADR-NNN: Title

- Status: Proposed | Accepted | Superseded by ADR-XXX
- Date: YYYY-MM-DD

## Context
The forces at play: requirements, constraints, what is uncertain.

## Decision
What we will do, stated plainly.

## Alternatives considered
Each option with its main pro and con.

## Consequences
What gets easier, what gets harder, what we will need to revisit.
```

</details>

## 13. Risks and Technical Debt

| Risk / debt | Impact | Likelihood | Mitigation | Owner |
|---|---|---|---|---|
| {{e.g. Single broker in staging}} | {{High}} | {{Medium}} | {{e.g. 3-node cluster before launch}} | {{owner}} |

## 14. Glossary

| Term | Meaning |
|---|---|
| {{term}} | {{definition in this system's context}} |
