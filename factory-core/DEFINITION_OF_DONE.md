# Factory Core v0 — Definition of Done

- Version: 0.3
- Status: Approved
- Owner: Product Owner
- Last updated: 2026-10-03

Applies with the governance/Foundation scope of [repository DoD](../governance/DEFINITION_OF_DONE.md). This completed checklist records the approved contracts-only baseline; it does not claim pilot execution. RV-009 carries the current authority/reset status; earlier review records retain historical evidence.

## Scope and contract quality
- [x] Manifest is current; scope remains documentation/contracts only, platform-agnostic.
- [x] Six contracts cover all seven logical record shapes, with purpose, consumers, fields, enums, conditional validation, history and mapping guidance.
- [x] Common conventions define IDs, references, timestamps, extensions, authority, versioning and safety once.
- [x] Every logical shape has a valid and invalid/boundary example, with expected rejection reasons.
- [x] Every JSON example parses; manual checks against required/conditional rules and cross-record invariants are recorded under reviews/.
- [x] Cross-contract consistency checked for project/entity IDs, actor definitions, time ordering, references, versions, enum meanings and state authority.
- [x] Paper mapping of one synthetic incident lifecycle spans all six contracts, including a failed test/rerun and review gate. This is a baseline check, not executed pilot evidence.

## Safety and governance
- [x] Examples use only Public/Synthetic data; no real secrets or confidential/production/customer payloads.
- [x] Privacy/redaction and intentional Personal disclosure gates are explicit.
- [x] Material conventions and proposed governance changes are recorded in ADR-0003; the Product Owner personally accepts that decision before merge, with direct authority recorded.
- [x] Deferred automation, schemas, compatibility tests and shared helpers have Upgrade Registry entries.
- [x] Known pilot uncertainties are documented; actual pilot adoption stays in Incident Tracker's DoD.

## Review and baseline
- [x] Original independent review is preserved in RV-003.
- [x] Finding-by-finding reconciliation and validation evidence are stored in RV-004.
- [x] Claude independently checks the revised commit, including the user-requested verification after the authority reset, and the response is linked/stored.
- [x] No unresolved Critical finding remains; accepted risk cannot clear Critical findings.
- [x] No unresolved High finding remains without direct, explicit Product Owner acceptance. Any extra verification beyond the normal two-pass cap has a bounded Product Owner instruction.
- [x] The Product Owner personally approves the exact independently reviewed candidate, governance changes and Factory Core baseline; merge authorization is recorded separately or explicitly included. No model or former delegation can supply those decisions.
- [x] After approval, the bundle and six contract headers are Approved at 0.2.0, ADR-0003 is Accepted, and the approved commit/decision are recorded. Until then all remain Draft/Proposed and the Factory Core change stays unmerged.

## Approval evidence
Direct Product Owner approval and the exact independently reviewed candidate are recorded in RV-011. Administrative status changes finalize that approval without changing contract semantics.
