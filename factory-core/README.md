# Factory Core v0

Factory Core is the contracts-and-standards layer for Portfolio Factory. It contains no shared implementation or platform selection. The six-contract split follows [ARCHITECTURE](../governance/ARCHITECTURE.md); it separates ADR-0002's combined evidence/review bullet without changing that accepted decision.

## Artifacts
- [Manifest](PROJECT_MANIFEST.md) — single scope statement
- [Definition of Done](DEFINITION_OF_DONE.md)
- [Common conventions](COMMON_CONVENTIONS.md) — normative for all six contracts
- [Audit / Event](contracts/AUDIT_EVENT_CONTRACT.md)
- [Workflow / Status](contracts/WORKFLOW_STATUS_CONTRACT.md)
- [Exception / Error](contracts/EXCEPTION_ERROR_CONTRACT.md)
- [Test Evidence](contracts/TEST_EVIDENCE_CONTRACT.md)
- [Portfolio Evidence](contracts/PORTFOLIO_EVIDENCE_CONTRACT.md)
- [Review / Governance](contracts/REVIEW_GOVERNANCE_CONTRACT.md)
- [Mapping template](MAPPING_TEMPLATE.md)
- [Accepted conventions decision](../decisions/ADR-0003_FACTORY_CORE_CONVENTIONS.md)
- Original review (RV-003)
- Initial reconciliation and validation (RV-004)
- Authority reset (RV-009)
- Independent verification (RV-010)
- Direct Product Owner approval (RV-011)

## Contract versioning (normative)
This is the single source for Core versioning. Factory Core v0 is a milestone name; the approved bundle and all six contracts are **0.2.0, Approved**. Bundle and contract versions move together in v0.
- Before 1.0: a minor version may break records; document the change and migration. A patch is clarification or a compatible correction only.
- From 1.0: breaking changes require a major version; compatible additions a minor; non-breaking corrections a patch.
- Every logical record (including both workflow shapes) requires `contract_version`. Embedded findings inherit their ReviewRecord version.
- Consumers select an explicitly supported version. Unknown versions fail validation; never silently treat them as the current version.
- Project versions are independent of Core versions. Project manifests pin the Core version and mapping.
- An ADR is required for material semantic changes. An ADR does not permit redefining fields while claiming conformance to the old version.

## Version history
| Version | State | Change / migration |
|---|---|---|
| 0.1.0 | Historical draft | Initial contracts reviewed at 014a1feeecb62ca2e1ea546e3003cfff8c607c13. Never approved as a baseline. |
| 0.2.0 | Approved baseline | Reconciles RV-003 and the second review; revision history includes a withdrawn delegation proposal; the approved baseline restores direct Product Owner approval and prohibits Critical-risk acceptance, alongside reserved metadata, initial workflow anchors, canonical references and snapshot revisions. Add contract version, test run identity, transition context/order, explicit review findings/gates, conditional safety/evidence fields. Existing draft records need remapping and validation; do not relabel without checking. |

## Baseline approval
The Product Owner directly approved the verified 0.2.0 baseline, ADR-0003/governance changes and merge of the Factory Core change. RV-011 records the exact approval context and independently reviewed SHA 841f45d76b51055b46fa01d962df859ef11b48cc. Later commits only store evidence or finalize approval/status metadata.

Critical findings cannot be risk-accepted. High findings require verified resolution or direct Product Owner acceptance. No model-delegated approval permission remains. Future substantive changes require their own review and direct approval.

Incident Tracker is the next planning/pilot project. Its implementation and actual contract adoption have not been completed by this baseline.
