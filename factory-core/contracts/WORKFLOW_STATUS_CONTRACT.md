# Factory Core Contract — Workflow / Status

- Contract: WorkflowState / WorkflowTransition
- Version: 0.2.0
- Status: Approved
- Owner: Product Owner

## Purpose
Define common semantics for lifecycle state and state transitions without forcing projects into the same business workflow.

## Consumers and common rules
Project workflow adapters, operators and test/evidence reviewers.

[Common conventions](../COMMON_CONVENTIONS.md) apply, including required `contract_version`, optional `metadata`, closed enums, identity, timestamps, references and safety. [Mapping template](../MAPPING_TEMPLATE.md) records project mappings.

## Required state fields
| Field | Type / format | Meaning |
|---|---|---|
| `workflow_id` | string | Identifier for the workflow instance |
| `entity_type` | string | Type of object moving through the workflow |
| `entity_id` | string | Safe identifier for the object |
| `current_state` | string | Project-defined current state |
| `initial_state` | string | Immutable initial state of this workflow |
| `initial_entered_at` | RFC 3339 UTC timestamp | Immutable time the initial state began |
| `state_category` | enum | `not_started`, `active`, `blocked`, `completed`, `cancelled` |
| `entered_state_at` | RFC 3339 UTC timestamp | When the current state began |
| `project_id` | string | Consuming project identifier |

## Optional state fields
| Field | Type / format | Meaning |
|---|---|---|
| `owner_id` | string | Current responsible actor/team identifier |
| `due_at` | RFC 3339 UTC timestamp | Due/SLA target if applicable |
| `reason_code` | string | Why the item is blocked/cancelled/etc. |
| `previous_state` | string | Prior project-defined state |
| `metadata` | key/value object | Safe project-specific extensions |

## Required transition fields
| Field | Type / format | Meaning |
|---|---|---|
| `transition_id` | string, unique | Identifier for the transition |
| `project_id` | string | Consuming project |
| `entity_id` | string | Same entity as the workflow instance |
| `sequence` | integer >= 1 | Contiguous transition order within this workflow |
| `workflow_id` | string | Workflow instance being changed |
| `from_state` | string | State before transition |
| `to_state` | string | State after transition |
| `transitioned_at` | RFC 3339 UTC timestamp | When the transition happened |
| `trigger_type` | enum | `human`, `system`, `agent`, `external` |

## Optional transition fields
| Field | Type / format | Meaning |
|---|---|---|
| `trigger_id` | string | Safe identifier for the triggering actor/process |
| `reason_code` | string | Machine-readable transition reason |
| `correlation_id` | string | Links transition to related audit events |
| `notes` | string | Short human-readable explanation |

## Validation rules
- Every project-defined state must map to exactly one `state_category`.
- Terminal states should map to `completed` or `cancelled`.
- `blocked` represents inability to progress. Each project's mapping declares whether a reason is required; the synthetic Incident Tracker mapping requires it. This is a project rule, not a universal Core mandate.
- `from_state` and `to_state` may not be identical unless the project explicitly documents self-transitions.
- Transition timestamps follow the common UTC profile and are nondecreasing in sequence order. Sequence, not timestamp precision, breaks ties.
- Projects must document allowed transitions for business-critical workflows.

## State authority and history
WorkflowTransition is the authoritative append-only record of successful state changes. WorkflowState retains immutable initial_state and initial_entered_at alongside the mutable current fields. These are the initialization anchor, not a transition numbered 0. Each subsequent sequence is exactly the previous sequence + 1; from_state equals the preceding to_state (or initial_state for sequence 1), and entity/project/workflow identity must match. transitioned_at cannot precede the initial_entered_at. Failed attempts produce audit/exception evidence, not a successful transition.

The current WorkflowState is a mutable projection: current_state equals the highest sequence's to_state; previous_state (when present) equals its from_state; entered_state_at equals its transitioned_at; state_category follows the project's documented mapping. With no transitions, current_state=initial_state and entered_state_at=initial_entered_at; previous_state is absent. initial_state and initial_entered_at never change during projection updates. Every committed transition has a matching AuditEvent referencing transition_id; disagreement fails consistency validation and must be reconciled visibly. No particular transactional storage implementation is required.

Categories: not_started = not begun; active = progressing; blocked = unable to progress; completed = successfully finished; cancelled = terminated without completion. trigger_type uses the shared actor definition. Due dates are targets and may be overdue; no due_at >= entered_state_at invariant is implied.

## Extension rules
Projects own their business-specific states such as `triaged`, `in_progress`, or `awaiting_customer`. Core only standardizes category semantics and transition evidence.

## Valid synthetic example
```json
{
  "contract_version": "0.2.0",
  "workflow_id": "wf-1007",
  "entity_type": "incident",
  "entity_id": "INC-1007",
  "current_state": "in_progress",
  "initial_state": "triaged",
  "initial_entered_at": "2026-10-02T21:00:00Z",
  "state_category": "active",
  "entered_state_at": "2026-10-02T21:14:00Z",
  "project_id": "incident-tracker",
  "owner_id": "demo-team-ops"
}
```

## Invalid / boundary example
Invalid because the custom state is mapped to an unsupported category and the timestamp is ambiguous.

```json
{
  "contract_version": "0.2.0",
  "workflow_id": "wf-1008",
  "entity_type": "incident",
  "entity_id": "INC-1008",
  "current_state": "triaged",
  "initial_state": "triaged",
  "initial_entered_at": "2026-10-02T21:00:00Z",
  "state_category": "working",
  "entered_state_at": "10/02/2026 4:14 PM",
  "project_id": "incident-tracker"
}
```

## Valid synthetic transition
Given initial state triaged at 2026-10-02T21:00:00Z, this produces the valid state example above and the Audit contract example.

```json
{
  "contract_version": "0.2.0",
  "transition_id": "tr-1007-001",
  "project_id": "incident-tracker",
  "entity_id": "INC-1007",
  "workflow_id": "wf-1007",
  "sequence": 1,
  "from_state": "triaged",
  "to_state": "in_progress",
  "transitioned_at": "2026-10-02T21:14:00Z",
  "trigger_type": "human",
  "trigger_id": "demo-user-01",
  "correlation_id": "corr-0042"
}
```

## Invalid transition boundary
Against the same initial state, this fails both sequence continuity (first must be 1) and from_state matching (initial is triaged).

```json
{
  "contract_version": "0.2.0",
  "transition_id": "tr-1007-bad",
  "project_id": "incident-tracker",
  "entity_id": "INC-1007",
  "workflow_id": "wf-1007",
  "sequence": 2,
  "from_state": "closed",
  "to_state": "in_progress",
  "transitioned_at": "2026-10-02T21:14:00Z",
  "trigger_type": "human",
  "trigger_id": "demo-user-01",
  "correlation_id": "corr-0042"
}
```
