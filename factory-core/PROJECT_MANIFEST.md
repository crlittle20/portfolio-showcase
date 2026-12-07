# Project Manifest — Factory Core v0

- Owner: Product Owner
- Status: Baseline
- Version: 0.2
- Last updated: 2026-10-03
- Scope level: MVP
- Data classification: Public / Synthetic only

## Problem
Portfolio Factory needs a small set of stable, reusable contracts so projects can produce compatible audit events, workflow states, errors, test evidence, portfolio evidence, and review records without inventing different conventions each time.

Without these contracts, each project can drift into incompatible schemas, inconsistent evidence, and one-off governance patterns. Building a shared software library before real project usage, however, would create speculative abstractions.

## Business / Professional Value
Factory Core v0 creates a platform-agnostic contract layer that:
- reduces rework across portfolio projects,
- improves consistency and traceability,
- makes testing and review easier,
- produces stronger portfolio evidence,
- allows reusable implementations to be extracted only after real usage proves their value.

## Users
- Product Owner
- ChatGPT as primary architect/orchestrator
- Claude as independent engineering reviewer
- Portfolio Factory projects consuming the contracts

## Non-goals
Factory Core v0 will not:
- build a shared software framework,
- create Power Apps, Power Automate flows, Dataverse solutions, APIs, or dashboards,
- choose a single implementation platform for all projects,
- define employer- or customer-specific data models,
- introduce autonomous agents,
- optimize for scale before the Incident Tracker pilot proves real requirements.

## Assumptions
- Portfolio Factory projects can map their implementation-specific fields into a small common contract.
- Contract semantics should remain stable even when implementation technology changes.
- Incident Tracker will be the first project to exercise all Core v0 contracts.
- Reusable implementation components will be extracted only after demonstrated reuse.

## Inputs
- Project manifests and ADRs
- Workflow/business events
- Validation and execution errors
- Test cases and test runs
- Screenshots, logs, diagrams, and other portfolio evidence
- Architecture and implementation review findings

## Outputs
- Versioned contract definitions for:
  - audit/event records,
  - workflow/status semantics,
  - exception/error records,
  - test evidence,
  - portfolio evidence,
  - review/governance records.
- Clear required/optional fields and validation rules.
- Mapping guidance for consuming projects.

## Core Workflow
1. A project references a Factory Core contract version in its manifest or ADR.
2. The project maps its implementation-specific fields to the Core contract.
3. Project tests validate required fields and allowed values.
4. Evidence and review artifacts reference project/version/commit identifiers where applicable.
5. Deviations or extensions are documented in project ADRs.
6. Repeated implementation patterns discovered in Incident Tracker are evaluated for later extraction into Factory Core.

## Data Model
Factory Core v0 is documentation-first. It defines logical record shapes rather than a physical database.

Primary logical records:
- AuditEvent
- WorkflowState / WorkflowTransition
- ExceptionRecord
- TestEvidenceRecord
- PortfolioEvidenceRecord
- ReviewRecord

Each contract defines identifiers, timestamps, source/project context, required fields, optional extensions, and validation expectations.

## Business Rules
- Core contracts remain platform-agnostic.
- Contract versioning follows the normative rules in `factory-core/README.md` (approved bundle 0.2.0; pre-1.0 breaking changes use a minor version).
- Required identifiers and timestamps must be machine-readable and unambiguous.
- Consuming projects use the common metadata extension model and mapping template. Material semantic changes require an ADR and a new contract version; an ADR does not exempt a record from the version it claims.
- Employer-confidential, production/customer, credential, or secret material is prohibited.
- Synthetic/public-safe data is the default for examples and tests.
- Core implementation code is not created until a real project demonstrates reusable value.

## Acceptance Criteria
Factory Core v0 is ready for Incident Tracker when:
- all six initial contracts exist,
- each contract defines purpose, required fields, optional fields, allowed values, validation rules, and examples,
- contracts do not require a specific implementation platform,
- project mapping/extension rules are explicit,
- Factory Core project-specific Definition of Done is satisfied,
- independent review and reconciliation leave no unresolved Critical finding and no unresolved High finding without direct Product Owner risk acceptance,
- Product Owner approves the contract baseline.

## KPIs
| Metric | Definition | Formula | Source | Target |
|---|---|---|---|---|
| Contract coverage | Initial Core contracts completed | completed contracts / 6 | Factory Core repository | 100% |
| Review blockers | Unresolved Critical findings plus unresolved High findings lacking direct Product Owner acceptance | count | review records | 0; Critical findings have no acceptance exception |
| Pilot adoption | Core contracts exercised by Incident Tracker | contracts used / 6 | Incident Tracker manifest/evidence | 100% before Incident Tracker MVP DoD |
| Breaking drift | Unrecorded project redefinitions of Core semantics | count | ADR/review audit | 0 |

## Risks
- Over-abstraction before real usage
- Contracts becoming too generic to be useful
- Platform-specific assumptions leaking into shared semantics
- Excessive governance overhead
- Schema drift between documentation and implementation
- Sensitive data accidentally entering examples or evidence

## Failure Handling / Rollback
If a contract proves unsuitable during Incident Tracker:
- do not silently change semantics,
- record the issue in the project review or Upgrade Registry,
- create an ADR for material contract changes,
- version the contract change,
- maintain the prior contract long enough to explain migration/compatibility.

## Dependencies
- Portfolio Factory Foundation v0.2
- ADR-0002 — Factory Core contracts-first strategy
- `governance/DATA_HANDLING.md`
- `governance/REVIEW_PROTOCOL.md`
- `governance/DEFINITION_OF_DONE.md`
- Incident Tracker pilot for real-world validation

## Factory Core
This project is Factory Core. Its MVP deliverable is the contract layer itself. Reusable software components are a later outcome and require evidence from real project usage.

## MVP
- Project manifest
- Project-specific Definition of Done
- Six initial platform-agnostic contracts
- Architecture review and reconciliation
- Product Owner approval

## Portfolio+
- Machine-readable schemas where valuable (for example JSON Schema)
- Contract validation automation
- CI checks for contract/examples consistency
- Shared implementation helpers proven by two or more projects
- Contract compatibility tests

## Future
- Reusable Power Platform components
- Shared Dataverse tables/solutions
- Cross-project telemetry aggregation
- Agent evaluation harness integration
- Portfolio-wide observability layer

## Test Strategy
- Validate each contract against required-field, conditional-field, allowed-value and cross-contract examples using the manual procedure and record in `reviews/RV-004_FACTORY_CORE_RECONCILIATION.md`.
- Include at least one valid and one invalid example per contract.
- Confirm examples use only synthetic/public-safe data.
- Have Incident Tracker map to every contract before its MVP DoD sign-off.
- Add automated validation only after the contract shape is stable enough to justify it.

## Evidence Plan
- Manifest and Definition of Done
- Contract documents
- ADRs for material contract decisions
- Claude architecture-review record
- Reconciliation record
- Incident Tracker mapping evidence
- Version history demonstrating controlled changes

## Definition of Done
See `factory-core/DEFINITION_OF_DONE.md` and `governance/DEFINITION_OF_DONE.md`.
