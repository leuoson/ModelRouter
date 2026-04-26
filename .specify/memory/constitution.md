<!--
SYNC IMPACT REPORT
Version change: [TEMPLATE] → 1.0.0
Added sections:
  - I. Problem-First, Not Stack-First (new)
  - II. Core-First, Adapter-Second (new)
  - III. Interoperability Before Product Shell (new)
  - IV. Measurable Cost Reduction Is a Release Gate (new)
  - V. Evaluation Before Expansion (new)
  - VI. Phased Delivery and Reversible Decisions (new)
  - Product and Architecture Constraints (new)
  - Development Workflow and Quality Gates (new)
  - Governance (new)
Modified principles: none (initial fill)
Removed sections: none
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ Constitution Check gate is per-feature; no structural update needed
  - .specify/templates/spec-template.md ✅ No constitution-driven mandatory sections added
  - .specify/templates/tasks-template.md ✅ Phased task structure consistent with Principle VI
Follow-up TODOs: none — all placeholders resolved
-->

# ModelRouter Constitution

## Core Principles

### I. Problem-First, Not Stack-First

ModelRouter MUST first prove that routing and orchestration can reduce cost without unacceptable quality
loss before choosing a fixed implementation stack.

All design decisions MUST answer three questions:

- Does it reduce total token cost?
- Does it preserve or improve task success quality?
- Can it be measured and compared objectively?

No irreversible stack decision, IDE packaging decision, or CLI productization decision may be made before
the project has a validated routing hypothesis and a usable evaluation loop.

### II. Core-First, Adapter-Second

ModelRouter MUST be designed as one shared core with multiple integration surfaces rather than as separate
products from the beginning.

The project core MUST contain:

- task understanding and normalization
- routing policy and escalation policy
- evaluation logic
- telemetry and cost accounting
- shared contracts

MCP and Skill integrations MUST be treated as adapters around the same core. Adapters MUST NOT contain
business policy that duplicates or overrides core routing logic except for protocol-specific translation.

### III. Interoperability Before Product Shell

ModelRouter MUST prioritize being usable by other AI agents before building its own IDE or CLI shell.

The project MUST first expose capabilities through stable, minimal, reusable contracts that other agents
can consume. Initial integration targets are:

- MCP-compatible tool access
- Skill-style workflow or prompt integration
- Future external automation surfaces

IDE or CLI experiences MAY be built later, but only after the shared contracts, evaluation workflow, and
telemetry are stable enough to reuse unchanged.

### IV. Measurable Cost Reduction Is a Release Gate

No routing strategy may be considered successful unless it is backed by data.

Every meaningful workflow MUST be observable through structured events that allow the team to compare:

- cost per task
- task success rate
- escalation rate
- latency distribution
- retry frequency
- human intervention rate when available

A new routing rule, escalation heuristic, or model policy MUST define its expected impact and how that
impact will be measured before implementation begins.

### V. Evaluation Before Expansion

ModelRouter MUST validate decisions using a controlled benchmark and review loop before expanding model
coverage, integration breadth, or product surface.

The project MUST maintain a representative task set covering at least:

- code generation
- code modification
- verification or review
- documentation-oriented tasks
- multi-step agent tasks when available

Any expansion to new models, new adapters, or new orchestration features MUST be evaluated against
existing baselines. If the project cannot measure whether a change improves cost-quality tradeoffs, that
change MUST be considered unfinished.

### VI. Phased Delivery and Reversible Decisions

Development MUST proceed in reversible stages with explicit validation between stages.

The preferred delivery sequence is:

1. Define shared contracts and event schema
2. Build routing and telemetry core
3. Expose MCP integration
4. Expose Skill integration
5. Validate with real agent usage
6. Only then consider IDE and CLI packaging

Large product moves MUST be justified by evidence gathered from earlier stages. Where uncertainty is high,
designs MUST prefer reversibility, small scope, and clear rollback paths.

## Product and Architecture Constraints

ModelRouter exists to optimize AI coding workflows through model specialization, task-aware routing, and
budget-aware escalation. The following constraints apply at all times:

- The project MUST remain model-provider-neutral at the contract level.
- The project MUST separate task description from model selection policy.
- The project MUST support low-cost-first execution with optional escalation to stronger or more
  expensive models.
- The project MUST preserve compatibility with external agents through stable schemas rather than
  provider-specific prompt assumptions.
- The project MUST avoid requiring a proprietary client shell for core value delivery.
- The project MUST treat context reduction, caching, routing, and verification as first-class
  optimization levers.
- The project MUST document all assumptions used to classify tasks or select escalation targets.
- Security-sensitive, high-risk, or low-confidence tasks SHOULD be eligible for stronger verification
  paths, and the conditions for that path MUST be defined explicitly.

## Development Workflow and Quality Gates

All new work MUST begin from a specification of:

- the user or agent capability being added
- the contract surface affected
- the telemetry events required
- the evaluation method for success or failure

Before implementation begins, the team MUST identify:

- who will consume the capability
- what input and output contract is expected
- what data will be collected
- what baseline will be used for comparison

Quality gates for feature completion:

- contract is defined or updated
- telemetry events are defined and emitted
- benchmark or evaluation path exists
- cost and quality expectations are documented
- adapter behavior is consistent with core behavior
- change is reversible or rollback is documented

Work that skips measurement, shared contracts, or evaluation MAY be explored as a prototype, but MUST NOT
be treated as production-ready capability.

## Governance

This constitution overrides ad hoc implementation preference when conflicts arise between speed and
architectural integrity.

Governance rules:

- All major design proposals MUST be checked against these principles.
- Any proposal to choose a fixed stack early, split the project prematurely, or build IDE/CLI before
  validating the shared core MUST include written justification and explicit exception approval.
- Amendments to this constitution MUST document: what changed, why the previous rule is no longer
  sufficient, and what migration or transition impact follows.
- Principle changes that alter project direction or sequencing MUST trigger a MINOR or MAJOR version bump.
- Clarifications that do not change project behavior MAY use a PATCH version bump.
- Compliance review MUST happen during planning, not only after implementation.

**Version**: 1.0.0 | **Ratified**: 2026-04-26 | **Last Amended**: 2026-04-26
