# Incident Tracker — Test and Evidence Plan

- Project: `incident-tracker`
- Version: 0.1.2
- Status: Post-Pass-2 cleanup candidate
- Data class: Synthetic
- Last updated: 2026-10-03

## 1. Test objective
Prove the walking skeleton is not merely visually functional. Tests must demonstrate workflow correctness, SLA logic, exception visibility, projection/audit consistency, concurrency and privilege boundaries, analytics correctness, and safe portfolio evidence against exact implementation source revisions when available.

## 2. Synthetic fixture set and seeding strategy
Canonical dataset reference: `dataset:incident-tracker/synthetic-incidents-v1`.

Two fixture modes are deliberately separated:

1. **Behavioral fixtures** are created through the real app/flows so they prove actual intake, transition, audit, exception and SLA behavior.
2. **Deterministic analytics/boundary fixtures** are loaded by a source-controlled test-only seeding procedure. The procedure may set synthetic past/future timestamps and due times directly and must create internally consistent transition/audit rows for any scenario meant to be consistent. These seeded records are evidence for analytics/data rules, not evidence that the live intake/transition flow created those timestamps.

The implementation phase should serialize a small deterministic fixture set covering:
- one P1 incident that meets both SLA targets;
- one P2 incident that misses acknowledgement but meets resolution;
- one P3 incident that enters blocked with a valid reason code + text;
- one P3 invalid blocked attempt with no reason;
- one P4 incident that is resolved, reopened, and resolved again with immutable `first_resolved_at`;
- one cancelled-before-deadline incident for denominator exclusion;
- one intentionally inconsistent projection used only for consistency-validator testing, with `exclude_from_kpi=true`;
- one exception lifecycle from open -> investigating -> resolved;
- matrix fixtures for allowed and rejected transition pairs.

All business actor IDs are synthetic (for example `demo-user-01`, `demo-team-ops`).

The seeding procedure must be source controlled, repeatable, synthetic-only, and record a dataset revision. Diagnostic/inconsistent fixtures must be segregated from Power BI expected-value fixtures by `fixture_group` and `exclude_from_kpi`.

## 3. Material acceptance test catalog

| Test ID | Type | Requirement | Scenario | Expected result | Material |
|---|---|---|---|---|---|
| IT-WF-001 | workflow | AC-INTAKE-01 / AC-AUDIT-01 | create valid P2 incident | unique IDs/state/SLA deadlines initialized; `initialized_at` set; exactly one `incident_created` event with `occurred_at=initial_entered_at` | yes |
| IT-WF-002 | workflow | AC-STATUS-01/02 | new -> triaged -> in_progress | authoritative contiguous transitions, projection update, exactly one matching audit per transition, and each successful state-change AuditEvent has `occurred_at=IncidentTransition.transitioned_at` | yes |
| IT-WF-003 | workflow | AC-STATUS-03 / AC-ERROR-01 | attempt in_progress -> blocked with no reason code/text | request rejected; no successful transition; validation/business_rule ExceptionRecord + `incident_status_change_rejected` failure AuditEvent | yes |
| IT-WF-004 | workflow | AC-STATUS-03 | retry blocked with reason code + text | transition succeeds; code/text retained in transition/audit and current projection while blocked | yes |
| IT-WF-005 | workflow | AC-STATUS-04 | attempt transition after closed | rejected; no successful transition; visible failure evidence | yes |
| IT-WF-006 | workflow | reopen rule | resolved -> in_progress | current `resolved_at` clears; `first_resolved_at` and prior history remain | yes |
| IT-WF-007 | workflow/concurrency | AC-STATUS-05 | two near-simultaneous requests against same authoritative sequence | actual platform behavior captured; duplicate successful `(workflow_id, sequence)` is not silently accepted as safe; limitation blocks stronger claim | yes |
| IT-WF-008 | workflow | AC-STATUS-01 | matrix-driven test across documented state pairs | every allowed pair succeeds with required fields; every disallowed/self/terminal pair rejects without successful transition | yes |
| IT-WF-009 | workflow/data | AC-STATUS-05 | deliberately stale Incident projection vs authoritative highest transition | transition fails closed; data-quality evidence created; no new successful transition | yes |
| IT-WF-010 | workflow/data | AC-STATUS-05 | transition request before intake initialization completes | transition fails closed with visible initialization exception | yes |
| IT-WF-011 | workflow/security | append-only/workflow-control claim boundary | normal operator attempts direct update/delete of IncidentTransition/AuditEvent, direct write to workflow-controlled Incident fields, and direct write to ExceptionRecord lifecycle-controlled fields | operations are denied under the verified role; any unenforced surface fails/blocks the corresponding platform-enforcement claim and is explicitly downgraded to drift-detected/by-convention evidence | yes |
| IT-WF-012 | workflow | blocked projection rule | leave blocked state after valid blocked entry | current blocked code/text clear; transition/audit history preserves reason | yes |
| IT-SLA-001 | data/workflow | AC-SLA-01 | P1 deadline calculation | 15m ack / 240m resolve targets | yes |
| IT-SLA-002 | workflow | AC-SLA-02 | ack deadline passes with no ack | ack breach changes false -> true once; event `occurred_at=ack_due_at`; remains true | yes |
| IT-SLA-003 | workflow | AC-SLA-02 | resolve deadline passes with no first resolution | resolve breach changes false -> true once; event `occurred_at=resolve_due_at`; remains true | yes |
| IT-SLA-004 | workflow | AC-SLA-02 | acknowledgement occurs just before vs just after ack deadline, including after poll interval | before = compliant/no breach; after = historical breach detected at transition even if monitor has not run | yes |
| IT-SLA-005 | workflow | AC-SLA-02 | first resolution just before vs just after resolve deadline | before = compliant/no breach; after = historical breach; reopen never changes first-resolution SLA outcome | yes |
| IT-SLA-006 | workflow | AC-SLA-01 | severity changed P3 -> P2 while still new | due dates recompute from original created_at and change is audited | yes |
| IT-SLA-007 | workflow | severity rule | severity edit attempted after leaving new | rejected; due dates unchanged | yes |
| IT-SLA-008 | workflow/concurrency | AC-SLA-02 | overlapping/retried monitor evaluation | first-breach flag/event created once; any duplicate event is a defect | yes |
| IT-ERR-001 | integration | AC-ERROR-01 | controlled transition-flow failure before successful transition write | safe ExceptionRecord created; no hidden success claim | yes |
| IT-ERR-002 | integration/data | partial-write boundary | inject (a) failure after IncidentTransition write before projection completion and (b) failure after projection succeeds but before matching AuditEvent write | exception visible; subsequent transition fails closed in both variants; validator detects the projection/history or latest-transition-audit inconsistency; affected incident remains blocked/unrepaired inside MVP | yes |
| IT-EXC-001 | workflow | AC-EXC-01 | exception creation -> investigating -> resolved -> reopen to investigating | continuous `exception_created` / `exception_status_changed` history; resolved conditional fields correct; reopen clears snapshot resolved_at but preserves history | yes |
| IT-EXC-002 | workflow | AC-EXC-01 | attempt accepted/ignored in MVP | rejected; no unsupported status persisted | yes |
| IT-CONS-001 | data/workflow | AC-CONSISTENCY-01 | projection differs from authoritative highest transition | data_quality exception created | yes |
| IT-CONS-002 | workflow | Core transition/audit rule | successful transition lacks, duplicates, mismatches, or has an AuditEvent timestamp different from `IncidentTransition.transitioned_at` in a diagnostic fixture | validator detects inconsistency | yes |
| IT-CONS-003 | data/workflow | Core projection invariants | fixture with broken from_state chain / gap / decreasing timestamp / wrong previous_state/state_category / inconsistent workflow-controlled SLA or blocked fields | validator detects each configured invariant failure | yes |
| IT-BI-001 | data | AC-BI-01 | known segregated fixture KPI totals | dashboard measures equal precomputed expected values and exclude diagnostic fixtures | yes |
| IT-BI-002 | data | KPI eligibility | cancelled-before-deadline and reopened fixtures | denominators follow manifest eligibility rules; MTTR uses first_resolved_at | yes |
| IT-UAT-001 | uat | MVP end-to-end | intake -> triage -> work -> monitoring -> resolve -> close | complete lifecycle works with reconstructable evidence | yes |

## 4. Non-material / supporting checks
- required title/severity validation;
- `incident_id` generation/alternate-key uniqueness smoke test;
- transition ID uniqueness;
- self-transition rejected;
- unknown target state rejected;
- sequence starts at 1 and increments contiguously;
- timestamps are UTC-compatible;
- ExceptionRecord conditional resolved fields;
- audit event type uses lower snake case;
- safe AuditEvent message/metadata;
- Power Apps queue filters;
- Power BI filters/drill behavior;
- synthetic/privacy check of screenshots and error text.

## 5. Concurrency boundary test — IT-WF-007
Scenario: two near-simultaneous transition requests against the same Incident/current authoritative sequence.

Purpose: characterize actual platform behavior and validate the candidate `(workflow_id, sequence)` uniqueness mechanism. This is a **material** test.

Implementation-gate outcome:
- if the platform reliably rejects/stops the duplicate, record the mechanism and evidence;
- if both can succeed or duplicate sequence/history can occur, the test fails or is blocked for any concurrency-safety claim; keep the limitation visible and add mitigation work before any production-readiness claim.

An unknown/unobserved outcome does not count as a pass.

## 6. Failure-injection approach
Use only safe synthetic failures, such as:
- request invalid transition;
- omit required blocked reason;
- transition before `initialized_at`;
- create a stale projection diagnostic fixture;
- in a test-only copy/branch of the flow, inject a controlled failure immediately after the transition-row create step and before projection completion;
- inject a second controlled failure after projection update succeeds but before the matching AuditEvent write, proving the latest-transition audit precondition also fails closed;
- create a deliberately missing/mismatched/timestamp-mismatched audit diagnostic fixture for the validator.

Do not intentionally expose credentials, real service data, or destructive actions. Automatic projection repair is out of MVP scope. An incident made inconsistent by a partial-write test remains blocked and unrepaired inside the MVP. Any manual remediation is outside the clean end-to-end evidence claim unless it is documented in the related ExceptionRecord resolution and explicitly represented as lower-assurance evidence.

## 7. Source revision and TestEvidenceRecord minimum
Before a material test can support an **exact-source** implementation claim, the dependency spike must establish a source-capture path.

Preferred path:
- export/unpack the Power Platform solution;
- commit that exact implementation artifact to GitHub;
- record solution version;
- run the material tests against that implementation;
- set TestEvidenceRecord `commit_sha` to the full Git SHA containing the tested solution source/export.

If exact export/unpack is unavailable:
- do not substitute a documentation-only SHA;
- record solution version and immutable exported-artifact hash when possible;
- mark the result lower assurance in notes/evidence metadata;
- block or narrow any gate/portfolio claim that requires exact-source traceability.

Each material execution records:
- `contract_version: 0.2.0`
- stable `test_case_id`
- unique `run_id`
- `material: true`
- `uses_dataset`
- `project_id: incident-tracker`
- exact `project_version`
- `requirement_ref`
- valid Core `test_type`
- UTC `executed_at`
- observable expected and actual result
- result pass/fail/blocked
- safe tester ID
- exact full `commit_sha` only when it genuinely pins the tested source
- `artifact_commit_sha` when repository evidence is captured
- preconditions
- steps
- non-empty evidence refs
- synthetic `dataset_ref` where applicable
- `defect_ref` for failures
- source-assurance note when exact implementation source is not pinned.

Failed and blocked runs are append-only evidence and are never overwritten by a later pass.

## 8. Evidence capture matrix

| Checkpoint | Evidence type | Claim |
|---|---|---|
| architecture | diagram/document | system boundaries and data/automation flow are explicit |
| Dataverse schema | screenshot/document | operational tables/relationships match approved architecture |
| uniqueness | screenshot/test | incident and workflow-sequence uniqueness controls behave as claimed |
| privilege model | screenshot/test | operator cannot mutate append-only tables, workflow-controlled Incident fields, or exception lifecycle fields where platform-enforcement claims are made |
| intake | screenshot + test result | app creates a valid initialized incident and creation audit event |
| valid transition | screenshot/log/test result | transition, projection, and AuditEvent remain consistent, including AuditEvent/transition timestamp parity |
| invalid transition | screenshot/test result | unsupported state change is rejected with visible failure evidence |
| blocked validation | screenshot/test result | blocked state requires machine code + human reason |
| stale projection | screenshot/log/test | transition fails closed instead of forking history |
| SLA breach | screenshot/log/test result | historical SLA breach is detected at transition/poll boundaries and remains true |
| exception | screenshot/log/test | exception lifecycle is controlled and audited |
| partial-write detection | before_after + test result | projection-failure and audit-failure variants are visible and later transitions fail closed |
| consistency detection | screenshot/test | configured Core projection/history/SLA/audit timestamp invariants are checked |
| Power BI | screenshot + metric evidence | KPI values match known segregated synthetic fixture expectations |
| source traceability | solution export/hash + repo ref | material tests identify the actual tested implementation source at the claimed assurance level |
| UAT | demo/test result | end-to-end lifecycle is repeatable |

## 9. PortfolioEvidenceRecord and privacy rules
For any evidence promoted to portfolio/public audience:
- use a specific claim, not generic “app works” language;
- artifact path must be stable and inspectable;
- behavior/test/metric claims link to exact source/test revisions at the available assurance level;
- portfolio/public audience requires privacy review;
- redaction status must be `not_required` or `redacted`;
- test-derived evidence points to the exact TestEvidenceRecord run;
- do not claim platform-enforced append-only or workflow-control behavior unless IT-WF-011 proves the configured privilege boundary for the specific surface;
- do not claim exact-source reproducibility unless §7 source pinning succeeds;
- manual remediation of an intentionally or accidentally inconsistent incident is not part of clean MVP evidence unless documented in the ExceptionRecord resolution and labeled lower assurance.

### Mandatory screenshot/log/export redaction checklist
Inspect and remove or intentionally mask, as applicable:
- Dataverse `createdby`, `modifiedby`, owner and other system identity fields;
- real account/email/display names;
- Power Automate flow owner and connection identity;
- tenant/environment IDs and URLs;
- Power BI workspace names and URLs;
- run-history URLs and browser chrome/account profile elements;
- connection references;
- secret/token/credential-like values;
- any Personal or Employer-Confidential content.

Use a dedicated demo account/environment when practical. Apply `governance/DATA_HANDLING.md` Power Platform pre-commit checks before committing exports, logs or screenshots.

## 10. Suggested evidence folder structure
```text
evidence/incident-tracker/
  architecture/
  app/
  automation/
  analytics/
  tests/
  privacy/
  demos/
  source-assurance/
```

Implementation should not create empty placeholder screenshots simply to satisfy structure.

## 11. Architecture gate exit criteria
Before implementation begins:
- project manifest, architecture, mapping, and this plan exist at one exact candidate SHA;
- deterministic preflight confirms review identity, SHA, class, data-touched flag, and governing refs;
- one bounded independent Claude architecture review is complete;
- Medium+ findings are reconciled in one batch;
- Pass 2 delta verification is complete;
- the small F1/F2/C1/C2 cleanup identified by Pass 2 is applied without opening a third review pass;
- Product Owner approval is obtained for the exact final architecture candidate.

## 12. Implementation gate exit criteria
- dependency spike records environment, uniqueness, privilege, and source-export results before material test claims;
- privilege evidence covers append-only tables, workflow-controlled Incident fields, and exception lifecycle-controlled fields for every platform-enforcement claim;
- all material test cases above have executions against the implementation candidate or an explicit blocked result with defect/block evidence;
- no unresolved Critical finding;
- no unresolved High finding unless validly accepted under governance;
- failed/blocked tests have explicit defect/block evidence;
- KPI fixture checks pass and diagnostic fixtures are excluded;
- Factory Core mapping is verified against observed implementation;
- portfolio evidence is captured and privacy-reviewed;
- implementation review is tied to exact SHA/source-assurance evidence;
- release decision is a direct Product Owner action.
