# Portfolio Factory Architecture

- Version: 0.2
- Status: Draft
- Owner: Product Owner
- Last reviewed: 2026-10-02

## Ecosystem boundary
Portfolio Factory is the professional-system track.

## Portfolio Factory hierarchy
- Factory Core
- Projects
  - Incident Tracker
  - Growth OS
  - CareerOS
  - ContentOps
  - Support Operations Intelligence

## Factory Core v0
Factory Core begins as a thin, platform-agnostic layer of contracts and standards, not a speculative shared software library.

Initial Core contracts:
- audit/event schema
- workflow/status conventions
- exception/error schema
- test-evidence conventions
- evidence conventions
- review/governance conventions

Reusable software or Power Platform components are extracted only after a real project proves they are needed. Incident Tracker is the first harvesting project.

Factory Core will receive its own manifest and project-specific Definition of Done when Core v0 work begins. ADR-0002 defines the contracts-first scope and sequencing.

## Shared technical layer
Use only when justified by the project:
- Microsoft 365 / SharePoint / Excel
- Power Apps
- Power Automate
- Dataverse
- SQL
- Power BI
- APIs / connectors
- Copilot Studio / Microsoft Foundry / OpenAI
- GitHub
- Automated testing and observability

Technology selection criteria:
- cost/licensing
- testability
- portability
- maintainability
- data/security fit
- portfolio demonstration value
- integration complexity

Platform-specific choices are made in project ADRs rather than hard-coded into Factory Core.

## Standard project lifecycle
1. Problem definition
2. Project manifest
3. Architecture and ADRs
4. Lightweight independent architecture review
5. Reconciliation / Product Owner decision where required
6. Walking skeleton
7. Test with synthetic data
8. Full independent implementation review
9. Reconciliation
10. MVP release
11. Measurement
12. Portfolio+ expansion
13. Evidence packaging
14. Retrospective
15. Reusable lessons/components returned to Factory Core

## Scope levels
### MVP
Smallest complete end-to-end system that proves the workflow and architecture.

### Portfolio+
Enhancements that materially improve professional demonstration, analytics, resilience, usability, or automation depth.

### Future
Valuable ideas intentionally deferred to protect delivery.

## Data safety
Follow `governance/DATA_HANDLING.md`. Employer-confidential, customer-sensitive, credential, or secret material must not be committed or pasted into model prompts. Public demonstrations use synthetic or otherwise authorized data.
