# ADR-0001 — Adopt Portfolio Factory Foundation Governance Model

- Status: Accepted
- Date: 2026-10-02
- Project: Portfolio Factory
- Scope level: MVP
- Author: ChatGPT
- Decider: Product Owner
- Approval date: 2026-10-02
- Related review ID: RV-001, RV-002
- Supersedes: —
- Superseded by: —

## Context
Portfolio Factory needs a traceable operating model before it builds shared components or portfolio projects.

## Options Considered
### Option A — Do nothing / rely on chat history
Pros: no setup cost.
Cons: decisions, reviews, and scope controls are not auditable.

### Option B — Lightweight repository governance
Pros: versioned, reviewable, reusable, low overhead.
Cons: requires maintaining a small set of documents.

### Option C — Heavy enterprise governance suite
Pros: maximum formal control.
Cons: disproportionate complexity for a single-owner portfolio factory.

## Decision
Adopt lightweight repository governance using a charter, architecture document, review protocol, Definition of Done, WIP policy, ADRs, review records, project/upgrade registries, and templates.

## Rationale
It creates enough traceability to support independent model review and evidence-as-built without turning governance into the product.

## Consequences
Governance changes must be versioned and material changes require Product Owner approval.

## Validation
The Foundation review and reconciliation can be reconstructed from repository records.

## Revisit Trigger
The governance overhead materially slows delivery or the project grows to multiple human contributors.
