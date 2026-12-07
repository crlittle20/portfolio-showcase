# Factory Core Contract — Test Evidence

- Contract: TestEvidenceRecord
- Version: 0.2.0
- Status: Approved
- Owner: Product Owner

## Purpose
Standardize how portfolio projects document test cases, execution results, and supporting evidence so quality claims are reconstructable rather than anecdotal.

## Consumers and common rules
Test authors, independent reviewers and release decision makers.

[Common conventions](../COMMON_CONVENTIONS.md) apply, including required `contract_version`, optional `metadata`, closed enums, identity, timestamps, references and safety. [Mapping template](../MAPPING_TEMPLATE.md) records project mappings.

## Required fields
| Field | Type / format | Meaning |
|---|---|---|
| `test_case_id` | string | Stable case identifier, repeatable across executions |
| `run_id` | string, unique within project | One execution of one test case |
| `material` | boolean | Whether this execution supports a material requirement/gate |
| `uses_dataset` | boolean | Whether a dataset/fixture was used |
| `project_id` | string | Consuming project |
| `project_version` | string | Version/release under test |
| `requirement_ref` | string | Requirement, rule, ADR, or acceptance criterion being tested |
| `test_type` | enum | `unit`, `integration`, `workflow`, `data`, `security`, `regression`, `uat` |
| `executed_at` | RFC 3339 UTC timestamp | When the test ran |
| `expected_result` | string | Observable expected behavior |
| `actual_result` | string | Observable actual behavior |
| `result` | enum | `pass`, `fail`, `blocked` |
| `tester` | string | Human/system identifier |

## Optional fields
| Field | Type / format | Meaning |
|---|---|---|
| `commit_sha` | full SHA | Source revision tested; required for material tests |
| `artifact_commit_sha` | full SHA | Snapshot holding repository-relative evidence |
| `dataset_ref` | string | Synthetic fixture/dataset identifier |
| `preconditions` | string/list | Preconditions before execution |
| `steps` | string/list | Steps performed |
| `evidence_refs` | list | Links/paths to screenshots, logs, outputs |
| `defect_ref` | string | Defect/issue identifier when failed |
| `notes` | string | Additional safe context |

## Validation rules
- `result` must use an allowed value.
- Failed tests require a defect_ref; blocked tests require a nonempty blocking explanation in notes.
- Evidence references must point to artifacts that can be inspected by the intended reviewer.
- uses_dataset=true requires dataset_ref resolving to a Synthetic fixture (or documented authorized data under DATA_HANDLING). uses_dataset=false requires notes explaining why no dataset applies.
- A reviewer must verify actual_result supports expected_result before accepting pass; this is a semantic human check, not just an enum check.
- When notes must explain both a blocked test and no dataset, explicitly include both labeled reasons in the string.
- material=true requires commit_sha, preconditions, steps and nonempty evidence_refs. Preconditions may explicitly say none. A pass for workflow or uat requires nonempty evidence_refs regardless of materiality. Materiality follows the governance Standard and cannot be set false to evade a gate.

## Standard, semantics and history
[TEST_EVIDENCE_STANDARD](../../governance/TEST_EVIDENCE_STANDARD.md) governs materiality and coverage. This contract is its logical record shape; all conditional requirements above apply in addition to required fields.

Test types: unit = isolated behavior; integration = component boundary; workflow = business lifecycle; data = data rules; security = safety/access control; regression = repeat check after change; uat = user acceptance. Manual/automated is an execution method (metadata.execution_method), and smoke is a local subtype; map a manual workflow smoke test to workflow.

Results: pass = observed expectation met; fail = observed mismatch; blocked = unable to complete the check, with no pass implied. Executions are append-only; test_case_id remains stable across reruns, but run_id and the record are new. Never overwrite a prior failure.

## Extension rules
Use metadata.project_subtype for local test subtypes; retain a valid Core test_type on every record.

## Valid synthetic example
```json
{
  "contract_version": "0.2.0",
  "test_case_id": "IT-WF-007",
  "run_id": "run-007-001",
  "material": true,
  "uses_dataset": true,
  "commit_sha": "1111111111111111111111111111111111111111",
  "artifact_commit_sha": "1111111111111111111111111111111111111111",
  "preconditions": "INC-1007 is in_progress.",
  "steps": ["Attempt blocked without reason", "Supply reason and retry"],
  "project_id": "incident-tracker",
  "project_version": "0.1.0",
  "requirement_ref": "requirement:incident-tracker/AC-STATUS-03",
  "test_type": "workflow",
  "executed_at": "2026-10-02T22:00:00Z",
  "expected_result": "A blocked incident requires a reason code.",
  "actual_result": "Transition was rejected until a reason code was supplied.",
  "result": "pass",
  "tester": "demo-tester-01",
  "dataset_ref": "dataset:incident-tracker/synthetic-incidents-v1",
  "evidence_refs": ["evidence/incident-tracker/tests/IT-WF-007.png"]
}
```

## Invalid / boundary example
Invalid because material evidence/commit/preconditions/steps and the declared dataset reference are missing; semantic review also rejects pass because actual contradicts expected.

```json
{
  "contract_version": "0.2.0",
  "test_case_id": "IT-WF-008",
  "run_id": "run-008-001",
  "material": true,
  "uses_dataset": true,
  "project_id": "incident-tracker",
  "project_version": "0.1.0",
  "requirement_ref": "AC-STATUS-03",
  "test_type": "workflow",
  "executed_at": "2026-10-02T22:04:00Z",
  "expected_result": "Blocked state requires a reason code.",
  "actual_result": "Blocked state saved with no reason code.",
  "result": "pass",
  "tester": "demo-tester-01"
}
```
