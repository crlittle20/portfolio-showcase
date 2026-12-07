# Factory Core Contract — Audit / Event

- Contract: AuditEvent
- Version: 0.2.0
- Status: Approved
- Owner: Product Owner

## Purpose
Provide a minimal, platform-agnostic record for important system or workflow events so projects can reconstruct what happened, when, where, and under which project/version context.

## Consumers and common rules
Workflow operators, troubleshooting and portfolio evidence reviewers.

[Common conventions](../COMMON_CONVENTIONS.md) apply, including required `contract_version`, optional `metadata`, closed enums, identity, timestamps, references and safety. [Mapping template](../MAPPING_TEMPLATE.md) records project mappings.

## Required fields
| Field | Type / format | Meaning |
|---|---|---|
| `event_id` | string, unique | Stable identifier for this event |
| `event_type` | string | Machine-readable event name |
| `occurred_at` | RFC 3339 UTC timestamp | When the event occurred |
| `project_id` | string | Consuming project identifier |
| `project_version` | string | Project/release version associated with the event |
| `source` | string | Component/process that emitted the event |
| `outcome` | enum | `success`, `failure`, `partial`, `informational` |

## Optional fields
| Field | Type / format | Meaning |
|---|---|---|
| `actor_type` | enum | `human`, `system`, `agent`, `external` |
| `actor_id` | string | Non-secret identifier for the actor |
| `transition_id` | string | Authoritative workflow transition when reporting a state change |
| `workflow_id` | string | Workflow instance for a state-change event |
| `correlation_id` | string | Links related events in one transaction/workflow |
| `entity_type` | string | Business/system object affected |
| `entity_id` | string | Safe identifier for the affected object |
| `previous_state` | string | Prior state if applicable |
| `new_state` | string | Resulting state if applicable |
| `message` | string | Human-readable summary |
| `metadata` | key/value object | Project-specific non-sensitive extensions |

## Validation rules
- `event_id` must be unique within the consuming project.
- `occurred_at` must follow the common UTC timestamp profile.
- `event_type` should use lower snake case, e.g. `incident_created`.
- `outcome` must be one of the allowed values.
- Secrets, credentials, employer-confidential content, or production/customer payloads must not be embedded in `message` or `metadata`.
- Workflow creation events (for example incident_created) initialize initial_state/initial_entered_at and are informational observations, exempt from transition_id and previous_state/new_state. They require workflow/entity context and occurred_at=initial_entered_at; their initial state is read from WorkflowState. Subsequent successful workflow state-change events require `transition_id`, `workflow_id`, `entity_type`, `entity_id` and both state fields. They must equal the referenced transition's from_state/to_state, with matching project/entity/workflow context and occurred_at = transitioned_at. These fields are informational copies; WorkflowTransition is authoritative.

## Semantics and history
`success` = action completed as intended; `failure` = action failed; `partial` = some intended work completed, with remaining work described in message; `informational` = observation with no attempted action. Partial outcomes require a nonempty message. actor_type uses the shared actor definition. AuditEvent is append-only; it does not itself authorize state changes.

## Extension rules
Use the common metadata extension model and document project-owned event_type values in the mapping.

## Valid synthetic example
```json
{
  "contract_version": "0.2.0",
  "event_id": "evt-000123",
  "event_type": "incident_status_changed",
  "occurred_at": "2026-10-02T21:14:00Z",
  "project_id": "incident-tracker",
  "project_version": "0.1.0",
  "source": "status-workflow",
  "outcome": "success",
  "actor_type": "human",
  "actor_id": "demo-user-01",
  "correlation_id": "corr-0042",
  "workflow_id": "wf-1007",
  "transition_id": "tr-1007-001",
  "entity_type": "incident",
  "entity_id": "INC-1007",
  "previous_state": "triaged",
  "new_state": "in_progress"
}
```

## Invalid / boundary example
Invalid because timestamp lacks timezone, `outcome` is unsupported, and a prohibited credential field is modeled in metadata (the literal value is fake).

```json
{
  "contract_version": "0.2.0",
  "event_id": "evt-000124",
  "event_type": "incident_status_changed",
  "occurred_at": "2026-10-02 21:14",
  "project_id": "incident-tracker",
  "project_version": "0.1.0",
  "source": "status-workflow",
  "outcome": "done",
  "metadata": {"api_key": "FAKE_PLACEHOLDER_DO_NOT_USE"}
}
```
