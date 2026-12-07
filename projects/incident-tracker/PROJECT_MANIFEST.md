# Project Manifest — Incident Tracker

- Owner: Product Owner
- Status: Post-Pass-2 cleanup candidate
- Version: 0.1.2
- Last updated: 2026-10-03
- Scope level: MVP walking skeleton
- Data classification: Synthetic only
- Project ID: `incident-tracker`
- Review class for this architecture gate: Material

## Problem
Operations teams need a reliable way to capture incidents, move them through a controlled lifecycle, track SLA commitments, expose exceptions, and reconstruct what happened. The portfolio also needs a first real pilot that proves Factory Core contracts can be mapped into an end-to-end Power Platform system rather than remaining paper standards.

## Business / Professional Value
This project should demonstrate practical Business Systems Analyst / Power Platform capability across requirements, process design, Dataverse data modeling, Power Apps UX, Power Automate orchestration, Power BI analytics, failure handling, testing, evidence capture, and governance.

The MVP is successful when one synthetic incident can travel end-to-end from intake to closure with:
- controlled state transitions,
- SLA calculation and breach detection,
- reconstructable transition/audit evidence,
- visible exception handling,
- Power BI metrics,
- test evidence tied to an exact implementation revision or explicitly lower-assurance evidence when source export is unavailable,
- portfolio evidence that is safe to share.

## Users
- **Operator / analyst:** creates, triages, owns, updates, and resolves incidents.
- **Operations lead:** monitors open work, SLA performance, severity mix, aging, and exceptions.
- **Portfolio / quality reviewer:** inspects architecture, tests, evidence, and Factory Core mappings.

## Non-goals
The MVP will not:
- use production, customer, employer-confidential, or real incident data;
- integrate with ServiceNow, Jira, PagerDuty, Teams, Slack, email, or external ticketing systems;
- use AI/agents for triage, summarization, decision-making, or autonomous actions;
- implement enterprise-scale RBAC, multi-tenancy, mobile offline, Power Pages, or public access;
- implement business-hours calendars, holiday calendars, or pauseable SLA clocks;
- attempt atomic multi-row transactions beyond what the selected Power Platform components natively guarantee;
- support exception `accepted` or `ignored` states in MVP;
- perform automatic or assisted projection repair;
- claim production readiness.

## Assumptions
- A Power Platform environment with Dataverse is available for development.
- Power Apps, Power Automate, and Power BI can connect to the same synthetic Dataverse environment.
- All timestamps are stored and evaluated in UTC; local display conversion is a presentation concern.
- Synthetic business actor/team identifiers are used for portfolio-safe evidence.
- Factory Core v0.2.0 is the contract baseline for the pilot.
- Where environment capabilities permit, operational users will not receive update/delete privileges on append-only transition/audit tables, direct-write privileges on workflow-controlled Incident fields, or direct-write privileges on exception lifecycle-controlled fields; the dependency spike must verify each protected surface before an enforcement claim is made.

## Inputs
- Manual incident intake from the Power Apps canvas app.
- Manual transition request: target state, actor context, optional/required reason code and text.
- Manual owner/category/summary updates for non-workflow fields.
- Controlled severity-change request while state is `new`.
- Exception-status request for the supported MVP lifecycle.
- Scheduled SLA-monitor execution.
- Scheduled/manual consistency validation.
- Synthetic SLA policy rows.

## Outputs
- Current Incident projection in Dataverse.
- IncidentTransition records intended to be append-only and protected from operator update/delete where the verified environment allows.
- AuditEvent records intended to be append-only and protected from operator update/delete where the verified environment allows.
- ExceptionRecord snapshots plus audit history for exception status changes.
- SLA due dates, persistent breach flags, acknowledgement/latest-resolution/first-resolution timestamps.
- Power BI operations dashboard.
- TestEvidenceRecord and PortfolioEvidenceRecord artifacts in the repository/evidence structure.

## Core Workflow
1. Operator creates an incident in Power Apps.
2. Dataverse stores the incident; the intake flow initializes workflow fields and SLA deadlines from severity and sets `initialized_at` only after initialization succeeds.
3. An `incident_created` AuditEvent is written at the initial state timestamp.
4. Operator requests workflow transitions through the app; direct editing of workflow state is not part of the intended UI path.
5. The transition flow refuses uninitialized or inconsistent incidents, derives `from_state` and the next sequence from authoritative transition history, requires exactly one matching AuditEvent for the latest successful transition when one exists, validates the request, creates the authoritative IncidentTransition, updates the Incident projection, and writes the matching AuditEvent.
6. Every rejected transition writes safe failure evidence: a `validation` or `business_rule` ExceptionRecord plus `incident_status_change_rejected` AuditEvent with `outcome=failure`; no successful WorkflowTransition is created.
7. System/flow failures route to ExceptionRecord through bounded error handling. Partial-write inconsistencies remain visible and fail closed for subsequent transitions. The affected incident remains blocked and unrepaired inside the MVP rather than being silently or manually normalized as part of clean evidence.
8. SLA breach conditions are evaluated both when relevant transitions occur and by the scheduled monitor; first-time breach events are written once.
9. A consistency validator compares the Incident projection, workflow-controlled derived fields, and authoritative transition/audit history and records a data-quality exception on disagreement. Automatic/assisted repair is deferred.
10. Exception status changes use the controlled MVP path `open -> investigating -> resolved`, with an `exception_status_changed` AuditEvent for each change. `accepted` and `ignored` are rejected in MVP.
11. Operator resolves and closes the incident.
12. Power BI reports operational KPIs from Dataverse, excluding explicitly segregated test-only inconsistent fixtures.
13. Tests and portfolio evidence are captured against the exact implementation revision when export/source capture is available; otherwise the gate records lower assurance and does not pretend a documentation commit is the tested implementation source.

## Data Model
### Incident
Current mutable business/workflow projection.

Key fields:
- `incident_id` — stable synthetic ID, preferably Dataverse autonumber/verified unique alternate key
- `title`
- `description`
- `severity` — `p1`, `p2`, `p3`, `p4`
- `category`
- `owner_id`
- `workflow_id`
- `initialized_at`
- `initial_state`
- `initial_entered_at`
- `current_state`
- `previous_state`
- `state_category`
- `entered_state_at`
- `transition_sequence`
- `ack_due_at`
- `resolve_due_at`
- `acknowledged_at`
- `first_resolved_at`
- `resolved_at`
- `ack_breached`
- `resolve_breached`
- `blocked_reason_code`
- `blocked_reason_text`
- `fixture_group` — nullable synthetic-test grouping
- `exclude_from_kpi` — false for normal fixtures; true only for deliberately corrupt/diagnostic fixtures
- `created_at`
- `updated_at`

### IncidentTransition
Authoritative successful state-change history. MVP design requires contiguous history and an environment-verified uniqueness mechanism for `(workflow_id, sequence)` before claiming concurrency protection.

Key fields mirror Factory Core WorkflowTransition: `transition_id`, `project_id`, `entity_id`, `workflow_id`, `sequence`, `from_state`, `to_state`, `transitioned_at`, `trigger_type`, `trigger_id`, `reason_code`, `correlation_id`, `notes`, `contract_version`.

### AuditEvent
Material event history following the Factory Core AuditEvent contract, including `message` and `metadata` where applicable.

### ExceptionRecord
Current exception snapshot following the Factory Core ExceptionRecord contract. Exception creation/status changes have matching AuditEvents. `approval_ref` is mapped for contract completeness, but MVP rejects `accepted` and `ignored`, so that conditional path is not exercised in the MVP lifecycle.

### SlaPolicy
Synthetic configuration table keyed by severity:
- `severity`
- `ack_minutes`
- `resolve_minutes`
- `enabled`
- `policy_version`

### Repository evidence records
TestEvidenceRecord, PortfolioEvidenceRecord, ReviewRecord, architecture docs, screenshots, diagrams, exported test results and review evidence remain source-controlled artifacts rather than operational Dataverse tables for MVP.

## Business Rules
### Severity and SLA
MVP uses elapsed UTC minutes from incident creation; no business-hours calendar.

| Severity | Acknowledge target | Resolve target |
|---|---:|---:|
| P1 | 15 min | 240 min |
| P2 | 30 min | 480 min |
| P3 | 240 min | 1,440 min |
| P4 | 480 min | 4,320 min |

- Severity is set at intake and may be changed only through the controlled severity-update path while `current_state = new`.
- A valid severity change while `new` recomputes `ack_due_at` and `resolve_due_at` from the original `created_at` using the newly selected enabled policy. The change and recomputed deadlines are audited.
- `ack_due_at = created_at + ack_minutes`.
- `resolve_due_at = created_at + resolve_minutes`.
- `acknowledged_at` is the timestamp of the successful `new -> triaged` transition.
- `first_resolved_at` is set on the first successful transition into `resolved` and never cleared.
- `resolved_at` is the timestamp of the latest successful transition into `resolved`; reopening clears only the current `resolved_at` projection.
- Acknowledgement breach is historical and true when either (a) acknowledgement occurs after `ack_due_at`, or (b) the deadline passes while acknowledgement is still absent. The transition path and monitor both evaluate the condition. Once true, it remains true.
- Resolution breach is historical and true when either (a) `first_resolved_at` occurs after `resolve_due_at`, or (b) the deadline passes while `first_resolved_at` is absent. Once true, it remains true.
- Breach AuditEvent `occurred_at` is the breached due timestamp; detection/write time is stored as `metadata.recorded_at`.
- Breach flag updates are conditional on the prior value being false so retries/overlapping monitor runs do not intentionally emit duplicate first-breach events.

### SLA KPI eligibility
- **Ack SLA denominator:** incidents that are acknowledged or that remain non-cancelled through `ack_due_at`. Incidents cancelled before `ack_due_at` without acknowledgement are excluded.
- **Resolve SLA denominator:** incidents with a first resolution or that remain non-cancelled through `resolve_due_at`. Incidents cancelled before `resolve_due_at` without a resolution are excluded.
- Compliance is derived from timestamps/due times; breach flags are operational historical indicators, not a second KPI truth source.
- Rows marked `exclude_from_kpi = true` are never included in KPI fixtures/measures.

### Workflow states
| Local state | Core category | Notes |
|---|---|---|
| `new` | `not_started` | intake created; awaiting triage |
| `triaged` | `active` | acknowledged, categorized, ready for work |
| `in_progress` | `active` | actively being worked |
| `blocked` | `blocked` | cannot progress; reason code + text required |
| `monitoring` | `active` | remediation applied; observing |
| `resolved` | `completed` | resolution achieved; may be reopened |
| `closed` | `completed` | terminal administrative close |
| `cancelled` | `cancelled` | terminal without successful completion |

Allowed transitions:
- `new -> triaged`
- `new -> cancelled`
- `triaged -> in_progress`
- `triaged -> cancelled`
- `in_progress -> monitoring`
- `in_progress -> blocked`
- `in_progress -> resolved`
- `blocked -> in_progress`
- `blocked -> cancelled`
- `monitoring -> in_progress`
- `monitoring -> resolved`
- `resolved -> closed`
- `resolved -> in_progress` (reopen)

Additional workflow rules:
- entering `blocked` requires non-empty machine-readable `reason_code` and human-readable reason text; the current projection fields are cleared when leaving `blocked`, while the authoritative transition/audit history retains the reason.
- `closed` and `cancelled` are terminal in MVP.
- Self-transitions are not allowed.
- Transition requests require `initialized_at` to be present, projection/history consistency to be true, and exactly one matching AuditEvent for the latest successful transition when one exists.
- `from_state` and next sequence are derived from the highest authoritative IncidentTransition, or from the initialized `new` state when no transition exists.
- Transition sequence must increase contiguously by 1 per workflow.
- Candidate Dataverse alternate keys for `incident_id` and `(workflow_id, sequence)` must be verified in the dependency spike before claiming uniqueness enforcement.
- A successful transition requires exactly one matching AuditEvent with matching transition/workflow/state/correlation fields and `AuditEvent.occurred_at = IncidentTransition.transitioned_at`.
- Every rejected transition writes failure evidence and no successful IncidentTransition.

## Acceptance Criteria
- **AC-INTAKE-01:** A valid synthetic incident can be created and receives a stable unique incident/workflow ID, initialized state `new`, UTC timestamps, and SLA deadlines.
- **AC-AUDIT-01:** Incident creation emits an `incident_created` AuditEvent consistent with Factory Core, with `occurred_at = initial_entered_at`.
- **AC-STATUS-01:** Only documented transitions succeed through the intended transition path; the full matrix is tested.
- **AC-STATUS-02:** A successful transition creates one IncidentTransition and one matching AuditEvent with timestamp parity and updates the Incident projection.
- **AC-STATUS-03:** Transition into `blocked` is rejected until a reason code and human-readable reason are supplied.
- **AC-STATUS-04:** Closed/cancelled incidents cannot transition further in MVP.
- **AC-STATUS-05:** A stale or inconsistent projection, uninitialized incident, missing/duplicate latest-transition AuditEvent, or duplicate `(workflow_id, sequence)` attempt fails closed and creates visible evidence rather than forking history.
- **AC-SLA-01:** SLA deadlines are calculated from the configured severity policy and recomputed correctly for a permitted severity edit while `new`.
- **AC-SLA-02:** Acknowledgement and resolution breach flags are raised exactly once when the applicable deadline is missed, including late transitions between monitor polls, and remain historically true.
- **AC-ERROR-01:** Rejected business-rule/validation attempts and system/flow/consistency failures produce safe visible evidence rather than disappearing silently.
- **AC-EXC-01:** MVP exception lifecycle changes `open -> investigating -> resolved` are controlled and each emits `exception_status_changed`; unsupported `accepted/ignored` requests are rejected.
- **AC-CONSISTENCY-01:** Projection/transition/audit disagreement, workflow-controlled SLA/blocked-field drift, AuditEvent/transition timestamp inequality, and broken Core projection invariants are detected and surfaced as data-quality exceptions.
- **AC-BI-01:** Power BI shows open incidents, incidents by severity/status, SLA compliance, MTTA, MTTR, aging, and open exceptions from synthetic data with diagnostic fixtures excluded.
- **AC-EVIDENCE-01:** Material workflow tests produce inspectable TestEvidenceRecord artifacts tied to the exact source-controlled Power Platform implementation revision. If exact source export is unavailable, the implementation gate is blocked or the evidence is explicitly lower assurance and may not claim exact-source traceability.
- **AC-EVIDENCE-02:** Portfolio screenshots/diagrams are synthetic, privacy-reviewed, and linked to specific claims.

## KPIs
| Metric | Definition | Formula | Source | MVP target |
|---|---|---|---|---|
| Open incidents | Incidents not closed/cancelled and not excluded from KPI | count by current state | Incident | visible and filterable |
| Ack SLA compliance | eligible incidents acknowledged on/before ack deadline | compliant acknowledged / eligible ack incidents | Incident + transitions | calculation verified by tests |
| Resolve SLA compliance | eligible incidents first resolved on/before resolve deadline | compliant first resolved / eligible resolve incidents | Incident + transitions | calculation verified by tests |
| MTTA | mean minutes creation -> acknowledgement | avg(acknowledged_at - created_at) | Incident | calculation verified |
| MTTR | mean minutes creation -> first successful resolution | avg(first_resolved_at - created_at) | Incident + transitions | calculation verified |
| Open exceptions | unresolved operational exceptions | count where status open/investigating | ExceptionRecord | visible and drillable |
| Projection consistency | checked incidents whose projection/history satisfy validator invariants | consistent incidents / checked incidents | Incident + transitions + audit | 100% for non-diagnostic fixture set |

## Risks
- **Partial writes:** Power Automate + Dataverse multi-row operations are not assumed to be atomic; compensate with fail-closed transition preconditions, visible exceptions, and consistency validation.
- **Race conditions:** concurrent transitions could calculate the same next sequence; MVP must verify an alternate-key/uniqueness mechanism or keep the limitation explicit and tested.
- **License/environment:** Dataverse/Power BI capability may depend on the available developer environment.
- **Append-only/workflow-control enforcement:** if the environment cannot implement a verified least-privilege Dataverse role/flow identity across append-only tables, workflow-controlled Incident fields, and exception lifecycle fields, portfolio claims must narrow the affected surface to `drift-detected / by convention`, not platform-enforced.
- **Source evidence:** material test claims require a source/export strategy that pins the tested solution; otherwise release evidence is lower assurance or blocked.
- **Evidence leakage:** screenshots/logs/run-history can expose `createdby`, `modifiedby`, connection identity, tenant/environment URLs, workspace names, account names or run URLs even when business data is synthetic; these require redaction/privacy review.
- **Overbuilding:** integrations, AI, complex notifications, automatic repair, and enterprise administration are deferred.

## Failure Handling / Rollback
- Each flow uses bounded Try/Catch-style scopes and records safe ExceptionRecords on failure.
- Every rejected transition produces a failure AuditEvent and validation/business-rule ExceptionRecord; no failed attempt is recorded as a successful IncidentTransition.
- If a transition is written but a later projection or audit step fails, the inconsistency is surfaced and subsequent transitions fail closed. The affected incident remains blocked and unrepaired inside the MVP; automatic/assisted repair is deferred.
- Any out-of-band/manual remediation is outside the clean MVP evidence claim unless the related ExceptionRecord resolution records what changed and the resulting evidence is explicitly labeled lower assurance. Manual remediation does not retroactively turn the earlier inconsistent run into clean/reconstructable evidence.
- Test reruns create new TestEvidenceRecord runs; prior failures remain inspectable.
- Architecture and implementation are source-controlled; rollback uses reviewed repository revisions and controlled Power Platform solution versions/exports when available.

## Dependencies / Pre-implementation spike
Before substantial build work, verify:
1. Dataverse environment access.
2. Ability to create a Canvas App using Dataverse.
3. Ability to create Power Automate cloud flows against Dataverse.
4. Ability to read the synthetic Dataverse tables from Power BI.
5. A source/export path capable of pinning the tested Power Platform solution to a repository revision. Preferred: solution export/unpack committed at the tested SHA. If export/unpack is unavailable, record solution version + immutable exported-artifact hash if any and treat material test evidence as lower assurance; do not claim exact-source traceability.
6. Candidate Dataverse uniqueness controls: `incident_id`/autonumber or alternate key, and `(workflow_id, sequence)` alternate key/uniqueness behavior on create.
7. Feasible least-privilege role/connection pattern preventing normal app users from updating/deleting IncidentTransition and AuditEvent, directly writing workflow-controlled Incident fields, or directly mutating exception lifecycle-controlled fields, while allowing the flow/service connection only the minimum required privileges.
8. Power Platform pre-commit/privacy hygiene from `DATA_HANDLING.md`, including connection references, tenant/environment identifiers, URLs/IDs and identity-bearing metadata.

A failed dependency spike changes implementation planning; it does not silently substitute a different platform architecture or support a stronger portfolio claim than the evidence warrants.

## Factory Core
MVP consumes Factory Core v0.2.0:
- AuditEvent
- WorkflowState / WorkflowTransition
- ExceptionRecord
- TestEvidenceRecord
- PortfolioEvidenceRecord
- ReviewRecord
- Common conventions and Definition of Done

Candidate reusable patterns to harvest only after pilot proof:
- transition-validation flow pattern,
- SLA policy/deadline pattern,
- audit-event helper,
- exception logging/status helper,
- projection consistency checker,
- Power BI operations KPI model.

No implementation helper is promoted into Factory Core merely because it exists once.

## MVP
One synthetic, portfolio-safe end-to-end walking skeleton using Power Apps + Dataverse + Power Automate + Power BI with controlled workflow, SLA tracking, exceptions, consistency validation, tests, and evidence.

## Portfolio+
- projection-repair workflow with explicit authorization and test coverage;
- role-specific views and richer UX;
- notification channels;
- editable SLA policy administration;
- richer root-cause/category analytics;
- deployment pipelines / solution packaging evidence;
- automated regression fixtures;
- polished demo narrative and architecture visuals.

## Future
- external ticketing integrations;
- business-hours SLA calendar;
- AI-assisted summarization or triage with evaluation harness;
- Power Pages external intake;
- advanced RBAC / environment strategy;
- reusable Factory Core implementation components proven across multiple projects.

## Test Strategy
Use only synthetic fixtures. Cover:
- valid intake plus creation AuditEvent timestamp parity;
- required-field validation;
- full matrix of allowed and rejected transitions;
- stale-projection, missing-latest-audit, and uninitialized fail-closed behavior;
- blocked-without-reason rejection and blocked reason retention/clearing projection behavior;
- terminal-state rejection;
- severity-edit deadline recomputation while `new`;
- SLA boundary cases immediately before/after deadline and late transition between poll intervals;
- reopen behavior including immutable `first_resolved_at`;
- transition/audit/projection consistency, successful state-change timestamp parity, and both projection-failure and audit-failure partial-write variants;
- workflow-controlled SLA/blocked-field drift detection;
- exception lifecycle `open -> investigating -> resolved` and unsupported accepted/ignored rejection;
- attempted direct modification of append-only tables, workflow-controlled Incident fields, and exception lifecycle-controlled fields under the configured privilege model;
- Power BI KPI calculation against a known segregated fixture set;
- concurrency/duplicate sequence behavior;
- regression after any workflow/SLA change.

Material workflow/UAT tests must include exact implementation source revision, steps, expected/actual result, inspectable evidence, and synthetic dataset reference. Documentation-only commit SHAs must not be presented as tested Power Platform source revisions.

## Evidence Plan
Capture during the build:
- architecture diagram;
- Dataverse table/relationship screenshots;
- verified uniqueness and privilege-control evidence across every surface for which platform enforcement is claimed;
- Power Apps intake/detail/transition screens;
- successful and rejected transition examples;
- SLA breach example;
- ExceptionRecord lifecycle example;
- Power Automate run history for representative success/failure paths;
- consistency defect detection example;
- Power BI command-center screenshot;
- serialized test evidence and fixture references;
- exact solution export/unpack revision or lower-assurance source-hash/version evidence.

Before any portfolio/public screenshot, log, run-history export or dashboard image is released, review/redact at minimum:
- Dataverse `createdby` / `modifiedby` / owner system fields;
- account/email/display names not intentionally synthetic;
- flow owner and connection identity;
- tenant/environment IDs and URLs;
- Power BI workspace names/URLs;
- run-history URLs, browser chrome and connection-reference details;
- any secret/token/credential-like value.

Use a dedicated demo account/environment when practical. All public evidence remains subject to `DATA_HANDLING.md` privacy review.

## Definition of Done
Reference `governance/DEFINITION_OF_DONE.md` and `factory-core/DEFINITION_OF_DONE.md`.

Project-specific completion additionally requires:
- all MVP acceptance criteria demonstrated;
- no unresolved Critical finding;
- no unresolved High finding unless validly accepted by the Product Owner under governance;
- architecture and implementation review evidence tied to exact revisions;
- tested Factory Core mapping for all used contract fields;
- synthetic dataset and material test records committed;
- portfolio evidence captured during implementation, not reconstructed afterward;
- no public portfolio claim stronger than the implemented privilege/source-traceability evidence;
- Product Owner approval for the exact MVP release candidate.
