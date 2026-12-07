# Incident Tracker — Architecture Candidate

- Project: `incident-tracker`
- Version: 0.1.2
- Status: Post-Pass-2 cleanup candidate
- Last updated: 2026-10-03
- Data class: Synthetic
- Architecture review class: Material

## 1. Architecture objective
Build the smallest complete Power Platform system that proves a controlled incident lifecycle, SLA management, auditability, exception handling, analytics, testing, and portfolio evidence while exercising Factory Core v0.2.0 contracts.

The architecture deliberately favors explicit, inspectable process behavior over enterprise breadth.

## 2. Component view

```text
Power Apps Canvas App
        |
        | create / transition request / controlled exception+severity actions
        v
Dataverse
  - Incident
  - IncidentTransition
  - AuditEvent
  - ExceptionRecord
  - SlaPolicy
        ^
        |
Power Automate
  - IT-FLOW-01 Intake Initialize
  - IT-FLOW-02 Transition Incident
  - IT-FLOW-03 SLA Monitor
  - IT-FLOW-04 Log Exception
  - IT-FLOW-05 Consistency Validate
  - IT-FLOW-06 Update Exception Status
  - IT-FLOW-07 Update Severity While New
        |
        v
Power BI
  - Operations Command Center

GitHub
  - architecture / manifest / Factory Core mapping
  - synthetic fixture definitions
  - test evidence
  - portfolio evidence metadata
  - solution export/unpack or source-assurance metadata
  - independent review records
```

## 3. Why Canvas App for MVP
Canvas App is selected instead of a model-driven-only interface because the MVP needs a controlled transition path and portfolio-visible UX without allowing routine direct editing of workflow state. State changes are requested through explicit app controls that call the transition flow.

This does not imply Canvas is globally preferred. A later pilot retrospective may conclude that a model-driven app is cheaper for other systems.

## 4. Dataverse logical model

### 4.1 Incident
Purpose: mutable current projection and core business record.

Primary key: Dataverse GUID plus business-safe `incident_id` unique alternate identifier or verified autonumber strategy.

Important columns:
- `incident_id` text, unique business ID
- `title` text, required
- `description` multiline text
- `severity` choice: p1/p2/p3/p4
- `category` choice/text
- `owner_id` text/synthetic actor reference
- `workflow_id` text, unique per incident lifecycle
- `initialized_at` datetime UTC nullable until intake initialization is complete
- `initial_state` text
- `initial_entered_at` datetime UTC
- `current_state` choice/text
- `previous_state` choice/text nullable
- `state_category` choice: not_started/active/blocked/completed/cancelled
- `entered_state_at` datetime UTC
- `transition_sequence` whole number >= 0
- `ack_due_at` datetime UTC
- `resolve_due_at` datetime UTC
- `acknowledged_at` datetime UTC nullable
- `first_resolved_at` datetime UTC nullable; set once
- `resolved_at` datetime UTC nullable; current/latest resolution projection
- `ack_breached` yes/no
- `resolve_breached` yes/no
- `blocked_reason_code` text nullable
- `blocked_reason_text` text nullable
- `fixture_group` text nullable
- `exclude_from_kpi` yes/no default false
- `created_at`, `updated_at`
- `contract_version` text pinned to `0.2.0` for Core-mapped fields

### 4.2 IncidentTransition
Purpose: authoritative successful state-change history.

Key columns:
- `transition_id`
- `contract_version`
- `project_id = incident-tracker`
- `entity_id = incident_id`
- `workflow_id`
- `sequence`
- `from_state`
- `to_state`
- `transitioned_at`
- `trigger_type`
- `trigger_id`
- `reason_code`
- `correlation_id`
- `notes`

Relationship: many IncidentTransition rows -> one Incident.

Candidate uniqueness mechanism: Dataverse alternate key on `(workflow_id, sequence)`. The dependency spike must verify create-time behavior before the project claims duplicate-sequence protection.

### 4.3 AuditEvent
Purpose: material event history mapped to Factory Core AuditEvent, including `message` and `metadata`.

Relationship: optional many AuditEvent rows -> one Incident; event rows may also refer to ExceptionRecord entity IDs.

### 4.4 ExceptionRecord
Purpose: current operational exception snapshot.

Key columns follow Factory Core required fields plus optional correlation/entity/error/retry/resolution fields and `approval_ref`. MVP supports `open`, `investigating`, and `resolved`; `accepted`/`ignored` are rejected until a Product Owner approval mechanism is deliberately implemented.

### 4.5 SlaPolicy
Purpose: synthetic configuration.

Primary key: `severity`.

Columns:
- `severity`
- `ack_minutes`
- `resolve_minutes`
- `enabled`
- `policy_version`

Initial fixture values are P1 15/240, P2 30/480, P3 240/1440, P4 480/4320.

## 5. Workflow-state design
`IncidentTransition` is authoritative for successful state changes. `Incident` is the mutable projection.

States and categories:
- new -> not_started
- triaged -> active
- in_progress -> active
- blocked -> blocked
- monitoring -> active
- resolved -> completed
- closed -> completed
- cancelled -> cancelled

Allowed transitions are defined in `PROJECT_MANIFEST.md` and duplicated into a machine-readable validation structure in the app/flow implementation. The implementation copy must be matrix-tested against the documented transition table.

### State-change invariant
For a successful transition request:
1. reload Incident and refuse the request if `initialized_at` is absent;
2. retrieve the highest authoritative IncidentTransition for the workflow;
3. derive authoritative `from_state` and next `sequence` from that highest transition, or from initialized state `new` / sequence 1 when no transition exists;
4. compare Incident projection (`current_state`, `transition_sequence`, `previous_state`, `entered_state_at`, `state_category`) with the authoritative history; also require exactly one matching AuditEvent for the latest successful transition when a transition exists; fail closed with data-quality evidence on any mismatch or missing/duplicate latest-transition audit;
5. verify the requested transition exists in the allow-list and is not a self/terminal violation;
6. validate state-specific requirements (`blocked` needs `reason_code` and human-readable reason text);
7. create IncidentTransition using the derived authoritative sequence; uniqueness enforcement is verified in the dependency spike;
8. update Incident projection, including clearing current blocked reason projection when leaving blocked and preserving transition/audit history;
9. update SLA timestamps/flags when applicable;
10. create exactly one matching AuditEvent with the same transition/workflow/state/correlation identity and `occurred_at = IncidentTransition.transitioned_at`;
11. if a post-transition projection or audit write fails, record an ExceptionRecord. A later transition fails closed because either the projection no longer matches authoritative history or the latest successful transition lacks exactly one matching AuditEvent.

Rejected validation/business-rule attempts do not create a successful IncidentTransition. Each rejection writes a safe validation/business_rule ExceptionRecord and `incident_status_change_rejected` AuditEvent with `outcome=failure`.

The MVP does not claim multi-row transactional atomicity.

### MVP inconsistency/remediation boundary
Automatic or assisted projection repair is not part of the MVP. If a partial write leaves an Incident inconsistent, that Incident remains blocked from further transitions and unrepaired within the MVP while the ExceptionRecord and audit evidence remain inspectable. Any out-of-band/manual remediation is outside the MVP evidence claim unless the remediation is explicitly documented in the related ExceptionRecord resolution and separately represented as lower-assurance evidence; such a manual action does not retroactively make prior end-to-end evidence clean or reconstructable.

## 6. Automation design

### IT-FLOW-01 — Intake Initialize
Trigger: Dataverse Incident row created.

Responsibilities:
- generate/validate business-safe incident/workflow identifiers; prefer verified Dataverse autonumber/alternate-key uniqueness rather than flow-only counters;
- read enabled SlaPolicy row for severity;
- initialize workflow state to `new`;
- set `initial_state`, `initial_entered_at`, `entered_state_at`;
- calculate SLA due timestamps;
- set breach flags false;
- initialize transition sequence to 0;
- emit `incident_created` AuditEvent with `occurred_at = initial_entered_at`;
- set `initialized_at` only after initialization and creation-audit requirements succeed.

Failure behavior:
- write ExceptionRecord through IT-FLOW-04 where possible;
- leave `initialized_at` empty;
- do not invent a successful transition;
- surface incomplete initialization in the app/view for repair planning.

### IT-FLOW-02 — Transition Incident
Trigger: Power Apps request with incident ID, target state, reason fields, authenticated caller context.

Responsibilities:
- do not trust app-supplied current state, sequence, or free-form actor identity;
- derive authoritative current state/sequence from IncidentTransition history as defined in §5;
- fail closed when Incident projection disagrees with history, initialization is incomplete, or the latest successful transition lacks exactly one matching AuditEvent;
- validate transition matrix;
- reject terminal-state/self-transition violations;
- require reason code + text for blocked state;
- create IncidentTransition using the authoritative next sequence;
- update Incident projection;
- set `acknowledged_at` on successful new -> triaged if empty;
- set `first_resolved_at` on first successful transition into resolved and never clear it;
- set/clear current `resolved_at` projection on resolve/reopen while retaining history;
- evaluate ack/resolve breach at transition time using actual timestamp vs due timestamp;
- emit matching AuditEvent with `occurred_at = transitioned_at`;
- return explicit success/failure to Power Apps.

Concurrency boundary:
The dependency spike evaluates an alternate key on `(workflow_id, sequence)` and any practical Dataverse concurrency controls. The implementation must characterize actual behavior with IT-WF-007. If duplicate successful sequence rows remain possible, the limitation stays visible and no production-readiness claim is allowed.

### IT-FLOW-03 — SLA Monitor
Trigger: Recurrence, target every 5 minutes for demo.

Responsibilities:
- query KPI-eligible/non-terminal incidents with pending historical SLA outcome;
- set `ack_breached` only when currently false and the ack condition is historically breached;
- set `resolve_breached` only when currently false and the first-resolution condition is historically breached;
- emit first-breach AuditEvent only when a flag changes false -> true;
- set breach event `occurred_at` to the applicable due timestamp and `metadata.recorded_at` to detection/write time;
- never clear a historical breach merely because the incident is later acknowledged/resolved.

Transition-time evaluation covers late acknowledgement/resolution that occurs between monitor polls.

### IT-FLOW-04 — Log Exception
Type: reusable child flow/pattern where environment permits; otherwise duplicated bounded scope with identical logical shape.

Responsibilities:
- create safe ExceptionRecord;
- prohibit secrets/production payloads from error text/metadata;
- attach correlation and entity references;
- emit `exception_created` AuditEvent when successful.

### IT-FLOW-05 — Consistency Validate
Trigger: scheduled and manually runnable.

Responsibilities:
- for each checked incident, find ordered authoritative transitions;
- verify sequence starts/continues without gaps or duplicates;
- verify each `from_state` matches the prior `to_state` and transition timestamps are nondecreasing;
- verify Incident projection equals the authoritative latest transition for `current_state`, `previous_state`, `transition_sequence`, `entered_state_at`, and `state_category`;
- verify `initial_state` / `initial_entered_at` remain consistent with initialized history;
- verify the `incident_created` AuditEvent exists exactly once and has `occurred_at = initial_entered_at`;
- verify each successful transition has exactly one matching AuditEvent with matching transition/workflow/states/correlation fields and `AuditEvent.occurred_at = IncidentTransition.transitioned_at`;
- detect orphan/mismatched transition-related AuditEvents where practical;
- verify workflow-controlled Incident data against authoritative/configured history where derivable: `ack_due_at` and `resolve_due_at` against the applicable SlaPolicy/original `created_at`; `acknowledged_at` against the first successful `new -> triaged`; `first_resolved_at` against the first successful transition into `resolved`; current `resolved_at` against current/latest resolution state; blocked reason fields against current blocked state/latest blocked transition; historical breach flags against the due-time/acknowledgement/first-resolution rules;
- create a `data_quality` ExceptionRecord on disagreement.

Automatic or assisted projection repair is deferred to Portfolio+ / Upgrade Registry. MVP detects and surfaces; it does not silently rewrite history or projection. An inconsistent incident remains fail-closed and unrepaired inside the MVP.

### IT-FLOW-06 — Update Exception Status
Trigger: controlled Power Apps action.

MVP allowed lifecycle:
- `open -> investigating`
- `investigating -> resolved`
- `resolved -> investigating` only when deliberately reopening with a reason

Responsibilities:
- reject `accepted` or `ignored` in MVP;
- require resolution/root-cause fields when resolving as required by Core;
- update the current ExceptionRecord snapshot;
- emit `exception_status_changed` AuditEvent for every successful status change with `metadata.old_status`, `metadata.new_status`, applicable `approval_ref`, and `metadata.recorded_at`;
- keep continuous audit history.

### IT-FLOW-07 — Update Severity While New
Trigger: controlled Power Apps action while current state is `new`.

Responsibilities:
- reject severity changes after leaving `new`;
- read the new enabled SlaPolicy;
- recompute `ack_due_at` and `resolve_due_at` from original `created_at`;
- audit old/new severity and deadlines;
- do not clear a breach that has already become historically true.

## 7. Power Apps design

### Screen 1 — Incident Queue
- searchable/filterable list by severity, state, owner, breach status;
- quick KPIs for open incidents and SLA breaches;
- create button;
- selecting row opens details.

### Screen 2 — Incident Intake
- title, description, severity, category, owner;
- required-field validation;
- no workflow-state choice on intake;
- creates Incident and waits for/validates initialization result before presenting transition actions.

### Screen 3 — Incident Detail
- current status/severity/SLA timestamps/breach indicators;
- timeline of IncidentTransition / key AuditEvent rows;
- non-state editable fields allowed by MVP rules;
- severity change uses IT-FLOW-07 and is shown only while `new`;
- transition controls show only valid next states from current state;
- blocked transition prompts for mandatory reason code + text;
- closed/cancelled records show no transition action;
- inconsistent/uninitialized records show no transition action and surface the exception state.

### Screen 4 — Exceptions
- open/investigating/resolved exception views;
- links back to incident/correlation ID;
- controlled status changes use IT-FLOW-06;
- `accepted`/`ignored` options are not offered in MVP.

Direct editing of `Incident.current_state`, sequence, breach flags, SLA due fields, workflow timestamps, IncidentTransition, AuditEvent, or ExceptionRecord status is not exposed as normal operator UI.

## 8. Privilege and append-only/workflow-control claim boundary
Preferred MVP privilege model, subject to dependency-spike verification:
- normal app users: read IncidentTransition/AuditEvent as needed, no update/delete on those tables;
- normal app users cannot directly write workflow-controlled Incident columns: `initialized_at`, `current_state`, `previous_state`, `state_category`, `entered_state_at`, `transition_sequence`, `ack_due_at`, `resolve_due_at`, `acknowledged_at`, `first_resolved_at`, `resolved_at`, `ack_breached`, `resolve_breached`, `blocked_reason_code`, or `blocked_reason_text`;
- normal app users cannot directly set `ExceptionRecord.status`, `resolved_at`, `approval_ref`, or other lifecycle-controlled exception fields; those changes route through IT-FLOW-06;
- Power Automate service/connection identity: minimum create/read/update privileges needed by the controlled flows;
- actor identity for audit is derived from authenticated caller context or a controlled synthetic alias mapping, not trusted free-form input.

Material privilege testing attempts direct modification of IncidentTransition/AuditEvent, workflow-controlled Incident fields, and exception lifecycle fields under the configured operator role.

If the environment cannot enforce all of this model, documentation/evidence must narrow the relevant claim to **drift-detected; append-only/workflow-control by convention** for the unenforced surface, with the limitation preserved in portfolio metadata. A passed append-only-table test alone does not imply protected Incident or ExceptionRecord lifecycle fields.

## 9. Power BI model
Primary source: Dataverse Incident, IncidentTransition, ExceptionRecord, SlaPolicy.

Initial report page: **Operations Command Center**.

Visuals/measures:
- open incidents card;
- ack SLA compliance % derived from timestamp/due-date rules;
- resolve SLA compliance % derived from `first_resolved_at` / due-date rules;
- MTTA;
- MTTR based on `first_resolved_at`;
- open exceptions;
- incidents by severity;
- incidents by current state;
- aging distribution;
- breach count/trend;
- drill-through incident detail if practical.

Filter dimensions: severity, status, category, owner, breach flag.

Rows with `exclude_from_kpi = true` are excluded from KPI measures. MVP metric logic must be validated against a known synthetic fixture set rather than inferred from visual appearance.

## 10. Security and data handling
- Synthetic business data only.
- No secrets in repository, screenshots, flow error text, notes, metadata, or fixture payloads.
- Development environment access is limited to the user and explicitly authorized accounts.
- Portfolio/public evidence must be privacy-reviewed and use synthetic business actors/IDs.
- Evidence review must explicitly inspect system-generated metadata: Dataverse createdby/modifiedby/owner fields, flow owner/connection identity, tenant/environment URLs/IDs, Power BI workspace names/URLs, run-history URLs, browser chrome, and connection references.
- Use a dedicated demo account/environment where practical.
- No agent/autonomous permissions are introduced.
- Operational delegation remains unrelated and blocked.

## 11. Failure modes and controls
| Failure mode | Control |
|---|---|
| invalid transition | reject before successful transition; create validation/business-rule ExceptionRecord + failure AuditEvent |
| blocked without code/text | reject and create the same visible failure evidence |
| uninitialized Incident | fail closed; surface intake-initialization exception |
| projection/history mismatch | fail closed for transition; validator creates data-quality exception |
| latest successful transition missing/duplicating matching AuditEvent | fail closed for subsequent transition; validator creates data-quality exception |
| transition row written, projection update fails | record exception; later transition remains blocked by projection/history precondition; no MVP repair |
| transition + projection succeed, matching audit write fails | record exception; later transition remains blocked by latest-audit precondition; no MVP repair |
| workflow-controlled Incident/Exception field changed outside intended path | role should deny; validator/tests detect derivable drift; unsupported enforcement claim is narrowed |
| AuditEvent missing/duplicated/mismatched | validator records data-quality exception, including timestamp parity |
| SLA recurrence skipped | transition-time + next monitor run evaluate historical deadline; evidence shows actual schedule behavior |
| overlapping SLA runs | breach update is conditional on false; duplicate first-breach event is a defect if observed |
| duplicate/concurrent transition | alternate-key/concurrency spike + material boundary test; no unsupported safety claim |
| Power BI wrong metric | fixture-based expected results + test evidence |
| screenshot/log contains identity/tenant metadata | explicit redaction checklist + privacy review before portfolio/public use |

Partial-write inconsistency is intentionally fail-closed in the MVP. The affected incident remains blocked and unrepaired inside MVP scope. Any manual remediation is outside the clean reconstruction claim unless captured in the related ExceptionRecord resolution and identified as lower-assurance/manual evidence.

## 12. Solution / source strategy
Power Platform implementation artifacts should be maintained in a development solution.

Preferred evidence path:
1. export/unpack the solution into the repository;
2. commit the exact exported/unpacked implementation;
3. record solution version;
4. execute material tests against that implementation candidate;
5. use that full Git commit SHA as TestEvidenceRecord `commit_sha`.

The dependency spike must establish a workable implementation-source path before exact-source material test claims are allowed.

If export/unpack cannot be made reliable, record solution version and an immutable exported-artifact hash when available, mark evidence lower assurance, and do **not** present a documentation-only Git SHA as the tested Power Platform source revision. The implementation/release gate remains blocked for any claim that requires exact-source traceability until an acceptable source-capture mechanism exists or the Product Owner explicitly narrows the release claim.

Before committing any Power Platform export, apply `DATA_HANDLING.md` hygiene for connection references, environment/tenant identifiers, URLs/IDs, account names, and secrets.

## 13. Dependency spike before implementation
Before substantial build work, verify:
1. Dataverse environment access.
2. Ability to create a Canvas App using Dataverse.
3. Ability to create Power Automate cloud flows against Dataverse.
4. Ability to read the synthetic Dataverse tables from Power BI.
5. Reliable solution export/unpack or other source-capture method sufficient for the intended evidence assurance.
6. `incident_id` uniqueness strategy (prefer autonumber/alternate key) and create-time `(workflow_id, sequence)` uniqueness behavior.
7. Least-privilege user/service identity pattern for IncidentTransition/AuditEvent, workflow-controlled Incident columns, and ExceptionRecord lifecycle fields.
8. Privacy/pre-commit handling for connection references, environment metadata and identity-bearing system fields.

A failed dependency spike changes implementation planning; it does not silently substitute a different platform architecture.

## 14. Testing architecture
Testing layers:
- **data:** required values, uniqueness candidates, SLA configuration, timestamp/enum rules;
- **workflow:** matrix-driven allowed/rejected transitions, blocked reason, terminal states, stale projection, initialization, reopen;
- **integration:** Power Apps -> Flow -> Dataverse behavior;
- **failure:** controlled flow failure, post-transition projection failure, post-projection audit failure, fail-closed behavior, exception logging;
- **consistency:** Core projection/transition/audit invariants, creation/state-change timestamp equalities, workflow-controlled SLA/breach/reason projections;
- **security:** attempted direct modification of append-only tables, workflow-controlled Incident fields, and exception lifecycle fields under configured role;
- **SLA:** due-date calculation, boundary before/after, transition-time late detection, monitor idempotency, severity edit recompute;
- **exception:** creation/status-change history and unsupported accepted/ignored rejection;
- **analytics:** KPI values against deterministic segregated fixture expectations;
- **regression:** rerun material workflow tests after logic changes;
- **UAT:** operator completes the full synthetic incident lifecycle.

Material test executions follow Factory Core TestEvidenceRecord and preserve failed/blocked runs.

## 15. Fixture strategy
Two fixture paths are explicit:

1. **Behavioral flow fixtures** are created through the real app/flows and assert the actual automation/audit behavior.
2. **Deterministic analytics/boundary fixtures** are loaded by a clearly labelled test-only seeding procedure with controlled timestamps/due dates and corresponding transition/audit rows. They are never represented as evidence that the live intake/transition flow created those timestamps.

The deliberately inconsistent fixture is marked `exclude_from_kpi = true` and a diagnostic `fixture_group`, so it cannot contaminate Power BI expected totals.

Fixture seeding scripts/steps are source controlled and synthetic only.

## 16. Evidence checkpoints
Capture evidence as each layer becomes real:
1. Dataverse schema, relationships, uniqueness controls and role/connection model.
2. Intake screen + created row + `incident_created` AuditEvent.
3. Valid transition and matching transition/audit records, including timestamp equality.
4. Rejected invalid/blocked-without-reason path with failure evidence.
5. Stale-projection fail-closed path.
6. SLA breach path including transition-time late detection.
7. Exception lifecycle path.
8. Controlled post-transition projection-failure and audit-failure defects + visible fail-closed detection.
9. Consistency validator results including workflow-controlled projections.
10. Power BI metric fixture validation.
11. End-to-end UAT lifecycle.
12. Exact source/export revision linkage and privacy-redacted evidence package.
13. Final architecture/implementation comparison and retrospective.

## 17. MVP release boundary
The walking skeleton is complete only when the end-to-end path, failure path, analytics path, evidence path, and stated privilege/source-assurance controls are demonstrated on synthetic data.

A visually working app without reconstructable transition/audit/test evidence is not complete. Incidents deliberately left inconsistent by failure-injection remain blocked/unrepaired in the MVP and are evidence of control behavior, not candidates for a clean successful-lifecycle claim.