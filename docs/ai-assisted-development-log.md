# Lumen — AI-Assisted Development Log

Companion: [Architecture](architecture.md) · [Requirements traceability](requirements-traceability.md)

The shared-layer ways of working require a short weekly record of delegated AI work, suggestions rejected and why, and at least one mistake caught. Record actual activity and evidence; do not imply a recommendation was implemented, reviewed or deployed before it was. Update this file weekly and link relevant PRs, tests or design-review notes.

## Week 1 — Design and architecture

**Design drafting and diagram review**

- Delegated: initial architecture proposal from the Lumen, Folio, Sentinel and shared-layer specifications; Mermaid diagram corrections; requirements traceability and technical design refinement.
- Rejected: replacing native Mermaid with SVG assets. The owner wanted editable Mermaid in the Markdown itself, with existing diagram content preserved.
- Mistake caught: the colored ER diagram used trailing semicolons on `classDef` and `class` directives, which broke parsing. The owner reported the failure; the directives were corrected without changing entity relationships. Earlier flowcharts also rendered differently across IDEs and GitHub, demonstrating that parsing success alone does not establish visual compatibility.
- Verification: Mermaid source corrections are recorded in the [design branch](https://github.com/Triad-Weave/Lumen/tree/feature/01-design-review). GitHub visual review and G1 approval remain pending.
- Evidence: [Lumen architecture](https://github.com/Triad-Weave/Lumen/blob/e131c1799ac557f1039ffadebe14051092b92592/docs/architecture.md), [LUM-01](https://github.com/Triad-Weave/Lumen/issues/1).

### LUM-01 — Design decisions and scope review

- Delegated: compare the existing design and current 14-issue backlog; explain PostgreSQL-backed sessions and upload manifests; propose initial product libraries, upload limits, RAG and worker configuration.
- Rejected: additional document formats and a reduced 100-document user-facing batch. The owner instructed that the original SRS requirements must remain unchanged (PDF/Markdown, 300 documents per batch).
- Mistake caught: previous architecture mapped a Sentinel connection-capacity request to PB-03 as if PB-03 specified 200 connections; the baseline instead defines the all-products 16 GB capacity target. The backlog also still used the earlier ticket numbering.
- Owner decision: agreed the product selections and initial defaults in sections 1–5 of the design discussion, subject to peer and team design review. Shared contracts, model IDs, budgets and measured settings are still pending.
- Evidence: [LUM-01](https://github.com/Triad-Weave/Lumen/issues/1), [design commit](https://github.com/Triad-Weave/Lumen/commit/e131c1799ac557f1039ffadebe14051092b92592), [architecture](architecture.md), [traceability](requirements-traceability.md). Peer and team design review remain pending.

### LUM-01 — Platform alignment

- Delegated: review the published Lumen design branch and Platform contracts, then prepare product-side integration and traceability updates.
- Rejected: retaining separate provider-side design copies in product and Platform repositories. A single provider contract reduces divergence.
- Mistake caught: the existing Lumen draft used an older queue schema version and gateway feature names; the optional backlog and provider links were also incomplete. The Platform proposal is the reference for consumer integration.
- Evidence: [reviewed design commit](https://github.com/Triad-Weave/Lumen/commit/e131c1799ac557f1039ffadebe14051092b92592), [Platform contracts](https://github.com/Triad-Weave/Platform/blob/main/docs/contracts.md), [shared-service integration](shared-services.md). The corrected revision requires normal peer and team design review.

### LUM-01 — G1 candidate completion, 2026-12-25

- Delegated: compare the current product branches, Platform contracts, original SRSs and Dec 7 architecture review; prepare design-only patches and review checklists.
- Proposed decisions for owner adoption: API-first bounded uploads, explicit DB privilege matrix, exact source locator, immutable embedding config gate, stratified 300-document benchmark and fixed scoring denominators. Prior product stack and SRS targets retained.
- Rejected suggestion: mark design approval complete or declare live service tests passed without supporting evidence. Peer review and implementation verification remain required. No new production service, paid inference or scope reduction.
- Mistake identified: proposed Platform feature header differed from Sentinel's actual `X-LLM-Feature`; its client also expects cost metadata and budget preflight. PLT-01 candidate reconciles this; runtime compatibility remains to be tested.
- Evidence: [design review register](architecture.md#173-g1-design-review), [consumer integration](shared-services.md), [LUM-01](https://github.com/Triad-Weave/Lumen/issues/1). This entry documents AI-assisted preparation only, not owner/peer sign-off or a deployed result.

## Week 2 — Skeleton deployment

- Delegated work: _Pending._
- Suggestions rejected and why: _Pending._
- Mistake caught and how verified: _Pending._
- PR / test / deployment evidence: _Pending._

## Week 3 — Evaluation baseline

- Delegated work: _Pending._
- Suggestions rejected and why: _Pending._
- Mistake caught and how verified: _Pending._
- PR / test / evaluation evidence: _Pending._

## Week 4 — Improvement and final demo

- Delegated work: _Pending._
- Suggestions rejected and why: _Pending._
- Mistake caught and how verified: _Pending._
- PR / test / evaluation / demo evidence: _Pending._
