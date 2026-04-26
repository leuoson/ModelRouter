# Quickstart — ModelRouter Phase 1 Core Specification

## Purpose

This quickstart describes the planned local workflow for building, validating, and evaluating the Phase 1 reusable routing core.

## Prerequisites

- Node.js 22 LTS
- pnpm workspace support
- PostgreSQL 17
- Redis 7

## Planned Workspace Layout

```text
apps/
  http-service/
packages/
  core-domain/
  compat-contracts/
  policy-engine/
  telemetry-spec/
  evaluation-kit/
  adapter-mcp/
  adapter-skill/
  model-provider/
```

## Initial Setup Flow

1. Install workspace dependencies.
2. Create PostgreSQL and Redis local instances for development.
3. Apply database migrations through `node-pg-migrate`.
4. Start the HTTP service in development mode.
5. Run unit, contract, integration, and evaluation tests.

## Planned Commands

```text
pnpm install
pnpm -r build
pnpm -r test
pnpm --filter @modelrouter/http-service dev
pnpm --filter @modelrouter/evaluation-kit run evaluate
pnpm --filter @modelrouter/evaluation-kit run compare -- --strategyA=baseline --strategyB=phase1
pnpm --filter @modelrouter/db run migrate up
```

## Validation Workflow

### 1. Contract Validation
- Validate intake and response payloads against the `compat-contracts` schemas.
- Confirm unified error envelopes for invalid input, budget conflicts, and routing failures.

### 2. Core Routing Validation
- Submit representative tasks for code generation, code modification, verification, documentation, and multi-step workflows.
- Confirm the classifier, strategy table, and escalation logic produce differentiated decisions.

### 3. Telemetry Validation
- Confirm the six standard events are emitted for each completed task flow.
- Confirm task-correlated events are persisted to PostgreSQL.
- Confirm logs and traces preserve `task_id` and `trace_id` correlation.

### 4. Evaluation Validation
- Run the frozen benchmark set.
- Review cost-per-task, task-success-rate, escalation-rate, and p95-latency outputs.
- Compare a baseline strategy against the current policy set.

## Testing Expectations

- Unit tests cover domain enums, state transitions, and policy rules.
- Contract tests cover valid inputs, invalid inputs, and boundary cases.
- Integration tests cover intake → classify → route → telemetry → outcome.
- Evaluation tests run only against mock model adapters.
- Coverage targets:
  - `core-domain` ≥ 90%
  - `policy-engine` ≥ 85%
  - adapters ≥ 70%

## Phase 1 Exit Check

Phase 1 is ready for further expansion only if:
- external agents can consume a stable routing contract,
- routing decisions remain explainable and inspectable,
- benchmark evaluation produces comparable outputs,
- the team can judge whether cost reduction preserves acceptable quality,
- and no adapter or transport layer contains duplicated routing policy.
