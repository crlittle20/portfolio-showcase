# Incident Tracker — Factory Core Mapping

- Project ID: `incident-tracker`
- Core version: `0.2.0`
- Mapping status: Reconciled architecture candidate
- Mapping revision: branch `incident-tracker-architecture-v0` until architecture candidate SHA is frozen
- Data class: Synthetic
- Last updated: 2026-10-03

## Local workflow states, Core categories and allowed transitions

| Local state | Core `state_category` |
|---|---|
| new | not_started |
| triaged | active |
| in_progress | active |
| blocked | blocked |
| monitoring | active |
| resolved | completed |
| closed | completed |
| cancelled | cancelled |

Allowed transitions:
- new -> triaged
- new -> cancelled
- triaged -> in_progress
- triaged -> cancelled
- in_progress -> monitoring
- in_progress -> blocked
- in_progress -> resolved
- blocked -> in_progress
- blocked -> cancelled
- monitoring -> in_progress
- monitoring -> resolved
- resolved -> closed
- resolved -> in_progress

Project rule: entering `blocked` requires a machine-readable `blocked_reason_code` and non-empty human-readable `blocked_reason_text`. The current Incident projection clears these fields when leaving `blocked`; the authoritative transition/audit history retains the reason.

## Canonical logical references
- project: `project:incident-tracker`
- incident: `incident:incident-tracker/<incident_id>`
- workflow: `workflow:incident-tracker/<workflow_id>`
- transition: `transition:incident-tracker/<transition_id>`
- audit event: `audit-event:incident-tracker/<event_id>`
- exception: `exception:incident-tracker/<exception_id>`
- test run: `test-run:incident-tracker/<test_case_id>#<run_id>`
- evidence snapshot: `evidence:incident-tracker/<evidence_id>#r<revision>`
- review snapshot: `review:incident-tracker/<review_id>#r<revision>`

Immutable repository evidence points to full commit SHAs. Snapshot revisions use predecessor references where the Core contract requires them.

## Data classes and release/privacy reviewer
Operational/demo data: Synthetic only.

No Personal or Employer-Confidential data is authorized in MVP. Portfolio/public evidence requires privacy review before release, including system-generated identity/tenant/environment metadata.

## Mapping table

| Core record.field | Project field / source | Transform / enum mapping | Identity / reference resolution | Validation and evidence |
|---|---|---|---|---|
| Common `contract_version` | mapped contract rows | fixed `0.2.0` | literal | schema/data test |
| Common `project_id` | all mapped rows | fixed `incident-tracker` | project registry slug | data test |
| AuditEvent.event_id | AuditEvent.event_id | generated unique text | audit-event logical ref | uniqueness test |
| AuditEvent.event_type | AuditEvent.event_type | lower_snake_case project event | documented local event catalog | event test |
| AuditEvent.occurred_at | AuditEvent.occurred_at | UTC RFC3339 logical value | event timestamp | creation event = `initial_entered_at`; successful state-change event = referenced `transitioned_at`; breach event = breached due timestamp; timestamp tests |
| AuditEvent.project_version | AuditEvent.project_version | current project version | manifest version | release check |
| AuditEvent.source | AuditEvent.source | flow/app component name | source catalog | event test |
| AuditEvent.outcome | AuditEvent.outcome | success/failure/partial/informational | Core enum | enum test; rejected transition uses failure |
| AuditEvent.actor_type | AuditEvent.actor_type | human/system | Core enum | event test |
| AuditEvent.actor_id | authenticated caller mapped to safe synthetic alias or system flow ID | no trusted free-form actor input | synthetic actor ref | privacy + identity check |
| AuditEvent.transition_id | matching transition ID | exact copy for successful state-change event | transition logical ref | transition/audit consistency test |
| AuditEvent.workflow_id | Incident.workflow_id | exact copy | workflow ref | consistency test |
| AuditEvent.correlation_id | generated correlation ID | same logical operation ID | correlation text | trace test |
| AuditEvent.entity_type | event context | `incident` or `exception` | fixed/local enum | event test |
| AuditEvent.entity_id | incident_id/exception_id | exact business-safe ID | corresponding logical ref | event test |
| AuditEvent.previous_state | transition.from_state | exact copy for successful state-change event | transition | consistency test |
| AuditEvent.new_state | transition.to_state | exact copy for successful state-change event | transition | consistency test |
| AuditEvent.message | AuditEvent.message | safe human-readable summary; required for partial outcome | event row | privacy + partial-outcome test |
| AuditEvent.metadata | AuditEvent.metadata | safe project-owned key/value object; reserved uses include `recorded_at`, `old_status`, `new_status`, `approval_ref` where applicable | event row | privacy + reserved-key lifecycle tests |
| WorkflowState.workflow_id | Incident.workflow_id | exact | workflow ref | workflow test |
| WorkflowState.entity_type | fixed | `incident` | fixed | mapping test |
| WorkflowState.entity_id | Incident.incident_id | exact | incident ref | workflow test |
| WorkflowState.current_state | Incident.current_state | local state | local state table | projection test |
| WorkflowState.initial_state | Incident.initial_state | fixed initial `new` | Incident row | initialization test |
| WorkflowState.initial_entered_at | Incident.initial_entered_at | UTC | Incident row | initialization test; incident_created occurred_at must match |
| WorkflowState.state_category | Incident.state_category | local state -> Core category | mapping table above | state mapping test |
| WorkflowState.entered_state_at | Incident.entered_state_at | UTC | highest transition or initial timestamp | projection test |
| WorkflowState.owner_id | Incident.owner_id | synthetic actor/team | synthetic actor ref | privacy + workflow test |
| WorkflowState.due_at | Incident.resolve_due_at | project chooses resolution due as generic workflow due target | Incident | SLA test |
| WorkflowState.reason_code | Incident.blocked_reason_code | machine-readable code required while blocked | Incident + latest blocked transition | AC-STATUS-03 / projection test |
| WorkflowState.previous_state | Incident.previous_state | exact prior local state | Incident | projection test |
| WorkflowTransition.transition_id | IncidentTransition.transition_id | generated unique | transition ref | uniqueness test |
| WorkflowTransition.project_id | IncidentTransition.project_id | fixed `incident-tracker` | registry slug | data test |
| WorkflowTransition.entity_id | IncidentTransition.entity_id | incident_id | incident ref | workflow test |
| WorkflowTransition.workflow_id | IncidentTransition.workflow_id | exact | workflow ref | workflow test |
| WorkflowTransition.sequence | IncidentTransition.sequence | authoritative prior sequence + 1; candidate uniqueness key `(workflow_id, sequence)` | workflow scope | continuity + concurrency test |
| WorkflowTransition.from_state | IncidentTransition.from_state | derived from highest authoritative prior transition or initialized state | state table | chain/allowed transition test |
| WorkflowTransition.to_state | IncidentTransition.to_state | local state | state table | allowed transition test |
| WorkflowTransition.transitioned_at | IncidentTransition.transitioned_at | UTC | transition | timestamp/nondecreasing test; matching AuditEvent occurred_at equality |
| WorkflowTransition.trigger_type | IncidentTransition.trigger_type | human/system | Core enum | transition test |
| WorkflowTransition.trigger_id | authenticated synthetic actor alias or flow ID | safe actor/source ref | actor/source ref | transition/privacy test |
| WorkflowTransition.reason_code | IncidentTransition.reason_code | required project code for blocked entry | transition | blocked-reason test |
| WorkflowTransition.correlation_id | IncidentTransition.correlation_id | operation correlation | correlation text | trace test |
| WorkflowTransition.notes | IncidentTransition.notes | safe human-readable blocked reason / synthetic notes | transition | privacy + reason-retention test |
| ExceptionRecord.exception_id | ExceptionRecord.exception_id | generated unique | exception ref | uniqueness test |
| ExceptionRecord.occurred_at | ExceptionRecord.occurred_at | UTC | exception row | timestamp test |
| ExceptionRecord.project_id | ExceptionRecord.project_id | fixed `incident-tracker` | registry slug | data test |
| ExceptionRecord.source | ExceptionRecord.source | app/flow/checker component | source catalog | exception test |
| ExceptionRecord.exception_type | ExceptionRecord.exception_type | validation/business_rule/integration/system/security/data_quality | Core enum | enum test |
| ExceptionRecord.severity | ExceptionRecord.severity | low/medium/high/critical | Core enum | enum test |
| ExceptionRecord.message | ExceptionRecord.message | safe synthetic summary | exception row | privacy test |
| ExceptionRecord.status | ExceptionRecord.status | Core enum; MVP permits open/investigating/resolved and rejects accepted/ignored | Core enum | lifecycle + unsupported-status test |
| ExceptionRecord.correlation_id | ExceptionRecord.correlation_id | operation correlation | correlation text | trace test |
| ExceptionRecord.entity_type | ExceptionRecord.entity_type | incident when applicable | fixed | exception test |
| ExceptionRecord.entity_id | ExceptionRecord.entity_id | incident_id when applicable | incident ref | exception test |
| ExceptionRecord.error_code | ExceptionRecord.error_code | project error code | documented code catalog | exception test |
| ExceptionRecord.retryable | ExceptionRecord.retryable | boolean | exception row | exception test |
| ExceptionRecord.retry_count | ExceptionRecord.retry_count | nonnegative integer | exception row | validation test |
| ExceptionRecord.root_cause | ExceptionRecord.root_cause | safe text | exception row | resolution test |
| ExceptionRecord.resolution | ExceptionRecord.resolution | safe text; required when resolved | exception row | status conditional test |
| ExceptionRecord.resolved_at | ExceptionRecord.resolved_at | UTC conditional; absent when not resolved; not before occurred_at | exception row | status conditional test |
| ExceptionRecord.approval_ref | ExceptionRecord.approval_ref | direct Product Owner decision reference when Core requires it; MVP accepted/ignored unsupported so normally null | decision ref | contract mapping + future boundary test |
| ExceptionRecord.metadata | ExceptionRecord.metadata | safe project subtype/context only | exception row | privacy test |
| TestEvidenceRecord.test_case_id | repository test record | stable ID such as `IT-WF-001` | test-run ref | evidence lint/manual check |
| TestEvidenceRecord.run_id | repository test record | unique execution ID | test-run ref | uniqueness check |
| TestEvidenceRecord.material | repository test record | true for gate-supporting tests | governance classification | review check |
| TestEvidenceRecord.uses_dataset | repository test record | true for synthetic fixture tests | dataset ref | evidence check |
| TestEvidenceRecord.project_id | repository test record | `incident-tracker` | registry slug | evidence check |
| TestEvidenceRecord.project_version | repository test record | exact tested version | manifest/release | evidence check |
| TestEvidenceRecord.requirement_ref | repository test record | AC / rule canonical reference | manifest section | traceability check |
| TestEvidenceRecord.test_type | repository test record | Core enum | Core enum | evidence check |
| TestEvidenceRecord.executed_at | repository test record | UTC | execution | evidence check |
| TestEvidenceRecord.expected_result | repository test record | observable expected behavior | test case | semantic review |
| TestEvidenceRecord.actual_result | repository test record | observed behavior | evidence artifact | semantic review |
| TestEvidenceRecord.result | repository test record | pass/fail/blocked | Core enum | evidence check |
| TestEvidenceRecord.tester | repository test record | safe human/system ID | tester ref | privacy check |
| TestEvidenceRecord.commit_sha | repository test record | full Git SHA containing the exact source-controlled tested Power Platform solution/export; documentation-only SHA is not substituted | Git commit | gate check; blocked/lower-assurance if exact implementation source cannot be pinned |
| TestEvidenceRecord.artifact_commit_sha | repository test record | evidence snapshot SHA when repo evidence used | Git commit | evidence check |
| TestEvidenceRecord.dataset_ref | repository test record | `dataset:incident-tracker/synthetic-incidents-v1` | fixture artifact | data-handling check |
| TestEvidenceRecord.preconditions | repository test record | explicit list/text | test case | evidence check |
| TestEvidenceRecord.steps | repository test record | explicit list/text | test case | evidence check |
| TestEvidenceRecord.evidence_refs | repository test record | repo-relative immutable artifacts | evidence refs | inspectability check |
| TestEvidenceRecord.defect_ref | repository test record | required on fail | issue/defect ref | evidence check |
| TestEvidenceRecord.notes | repository test record | safe context; lower-assurance note if applicable | test record | evidence check |
| PortfolioEvidenceRecord.evidence_id | repository evidence metadata | stable ID | evidence ref | uniqueness check |
| PortfolioEvidenceRecord.revision | repository evidence metadata | integer >= 1 | evidence snapshot | revision check |
| PortfolioEvidenceRecord.project_id | repository evidence metadata | `incident-tracker` | registry slug | evidence check |
| PortfolioEvidenceRecord.project_version | repository evidence metadata | demonstrated version | manifest | evidence check |
| PortfolioEvidenceRecord.evidence_type | repository evidence metadata | Core enum | Core enum | evidence check |
| PortfolioEvidenceRecord.captured_at | repository evidence metadata | UTC | capture record | evidence check |
| PortfolioEvidenceRecord.title | repository evidence metadata | concise title | evidence record | semantic review |
| PortfolioEvidenceRecord.claim | repository evidence metadata | specific inspectable claim bounded by source/privilege assurance | requirement/test | semantic review |
| PortfolioEvidenceRecord.artifact_ref | repository evidence metadata | repo-relative/stable artifact | immutable artifact | existence check |
| PortfolioEvidenceRecord.requirement_ref | repository evidence metadata | AC/rule ref | manifest | traceability check |
| PortfolioEvidenceRecord.test_case_ref | repository evidence metadata | exact test run for test-derived evidence | test-run ref | traceability check |
| PortfolioEvidenceRecord.previous_revision_ref | repository evidence metadata | prior snapshot when revision > 1 | evidence ref | revision check |
| PortfolioEvidenceRecord.artifact_commit_sha | repository evidence metadata | evidence snapshot SHA | Git commit | evidence check |
| PortfolioEvidenceRecord.privacy_review_ref | repository evidence metadata | required for portfolio/public | privacy review ref | release check |
| PortfolioEvidenceRecord.commit_sha | repository evidence metadata | behavior/source SHA when claim depends on code | Git commit | evidence check |
| PortfolioEvidenceRecord.kpi_ref | repository evidence metadata | KPI definition when evidence_type metric | manifest KPI | metric check |
| PortfolioEvidenceRecord.audience | repository evidence metadata | internal/portfolio/public | Core enum | release check |
| PortfolioEvidenceRecord.redaction_status | repository evidence metadata | not_required/redacted/review_required | Core enum | release check |
| ReviewRecord.review_id | repository review record | stable review ID | review ref | review check |
| ReviewRecord.revision | repository review record | integer >= 1 | review snapshot | revision check |
| ReviewRecord.gate_id | repository review record | `incident-tracker-architecture`, later implementation/release gates | stable gate ID | review check |
| ReviewRecord.project_id | repository review record | `incident-tracker` | registry slug | review check |
| ReviewRecord.review_type | repository review record | architecture/implementation/security/release/retrospective | Core enum | review check |
| ReviewRecord.reviewed_version | repository review record | project/milestone version | manifest | review check |
| ReviewRecord.reviewed_ref | repository review record | exact full candidate SHA | Git commit | preflight |
| ReviewRecord.reviewer | repository review record | independent reviewer identity | safe reviewer ID | review check |
| ReviewRecord.reviewed_at | repository review record | UTC | review | review check |
| ReviewRecord.status | repository review record | open/reconciled/closed/escalated | Core enum | review check |
| ReviewRecord.reconciliation_round | repository review record | follows Review Protocol | cycle identity | review check |
| ReviewRecord.findings | repository review record | full original finding array | finding records | review check |
| ReviewRecord.product_owner_approval | repository review record | pending/approved/rejected | direct Product Owner decision | gate check |

## Local event catalog
Initial event types:
- `incident_created` — informational creation observation; `occurred_at = initial_entered_at`; no transition/state-copy fields required
- `incident_status_changed` — successful state change; `occurred_at = referenced IncidentTransition.transitioned_at`; copies exact previous/new state
- `incident_status_change_rejected` — failed validation/business-rule transition attempt; `outcome=failure`; no successful transition_id
- `incident_severity_changed` — successful controlled severity/deadline recompute while `new`
- `incident_ack_sla_breached` — informational historical breach; `occurred_at = ack_due_at`, detection time in `metadata.recorded_at`
- `incident_resolve_sla_breached` — informational historical breach; `occurred_at = resolve_due_at`, detection time in `metadata.recorded_at`
- `exception_created` — creation event; exception entity context; metadata includes new_status=`open`
- `exception_status_changed` — every exception snapshot status change; metadata includes old_status/new_status and approval_ref when Core requires it

`incident_projection_repaired` is deferred from MVP together with automatic/assisted projection repair.

## Evidence/privacy mapping notes
Portfolio/public evidence review explicitly checks and redacts where needed:
- Dataverse createdby/modifiedby/owner system identity fields;
- flow owner and connection identity;
- tenant/environment IDs and URLs;
- Power BI workspace names/URLs;
- run-history URLs/browser chrome;
- connection-reference details and secret-shaped values.

## Known pilot uncertainties
- Dataverse/Power Automate multi-row write behavior is not assumed atomic.
- `(workflow_id, sequence)` uniqueness and concurrent transition behavior must be demonstrated rather than claimed.
- Least-privilege append-only enforcement depends on the available environment; if not verified, claims are limited to drift-detected append-only-by-convention.
- Solution export/source-control mechanics depend on the available Power Platform environment. Exact-source test evidence is not claimed unless the tested implementation is pinned to a source/export revision.
- The mapping may reveal Core fields that are awkward in Dataverse; record those as pilot feedback rather than changing Core semantics silently.

## Gate rule
This mapping is documentation until the Incident Tracker implementation executes tests against it. No Factory Core implementation helper is promoted from this pilot until the pattern is proven reusable in at least one additional project or the Product Owner explicitly approves an earlier standardization decision.
