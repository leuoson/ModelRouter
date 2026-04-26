# Phase 0 Research — ModelRouter Phase 1 Core Specification

## Decision 1: Use a layered monorepo with a reusable routing core
- **Decision**: Structure Phase 1 as a pnpm monorepo with `core-domain`, `compat-contracts`, `policy-engine`, `telemetry-spec`, `evaluation-kit`, `adapter-mcp`, `adapter-skill`, and a thin HTTP service layer.
- **Rationale**: This preserves a shared core while keeping transport and adapter logic outside business policy, which matches the constitution's core-first and interoperability-first requirements.
- **Alternatives considered**:
  - Single package: simpler to start, but weakens dependency boundaries and makes adapter drift more likely.
  - Separate products per surface: conflicts with the requirement for one reusable core.

## Decision 2: Keep internal domain schemas and external contracts separate
- **Decision**: Use `zod` schemas and exported TypeScript types for internal domain entities, while exposing external request/response contracts through `TypeBox`/JSON Schema in `compat-contracts`.
- **Rationale**: Internal models need strong semantic validation and invariants; external consumers need stable JSON-schema-driven contracts for Fastify and adapter interoperability.
- **Alternatives considered**:
  - One schema system for everything: simpler initially, but tends to mix domain semantics with transport concerns.
  - Transport-first schemas driving the core domain: increases risk of protocol-specific leakage into the routing core.

## Decision 3: Keep all routing and escalation policy data-driven
- **Decision**: Store classification thresholds, routing strategy tables, retry limits, and escalation triggers in versioned JSON policy files loaded by `policy-engine`.
- **Rationale**: Phase 1 is about validating whether routing rules improve cost-quality tradeoffs. Data-driven policy is easier to inspect, compare, tune, and benchmark than hardcoded control flow.
- **Alternatives considered**:
  - Hardcoded `if/else` rules in services: fast to prototype, but weak for auditability and A/B comparison.
  - A full external rules engine: more flexible, but too much complexity for Phase 1.

## Decision 4: Persist only domain-level telemetry events, not full trace exhaust
- **Decision**: Emit OpenTelemetry spans for runtime observability, but persist only standardized domain lifecycle events to PostgreSQL in `telemetry_events`.
- **Rationale**: Phase 1 needs auditable, comparable records for evaluation, not a high-volume trace warehouse. This keeps the evaluation loop focused and storage costs predictable.
- **Alternatives considered**:
  - Persist all spans and span events: richer debugging detail, but too noisy for evaluation and expensive to store.
  - Persist only final task outcomes: too little detail to explain routing decisions or escalation behavior.

## Decision 5: Cache routing decisions only, never execution outcomes
- **Decision**: Use Redis to cache `RoutingDecision` by a normalized task fingerprint for one hour, and never reuse `ExecutionOutcome` from cache.
- **Rationale**: Routing decisions are comparatively stable for semantically equivalent tasks; execution outcomes depend on transient context, retries, and provider behavior, so reusing them would distort evaluation.
- **Alternatives considered**:
  - Cache both decisions and outcomes: higher reuse, but unacceptable risk of stale or misleading results.
  - Disable cache entirely: safer, but prevents validation of caching as a cost-reduction lever.

## Decision 6: Detect budget-risk conflicts explicitly rather than silently degrading quality
- **Decision**: When `budget_policy` requests the economy path but `risk_level` is `CRITICAL`, surface a conflict warning and require explicit escalation semantics in the decision result.
- **Rationale**: Silent cost-first degradation would violate the constitution's quality and measurability gates. Explicit conflict handling makes tradeoffs observable and reviewable.
- **Alternatives considered**:
  - Always obey budget: cheaper, but unsafe for high-risk tasks.
  - Always override budget on risk: safer, but obscures caller intent and reduces evaluation clarity.

## Decision 7: Freeze a small public contract surface for Phase 1
- **Decision**: Publish a narrow contract line centered on `TaskIntakeRequest`, `RoutingDecisionResponse`, `ErrorResponse`, decision lookup, and evaluation summary under contract version `v1alpha1`.
- **Rationale**: Phase 1 needs stable semantics for external agents without overcommitting to a large surface area before evaluation proves the approach.
- **Alternatives considered**:
  - Large contract set from the beginning: increases maintenance and slows iteration.
  - No explicit contract versioning: makes compatibility and adapter evolution ambiguous.

## Decision 8: Evaluate with a frozen representative benchmark and mock model adapters
- **Decision**: Maintain benchmark fixtures with at least 10 samples per task category and run evaluation and A/B comparison only against mock provider adapters in automated tests.
- **Rationale**: Controlled, repeatable evaluation is required to judge whether routing improves the cost-quality tradeoff. Mock adapters keep results stable and prevent test cost drift.
- **Alternatives considered**:
  - Rely on live model APIs: more realistic, but too variable and expensive for repeatable regression testing.
  - Evaluate only manually: insufficient coverage and weak comparability.
