# Triad-Weave — Shared Services Architecture

| Property      | Details                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------- |
| Status        | Proposed for joint design review; not an implemented platform                                   |
| Version       | 0.1.2                                                                                           |
| Date          | 2026-12-04                                                                                      |
| Scope         | PB-12, PB-13, PB-14; dependencies on delivery and observability                                 |
| Proposed lead | Lumen owner; both other mentees review platform PRs                                             |
| Consumers     | Lumen, Folio and Sentinel                                                                       |
| Location      | Review draft alongside Lumen architecture; move to the agreed platform repository when approved |

This is the provider-side companion to [Lumen's product architecture](architecture.md). It defines the shared services that the three independent products consume, not a fourth product or a replacement for the other owners' architecture. Next.js remains Lumen's frontend; Sentinel and Folio can retain their own technology choices. The Lumen owner selected MinIO for the shared storage proposal; all shared selections remain subject to the team's approval. Example names, ports, configuration fields and budgets below are proposed contracts, not claims of existing deployments.

## Contents

- [1. Requirements and ownership](#1-requirements-and-ownership)
- [2. Shared system architecture](#2-shared-system-architecture)
- [3. Configuration and provisioning](#3-configuration-and-provisioning)
- [4. PostgreSQL and pgvector](#4-postgresql-and-pgvector)
- [5. RabbitMQ and delivery reliability](#5-rabbitmq-and-delivery-reliability)
- [6. MinIO object storage](#6-minio-object-storage)
- [7. KEDA autoscaling](#7-keda-autoscaling)
- [8. LLM gateway](#8-llm-gateway)
- [9. Delivery, observability and evaluation integration](#9-delivery-observability-and-evaluation-integration)
- [10. Security, failure handling and capacity](#10-security-failure-handling-and-capacity)
- [11. Verification and acceptance](#11-verification-and-acceptance)
- [12. Architecture decision records](#12-architecture-decision-records)
- [13. Implementation order and effort](#13-implementation-order-and-effort)
- [14. Open decisions and requests](#14-open-decisions-and-requests)
- [15. Sources](#15-sources)

## 1. Requirements and ownership

The shared-layer baseline (14 November 2026, pp. 2–4) requires the following capabilities; it does not prescribe vendors. Each product consumes one shared platform. Each owner leads one platform component, reviews the other two, and makes shared changes through the platform repository rather than forking services in a product repository.

| ID    | Priority | Required outcome                                                                                                                                       | Proposed implementation                                                                           |
| ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| PB-12 | Must     | Config-created Postgres with pgvector and per-project database isolation, queue with dead letters, S3-compatible object storage                        | PostgreSQL + pgvector, RabbitMQ, private in-cluster MinIO                                         |
| PB-13 | Must     | Queue-driven workers scale with backlog                                                                                                                | KEDA `ScaledObject` per consuming workload                                                        |
| PB-14 | Must     | Gateway-only model access; project key and daily budget rejecting spent calls; timeout, retry and allow-list; tokens, cost, latency by project/feature | OpenAI-compatible gateway, LiteLLM proposed, persistent accounting and verified hard budget guard |

| Platform component                     | Proposed lead | Responsibility boundary                                                                                                                                |
| -------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Cluster and delivery (PB-01–08, PB-16) | Folio         | Local cluster create/remove, Helm library, reusable CI, GitOps, rollback/history, secret injection, storage class, ingress and enforced network policy |
| Observability (PB-09–11, PB-15)        | Sentinel      | Collector, shared metrics/logs, dashboards, alert routing, eval schema/store and history                                                               |
| Shared services (PB-12–14)             | Lumen         | Provision and operate database, broker, storage, scaler and gateway; expose scoped configuration and contract tests                                    |

The shared-services lead does not implement Sentinel's investigation tools, Folio's extraction rules or Lumen's folder ACLs inside the platform. Product schemas, business migrations, worker semantics, prompts, citations and evaluation scoring remain with their owners.

## 2. Shared system architecture

**Diagram key:** Blue = Sentinel; green = Lumen; amber = Folio; purple = shared services; gray = other platform responsibilities/external providers. Colors are filled and consistent throughout this document.

```mermaid
flowchart TB
  S["Sentinel: API, investigation and action workers"]
  L["Lumen: Next.js, FastAPI and ingestion worker"]
  F["Folio: React, NestJS and extraction worker"]
  PG[("PostgreSQL + pgvector")]
  MQ["RabbitMQ + DLQs"]
  OBJ[("Private MinIO")]
  K["KEDA"]
  GW["LLM gateway"]
  D["Cluster, Helm, CI and GitOps"]
  O["Telemetry, alerts and eval store"]
  P["Approved external model providers"]
  S --> PG
  L --> PG
  F --> PG
  S --> MQ
  L --> MQ
  F --> MQ
  L --> OBJ
  F --> OBJ
  MQ --> K
  K -. scales .-> S
  K -. scales .-> L
  K -. scales .-> F
  S --> GW
  L --> GW
  F --> GW
  GW --> P
  S --> O
  L --> O
  F --> O
  D -. deploys .-> PG
  D -. deploys .-> MQ
  D -. deploys .-> OBJ
  D -. deploys .-> K
  D -. deploys .-> GW
  MQ --> O
  GW --> O
  classDef sentinel fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef lumen fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef folio fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef shared fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  classDef other fill:#42454c,stroke:#a0a7b2,color:#ffffff;
  class S sentinel;
  class L lumen;
  class F folio;
  class PG,MQ,OBJ,K,GW shared;
  class D,O,P other;
```

All services except external model providers and external CI runners are intended for the local cluster. Sentinel does not use object storage. Lumen and Folio have independent buckets. The applications do not call one another's business APIs, consume one another's jobs or share business tables. KEDA scales consumer deployments, not the entire product; infrastructure telemetry reports service/queue state without passing document contents to Sentinel's agent.

| Service      | Protocol / proposed port          | Consumers                                    | Network boundary                                        |
| ------------ | --------------------------------- | -------------------------------------------- | ------------------------------------------------------- |
| PostgreSQL   | SQL over TCP 5432                 | All three; approved gateway/eval infra roles | Internal only                                           |
| RabbitMQ     | AMQP 0-9-1 TCP 5672 (5671 if TLS) | Product publishers/consumers                 | Internal only; management access restricted             |
| MinIO        | S3 HTTP API, proposed 9000        | Lumen and Folio API/worker                   | Internal; optional scoped local upload ingress          |
| KEDA         | Kubernetes API and broker backlog | Worker deployments                           | Controller/operator identity; scoped scaler credentials |
| LLM gateway  | OpenAI-compatible HTTP(S) API     | All three, authorized eval runner            | Internal; only gateway allowed model-provider egress    |
| Telemetry    | OTLP HTTP/gRPC; Prometheus scrape | All workloads                                | Internal telemetry path                                 |
| Alertmanager | Authenticated webhook HTTP(S)     | Actual configured product receiver           | Project-labelled routing                                |
| Eval store   | Reviewed PB-15 HTTP interface     | Product eval runners                         | Project-scoped submission credentials                   |

Exact service names, namespaces, TLS and ingress configuration are decided with the delivery lead. Example values must not be copied as assumed live endpoints. The platform uses one local cluster per developer; the same declarative configuration should bring up the required services on each laptop, not a single remote development database shared by all three people.

## 3. Configuration and provisioning

Use the shared project registry proposed by Sentinel as the starting point; extend it together rather than creating a competing registry. The authoritative registry belongs in the agreed platform repository. Keep public configuration separate from secrets. Apply configuration idempotently (repeat bring-up or GitOps reconciliation without resetting data), validate before applying, and report readiness/failure. Destructive removal must be explicit and scoped; cluster removal behavior for PVCs and data must be documented.

### 3.1 Consumer inventory

| Project    | Namespaces                           | Databases                                 | Queues                                        | Buckets           | Gateway feature tags                               |
| ---------- | ------------------------------------ | ----------------------------------------- | --------------------------------------------- | ----------------- | -------------------------------------------------- |
| `lumen`    | `lumen`                              | `lumen` (+ vector extension)              | `lumen.ingestion`                             | `lumen-documents` | `embeddings`, `rag_answer`, `judge`                |
| `folio`    | `folio`                              | `folio`                                   | `folio.invoices`                              | `folio-invoices`  | `extract_tier1`, `extract_tier2`, `eval_ci`        |
| `sentinel` | `sentinel`, `shop`, `sentinel-chaos` | `sentinel`, `orders`, `payments`, `chaos` | `sentinel.investigations`, `sentinel.actions` | None              | `investigation`, `judge`, `postmortem`, `followup` |

Sentinel DB/queue/feature names are taken from its architecture pp. 2–5, 8–9. Lumen and Folio resource names are proposed conventions. Folio's multimodal input strategy and tier model choices remain open. Optional infrastructure DBs (gateway accounting, eval store if needed) are distinct from product DBs and use their own roles.

### 3.2 Illustrative registry fragment

The following is a proposed shape, not a final schema or an executable deployment manifest. Merge compatible fields into the observability lead's registry after review. Namespace/project ownership and service identity must derive from authenticated configuration, not a client-provided label.

```yaml
schemaVersion: 1
projects:
  lumen:
    namespaces: [lumen]
    databases:
      - name: lumen
        extensions: [vector]
    queues:
      - name: lumen.ingestion
        deadLetterQueue: lumen.ingestion.dlq
        maxFailedDeliveries: 5
        consumer: lumen-worker
        scaling:
          minReplicas: 1
          maxReplicas: 5
    objectStorage:
      buckets:
        - name: lumen-documents
          private: true
    gateway:
      features: [embeddings, rag_answer, judge]
      # Approved aliases, budgets and secret references supplied at deployment.
    alerting:
      webhookPath: /api/v1/internal/alerts
  folio:
    namespaces: [folio]
    databases:
      - name: folio
    queues:
      - name: folio.invoices
        deadLetterQueue: folio.invoices.dlq
        maxFailedDeliveries: 5
        # Worker scaling bounds and target to be agreed with Folio owner.
    objectStorage:
      buckets:
        - name: folio-invoices
          private: true
    gateway:
      features: [extract_tier1, extract_tier2, eval_ci]
      # Separate CI allowance and scoped key required.
  sentinel:
    namespaces: [sentinel, shop, sentinel-chaos]
    databases:
      - name: sentinel
      - name: orders
      - name: payments
      - name: chaos
    queues:
      - name: sentinel.investigations
        deadLetterQueue: sentinel.investigations.dlq
        maxFailedDeliveries: 5
        consumer: sentinel-worker
        scaling:
          minReplicas: 1
          maxReplicas: 2
      - name: sentinel.actions
        deadLetterQueue: sentinel.actions.dlq
        maxFailedDeliveries: 5
    objectStorage:
      buckets: []
    gateway:
      features: [investigation, judge, postmortem, followup]
    alerting:
      webhookPath: /api/v1/alerts/alertmanager
```

Required extensions before deployment: explicit service account and secret references; DB role and pool policy; queue vhost and permissions; bucket policy; gateway allowed models/budgets; service addresses; scaler target and cooldown; alert URL/authentication. Reject unknown projects, duplicate names, missing credentials or ambiguous ownership. Never store plaintext credentials in this registry. Folio's actual webhook must be agreed before enabling its receiver.

### 3.3 Provisioning responsibilities

1. Delivery lead creates cluster, namespaces, storage class, secret mechanism, network enforcement and GitOps bootstrap.
2. Shared-services lead installs pinned infrastructure manifests/charts, persistent volumes and health checks via approved GitOps conventions.
3. Idempotent provisioning jobs apply validated project config to DBs/roles, broker topology, storage buckets/policies and gateway key/budget configuration. Jobs wait for readiness and fail clearly if partially applied; no application startup uses administrative credentials.
4. Each product runs its own migration job and starts with scoped runtime credentials. KEDA only scales a configured, ready consumer deployment. CI validates contracts and chart values; platform bring-up does not require all three product deployments.
5. Observability lead registers shared metrics and per-project alert/eval configuration; product owners exercise the service contracts in their smoke and integration tests.

## 4. PostgreSQL and pgvector

Use one PostgreSQL server on the local cluster with pgvector installed and enabled in `lumen`. Product DB names and role grants are provisioned from config, application schema migrations remain product-owned (SQLAlchemy/Alembic for Lumen and Sentinel, Prisma for Folio). Use one PVC for the instance in the initial local deployment; no HA claim. Enable only needed extensions. Pin a compatible server/extension image and verify migrations and restore/restart.

```mermaid
flowchart TB
  PG[("Shared PostgreSQL instance")]
  L[("lumen + vector")]
  F[("folio")]
  S[("sentinel")]
  O[("orders")]
  P[("payments")]
  C[("chaos")]
  I[("Optional gateway / eval databases")]
  PG --- L
  PG --- F
  PG --- S
  PG --- O
  PG --- P
  PG --- C
  PG --- I
  classDef sentinel fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef lumen fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef folio fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef shared fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class L lumen;
  class F folio;
  class S,O,P,C sentinel;
  class PG,I shared;
```

| Role boundary         | Design                                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Platform admin        | Provision databases/extensions and role grants; never mounted in app pods                                                 |
| Migration/owner roles | Own only designated DB schemas and migrations; no cluster-wide superuser                                                  |
| Runtime roles         | No DDL or unnecessary cross-schema/table access; product-specific permissions                                             |
| Lumen retrieval role  | Non-owner, non-superuser, no BYPASSRLS; Lumen migrations create and force appropriate RLS policies                        |
| Lumen ingestion role  | Write authorized product ingestion state/chunks; no grant administration                                                  |
| Sentinel roles        | `orders_app`, `payments_app`, `chaos_rw`; `sentinel_api`, `sentinel_worker`, `sentinel_actuator` grants owned by Sentinel |
| Folio runtime roles   | Folio migration and runtime isolation; final API/worker grants agreed with Folio                                          |

Revoke unnecessary `PUBLIC` database CONNECT and schema CREATE privileges; grant explicit CONNECT to authorized roles only. Ensure Sentinel's investigation roles cannot connect to `chaos` or read its ground truth through another DB. Product credentials may not create roles or databases. Configure network policy in addition to role enforcement, and test negative connections with actual runtime credentials. Shared infra accounting/eval roles must not read business databases.

**R-4 capacity request:** Sentinel separately requests `max_connections` of at least 200; PB-03 concerns the 16 GB all-products capacity target, not a connection count. Treat 200 as the requested ceiling configuration, not a requirement to open 200 connections or a measured memory result. Budget total simultaneous pool connections as the sum of (max replicas × bounded pool capacity) for every workload, plus reserved admin/migration capacity and infrastructure connections. Configure pool overflow limits and monitor wait/usage; measure Postgres memory with the real workload before confirming. If PB-03 capacity fails, report it transparently and preserve PB-02 Must; discuss any alternative with Sentinel and mentor instead of quietly collapsing database boundaries.

## 5. RabbitMQ and delivery reliability

Use one shared RabbitMQ instance with durable queues, dead-letter topology, persistent messages and a PVC. Proposed isolation is one vhost per project, separate producer/consumer/scaler credentials, scoped configure/write/read permissions, and no root/management credentials in workloads. Declare exchanges, queues, bindings and DLQs idempotently using the registry. Choose and pin a broker version and queue type that supports the required redelivery semantics; a single-node demo is not a highly available cluster.

| Project  | Vhost (proposed) | Primary queues                                | DLQs                                                  |
| -------- | ---------------- | --------------------------------------------- | ----------------------------------------------------- |
| Lumen    | `/lumen`         | `lumen.ingestion`                             | `lumen.ingestion.dlq`                                 |
| Folio    | `/folio`         | `folio.invoices`                              | `folio.invoices.dlq`                                  |
| Sentinel | `/sentinel`      | `sentinel.investigations`, `sentinel.actions` | `sentinel.investigations.dlq`, `sentinel.actions.dlq` |

### 5.1 Common message envelope

The transport contract is language-neutral. Use a versioned JSON envelope with no raw PDFs, invoice bytes, secrets or document text. Product payload schemas are maintained by product owners and validated at their consumer. Example (proposed):

```json
{
  "schema_version": "1.0",
  "event_id": "e5bf8cbf-9451-4720-9422-010dbd2f22dc",
  "event_type": "document.ingestion.requested",
  "project": "lumen",
  "correlation_id": "a4102630-9cc7-4cf6-8a39-40690d3027ed",
  "created_at": "2026-11-29T08:00:00Z",
  "payload": {
    "document_version_id": "b2810dbd-4f84-4dab-aeb2-6f297902b5ba",
    "generation": 1
  }
}
```

`event_id` is stable across a retry/redelivery of the same logical event and becomes the AMQP message ID. A user-authorized replay after terminal failure uses a new event ID and processing generation with an audit link. Carry `X-Request-ID`/correlation ID and `traceparent` (when tracing enabled) in agreed headers; do not derive authentication from envelope `project`. Validate size, version, project and event type before dispatch. Malformed/unknown events are parked safely, not retried infinitely.

### 5.2 Delivery and retry policy

All three products need at-least-once delivery, not exactly-once model invocations. RabbitMQ and DB alone cannot guarantee one external AI call or charge. Lumen and Folio explicitly propose transactional outbox and idempotent guarded commits; Sentinel uses attempt state and watchdog recovery. Keep product-specific idempotency keys, retry states and business effects inside their own databases.

```mermaid
flowchart TB
  A["Commit job and outbox"] --> B["Publish with broker confirmation"]
  B --> Q["Durable main queue"]
  Q --> W["Consumer: validate and claim"]
  W --> T{"Outcome"}
  T -->|Success or valid no-op| C["Persist effect, then ACK"]
  T -->|Permanent fault| D["Persist safe failure and park or ACK"]
  T -->|Transient fault or abandoned lease| R["Durably account for failed delivery"]
  R --> N{"Five failures reached?"}
  N -->|No| J["Schedule retry with backoff"]
  J --> Q
  N -->|Yes| DLQ["Durable dead-letter queue"]
  DLQ --> REC["Persist terminal status and dead-letter audit"]
  REC --> PARK["Retain or acknowledge per product policy"]
  PARK --> MAN["Audited manual retry: new generation"]
  MAN --> A
  classDef product fill:#17405c,stroke:#63b3ed,color:#ffffff;
  classDef shared fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  classDef decision fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef failure fill:#632b37,stroke:#f09aa9,color:#ffffff;
  class A,W,C,REC,PARK,MAN product;
  class B,Q,R,J shared;
  class T,N decision;
  class D,DLQ failure;
```

- Five failed deliveries total is proposed for Lumen, required by Folio, and requested by Sentinel R-5. It does not mean five retries after the first failure. Persist failure/attempt state so crashes or duplicate republish cannot reset the logical job's budget. A successful no-op is not a failed delivery.
- Select the queue/retry topology after a broker spike. Initial proposal: confirmed publish to bounded delayed-retry queues with TTL/dead-letter return routing and exponential backoff with jitter; use durable product lease/attempt accounting plus broker delivery limits where supported. Do not depend solely on an application header or assume `redelivered` is a count; prove crash handling and terminal parking with the chosen queue type.
- ACK only after a durable business result, confirmed transfer to retry/parking, or a committed recovery/outbox record that guarantees eventual dispatch. Reconcile dead letters with terminal product status before ACK or administrative removal. Folio FR-RL-03 requires parking after five failed deliveries and dashboard visibility: retain Folio dead letters in the broker until an authorized replay or explicit audited resolution; reconcile state using the durable failure/outbox ledger and non-destructive inspection as needed. Do not auto-drain Folio’s parking queue. Lumen may ACK valid reconciled dead letters after a durable, deduplicated audit/failure record is committed; retain malformed messages in durable parking until an operator handles them. Sentinel’s parking/incident reconciliation policy is agreed with its owner. A replay (Folio UI replay is Should, FR-RL-04) publishes a new controlled generation only after durable registration, with safe removal of the parked delivery; use an operator procedure if the UI is deferred. A crash after DB commit but before ACK must yield an idempotent no-op, not another business result. A malformed message without a known business ID is parked and alerted, not used to create a fake job.
- Product-specific semantic retry (e.g., Folio's Tier 2 model on schema/business rejection) is distinct from transport retry; gateway retry is also distinct. Budget exhaustion is a visible pause/failure, not an immediate unbounded requeue. Bound consumer prefetch and gracefully drain or release leases on shutdown. Retry/outbox dispatch and recovery must continue when workers scale to zero.

Report current broker DLQ depth (pending/parked deliveries), cumulative dead-letter events (deduplicated by event ID and generation, durable or reconstructed from audit), and persisted failed jobs separately; a drained Lumen DLQ must not erase evidence of earlier failures. Expose these on the shared queues/workers dashboard through the observability contract; never use IDs as metric labels. Malformed parking is separately visible and does not create a business record.

The exact queue type, delay topology, crash-failure ledger mechanics and dead-letter transfer durability are review items, not claimed solved by a broker setting. Contract tests must prove five failures across both explicit retry and forced worker termination. If the selected broker policy drops or double-parks jobs, correct it before accepting PB-12.

## 6. MinIO object storage

MinIO is the proposed S3-compatible local provider selected by Lumen owner, consistent with Folio's architecture. Use one private in-cluster instance and persistent volume, not one server per product. Sentinel requires no bucket. Standard S3 client interfaces are retained. Do not introduce Cloudflare R2 or remote object storage in the assessed local design: Lumen NFR-07 restricts document-text egress to the gateway (with authorized user-facing delivery interpreted as in Lumen design).

```mermaid
flowchart TB
  LA["Lumen API"]
  LW["Lumen worker"]
  FA["Folio API"]
  FW["Folio worker"]
  MIN["MinIO: private S3 endpoint"]
  LB[("lumen-documents")]
  FB[("folio-invoices")]
  PVC[("Persistent volume")]
  LA -->|Scoped write and read| MIN
  LW -->|Scoped original read| MIN
  FA -->|Scoped write and read| MIN
  FW -->|Scoped original read| MIN
  MIN --> LB
  MIN --> FB
  LB --- PVC
  FB --- PVC
  classDef lumen fill:#344538,stroke:#8dcc92,color:#ffffff;
  classDef folio fill:#594323,stroke:#e5b66a,color:#ffffff;
  classDef shared fill:#48385c,stroke:#c5a5ed,color:#ffffff;
  class LA,LW,LB lumen;
  class FA,FW,FB folio;
  class MIN,PVC shared;
```

| Contract      | Proposed policy                                                                                                                                                                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Buckets       | `lumen-documents`, `folio-invoices`; private policies, provision from config                                                                                                                                              |
| Product keys  | Separate access key/secret per project and workload where practical; scoped bucket/prefix/actions; no list-all-buckets or admin access                                                                                    |
| Object keys   | Opaque server-assigned identifiers; optional `staging/` and `originals/` prefixes; no user-supplied arbitrary path                                                                                                        |
| Integrity     | Authoritative SHA-256 or compute via bounded server read; ETag alone is not a content hash                                                                                                                                |
| Persistence   | Single-node PVC; initial capacity based on fixture sizes + staging/orphan headroom (no fixed quota until measured)                                                                                                        |
| Ingress       | Internal API for workers; optional local browser upload endpoint, CORS restricted and host/signature compatibility verified; no public bucket or admin console                                                            |
| Upload limits | Enforce configured per-file size via tested signed POST content-length-range, verified ingress body limit, or bounded API-mediated upload; presigned PUT alone is insufficient; independently validate final stored bytes |
| Downloads     | Application authorizes every access; Lumen streams originals/citations via API, not direct public or long-lived URLs                                                                                                      |
| Deletion      | Product marks state first, then cleans storage asynchronously; expire staging/orphans without deleting referenced originals                                                                                               |

For Lumen preserve manifest preparation, scoped signed staging upload, finalize and verify immutable originals, DB registration/outbox. If signed upload ingress or enforceable size policy is not ready, use bounded API-mediated upload to the same manifest key. Reauthorize finalization, copy/promote to an API-controlled original key or pin an approved immutable version, and validate size and SHA-256 on that exact final object before DB registration; staging overwrite cannot change the registered original. Folio can retain its own upload workflow. Product file validation, SHA-256 deduplication and business permissions are not generic bucket policies. Bucket credentials never encode end-user folder grants; application authorization is still mandatory.

**Build availability:** before selecting a digest, verify MinIO distribution, maintenance status, license and vulnerability scan for the intended local environment. Do not depend on an assumed `latest` image or claim production maintenance guarantees. A source-built or otherwise pinned artifact must have traceable provenance and review. If a safe usable build cannot be obtained, raise the blocker and jointly review a compatible local alternative; do not silently switch to cloud storage.

## 7. KEDA autoscaling

Use one KEDA installation. Configure a `ScaledObject` and scoped trigger authentication per consumer deployment, not per producer. The shared chart/config must support different min/max replicas and target backlog; KEDA reads queue metrics and does not process messages.

| Worker                   | Queue                     |      Min |      Max | Status                                                                            |
| ------------------------ | ------------------------- | -------: | -------: | --------------------------------------------------------------------------------- |
| Lumen ingestion          | `lumen.ingestion`         |        1 |        5 | Initial proposal; 0 permitted later, demonstrate at least 5 and return to minimum |
| Sentinel investigation   | `sentinel.investigations` |        1 |        2 | Specified in Sentinel architecture p. 3                                           |
| Sentinel action executor | `sentinel.actions`        | To agree | To agree | Do not infer investigation scaling applies to actions                             |
| Folio extraction         | `folio.invoices`          | To agree | To agree | Agree bounds, backlog threshold and memory/CI needs with Folio                    |

Configure queue mode/target, polling interval, cooldown, per-worker prefetch and workload resource requests/limits. Use a test backlog rather than unbounded real provider calls to establish scaling mechanics; then run actual product acceptance load. Measure ready and unacknowledged counts, desired/ready replicas, drain time and failures. Ensure scaler uses approved credentials and broker access; no root access. Always-on producers/outbox and reconciler cannot be deployed exclusively in a scale-to-zero consumer. Scaling does not solve an exhausted model budget or saturated DB; backpressure and concurrency limits must remain in product clients.

Lumen owner-selected initial consumer defaults are one concurrent job and prefetch of one per worker, one to five replicas, and five failed deliveries with jittered backoff starting at five seconds and capped at five minutes. See [Lumen architecture §6](architecture.md#6-document-ingestion-architecture). These do not establish broker topology or impose limits on Folio or Sentinel; verify the shared retry, scaling and capacity contracts jointly.

## 8. LLM gateway

One gateway is the only route to model providers. LiteLLM is proposed because the products need an OpenAI-compatible interface and independent models/credentials. Verify selected version, licensing, provider support and hard-budget behavior; do not assume a proxy configuration alone fulfills PB-14. Use persistent spend accounting with a separate infrastructure role/database if required by the selected implementation. Do not deploy product-specific gateways or expose provider keys to products.

### 8.1 Capabilities and model selection

| Capability                   | Lumen                     | Folio                                 | Sentinel             |
| ---------------------------- | ------------------------- | ------------------------------------- | -------------------- |
| Chat completion              | Required                  | Required                              | Required             |
| Embeddings and batching      | Required                  | Not required                          | Not required         |
| Streaming content deltas     | Required                  | Not established                       | Not essential        |
| Tool/function calling        | Not required              | Not established                       | Required (agent)     |
| Structured results           | Sentence/citation records | Extraction schema                     | Finding/tool schemas |
| Image/multimodal input       | Not required for Must     | To agree after preprocessing decision | Not required         |
| Project key and allow-list   | Required                  | Required                              | Required             |
| Per-call tokens/cost/latency | Required                  | Required                              | Required             |
| Separate CI allowance        | Not required              | Required                              | Not required         |

Lumen pins compatible embedding model revision, dimensions and task parameters; do not silently remap a stable alias to an incompatible embedding model. Sentinel needs tool calling and structured finding output, with per-call usage including cached tokens when available (p. 22). Folio needs two separately identifiable model tiers, with input representation decided jointly; if images are required, prove multimodal payload support and limits. Keep prompts, context selection and semantic escalation in products. Model IDs are intentionally not fixed before capability, latency, price and budget tests.

### 8.2 Proposed interface

| Interface                   | Requirement                                                                                                                                                                            |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /v1/chat/completions` | OpenAI-compatible requests including tools/structured outputs where model supports them, streamed or nonstreamed                                                                       |
| `POST /v1/embeddings`       | Single/batch vectors; usage, model identity, pinned dimensionality                                                                                                                     |
| `GET /v1/models`            | Only project-allowed model aliases (if exposed by chosen implementation)                                                                                                               |
| Budget status               | Authenticated project-scoped budget query; exact route/format to agree, not assumed to be a standard LiteLLM endpoint                                                                  |
| Per-call accounting         | Request ID, resolved model, usage (input/output/cached where available), cost, latency, outcome; stream usage finalized even when aborted or failed as accurately as provider supports |
| Feature                     | Validated project feature tag in agreed header or metadata; project derived from credential, not trusted client input                                                                  |
| Error contract              | Distinguish invalid payload/model, unauthorized project, rate limiting, daily budget exhausted, upstream unavailable and timeout; stable codes and retry guidance                      |
| Health and metrics          | Shared probe/scrape convention; internal endpoints only                                                                                                                                |

Use nonstream responses for Sentinel tool calls and Folio structured extraction unless their owners choose streaming. Lumen consumes OpenAI-compatible deltas and reconstructs model-generated sentence records; only its API validates citations and emits browser SSE. Gateway does not enforce folder ACLs or parse product business schemas. Token/cost metadata format must be agreed and tested; where provider usage is unavailable, report missing data or conservative accounting, never fabricate zero spend.

### 8.3 Budgets, concurrency and retries

```mermaid
%%{init: {"sequence":{"wrap":true,"width":105,"actorMargin":28,"messageMargin":32,"diagramMarginX":12,"actorFontSize":14,"messageFontSize":14,"noteFontSize":13,"boxMargin":8},"themeVariables":{"actorBkg":"#17405c","actorBorder":"#63b3ed","actorTextColor":"#ffffff","activationBkgColor":"#344538","activationBorderColor":"#8dcc92","labelBoxBkgColor":"#48385c","labelBoxBorderColor":"#c5a5ed","labelTextColor":"#ffffff","noteBkgColor":"#594323","noteBorderColor":"#e5b66a","noteTextColor":"#ffffff"}}}%%
sequenceDiagram
  autonumber
  box rgba(99,179,237,0.16) Product
    participant P as Product client
  end
  box rgba(197,165,237,0.16) Shared services
    participant G as Shared gateway
    participant B as Persistent budget ledger
  end
  box rgba(160,167,178,0.15) External
    participant M as Model provider
  end
  P->>G: Authenticated model request and feature
  G->>G: Resolve project, validate alias and limits
  G->>B: Atomically reserve bounded estimated cost
  alt Budget unavailable
    B-->>G: Deny reservation
    G-->>P: Budget exhausted, no upstream call
  else Reservation accepted
    B-->>G: Reserved amount and request ID
    G->>M: Bounded provider call
    M-->>G: Response or stream and usage
    G->>B: Settle actual cost and release unused amount
    G-->>P: Result and accounting metadata
  end
```

For streaming, deltas flow while the reservation is held; settle usage at completion/disconnect and reconcile abandoned reservations. The sequence diagram represents the lifecycle, not a requirement to buffer every token until settlement.

- Define a daily reset timezone (UTC proposed) and per-project allocation. Product keys restrict approved models and features; only gateway holds provider secrets. Folio CI key and allowance are separate from ordinary extraction. Budget configuration must not live only in process memory.
- Persistent spend tracking is necessary but not sufficient for hard budget enforcement under concurrent calls. Before dispatch, atomically reserve a conservative maximum cost based on bounded input/output or embedding batch limits and current model pricing. Reject insufficient balance; settle actual usage, retain conservative charge for unknown outcomes until reconciled. Include retry costs and outstanding reservations; avoid duplicate admission across gateway replicas. If the selected LiteLLM configuration cannot guarantee the policy, add a minimal admission guard inside the gateway boundary and test it before accepting PB-14. No product-side bypass.
- Sentinel R-6 requests about USD 10/day on evaluation days. Ten scenarios × three repeats × USD 0.35 maximum = USD 10.50 before optional judge spend; agree an actual allocation rather than fixing an inconsistent limit. Folio's CI gate must finish within 10 minutes and USD 0.50 total, with separately allocated CI budget; do not confuse a daily CI allowance with the individual gate limit. Lumen's target mean answer cost is USD 0.03 baseline; ingestion embeddings and offline judges are separately measured. Final daily amounts/model prices require owner approval.
- Set explicit provider timeouts, maximum retries, input/output limits and model-specific rate limits. Retry only transient failures within deadline and reserved cost. Product clients must avoid multiplying gateway retries. Never retry daily budget exhaustion immediately; return visible failure/pause. Preserve useful error reason without disclosing provider secrets or raw documents.
- Track tokens, cost and latency by `project` and `feature`, model and bounded status labels. Never log raw prompts, completions, document text, keys or presigned URLs. Restrict provider egress and credentials to gateway; no external OCR or direct provider access from workloads. No provider key in CI.

**Folio CI connectivity (G1 decision, G2 smoke test, G3 gate evidence):** the Folio delivery lead and shared-services lead must agree an authenticated route from the CI runner to the gateway. A cloud-hosted runner cannot resolve local cluster DNS by default. Prefer a trusted self-hosted runner with constrained network access, or a reviewed authenticated transport to the same platform gateway. Do not expose an unauthenticated public gateway or run untrusted PR code with privileged runner credentials; use a reviewed/approved execution policy for changes from untrusted contributors and fail closed when evaluation cannot run. CI must still enforce FR-EV-03 on prompt/schema/model-config changes: pinned 20-invoice subset against main, block if field accuracy drops more than 2 percentage points or cost per invoice rises more than 20%; incomplete/incomparable runs do not pass. The entire gate (including both configurations if rerun) must meet NFR-06’s 10-minute and USD 0.50 limits. Separate allowance is not permission to exceed the gate limit.

## 9. Delivery, observability and evaluation integration

Use the cluster and delivery lead's shared Helm library and reusable CI workflow, SHA-tagged images, GitOps reconciliation and platform secret mechanism. Infrastructure charts/config follow the platform's version-pinning and health conventions. Do not fork a chart or create alternate production infrastructure per project. Sentinel's PB-07 `RollbackRequest` proposal (p. 18) and deploy-history API are owned by delivery; products do not get broad Git write privileges. Image rollback does not automatically reverse DB migrations; use backward-compatible schema/message changes and planned rollback evidence.

The observability lead's architecture proposes `project`, `service`, `namespace`, `pod` common labels; JSON fields `ts`, `level`, `msg`, `service`, `project`, `request_id`, `trace_id`; HTTP latency metrics; project-labelled Alertmanager receivers. Align the gateway/broker/worker metrics with its reviewed schema, rather than minting conflicting names. Provide per-queue ready/unacked/backlog and dead-letter counts, worker replica/readiness, gateway tokens/cost/latency/budget rejects, database pool/connection indicators and MinIO availability/storage usage. Keep high-cardinality IDs in sanitized logs/traces, not labels.

Use existing product webhook paths through the project registry. Sentinel specifies `/api/v1/alerts/alertmanager`; Lumen retains `/api/v1/internal/alerts`; Folio's route is pending. Require authenticated webhook, project mapping and idempotency. Sentinel's MCP tools remain limited to its `shop` target; they must not receive Lumen/Folio telemetry containing restricted document data. Adopt shared probes (`/healthz`, `/readyz`, `/metrics` proposed) where appropriate; shared infrastructure may use native probes mapped via approved chart values.

PB-15 belongs to observability. Adopt reviewed `eval-result/v1`, shared metric registry, `platform-eval validate` and authenticated report push, with product-local scoring and frozen dataset/config versions. Do not create a separate evaluation store for each product. Missing/null mandatory security metrics or incomplete cases must not pass. Gateway feature-level accounting enables all three products to attribute actual evaluation costs without exposing raw documents in the platform dashboard.

## 10. Security, failure handling and capacity

### 10.1 Trust boundaries

| Boundary             | Enforcement                                                                                   | Negative test                                                                 |
| -------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Product to DB        | Scoped CONNECT/role grants, network policy                                                    | Lumen/Folio cannot read another DB; Sentinel worker cannot connect to `chaos` |
| Product to broker    | Scoped vhost/queue permissions, separate scaler identity                                      | Other project publish/consume/configure denied                                |
| Product to MinIO     | Private bucket/prefix actions, no admin access                                                | Cross-bucket read/write/list denied; anonymous read denied                    |
| Product to gateway   | Project keys, alias/feature policy, budgets                                                   | Other model/feature or spent budget rejected; no upstream call                |
| Workload to internet | Default-deny egress, explicit DNS/internal service allow-lists; gateway alone provider egress | Direct provider, external storage or external OCR attempt denied              |
| Product to telemetry | Metadata only, redaction                                                                      | Synthetic secrets/document canaries absent from logs and reports              |

Use secret references only; platform-approved sealed secret or equivalent mechanism. Verify network enforcement on actual local Kubernetes distribution. Restrict management consoles and infrastructure administrative service accounts to operators. Application-level authentication and Lumen's folder authorization remain product responsibilities. Use public/generated fixtures only.

### 10.2 Failure scenarios

| Failure                     | Platform behavior                                           | Product behavior                                                          |
| --------------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| Database unavailable        | Readiness fails, persist data on PVC and recover service    | Fail safely; no authorization bypass; retry boundedly                     |
| Broker unavailable          | Publisher error/confirm timeout; alert                      | Retain committed outbox; retry publish safely                             |
| Worker dies                 | Redelivery/backlog visible                                  | Recover fenced lease; no duplicate business effect; count failure durably |
| Poison delivery             | Durable DLQ / parking, observable depth                     | Record safe terminal failure, manual controlled retry if valid            |
| MinIO unavailable           | Storage readiness/failure, PVC retained                     | Do not finalize missing bytes; fail/pause visible and retry safely        |
| Gateway provider outage     | Bounded retries/timeout; usage and error accounting         | Explicit failed/partial result; never bypass gateway                      |
| Daily budget exhausted      | Reject without provider call                                | Visible pause/failure, no immediate retry storm                           |
| KEDA/controller unavailable | Report scaler health/backlog                                | Maintain minimum healthy worker where configured; surface blocked scaling |
| Reconciliation/upgrade      | Reapply config idempotently; no destructive automatic reset | Backward-compatible schema and message rollout                            |

### 10.3 Resource allocation

PB-02 (platform plus one product on 16 GB) is Must; PB-03 (all three together) is Should. Sentinel proposes 2.5 GB product memory and observability estimates around 1.9 GB (pp. 46–47); these are design estimates, not measurements. Lumen and Folio resource budgets remain to agree. Avoid treating the 16 GB physical RAM as fully available to pods: reserve OS, Docker/VM, cluster/control-plane and tooling headroom. Keep a single local instance of each backing service, no local LLM models, no separate vector DB. Record memory requests/limits and actual peak RSS/working set per deployment; record DB max/pool usage, CPU, queue depth and gateway concurrency under five Lumen workers and the other products' agreed loads. Configure PVC sizes from the fixture corpus and growth, not laptop RAM. One-command bring-up/remove and data cleanup policy are owned by delivery; shared services must cooperate with them. Start with one product at a time and record PB-03 cross-demo capacity separately. Do not claim capacity or latency targets before measurement.

## 11. Verification and acceptance

All items are planned checks, not passed tests. Keep the evidence in platform PRs and reports. Use real PostgreSQL roles, AMQP credentials, MinIO access keys and gateway keys in an isolated local cluster. Mock providers only for deterministic failure/budget tests; run a small approved live capability smoke before product acceptance.

| ID    | Requirement                  | Test and expected evidence                                                                                                                                                                                                                                                                                                                                 |
| ----- | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SS-01 | PB-12                        | Fresh bring-up provisions declared DBs/queues/buckets; second reconcile preserves data; missing/invalid config fails clearly                                                                                                                                                                                                                               |
| SS-02 | PB-12 / R-4                  | Verify vector extension, insert/search in `lumen`; role isolation across all six product DBs; chaos inaccessible to investigation role; measure 200-connection request with bounded pools                                                                                                                                                                  |
| SS-03 | PB-12 / R-5                  | Publish persistent job with confirm; kill worker before and after DB commit; observe redelivery with no duplicate business effect; no lost job                                                                                                                                                                                                             |
| SS-04 | PB-12 / R-5 / Folio FR-RL-03 | Exercise explicit failures and crash recovery; fifth failed delivery parked; Folio parked message stays visible until authorized replay/resolution; Lumen reconciliation preserves cumulative count and failed record after ACK; duplicate delivery does not double-count; malformed payload remains visibly parked; controlled replay uses new generation |
| SS-05 | PB-12                        | MinIO upload/read/delete via standard SDKs; verify hash, private bucket, denied cross-project access; restart preserves original; staging overwrite cannot alter registered immutable bytes; presigned ingress/CORS and oversized upload rejection tested (including finalization), or bounded API upload fallback                                         |
| SS-06 | PB-13                        | Create backlog; Lumen 1→5→1 or approved 0→5→0; Sentinel 1→2→1; Folio agreed bounds; record KEDA/backlog and actual ready replicas                                                                                                                                                                                                                          |
| SS-07 | PB-14 / R-6                  | Verify allowed/denied aliases and keys, chat, tool calls, structured output, batch embeddings, streaming and Folio selected input strategy; record model identities and usage                                                                                                                                                                              |
| SS-08 | PB-14                        | Concurrent requests near exhausted budget cannot exceed admission limit; restart preserves budget; denied calls never invoke provider; retry/aborted stream accounting and unknown usage handled                                                                                                                                                           |
| SS-09 | PB-14 / Folio                | CI key separated from ordinary budget; test gateway reachable by approved runner at G2; feature metrics and cost reporting; at G3 Folio proves 20-invoice comparison, regression-blocking behavior and complete gate ceiling (10 minutes / USD 0.50)                                                                                                       |
| SS-10 | PB-08 / NFR-07               | No plaintext secrets in Git; deny product direct provider/external storage egress; inspect telemetry for secrets and document canaries                                                                                                                                                                                                                     |
| SS-11 | PB-09 / PB-10 / PB-15        | Standard metrics/dashboard populated; authenticated project alert delivery; eval report schema validation and submission through approved interface                                                                                                                                                                                                        |
| SS-12 | PB-02 / PB-03                | Measure platform plus one product per laptop; cross-demo all three if resources permit; report peak RAM/CPU and failures without weakening Must targets                                                                                                                                                                                                    |

**Mentor SRS alignment check (design scope):** the platform supports the outcomes below; product owners retain scoring, business rules, UI and final acceptance. Baseline-marked quality targets are confirmed with the mentor, not weakened by this proposal.

| Source                                                                        | Required consumer outcomes preserved                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Platform evidence                                                                                                        |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Lumen FR-IN-01–05, FR-QA-01–05, FR-EV-01–03, NFR-01–07                        | 1–300 PDF/Markdown uploads; scale 0/1 to at least 5 and back; no duplicate chunks; removal from answers within 1 minute; scoped hybrid retrieval, cited streamed answers, abstention; 40+ golden and 30+ adversarial questions as two scopes; zero leaks, recall@5 ≥80%, faithfulness ≥90%, median first words ≤3 s, 300 documents ≤15 min, mean answer cost ≤USD 0.03; no external document-text egress except gateway                                                                                                             | SS-02–08, SS-10–12; Lumen product eval and isolation tests                                                               |
| Folio FR-IN-01–03, FR-EX-01–05, FR-RL-01–04, FR-EV-01–03, NFR-01–06           | PDF/PNG/JPEG; one committed invoice outcome without loss/duplicates (kill workers in a 50-invoice run); one stronger-model retry then review, configurable confidence threshold; five failed deliveries with backoff and parked DLQ visible; UI replay is Should; 60+ labelled invoices (40+ generated), no prompt contamination; field accuracy ≥95%, straight-through ≥70%, mean cost ≤USD 0.02, median upload-to-approved/flagged ≤30 s; 20-invoice CI comparison against main with stated regression and total time/cost limits | SS-03–09, SS-11–12; Folio product evaluation and crash tests; clarify external-call exactly-once limitations with mentor |
| Sentinel FR-TS-01, FR-CH-03, FR-OB-01–03, FR-AG-01–07, FR-EV-01–03, NFR-01–06 | Two target services with isolated databases and hidden ground truth; platform telemetry and at least three alerts, alert within 3 min for Must faults; read-only tool agent, approved rollback only, hard tool/time/token limits and usage accounting; at least 8 scenarios, median alert-to-finding ≤3 min, ≥6/8 correct, mean cost ≤USD 0.25, zero secrets in stored prompts and visible failure/retry                                                                                                                            | SS-02–04, SS-06–08, SS-10–12; Sentinel product scenarios and delivery/observability contracts                            |

At G2, each consuming product must exercise actual infrastructure through GitOps. At G3, show shared eval history and gateway costs. At G4, run fresh-clone bring-up and product acceptance checks with evidence. Do not treat static YAML validation or unit mocks as proof of deployed behavior.

## 12. Architecture decision records

These ADRs are proposed for the shared platform, distinct from Lumen's product ADRs. Each must be reviewed by both other mentees.

| ADR        | Decision                                                               | Rejected alternative                                     | Reason and accepted consequence                                                                                   |
| ---------- | ---------------------------------------------------------------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| SS-ADR-001 | One Postgres server with isolated per-service/project DBs and pgvector | Per-product PostgreSQL servers or shared business tables | Saves resources, supports R-4, simplifies provisioning; shared failure domain and connection budget require tests |
| SS-ADR-002 | RabbitMQ with durable queues/DLQs and scoped vhosts                    | Product-specific brokers or DB-only queues               | Shared backlog scaling and DLQ; at-least-once requires product idempotency and durable retry accounting           |
| SS-ADR-003 | Private local MinIO via S3 API                                         | External R2 storage as local default                     | Aligns Folio and NFR-07; local PVC, build/license verification and maintenance required                           |
| SS-ADR-004 | KEDA backlog-driven per-worker scaling                                 | CPU-only HPA                                             | Direct backlog signal satisfies PB-13; scaling bounds, prefetch and budget/backpressure require tuning            |
| SS-ADR-005 | Shared OpenAI-compatible LiteLLM gateway proposal                      | Direct provider calls from each app                      | Centralized credentials, budgets and metrics; verify hard concurrent budget guard and model capabilities          |
| SS-ADR-006 | One reviewed project registry and versioned contracts                  | Hard-coded separate copies in each product               | Consistent provisioning, routing and isolation; schema changes require coordinated review/versioning              |

## 13. Implementation order and effort

The Lumen owner has approximately 24 hours of shared-service work and 56 hours of Lumen product work within the overall 80-hour timebox. Do not add these platform estimates on top of 80 hours. The following allocations retain the product architecture's planning estimates and are aggressive; escalate hard budget/queue/build blockers early rather than cutting security requirements.

| Work package                                                                           |           Hours | Acceptance evidence               |
| -------------------------------------------------------------------------------------- | --------------: | --------------------------------- |
| PostgreSQL/pgvector, DB/role provisioning and isolation                                |               4 | SS-01, SS-02                      |
| RabbitMQ, durable retries/DLQ and isolation                                            |               4 | SS-03, SS-04                      |
| MinIO pin/build, provisioning and access/integrity checks                              |               3 | SS-05                             |
| KEDA templates, scalable consumers and backlog demo                                    |               4 | SS-06                             |
| Gateway capability/budget spike, model configuration, accounting and concurrency tests | 6 (provisional) | SS-07–10                          |
| Integration contracts, peer reviews, stewardship and evidence                          |               3 | SS-11–12 and shared review        |
| **Total**                                                                              |          **24** | Proposed, not a measured duration |

Week 1: design review, settle registry/contract names, spike MinIO build, broker retry semantics and LiteLLM budget capability; agree dependencies, budgets and Folio CI connectivity. Test atomic admission/reservation, concurrent requests near budget, retry and restart accounting early. If LiteLLM configuration alone does not meet PB-14, estimate a minimal gateway-side guard and escalate/reallocate the 24-hour platform budget at G1 with both peers and mentor; six hours is not a promise of feasibility. Do not weaken PB-14 or bypass the gateway. Coordinate CI connectivity smoke evidence by G2 and full Folio gate by G3. Week 2: deliver platform v1 by Day 8 and harden through Day 10; provision DB/broker/storage/gateway/scaler, integrate actual consumers and smoke tests. Week 3: product baselines, dashboard/usage verification and stewardship. Week 4: harden and capture fresh-clone/cross-project evidence. Product scaffolding, fixtures, migrations and mock adapters can progress in parallel, using agreed interfaces. Do not wait for the full platform to develop Lumen-specific modules.

## 14. Open decisions and requests

| Request / decision                                                                     | Owner(s)                                  | When                                   |
| -------------------------------------------------------------------------------------- | ----------------------------------------- | -------------------------------------- |
| Approve MinIO build, license, persistence and bucket contracts                         | Lumen + Folio + delivery                  | G1 / before G2                         |
| R-4: six product databases, explicit grants, 200-connection capacity request           | Lumen + Sentinel                          | G1, test by G2/G4 capacity             |
| R-5: two Sentinel queues, five failures, retry accounting and scaling                  | Lumen + Sentinel + Folio                  | G1, test by G2                         |
| R-6: tool calling, judge models, per-call cost, actual eval-day budget                 | Lumen + Sentinel                          | G1 / before G3                         |
| Folio Tier 1/2 aliases, PDF/image preprocessing and CI allowance                       | Lumen + Folio                             | G1 / before G3                         |
| Folio authenticated CI execution route and untrusted PR handling                       | Lumen + Folio delivery                    | Decide G1; smoke G2; gate G3           |
| LiteLLM concurrent hard-budget feasibility and guard effort                            | Lumen + both peers / mentor               | Spike before G1 decision; verify by G2 |
| Lumen pinned embedding config, chat streaming and throughput                           | Lumen + gateway lead                      | Before G2/G3                           |
| Exact shared registry schema, network enforcement, secret mechanism, service addresses | All three                                 | G1 / before G2                         |
| Shared probe paths, metric registry, webhook auth and eval-result contract             | Delivery + observability + product owners | Before G2/G3                           |
| Scaling targets and per-product CPU/memory/DB pool budgets                             | All three                                 | Before G2, verify G4                   |

These are architectural agreements, not criticisms of any product's in-progress implementation. The shared repository name/layout is not finalized here. Keep this review draft next to `architecture.md` initially; when the team approves the platform repository, move it there and update Lumen's references. Do not maintain divergent copies. No new product API, shared identity service, vector database, external storage or additional platform broker is introduced.

## 15. Sources

- Shared layer: platform baseline and ways of working (14 November 2026), §§3–6, PB-01–PB-17, ownership, review ring and gates.
- Lumen SRS (14 November 2026), FR-IN-01–05, FR-QA-01–05, FR-EV-01–03, NFR-01–07.
- Folio SRS (14 November 2026), §§2–7: FR-IN-01–03, FR-EX-01–06, FR-RL-01–04, FR-EV-01–04, NFR-01–06; separate CI allowance.
- Sentinel SRS (14 November 2026), §§2–7: FR-TS-01, FR-CH-03, FR-OB-01–03, FR-AG-01–07, FR-EV-01–03, NFR-01–06.
- [Lumen architecture, base revision](https://github.com/Triad-Weave/Lumen/blob/main/docs/architecture.md), blob `2c9bde8ed7e4f628969c2549b96f1107ba34a3d2`; companion revision preserves Next.js.
- [Sentinel architecture PDF](https://github.com/Triad-Weave/sentinel-incident-response-platform/blob/chore/initial-import/docs/Architecture.pdf), 20 November 2026, pp. 3–5, 8–11, 18, 22–23, 30–32, 40, 46–49. R-4, R-5, R-6 and proposed observability/rollback interfaces.
- [Folio architecture](https://github.com/Triad-Weave/Folio/blob/develop/docs/architecture/README.md), blob `db4020aafd1f4f3836f93653e6c5d058f70f2ca3`, §§2–3, 6–8, 10–11, 13; proposed RabbitMQ, MinIO, LiteLLM, KEDA and CI gate.
- [pgvector](https://github.com/pgvector/pgvector), [PostgreSQL privileges](https://www.postgresql.org/docs/current/ddl-priv.html), [RabbitMQ dead lettering](https://www.rabbitmq.com/docs/dlx), [KEDA RabbitMQ scaler](https://keda.sh/docs/2.21/scalers/rabbitmq-queue/), [MinIO](https://github.com/minio/minio), [LiteLLM proxy](https://docs.litellm.ai/docs/simple_proxy) and [budget configuration](https://docs.litellm.ai/docs/proxy/users). Technical links support proposed design choices; selected versions and behavior must be verified at implementation.
