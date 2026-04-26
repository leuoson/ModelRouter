# Data Model — ModelRouter Phase 1 Core Specification

## Overview

Phase 1 defines one reusable routing core centered on task intake, task interpretation, routing judgment, outcome recording, and evaluation. The core data model must remain provider-neutral and stable across HTTP, MCP, and Skill entry surfaces.

## Entities

### 1. Task
**Purpose**: The canonical unit of work submitted by a `ConsumerAgent`.

**Key fields**:
- `id` — UUID primary identifier
- `consumerAgentId` — submitting agent identifier
- `goal` — requested coding objective
- `rawTaskType` — caller-provided task category, if any
- `contextSnippet` — normalized task context summary
- `contextCompleteness` — normalized completeness level
- `budgetPolicy` — requested budget posture
- `riskLevel` — declared or inferred risk level
- `currentState` — lifecycle state
- `taskFingerprint` — normalized hash used for routing-decision cache lookup
- `createdAt` / `updatedAt` — lifecycle timestamps

**Validation rules**:
- `goal` is required and cannot be blank.
- `currentState` must follow the allowed state machine.
- `taskFingerprint` must be derived from normalized semantics, not raw transport formatting.

**Relationships**:
- One `Task` is submitted by one `ConsumerAgent`.
- One `Task` has one current `TaskProfile`.
- One `Task` may have many `RoutingDecision` records over time.
- One `Task` may have zero or one terminal `ExecutionOutcome`.
- One `Task` may have many telemetry events and may appear in many evaluation comparisons.

### 2. TaskProfile
**Purpose**: The normalized description of task characteristics used for routing.

**Key fields**:
- `taskId`
- `taskType` — one of `CODE_GENERATION | CODE_MODIFICATION | VERIFICATION | DOCUMENTATION | MULTI_STEP`
- `goalSummary`
- `contextCompleteness`
- `riskLevel` — one of `LOW | MEDIUM | HIGH | CRITICAL`
- `budgetPolicy`
- `classificationConfidence`
- `classificationMethod`
- `ambiguityFlags`
- `createdAt`

**Validation rules**:
- `taskType` must be one of the defined enum values.
- `classificationConfidence` must be between 0 and 1.
- `ambiguityFlags` must explain why a task is unclear or weakly classified.

**Relationships**:
- Each `TaskProfile` belongs to one `Task`.
- A `RoutingDecision` is always based on exactly one `TaskProfile` snapshot.

### 3. RoutingDecision
**Purpose**: The routing recommendation or handling strategy emitted by the core.

**Key fields**:
- `id`
- `taskId`
- `recommendedStrategy`
- `modelTier` — one of `ECONOMY | STANDARD | PREMIUM`
- `requiresEscalation`
- `estimatedCostTier`
- `confidenceLevel`
- `decisionReasonCode`
- `decisionReasonText`
- `strategyVersion`
- `contractVersion`
- `createdAt`

**Validation rules**:
- `confidenceLevel` must be between 0 and 1.
- `recommendedStrategy` must always be present unless the result is explicitly `UNROUTABLE`.
- `requiresEscalation` must be `true` when risk or confidence thresholds require it.

**Relationships**:
- A `Task` can have multiple `RoutingDecision` records if re-routing or escalation occurs.
- Each `RoutingDecision` may produce one or more telemetry events and may later link to one `ExecutionOutcome`.

### 4. DecisionReason
**Purpose**: Human-readable and machine-classifiable explanation of why a decision was made.

**Key fields**:
- `routingDecisionId`
- `reasonCode`
- `summary`
- `supportingSignals` — normalized factors such as task type, risk, low confidence, budget conflict
- `createdAt`

**Validation rules**:
- Must contain both a machine-usable `reasonCode` and a short readable summary.
- `supportingSignals` must map only to normalized profile or policy facts.

**Relationships**:
- Each `DecisionReason` belongs to exactly one `RoutingDecision`.

### 5. ExecutionOutcome
**Purpose**: The terminal handling result for a task after execution or evaluation.

**Key fields**:
- `id`
- `taskId`
- `resultStatus` — one of `SUCCESS | INSUFFICIENT | UNCLEAR | UNROUTABLE | FAILED`
- `finalStrategy`
- `escalationCount`
- `retryCount`
- `humanAttentionRequired`
- `qualityAssessment`
- `costEstimate`
- `tokenInputTotal`
- `tokenOutputTotal`
- `latencyMsTotal`
- `completedAt`

**Validation rules**:
- `resultStatus` must be one of the defined enum values.
- `UNCLEAR` is used when the task itself is ambiguous.
- `UNROUTABLE` is used when the task is understood but no reliable route can be chosen.
- `FAILED` is used when execution starts but does not complete successfully.

**Relationships**:
- Each terminal `ExecutionOutcome` belongs to one `Task`.
- An `EvaluationRecord` references one `ExecutionOutcome`.

### 6. EvaluationRecord
**Purpose**: The comparable record used to determine whether a routing strategy is effective.

**Key fields**:
- `id`
- `taskId`
- `evaluationRunId`
- `strategyVersion`
- `baselineLabel`
- `taskCategory`
- `costPerTask`
- `successFlag`
- `escalationRate`
- `latencyMs`
- `reviewNotes`
- `createdAt`

**Validation rules**:
- `evaluationRunId` is required for benchmark comparisons.
- `successFlag` must be derivable from `ExecutionOutcome.resultStatus`.
- `costPerTask`, `escalationRate`, and `latencyMs` must be comparable numeric values.

**Relationships**:
- Many `EvaluationRecord` rows may reference the same `Task` across different strategy versions.
- Many `EvaluationRecord` rows belong to one evaluation run.

### 7. ConsumerAgent
**Purpose**: The external AI agent that consumes ModelRouter decisions.

**Key fields**:
- `id`
- `callerType`
- `displayName`
- `integrationSurface`
- `contractVersion`
- `createdAt`

**Validation rules**:
- `id`, `callerType`, and `contractVersion` are required.
- `integrationSurface` is descriptive metadata and must not alter core semantics.

**Relationships**:
- One `ConsumerAgent` can submit many `Task` records.

## State Machines

### Task Lifecycle
`RECEIVED → CLASSIFIED → ROUTED → EXECUTING → COMPLETED`

Additional terminal or branching states:
- `ROUTED → ESCALATED → EXECUTING`
- `CLASSIFIED → FAILED` when classification processing fails unexpectedly
- `ROUTED → FAILED` when execution cannot continue
- `RECEIVED → FAILED` only for malformed internal handling, not for user ambiguity

### Outcome Semantics
- `SUCCESS`: handling path completed with acceptable result.
- `INSUFFICIENT`: handling completed but evidence shows the result did not satisfy quality or completeness expectations.
- `UNCLEAR`: task intent or required context was too ambiguous to proceed reliably.
- `UNROUTABLE`: task was understood, but the system could not determine a safe or justified route.
- `FAILED`: execution or processing failed after routing was attempted.

## Storage Mapping

### PostgreSQL tables
- `tasks` ← `Task`
- `routing_decisions` ← `RoutingDecision` + embedded `DecisionReason` summary fields
- `execution_outcomes` ← `ExecutionOutcome`
- `telemetry_events` ← standardized domain events keyed by `task_id`
- `evaluation_runs` ← evaluation run metadata and aggregate outputs

### Redis cache
- Keyed by `taskFingerprint + strategyVersion + contractVersion`
- Stores only serialized `RoutingDecision`
- TTL: 1 hour
- Cache collisions trigger bypass and re-computation; they never reuse `ExecutionOutcome`

## Derived and Computed Values
- `taskFingerprint` is derived from normalized task type, context hash, and budget policy.
- `classificationConfidence` is produced by the classifier.
- `requiresEscalation` is derived from confidence thresholds, risk level, and retry state.
- `costEstimate` is derived from token totals and pricing metadata, not from caller input.
- `successFlag` is derived from terminal outcome semantics.

## Cross-Entity Invariants
- A `RoutingDecision` cannot exist without a `TaskProfile`.
- A cached record may reuse a `RoutingDecision`, but never an `ExecutionOutcome`.
- Adapter-specific metadata may be stored for traceability, but it cannot alter core entity meaning.
- Evaluation comparisons must use the same benchmark task definitions across strategies.
- `contractVersion` must be present on all externally visible request and response contracts.
