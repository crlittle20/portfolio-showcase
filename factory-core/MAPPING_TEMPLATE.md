# Project mapping template

Copy into the consuming project's documentation and pin a Core version and mapping revision. This is a documentation template, not an Incident Tracker implementation.

- Project ID (registry):
- Core version:
- Mapping revision (full commit SHA):
- Local workflow states, Core categories and allowed transitions:
- Canonical logical-reference index, immutable artifact locations and snapshot revision/predecessor storage:
- Data classes, authorized Personal use (if any), and release/privacy reviewer:
- Known pilot uncertainties:

| Core record.field | Project field / source | Transform, enum/subtype mapping | Identity / reference resolution | Validation and evidence |
|---|---|---|---|---|
| AuditEvent.event_type | | | | |
| WorkflowState.initial_state / initial_entered_at / current_state / state_category | | | | |
| WorkflowTransition.from_state / to_state / sequence | | | | |
| ExceptionRecord.exception_type / status | | | | |
| TestEvidenceRecord.test_case_id / run_id | | | | |
| PortfolioEvidenceRecord.revision / previous_revision_ref / artifact_ref | | | | |
| ReviewRecord.revision / gate_id / findings / direct Product Owner approval fields | | | | |

Complete a row for every required field and each used optional field. Include common contract_version, project IDs, timestamps and pinned references. Map local subtypes into metadata.project_subtype while retaining a valid Core enum. Record unsupported mappings as gaps; do not rename Core meanings to hide them. The paper lifecycle dry-run is in RV-004; actual pilot mapping and executed evidence remain an Incident Tracker gate.
