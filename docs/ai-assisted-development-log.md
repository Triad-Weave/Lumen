# Lumen — AI-Assisted Development Log

Companion: [Architecture](architecture.md) · [Requirements traceability](requirements-traceability.md)

The shared-layer ways of working require a short weekly record of delegated AI work, suggestions rejected and why, and at least one mistake caught. Record actual activity and evidence; do not imply a recommendation was implemented, reviewed or deployed before it was. Update this file weekly and link relevant PRs, tests or design-review notes.

## Week 1 — Design and architecture

**Draft entry for owner review (based on the architecture drafting conversation):**

- Delegated: initial architecture proposal from the Lumen, Folio, Sentinel and shared-layer specifications; Mermaid diagram corrections; requirements traceability and technical design refinement.
- Rejected: replacing native Mermaid with SVG assets. The owner wanted editable Mermaid in the Markdown itself, with existing diagram content preserved.
- Mistake caught: the colored ER diagram used trailing semicolons on `classDef` and `class` directives, which broke parsing. The owner reported the failure; the directives were corrected without changing entity relationships. Earlier flowcharts also rendered differently across IDEs and GitHub, demonstrating that parsing success alone does not establish visual compatibility.
- Verification: see the delivered diagram-validation report; GitHub visual review of the new version is pending. Design remains Proposed until mentor review.
- Owner confirmation / evidence links: _Add actual PR, preview, test and review links here._

### LUM-01 — Design decisions and scope review

- Delegated: compare the existing design and current 14-issue backlog; explain PostgreSQL-backed sessions and upload manifests; propose initial product libraries, upload limits, RAG and worker configuration.
- Rejected: additional document formats and a reduced 100-document user-facing batch. The owner instructed that the original SRS requirements must remain unchanged (PDF/Markdown, 300 documents per batch).
- Mistake caught: previous architecture mapped a Sentinel connection-capacity request to PB-03 as if PB-03 specified 200 connections; the baseline instead defines the all-products 16 GB capacity target. The backlog also still used the earlier ticket numbering.
- Owner decision: agreed the product selections and initial defaults in sections 1–5 of the design discussion, subject to required peer/mentor review. Shared contracts, model IDs, budgets and measured settings are still pending.
- Evidence: [LUM-01](https://github.com/Triad-Weave/Lumen/issues/1), [architecture](architecture.md), [traceability](requirements-traceability.md). Add actual commit and review links after inspecting the diff. No implementation or peer/mentor approval is claimed.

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
