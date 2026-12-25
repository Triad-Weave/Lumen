# Lumen — Shared-Service Integration

| Property | Details                                                         |
| -------- | --------------------------------------------------------------- |
| Status   | G1 contract candidate; peer approval pending                    |
| Version  | 0.1.3                                                           |
| Scope    | Lumen consumer interfaces for PB-01–PB-15                       |
| Provider | [Triad-Weave Platform](https://github.com/Triad-Weave/Platform) |

Lumen consumes the Platform's proposed shared contracts. Provider provisioning, topology, budgets, security policy, shared diagrams and delivery procedures are maintained in [Platform architecture](https://github.com/Triad-Weave/Platform/blob/main/docs/architecture.md), [shared services](https://github.com/Triad-Weave/Platform/blob/main/docs/shared-services.md) and [consumer contracts](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md). This document describes product-specific settings, responsibility boundaries and acceptance tests. Exact service addresses, role credentials, model revisions and quota values are configured through the reviewed Platform registry.

## 1. Requirements and ownership

Lumen owns workspace access control, migrations, document intake and indexing, queue business semantics, retrieval, citations and evaluation. The Platform team owns service provisioning, shared queue topology, storage policies, scaling infrastructure, model routing and budget enforcement, GitOps and observability. Shared changes require both peers' approval. Lumen consumes interfaces without creating duplicate production services or using direct provider keys.

## 2. Shared system architecture

The web frontend communicates with the FastAPI API. The API uses PostgreSQL for sessions, access control and metadata; private MinIO for originals; RabbitMQ for asynchronous work. The independent ingestion worker reads originals, parses them, uses the gateway to embed and publishes a ready index transactionally. Question answering uses permission-scoped PostgreSQL retrieval and the gateway for generation. Both API and worker emit standard telemetry. See [Lumen architecture §3](architecture.md#3-system-context-and-responsibility-split) for the component and deployment diagrams and [Platform architecture](https://github.com/Triad-Weave/Platform/blob/main/docs/architecture.md) for shared topology.

## 3. Configuration and provisioning

### 3.1 Consumer inventory

| Resource             | Proposed Lumen configuration                                                         |
| -------------------- | ------------------------------------------------------------------------------------ |
| Namespace / database | `lumen` / `lumen` with pgvector                                                      |
| Roles                | `lumen_migrate`, `lumen_api`, `lumen_ingest`, `lumen_retrieve`                       |
| RabbitMQ             | Project-scoped vhost `/lumen`, `lumen.ingestion` and `lumen.ingestion.dlq`           |
| Storage              | Private `lumen-documents` bucket                                                     |
| Gateway              | `lumen-embedding`, `lumen-chat`; `lumen-judge` when approved for optional evaluation |
| Worker               | 1–5 replicas, prefetch 1, one active job per worker                                  |
| Alerts               | Authenticated `/api/v1/internal/alerts`                                              |

### 3.2 Illustrative registry fragment

The authoritative project registry and schema belong to Platform: [contract §1](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md#1-project-registry). Lumen supplies configuration requirements and consumes the reviewed values via environment configuration and secret references. Do not maintain an independent registry. Required settings include DB host/name and role-specific DSNs, broker host/vhost and separate scoped credentials, private S3 endpoint/bucket and staging policy, gateway endpoint/project key and approved aliases, worker limits, telemetry and webhook credentials. Exact environment-variable names are established in LUM-02. Only placeholder values belong in `.env.example`.

### 3.3 Provisioning responsibilities

Platform provisions and verifies credentials and persistent services; Lumen owns its Alembic migrations and schema. Disposable local dependencies and deterministic test adapters support development; final integration uses actual shared services.

## 4. PostgreSQL and pgvector

Use isolated `lumen` database and pgvector. Keep migration ownership separate from API, ingestion and retrieval roles. The retrieval role is non-owner, cannot bypass RLS, and cannot query other project databases. Application authorization and transaction-scoped access checks precede both lexical and vector candidate selection. Connection pools are bounded by configured replicas and provider limits. No session-level authorization state may leak between pooled requests. Migration, indexes, vector dimensions, active-version constraints, uniqueness and permissions remain Lumen responsibilities. See [Platform PostgreSQL](https://github.com/Triad-Weave/Platform/blob/main/docs/shared-services.md#2-postgresql) and architecture §5, §7.2, §12.

## 5. RabbitMQ and delivery reliability

### 5.1 Common message envelope

Use the Platform's [queue protocol](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md#2-queue-protocol). The proposed schema version is integer `1`; event type is `document.ingestion.requested`. The envelope contains a stable `event_id`, `project`, `event_type`, `correlation_id`, `created_at` and a payload with `document_version_id` and `generation`. The AMQP message ID remains stable across retries. No document text, credentials or arbitrary URLs are carried. A deliberate replay uses a new event ID and generation; Lumen validates every payload.

### 5.2 Delivery and retry policy

Publish the transactional outbox with publisher confirms. Claim jobs using durable leases/fencing, validate the registered immutable original and publish ready chunks atomically. ACK only after a committed outcome or recoverable confirmed retry/parking. Use at-least-once delivery with idempotent business effects, not a claim of exactly-once upstream model execution. Count five failed deliveries total, including worker crashes; exponential backoff with jitter starts at 5 seconds and is capped at 5 minutes. Permanent failures may terminate earlier. Persist visible failure reasons; reconcile valid DLQ entries to durable audit before ACK and retain malformed entries for operators. Controlled admin retry starts a new generation; duplicate or superseded successful no-ops do not consume failure allowance. See architecture §6.2–6.3 and LUM-06/10.

## 6. MinIO object storage

Use `lumen-documents` with private policies and scoped service credentials. Product defaults: PDF and Markdown, 300 files per logical batch, configurable 20 MiB/file, 15-minute signed staging target, 24-hour manifest expiry, five concurrent transfers. Authorize preparation and finalization; enforce size during upload and validate stored size/type/checksum. Promote staging into a backend-controlled immutable key (or pin a reviewed object version), verify the exact final bytes with SHA-256 and bind the worker to that reference. Never grant browsers write access to final originals; never use ETag alone as SHA-256. Use bounded authenticated API upload for G2; signed POST is optional only after actual host/signature, size and CORS checks. The MinIO community source build is conditional on PLT-10 security/license and build verification; no public or remote substitute. Deduplicate only within the same workspace/folder and preserve grants. Reauthorize original reads and citation access. Cleanup abandoned staging without removing referenced originals. Platform provisions bucket policies and connectivity; Lumen owns manifests, finalization and product deletion. See architecture §6.1 and [storage contract](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md#3-storage-and-scaling).

## 7. KEDA autoscaling

Initial worker configuration is minimum 1, maximum 5, prefetch 1 and one active job per worker; candidate KEDA target 1 ready message per replica, 15 s polling and 60 s scale-down stabilization, adjusted on real evidence. Lumen maximum DB pool allowance is 28 connections (see Platform §2.2); no overflow by default. Scale based on the authenticated queue trigger and verify scale-up, draining and return to minimum. Keep outbox dispatch independent of ingestion consumer scaling. Shutdown must preserve leases and recoverable deliveries. Bound database pools, gateway concurrency and memory against the actual workload; test 300 typical documents with real services. PB-02 is mandatory; PB-03 is an optional combined-product profile managed in Platform. See architecture §6.5 and PLT-11.

## 8. LLM gateway

### 8.1 Capabilities and model selection

| Alias             | Feature tag                    | Requirement                                     |
| ----------------- | ------------------------------ | ----------------------------------------------- |
| `lumen-embedding` | `ingestion`, `query_embedding` | Batch embeddings and stable vector identity     |
| `lumen-chat`      | `answer`                       | Streamed generation, parseable citation records |
| `lumen-judge`     | `judge`                        | Optional versioned faithfulness evaluation      |

These names follow the proposed [Platform alias catalog](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md#41-catalog-and-aliases). Use the PLT-01 candidate header `X-LLM-Feature`, matching Sentinel; send a unique `X-Request-ID` per logical model request and retain the canonical response ID. Joint approval pending. Pin resolved embedding identity, dimension, preprocessing and route revision. Changing vector identity requires re-embedding and atomic index activation; generation model changes require comparable regression evidence. Do not select direct providers or accept arbitrary model URLs.

### 8.2 Proposed interface

Configure the OpenAI SDK against the shared gateway's `/v1/embeddings` and `/v1/chat/completions` routes. Send approved alias, scoped bearer key, `X-LLM-Feature` and `X-Request-ID`. Consume canonical `X-Request-ID`, usage/cost metadata and `GET /v1/usage/{request_id}` for settlement (base URL includes /v1, so SDK paths are relative). Budget preflight `GET /v1/budget` is advisory only; dispatch remains atomic. Record resolved provider/model, route revision, tokens, cost, latency and outcome using the agreed usage contract. The API validates each factual sentence against the model-visible evidence allowlist and reauthorizes its sources before emitting browser SSE; provider tokens are not sent directly to the browser. Preserve cancellation and terminal error behavior. Treat unknown usage as unknown rather than zero. No raw prompts, documents or private data in telemetry.

### 8.3 Budgets, concurrency and retries

Platform owns persistent, concurrency-safe hard-budget admission, retry reservations, quotas and accounting. Lumen bounds input/output, embedding batch and request concurrency, respects retry/timeout/error categories and stops on budget rejection rather than bypassing the gateway. Keep ingestion transport retries distinct from model attempts. The mean answer-cost target is USD 0.03 (baseline), including query embedding and generation; report judge and ingestion spend separately. Daily budgets and exact model limits remain disabled until PLT-12/13 capability, price, quota and team approval; free routes still require approved rate/token limits. Unknown cost fails closed rather than being treated as free. See [gateway contract](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md#4-model-gateway).

## 9. Delivery, observability and evaluation integration

Use shared chart, reusable CI, SHA-tagged images, GitOps, secret injection, standard probes and same-origin ingress with buffering disabled for answer streams. Register Lumen's authenticated alert endpoint and handle deduplication with correlation IDs; expose bounded metrics and JSON logs without raw content. Publish product-local scores using the reviewed `eval-result/v1` schema, authenticated project scope and canonical history store. Preserve frozen corpus/dataset revision, model/config revision, case counts, leak count, recall, faithfulness, citation accuracy, latency and usage; incomplete runs cannot pass. See [Platform delivery](https://github.com/Triad-Weave/Platform/blob/main/docs/cluster-delivery.md) and [observability](https://github.com/Triad-Weave/Platform/blob/main/docs/observability.md).

## 10. Security, failure handling and capacity

### 10.1 Trust boundaries

Only gateway may send document text to external model providers. Protect database roles, broker vhost, private storage and product API independently; application-level folder grants cannot be delegated to the model or bucket policy. Use scoped secrets and enforced network policies; no plaintext credentials, direct provider keys, external OCR or raw document telemetry.

### 10.2 Failure scenarios

Test unavailable DB/storage/broker/gateway, crash after commit before ACK, retry exhaustion, stale lease and generation, malformed messages, duplicate finalization, cancellation, revoked access during answering, and budget denial. Persist actionable state without exposing restricted data. Product acceptance uses actual shared services, not simulated deployment results.

### 10.3 Resource allocation

Use the reference resource profiles in [Platform architecture §10](https://github.com/Triad-Weave/Platform/blob/main/docs/architecture.md). Measure actual memory, CPU, pool usage, queue backlog, worker replicas, latency and cost during the representative workload. Keep one product profile mandatory (PB-02) and the combined profile optional (PB-03).

## 11. Verification and acceptance

| Lumen issue | Integration acceptance                                          | Platform dependency   |
| ----------- | --------------------------------------------------------------- | --------------------- |
| LUM-02      | Local boot and real GitOps delivery, chart, CI, probes, secrets | PLT-04–07             |
| LUM-04 / 08 | Isolated PostgreSQL roles and permission-scoped retrieval       | PLT-08                |
| LUM-05      | Bounded, private, verified immutable upload and fallback        | PLT-08 / 10           |
| LUM-06 / 10 | Confirmed delivery, fencing, duplicate and crash recovery, DLQ  | PLT-08 / 09 / 10      |
| LUM-07      | Compatible embeddings and indexed version, actual scaling       | PLT-08 / 11–13        |
| LUM-09      | Real stream, usage, exact citations and no direct model egress  | PLT-04 / 07 / 12 / 13 |
| LUM-11      | Canonical eval validation, authenticated submission and history | PLT-12 / 13 / 16      |
| LUM-12      | Telemetry, project alert, secret and network isolation          | PLT-04 / 14 / 15      |
| LUM-13 / 14 | Representative bulk, recovery, security and release evidence    | PLT-17                |

The [requirements traceability matrix](requirements-traceability.md) links all requirements to their responsible issues. Product test evidence remains in Lumen; provider evidence remains in Platform.

## 12. Architecture decision records

Lumen product decisions are maintained in [architecture §13](architecture.md#13-architecture-decision-records-adrs). Shared infrastructure ADRs and their rationale are maintained in [Platform architecture](https://github.com/Triad-Weave/Platform/blob/main/docs/architecture.md). Coordinate changes to interfaces with all affected consumers before adoption.

## 13. Implementation order and effort

Coordinate the 24-hour shared-services allocation through PLT-01, PLT-08–13 and the individual share of PLT-17. The 56-hour mandatory product allocation is maintained in architecture §15. Shared services and local product slices proceed in parallel; G1 contract review, G2 live integration, G3 evaluation and G4 measured acceptance govern closure. See [Platform implementation plan](https://github.com/Triad-Weave/Platform/blob/main/docs/implementation-plan.md).

## 14. Open decisions and requests

- G1: review the PLT-01 candidate registry, role privileges, queue envelope, gateway error/usage fixtures and API-first storage. Obtain both peers' shared approval; PLT-02/03 own delivery and webhook/eval decisions.
- Before G2: PLT-08–13 validate actual pinned services, MinIO build, model capabilities, vector identity/dimension, quotas and daily budgets, and atomic admission. No unapproved dispatch.
- G2/G3: confirm eval schema, submission and scoring evidence, actual corpus manifest defined in architecture §10.1 and original measured performance targets.
- G4: verify recovery, capacity and egress isolation against actual shared services.

Track decisions in architecture §17 and the corresponding Platform issues. Pending review is not approval.

## 15. Sources

- Lumen SRS §§4–7 and shared-layer platform baseline §§3–7.
- [Platform architecture](https://github.com/Triad-Weave/Platform/blob/main/docs/architecture.md), [shared services](https://github.com/Triad-Weave/Platform/blob/main/docs/shared-services.md), [contracts](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md), [implementation plan](https://github.com/Triad-Weave/Platform/blob/main/docs/implementation-plan.md) and [requirements](https://github.com/Triad-Weave/Platform/blob/main/docs/requirements-traceability.md).
