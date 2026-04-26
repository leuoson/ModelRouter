# Tasks: ModelRouter Phase 1 Core Specification

**Input**: Design documents from `/specs/001-phase1-core-routing/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Testing is required for this feature. Include unit, contract, integration, and evaluation tasks before implementation in each applicable story.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g. `US1`, `US2`, `US3`)
- Every task includes exact file path(s)

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize the pnpm monorepo, shared tooling, and package skeleton required for all later work.

- [ ] T001 Create workspace manifests and root scripts in package.json, pnpm-workspace.yaml, tsconfig.base.json, and tsup.base.ts
- [ ] T002 [P] Configure linting, formatting, and strict TypeScript rules in eslint.config.js, .prettierrc.json, and .editorconfig
- [ ] T003 [P] Configure workspace testing and release tooling in vitest.workspace.ts, .changeset/config.json, and .github/workflows/ci.yml
- [ ] T004 Scaffold app and package manifests for apps/http-service/package.json, packages/core-domain/package.json, packages/compat-contracts/package.json, packages/policy-engine/package.json, packages/telemetry-spec/package.json, packages/evaluation-kit/package.json, packages/adapter-mcp/package.json, packages/adapter-skill/package.json, and packages/model-provider/package.json
- [ ] T005 Create shared build and dev scripts for monorepo packages in apps/http-service/tsup.config.ts and packages/*/tsup.config.ts

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Build the shared domain, contracts, persistence, and observability foundations that all user stories depend on.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T006 Create initial PostgreSQL schema migrations for tasks, routing_decisions, execution_outcomes, telemetry_events, and evaluation_runs in infra/postgres/migrations/0001_phase1_core.ts
- [ ] T007 [P] Implement core enums and lifecycle states in packages/core-domain/src/enums/task-type.ts, packages/core-domain/src/enums/risk-level.ts, packages/core-domain/src/enums/result-status.ts, and packages/core-domain/src/state-machines/task-state-machine.ts
- [ ] T008 [P] Implement core entity schemas and exports for Task, TaskProfile, RoutingDecision, DecisionReason, ExecutionOutcome, EvaluationRecord, and ConsumerAgent in packages/core-domain/src/entities/*.ts and packages/core-domain/src/schemas/*.ts
- [ ] T009 [P] Define shared contract versioning and error envelope schemas in packages/compat-contracts/src/versions/contract-version.ts, packages/compat-contracts/src/errors/error-response.ts, and packages/compat-contracts/src/index.ts
- [ ] T010 [P] Define task intake, decision lookup, and evaluation summary schemas in packages/compat-contracts/src/requests/task-intake-request.ts, packages/compat-contracts/src/requests/get-decision-request.ts, packages/compat-contracts/src/requests/evaluation-summary-request.ts, and packages/compat-contracts/src/responses/*.ts
- [ ] T011 [P] Implement model provider ports and mock adapters in packages/model-provider/src/ports/model-provider-adapter.ts, packages/model-provider/src/ports/model-call.ts, and packages/model-provider/src/mocks/mock-provider-adapter.ts
- [ ] T012 Implement versioned policy config loading in packages/policy-engine/src/config/load-policy-config.ts, packages/policy-engine/src/config/phase1-routing-policy.json, and packages/policy-engine/src/config/phase1-escalation-policy.json
- [ ] T013 [P] Define telemetry event schemas and emission interfaces in packages/telemetry-spec/src/events/*.ts, packages/telemetry-spec/src/emitters/telemetry-emitter.ts, and packages/telemetry-spec/src/spans/span-names.ts
- [ ] T014 [P] Implement shared PostgreSQL/Redis infrastructure adapters in packages/telemetry-spec/src/persistence/postgres-telemetry-store.ts, packages/policy-engine/src/services/decision-cache.ts, and apps/http-service/src/services/infrastructure.ts
- [ ] T015 Implement unified HTTP error handling, structured logging, and trace context in apps/http-service/src/errors/http-error-handler.ts, apps/http-service/src/errors/error-schema.ts, apps/http-service/src/telemetry/request-tracing.ts, and apps/http-service/src/telemetry/logger.ts
- [ ] T016 [P] Add baseline unit and contract test scaffolding in packages/core-domain/test/setup.ts, packages/compat-contracts/test/setup.ts, packages/policy-engine/test/setup.ts, and apps/http-service/test/setup.ts

**Checkpoint**: Foundation ready — user story work can start.

---

## Phase 3: User Story 1 - Receive Clear Routing Guidance (Priority: P1) 🎯 MVP

**Goal**: External agents can submit a coding task and receive a clear, structured routing recommendation with explanation and escalation guidance.

**Independent Test**: Submit a task through the HTTP intake surface and verify that the response contains a structured routing decision, human-readable explanation, confidence, escalation flag, and user-safe error states.

### Tests for User Story 1

- [ ] T017 [P] [US1] Add contract tests for task intake and routing decision responses in packages/compat-contracts/test/route-task.contract.test.ts
- [ ] T018 [P] [US1] Add HTTP integration test for task intake to routing decision flow in apps/http-service/test/route-task.integration.test.ts

### Implementation for User Story 1

- [ ] T019 [US1] Implement route-task orchestration service in packages/policy-engine/src/services/route-task.ts
- [ ] T020 [P] [US1] Implement decision explanation builder and reason codes in packages/policy-engine/src/services/decision-reasoner.ts and packages/core-domain/src/entities/decision-reason.ts
- [ ] T021 [P] [US1] Implement task intake persistence and task fingerprint generation in apps/http-service/src/services/task-intake-store.ts and packages/core-domain/src/entities/task.ts
- [ ] T022 [P] [US1] Implement HTTP route parsing and response formatting for task routing in apps/http-service/src/routes/route-task.ts
- [ ] T023 [US1] Implement user-safe routing error mapping for TASK_UNCLEAR, CONTEXT_INSUFFICIENT, and BUDGET_CONFLICT in apps/http-service/src/errors/route-task-errors.ts
- [ ] T024 [US1] Wire cache lookup/store for reusable RoutingDecision results in packages/policy-engine/src/services/decision-cache.ts and packages/policy-engine/src/services/route-task.ts

**Checkpoint**: User Story 1 should now be independently functional and demoable as the MVP.

---

## Phase 4: User Story 2 - Inspect Decision and Outcome History (Priority: P1)

**Goal**: Maintainers can inspect how a task was interpreted, routed, completed, and recorded for later evaluation.

**Independent Test**: Complete a task flow, then retrieve its stored decision and outcome record and verify that task profile, routing path, result state, and telemetry-relevant data are inspectable.

### Tests for User Story 2

- [ ] T025 [P] [US2] Add telemetry persistence tests for lifecycle events and correlated task records in packages/telemetry-spec/test/task-lifecycle.telemetry.test.ts
- [ ] T026 [P] [US2] Add integration test for decision and outcome retrieval in apps/http-service/test/get-decision.integration.test.ts

### Implementation for User Story 2

- [ ] T027 [P] [US2] Implement lifecycle event emitters for task_received, task_classified, route_decided, model_called, route_escalated, and task_finished in packages/telemetry-spec/src/events/*.ts and packages/telemetry-spec/src/emitters/otel-emitter.ts
- [ ] T028 [P] [US2] Implement task, decision, outcome, and telemetry repositories in apps/http-service/src/services/task-record-repository.ts and packages/telemetry-spec/src/persistence/postgres-telemetry-store.ts
- [ ] T029 [US2] Implement execution outcome classification for SUCCESS, INSUFFICIENT, UNCLEAR, UNROUTABLE, and FAILED in packages/policy-engine/src/services/outcome-classifier.ts and packages/core-domain/src/entities/execution-outcome.ts
- [ ] T030 [US2] Implement decision retrieval service and response projector in apps/http-service/src/services/get-decision-service.ts and apps/http-service/src/routes/get-decision.ts
- [ ] T031 [US2] Add correlated task_id and trace_id logging/span fields across intake, routing, and retrieval flows in apps/http-service/src/telemetry/request-tracing.ts and apps/http-service/src/telemetry/logger.ts

**Checkpoint**: User Stories 1 and 2 should both work independently, with inspectable records for every completed task.

---

## Phase 5: User Story 3 - Route by Task Differences (Priority: P2)

**Goal**: ModelRouter produces meaningfully different guidance for code generation, code modification, verification, documentation, and multi-step tasks.

**Independent Test**: Submit representative tasks for each task category and verify that classification, confidence, strategy, and escalation guidance differ in ways that reflect task type, context, risk, and budget.

### Tests for User Story 3

- [ ] T032 [P] [US3] Add unit tests for task classification and confidence scoring across all task categories in packages/policy-engine/test/task-classifier.test.ts
- [ ] T033 [P] [US3] Add integration test for differentiated routing outcomes across five task categories in apps/http-service/test/task-differentiation.integration.test.ts

### Implementation for User Story 3

- [ ] T034 [P] [US3] Implement task classifier and confidence scoring in packages/policy-engine/src/classifier/task-classifier.ts
- [ ] T035 [P] [US3] Implement strategy table and model tier mapping in packages/policy-engine/src/strategies/strategy-table.ts
- [ ] T036 [P] [US3] Implement escalation decider and retry-threshold logic in packages/policy-engine/src/escalation/escalation-decider.ts
- [ ] T037 [US3] Implement budget conflict detection and warning output in packages/policy-engine/src/strategies/budget-conflict-detector.ts
- [ ] T038 [US3] Add differentiated phase-1 policy configuration for CODE_GENERATION, CODE_MODIFICATION, VERIFICATION, DOCUMENTATION, and MULTI_STEP in packages/policy-engine/src/config/phase1-routing-policy.json
- [ ] T039 [US3] Integrate task-difference routing into route-task orchestration and reason generation in packages/policy-engine/src/services/route-task.ts and packages/policy-engine/src/services/decision-reasoner.ts

**Checkpoint**: User Story 3 should now demonstrate real task-aware routing value.

---

## Phase 6: User Story 4 - Preserve Stable Core Semantics (Priority: P2)

**Goal**: The same task produces equivalent core decision semantics regardless of whether it enters through HTTP, MCP, or Skill adapters.

**Independent Test**: Express the same task through HTTP, MCP, and Skill surfaces and verify equivalent normalized task meaning, routing decision semantics, and retrieval behavior.

### Tests for User Story 4

- [ ] T040 [P] [US4] Add adapter contract translation tests for MCP tools and Skill structured mode in packages/adapter-mcp/test/contract-translation.test.ts and packages/adapter-skill/test/contract-translation.test.ts
- [ ] T041 [P] [US4] Add cross-surface semantic equivalence integration test in apps/http-service/test/cross-surface-semantics.integration.test.ts

### Implementation for User Story 4

- [ ] T042 [P] [US4] Implement MCP tool handlers for route_task, get_decision, and get_evaluation_summary in packages/adapter-mcp/src/tools/route-task.ts, packages/adapter-mcp/src/tools/get-decision.ts, and packages/adapter-mcp/src/tools/get-evaluation-summary.ts
- [ ] T043 [P] [US4] Implement MCP request/response translators in packages/adapter-mcp/src/translators/task-intake-translator.ts and packages/adapter-mcp/src/translators/decision-response-translator.ts
- [ ] T044 [P] [US4] Implement Skill structured JSON and natural-language summary modes in packages/adapter-skill/src/modes/structured-json.ts, packages/adapter-skill/src/modes/natural-language-summary.ts, and packages/adapter-skill/src/translators/skill-translator.ts
- [ ] T045 [US4] Implement shared normalization helpers for cross-surface semantic equivalence in packages/core-domain/src/schemas/task-normalization.ts
- [ ] T046 [US4] Enforce adapter boundary rules and semantic parity assertions in packages/adapter-mcp/test/semantic-parity.test.ts and packages/adapter-skill/test/semantic-parity.test.ts

**Checkpoint**: User Story 4 should now prove that integration surface does not change core routing semantics.

---

## Phase 7: User Story 5 - Decide Whether Expansion Is Justified (Priority: P3)

**Goal**: Planners can run a representative benchmark set and determine whether the routing core justifies deeper investment or broader packaging.

**Independent Test**: Run the representative benchmark set, inspect evaluation records and summary output, and verify that the system supports a go / no-go / refine decision about expansion.

### Tests for User Story 5

- [ ] T047 [P] [US5] Add benchmark fixture validation tests for category coverage and reproducibility in packages/evaluation-kit/test/benchmark-fixtures.test.ts
- [ ] T048 [P] [US5] Add evaluation runner and A/B comparison regression tests with mock adapters in packages/evaluation-kit/test/evaluation-runner.test.ts and packages/evaluation-kit/test/compare-strategies.test.ts

### Implementation for User Story 5

- [ ] T049 [P] [US5] Create benchmark fixtures with at least 10 samples for each task category in packages/evaluation-kit/fixtures/benchmarks/*.json
- [ ] T050 [P] [US5] Implement evaluation run persistence and aggregate result storage in infra/postgres/migrations/0002_evaluation_runs.ts and packages/evaluation-kit/src/runner/evaluation-run-store.ts
- [ ] T051 [US5] Implement benchmark batch runner that produces EvaluationRecord outputs in packages/evaluation-kit/src/runner/run-benchmark.ts
- [ ] T052 [US5] Implement A/B strategy comparison and delta summary reporting in packages/evaluation-kit/src/comparison/compare-strategies.ts and packages/evaluation-kit/src/reports/evaluation-summary.ts
- [ ] T053 [US5] Implement evaluation summary service and HTTP route in apps/http-service/src/services/get-evaluation-summary-service.ts and apps/http-service/src/routes/get-evaluation-summary.ts
- [ ] T054 [US5] Wire evaluation summary support into the MCP adapter in packages/adapter-mcp/src/tools/get-evaluation-summary.ts and packages/adapter-mcp/src/translators/evaluation-summary-translator.ts

**Checkpoint**: User Story 5 should now support an initial evidence-based product planning decision.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Finish documentation, CI quality gates, and end-to-end validation across all stories.

- [ ] T055 [P] Document workspace usage, package boundaries, and validation flow in README.md and specs/001-phase1-core-routing/quickstart.md
- [ ] T056 [P] Enforce coverage thresholds and test commands in package.json, vitest.workspace.ts, and .github/workflows/ci.yml
- [ ] T057 Add OpenTelemetry metrics and task-level counters for task_total, task_success_rate, escalation_rate, avg_cost_per_task, and p95_latency in apps/http-service/src/telemetry/metrics.ts and packages/telemetry-spec/src/emitters/metrics-emitter.ts
- [ ] T058 Validate the full quickstart flow and capture the initial benchmark baseline in specs/001-phase1-core-routing/quickstart.md and packages/evaluation-kit/fixtures/benchmarks/README.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1: Setup** — no dependencies.
- **Phase 2: Foundational** — depends on Setup and blocks all user stories.
- **Phase 3: US1** — depends on Foundational only; this is the MVP.
- **Phase 4: US2** — depends on Foundational; can proceed in parallel with US1 once shared repositories and telemetry interfaces exist.
- **Phase 5: US3** — depends on Foundational; may build in parallel with US1/US2 but should merge after route-task orchestration exists.
- **Phase 6: US4** — depends on Foundational and the public route/decision flows established by US1 and US2.
- **Phase 7: US5** — depends on Foundational plus differentiated routing and telemetry from US2 and US3.
- **Phase 8: Polish** — depends on all selected stories being complete.

### User Story Dependencies

- **US1 (P1)**: Starts after Foundational; no dependency on other user stories.
- **US2 (P1)**: Starts after Foundational; independent value, but reuses task and decision records created by shared foundations.
- **US3 (P2)**: Starts after Foundational; enhances routing behavior without changing US1 contract semantics.
- **US4 (P2)**: Starts after US1/US2 establish stable core request and retrieval semantics.
- **US5 (P3)**: Starts after US2/US3 provide telemetry and differentiated routing needed for meaningful evaluation.

### Dependency Graph

- Setup → Foundational
- Foundational → US1
- Foundational → US2
- Foundational → US3
- US1 + US2 → US4
- US2 + US3 → US5
- US1 + US2 + US3 + US4 + US5 → Polish

### Within Each User Story

- Tests must be written before implementation tasks.
- Domain/config/schema work comes before orchestration.
- Orchestration comes before transport or adapter wiring.
- Story checkpoints must pass before declaring the story complete.

## Parallel Opportunities

- Setup tasks `T002`, `T003`, and `T004` can run in parallel after `T001` starts.
- Foundational tasks `T007` through `T014` can be split by package and executed in parallel.
- US1 tests `T017` and `T018` can run in parallel.
- US2 tests `T025` and `T026` can run in parallel; implementation tasks `T027` and `T028` can also run in parallel.
- US3 tasks `T034`, `T035`, and `T036` can run in parallel against shared policy configuration.
- US4 tasks `T042`, `T043`, and `T044` can run in parallel by adapter surface.
- US5 tasks `T047`, `T048`, `T049`, and `T050` can run in parallel across evaluation fixtures and persistence.
- Polish tasks `T055` and `T056` can run in parallel.

---

## Parallel Example: User Story 1

```text
T017 packages/compat-contracts/test/route-task.contract.test.ts
T018 apps/http-service/test/route-task.integration.test.ts
T020 packages/policy-engine/src/services/decision-reasoner.ts + packages/core-domain/src/entities/decision-reason.ts
T021 apps/http-service/src/services/task-intake-store.ts + packages/core-domain/src/entities/task.ts
T022 apps/http-service/src/routes/route-task.ts
```

## Parallel Example: User Story 2

```text
T025 packages/telemetry-spec/test/task-lifecycle.telemetry.test.ts
T026 apps/http-service/test/get-decision.integration.test.ts
T027 packages/telemetry-spec/src/events/*.ts + packages/telemetry-spec/src/emitters/otel-emitter.ts
T028 apps/http-service/src/services/task-record-repository.ts + packages/telemetry-spec/src/persistence/postgres-telemetry-store.ts
```

## Parallel Example: User Story 3

```text
T032 packages/policy-engine/test/task-classifier.test.ts
T033 apps/http-service/test/task-differentiation.integration.test.ts
T034 packages/policy-engine/src/classifier/task-classifier.ts
T035 packages/policy-engine/src/strategies/strategy-table.ts
T036 packages/policy-engine/src/escalation/escalation-decider.ts
```

## Parallel Example: User Story 4

```text
T040 packages/adapter-mcp/test/contract-translation.test.ts + packages/adapter-skill/test/contract-translation.test.ts
T041 apps/http-service/test/cross-surface-semantics.integration.test.ts
T042 packages/adapter-mcp/src/tools/*.ts
T043 packages/adapter-mcp/src/translators/*.ts
T044 packages/adapter-skill/src/modes/*.ts + packages/adapter-skill/src/translators/skill-translator.ts
```

## Parallel Example: User Story 5

```text
T047 packages/evaluation-kit/test/benchmark-fixtures.test.ts
T048 packages/evaluation-kit/test/evaluation-runner.test.ts + packages/evaluation-kit/test/compare-strategies.test.ts
T049 packages/evaluation-kit/fixtures/benchmarks/*.json
T050 infra/postgres/migrations/0002_evaluation_runs.ts + packages/evaluation-kit/src/runner/evaluation-run-store.ts
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational.
3. Complete Phase 3: User Story 1.
4. Validate the independent test for US1 through the HTTP route-task flow.
5. Stop and review whether the structured decision output is clear enough for external agents.

### Incremental Delivery

1. Build Setup + Foundational to stabilize the workspace, contracts, domain, and policy infrastructure.
2. Deliver US1 to prove external routing guidance.
3. Deliver US2 to make the hypothesis inspectable.
4. Deliver US3 to prove task-aware differentiation.
5. Deliver US4 to preserve stable semantics across surfaces.
6. Deliver US5 to decide whether Phase 2 expansion is justified.
7. Finish with Polish and quickstart validation.

### Suggested MVP Scope

- **Recommended MVP**: Phase 1 + Phase 2 + Phase 3 (US1 only)
- **Why**: This is the smallest slice that proves external agents can submit a task and receive clear, explainable routing guidance.
