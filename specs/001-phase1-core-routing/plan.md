# Implementation Plan: ModelRouter Phase 1 Core Specification

**Branch**: `[main]` | **Date**: 2026-04-26 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-phase1-core-routing/spec.md`

**Note**: This plan covers Phase 0 research and Phase 1 design artifacts for the reusable ModelRouter routing core.

## Summary

Build ModelRouter Phase 1 as a reusable TypeScript monorepo centered on a shared routing core, stable external contracts, measurable telemetry, and a benchmark-driven evaluation loop. The implementation keeps routing and escalation policy in core packages, exposes thin HTTP/MCP/Skill translation layers, persists comparable lifecycle records, and uses mockable provider adapters so the team can verify whether task-aware routing improves the cost-quality tradeoff before expanding product surfaces.

## Technical Context

**Language/Version**: TypeScript 5.x with strict mode, running on Node.js 22 LTS  
**Primary Dependencies**: pnpm workspaces, tsup, Fastify 5.x, `@fastify/type-provider-typebox`, TypeBox, zod, OpenTelemetry SDK, PostgreSQL 17, Redis 7, node-pg-migrate, Vitest, pino, Changesets  
**Storage**: PostgreSQL 17 (`tasks`, `routing_decisions`, `execution_outcomes`, `telemetry_events`, `evaluation_runs`) and Redis 7 for 1-hour routing-decision cache reuse  
**Testing**: Vitest for unit, contract, integration, and evaluation tests with mock model adapters only  
**Target Platform**: Node.js monorepo packages and a thin HTTP service consumed by external AI agents and adapter surfaces  
**Project Type**: pnpm monorepo with shared domain, policy, telemetry, evaluation, adapter, and transport packages  
**Performance Goals**: Core routing decisions p95 ≤ 250 ms without external model calls; HTTP route-task response p95 ≤ 400 ms for non-execution routing requests; benchmark evaluation of 50 representative tasks completes within 10 minutes using mocks; 100% of accepted tasks emit the standard telemetry lifecycle events  
**Constraints**: No `any`; adapters contain no routing business logic; routing and escalation rules must be data-driven from versioned JSON/YAML policy files; unified JSON error envelope with no internal stack traces; tests cannot call real model APIs; only `RoutingDecision` may be cached; dependency direction must remain adapter → contracts → core and policy → core with no reverse coupling  
**Scale/Scope**: Phase 1 covers one reusable routing core, one thin HTTP service, two external adapters (MCP and Skill), one provider abstraction layer with mock-capable adapters, five task categories, six standard telemetry events, and a frozen benchmark set of at least 50 tasks (10 per category)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-Phase 0 Gate Review

- **I. Problem-First, Not Stack-First** — **PASS**: The plan exists to test whether routing reduces cost without unacceptable quality loss. Stack choices are constrained to support measurement and remain reversible.
- **II. Core-First, Adapter-Second** — **PASS**: Business policy lives in `core-domain`, `policy-engine`, telemetry, and evaluation layers. MCP, Skill, and HTTP remain translation layers only.
- **III. Interoperability Before Product Shell** — **PASS**: Phase 1 defines stable contracts and reusable core semantics before any IDE or CLI packaging.
- **IV. Measurable Cost Reduction Is a Release Gate** — **PASS**: Standard events, evaluation records, benchmark runs, and A/B comparisons are built into the design.
- **V. Evaluation Before Expansion** — **PASS**: The plan requires representative benchmark coverage for code generation, code modification, verification/review, documentation, and multi-step tasks.
- **VI. Phased Delivery and Reversible Decisions** — **PASS**: Provider adapters are interface-first and mockable, policies are data-driven, and package boundaries are reversible without product-shell lock-in.

### Post-Phase 1 Design Re-check

- **PASS**: `research.md` documents reversible architectural decisions and explicit alternatives.
- **PASS**: `data-model.md` defines shared core entities, lifecycle state transitions, and evaluation records independent of surface adapters.
- **PASS**: `contracts/` freezes a minimal external contract line and adapter semantics.
- **PASS**: `quickstart.md` keeps validation centered on contracts, telemetry, and benchmark evidence rather than product packaging.

## Project Structure

### Documentation (this feature)

```text
specs/001-phase1-core-routing/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── core-routing-contract.md
│   └── adapter-tools.md
└── tasks.md
```

### Source Code (repository root)

```text
apps/
└── http-service/
    ├── src/
    │   ├── routes/
    │   ├── services/
    │   ├── errors/
    │   └── telemetry/
    └── test/

packages/
├── core-domain/
│   ├── src/
│   │   ├── entities/
│   │   ├── enums/
│   │   ├── state-machines/
│   │   └── schemas/
│   └── test/
├── compat-contracts/
│   ├── src/
│   │   ├── requests/
│   │   ├── responses/
│   │   ├── errors/
│   │   └── versions/
│   └── test/
├── policy-engine/
│   ├── src/
│   │   ├── classifier/
│   │   ├── strategies/
│   │   ├── escalation/
│   │   └── config/
│   └── test/
├── telemetry-spec/
│   ├── src/
│   │   ├── events/
│   │   ├── emitters/
│   │   ├── persistence/
│   │   └── spans/
│   └── test/
├── evaluation-kit/
│   ├── src/
│   │   ├── runner/
│   │   ├── comparison/
│   │   └── reports/
│   ├── fixtures/
│   │   └── benchmarks/
│   └── test/
├── adapter-mcp/
│   ├── src/
│   │   ├── tools/
│   │   └── translators/
│   └── test/
├── adapter-skill/
│   ├── src/
│   │   ├── modes/
│   │   └── translators/
│   └── test/
└── model-provider/
    ├── src/
    │   ├── ports/
    │   ├── openai-compatible/
    │   ├── anthropic/
    │   ├── google/
    │   └── mocks/
    └── test/

infra/
└── postgres/
    └── migrations/
```

**Structure Decision**: Use a monorepo with one shared routing core and thin transport/adapter edges. `core-domain`, `policy-engine`, `telemetry-spec`, and `evaluation-kit` hold the reusable Phase 1 value. `compat-contracts` defines stable external schemas. `adapter-mcp`, `adapter-skill`, and `apps/http-service` remain protocol or transport shells only. `model-provider` isolates the execution port and mock adapters so evaluation and tests remain provider-neutral.

## Complexity Tracking

No constitution violations require justification in this plan. The package split is intentional to preserve dependency direction, protocol neutrality, and reversibility.
