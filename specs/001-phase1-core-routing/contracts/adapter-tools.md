# Adapter Tool Contracts

## Goal

Adapters provide protocol-specific translation around the same core routing semantics. They must not redefine routing policy.

## MCP Adapter Tools

### 1. `route_task`
**Purpose**: Accept a normalized or near-normalized external task request and return a `RoutingDecisionResponse` or `ErrorResponse`.

**Core mapping**:
- Input maps to `TaskIntakeRequest`
- Output maps to `RoutingDecisionResponse` or `ErrorResponse`

### 2. `get_decision`
**Purpose**: Retrieve the latest routing decision and status metadata for a known task.

**Core mapping**:
- Input maps to `GetDecisionRequest`
- Output maps to the stored decision view for the task

### 3. `get_evaluation_summary`
**Purpose**: Return aggregate results from a completed evaluation run.

**Core mapping**:
- Input maps to `EvaluationSummaryRequest`
- Output maps to `EvaluationSummaryResponse`

## Skill Adapter Modes

### Structured JSON Mode
- Accepts the same semantic content as `TaskIntakeRequest`
- Returns the same semantic content as `RoutingDecisionResponse` or `ErrorResponse`
- Exists to keep Skill consumption equivalent to other structured integrations

### Natural Language Summary Mode
- Accepts structured or semi-structured task content
- Returns a human-readable summary generated from the canonical routing decision
- Must remain a projection of the canonical decision rather than an alternative policy path

## Adapter Boundary Rules

- Adapters may translate field names, envelopes, and formatting.
- Adapters may add protocol metadata for traceability.
- Adapters may not add routing heuristics, override escalation thresholds, or bypass error semantics.
- Equivalent tasks across surfaces must map to equivalent normalized task meaning.
- Core contract versioning remains authoritative across all adapters.
