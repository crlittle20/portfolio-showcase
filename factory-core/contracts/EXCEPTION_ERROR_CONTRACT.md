# Factory Core Contract — Exception / Error

- Contract: ExceptionRecord
- Version: 0.2.0
- Status: Approved
- Owner: Product Owner

## Purpose
Provide a consistent, safe structure for recording validation failures, business exceptions, integration errors, and system failures without exposing secrets or sensitive payloads.

## Consumers and common rules
Project error handlers, operators and remediation reviewers.

[Common conventions](../COMMON_CONVENTIONS.md) apply, including required `contract_version`, optional `metadata`, closed enums, identity, timestamps, references and safety. [Mapping template](../MAPPING_TEMPLATE.md) records project mappings.

## Required fields
| Field | Type / format | Meaning |
|---|---|---|
| `exception_id` | string, unique | Stable identifier for the exception |
| `occurred_at` | RFC 3339 UTC timestamp | When the exception occurred |
| `project_id` | string | Consuming project identifier |
| `source` | string | Component/process where the exception originated |
| `exception_type` | enum | `validation`, `business_rule`, `integration`, `system`, `security`, `data_quality` |
| `severity` | enum | `low`, `medium`, `high`, `critical` |
| `message` | string | Safe human-readable summary |
| `status` | enum | `open`, `investigating`, `resolved`, `accepted`, `ignored` |

## Optional fields
| Field | Type / format | Meaning |
|---|---|---|
| `correlation_id` | string | Links the exception to related events/workflows |
| `entity_type` | string | Affected object type |
| `entity_id` | string | Safe identifier for the affected object |
| `error_code` | string | Machine-readable project/integration code |
| `retryable` | boolean | Whether automatic/manual retry is safe |
| `retry_count` | integer >= 0 | Number of attempts made |
| `root_cause` | string | Safe summary after investigation |
| `resolution` | string | Safe summary of corrective action |
| `resolved_at` | timestamp | Required when resolved; not before occurred_at |
| `approval_ref` | reference | Recorded Product Owner decision for accepted/ignored High or non-Critical security exceptions |
| `metadata` | key/value object | Non-sensitive project-specific details |

## Validation rules
- `severity`, `status` and `exception_type` must use the allowed values.
- `message`, `root_cause`, `resolution`, and `metadata` must not contain credentials, secrets, full production/customer payloads, or employer-confidential data.
- `retry_count` cannot be negative.
- If status is resolved, resolution and resolved_at are required. resolved_at must not precede occurred_at. If status is not resolved, resolved_at must be absent.
- Security-related exceptions should not expose exploit details beyond what is needed for remediation.

## Semantics and history
Exception types: validation = rejected input; business_rule = domain constraint; integration = external dependency failure; system = internal execution failure; security = security control concern; data_quality = inaccurate/inconsistent data.

Operational severity: low = minor localized effect; medium = recoverable disruption; high = material service/data risk; critical = core workflow or safety failure. These describe operational impact, not automatic review-finding classifications; material release risks must also enter the review gate.

Status: open = recorded, awaiting action; investigating = diagnosis in progress; resolved = corrective action completed; accepted = known residual risk retained; ignored = reviewed duplicate/non-actionable signal, not silent dismissal. Accepted/ignored require a rationale in resolution; for High or non-Critical security exceptions, approval_ref must resolve to a direct Product Owner decision with identity, timestamp, rationale and scope. Models cannot supply that decision. A Critical exception cannot use accepted or ignored: it must remain open/investigating until resolved, and any corresponding Critical review finding independently blocks its gate until verified resolution. Operational status changes cannot waive review findings.

ExceptionRecord is a current snapshot. Creation and every status change require an append-only AuditEvent with event_type exception_created or exception_status_changed respectively, entity_type exception, entity_id = exception_id, occurred_at = change time and Core-reserved metadata containing old_status (absent on creation), new_status and approval_ref when required. Events must form a continuous status history starting at occurrence time. Reopening removes resolved_at from the snapshot but retains earlier resolution/time in history. Workflow state-copy rules do not apply to exception status events. retryable/retry_count describe observed retry policy and attempts; they do not initiate retries.

## Extension rules
Projects may define error_code values and metadata.project_subtype; the required Core exception_type stays closed.

## Valid synthetic example
```json
{
  "contract_version": "0.2.0",
  "exception_id": "err-0042",
  "occurred_at": "2026-10-02T21:19:00Z",
  "project_id": "incident-tracker",
  "source": "incident-intake",
  "exception_type": "validation",
  "severity": "medium",
  "message": "Required incident category was not supplied.",
  "status": "resolved",
  "entity_type": "incident",
  "entity_id": "INC-1010",
  "error_code": "VAL_CATEGORY_REQUIRED",
  "retryable": true,
  "retry_count": 1,
  "resolution": "Category added and intake resubmitted.",
  "resolved_at": "2026-10-02T21:20:00Z"
}
```

## Invalid / boundary example
Invalid because severity and status are unsupported and the metadata models a prohibited credential field (the literal value is fake).

```json
{
  "contract_version": "0.2.0",
  "exception_id": "err-0043",
  "occurred_at": "2026-10-02T21:20:00Z",
  "project_id": "incident-tracker",
  "source": "connector",
  "exception_type": "integration",
  "severity": "urgent",
  "message": "Connector failed.",
  "status": "fixed",
  "metadata": {"password": "FAKE_PLACEHOLDER_DO_NOT_USE"}
}
```
