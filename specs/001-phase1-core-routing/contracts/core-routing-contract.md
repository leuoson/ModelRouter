# Core Routing Contract

## Contract Scope

Phase 1 exposes a narrow reusable contract surface for external agents and thin adapters. The core semantic contract is versioned as `v1alpha1`.

## Shared Rules

- Every externally visible request and response carries `contract_version`.
- The contract is provider-neutral.
- The contract expresses routing semantics, not model-provider implementation details.
- Error responses never expose internal stack traces.

## Task Intake Request

**Name**: `TaskIntakeRequest`

| Field | Required | Description |
|------|----------|-------------|
| `contract_version` | Yes | Public contract line, fixed to `v1alpha1` for Phase 1 |
| `task_goal` | Yes | Requested coding objective |
| `task_type` | No | Caller-supplied task category hint |
| `context_snippet` | No | Relevant task context summary |
| `context_completeness` | Yes | Declared completeness of the provided context |
| `risk_level` | Yes | Normalized risk level |
| `budget_policy` | Yes | Desired budget posture |
| `caller_id` | Yes | External consumer agent identifier |
| `caller_type` | Yes | Consumer agent type or integration role |

### Intake Semantics
- Missing or blank `task_goal` yields a validation error.
- `task_type` is advisory and may be overridden by normalization and classification.
- `context_completeness` influences confidence and escalation behavior.
- `budget_policy` cannot silently override critical-risk handling.

## Routing Decision Response

**Name**: `RoutingDecisionResponse`

| Field | Required | Description |
|------|----------|-------------|
| `contract_version` | Yes | Public contract line |
| `task_id` | Yes | Correlation identifier |
| `recommended_strategy` | Yes | Recommended handling path |
| `decision_reason` | Yes | Short explanation for the recommendation |
| `confidence_level` | Yes | Normalized confidence score from 0 to 1 |
| `requires_escalation` | Yes | Indicates whether stronger handling is recommended |
| `estimated_cost_tier` | Yes | Relative cost tier estimate |

### Decision Semantics
- `recommended_strategy` describes the route, not a provider-specific prompt.
- `decision_reason` must be understandable by external agents and maintainers.
- `requires_escalation` is `true` for low-confidence, high-risk, or retry-threshold conditions.
- `estimated_cost_tier` communicates cost posture for comparison and audit.

## Decision Lookup

**Request**: `GetDecisionRequest`

| Field | Required | Description |
|------|----------|-------------|
| `contract_version` | Yes | Public contract line |
| `task_id` | Yes | Task correlation identifier |

**Response**: Reuses `RoutingDecisionResponse` and may include additional read-only status metadata such as current task state and escalation count.

## Evaluation Summary

**Request**: `EvaluationSummaryRequest`

| Field | Required | Description |
|------|----------|-------------|
| `contract_version` | Yes | Public contract line |
| `evaluation_run_id` | Yes | Evaluation run identifier |

**Response**: `EvaluationSummaryResponse`

| Field | Required | Description |
|------|----------|-------------|
| `contract_version` | Yes | Public contract line |
| `evaluation_run_id` | Yes | Evaluation run identifier |
| `cost_per_task_avg` | Yes | Average cost per task |
| `cost_per_task_p95` | Yes | P95 cost per task |
| `task_success_rate` | Yes | Fraction of successful tasks |
| `escalation_rate` | Yes | Fraction of tasks requiring escalation |
| `p95_latency_ms` | Yes | P95 task latency |
| `strategy_label` | Yes | Strategy or policy version label |

## Error Contract

**Name**: `ErrorResponse`

| Field | Required | Description |
|------|----------|-------------|
| `contract_version` | Yes | Public contract line |
| `error_code` | Yes | One of `TASK_UNCLEAR`, `ROUTING_FAILED`, `EXECUTION_FAILED`, `BUDGET_CONFLICT`, `CONTEXT_INSUFFICIENT` |
| `message` | Yes | User-safe summary |
| `suggestion` | No | Suggested corrective next step |
| `details` | No | Structured machine-readable metadata |

### Error Semantics
- `TASK_UNCLEAR`: the task goal is too ambiguous.
- `CONTEXT_INSUFFICIENT`: the task may be valid, but the context is not sufficient.
- `BUDGET_CONFLICT`: budget and risk constraints conflict.
- `ROUTING_FAILED`: the task was understood but no route could be justified.
- `EXECUTION_FAILED`: execution began but did not complete successfully.

## Compatibility Rules

- Additive fields must be optional within the same contract line.
- Breaking field meaning changes require a new major contract line.
- Adapters may translate surface-specific formatting, but they must preserve the semantics defined here.
