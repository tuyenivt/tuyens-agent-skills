# Tuyen's Agent Skills - Architecture

Stack-agnostic architecture plugin for Claude Code, for architects, tech leads, and on-call responders. Covers the pipeline from requirements analysis through design and build planning, plus live incident response: requirements analysis (a PRD checked against itself and the current system before design), system design (bundling API contract design and C4 diagrams into the same workflow), reviewer-facing design briefs that exist to win an epic's approval, stakeholder briefs that tell the people a change affects what changes for them, migration planning (monolith decomposition, microservices consolidation, legacy modernization, zero-downtime schema change), dependency upgrade assessment, design-to-tasks breakdown, and the live incident lifecycle (alert triage, security signal triage, root-cause analysis). Every design and planning workflow doubles as a review workflow - pass an existing artifact and you get a severity-tagged review (Blocker / Major / Minor / Nit) with an Approve / Approve-with-changes / Needs-rework verdict. The stakeholder brief is the exception: it has no review mode, and its Update Mode checks a shared brief against the design instead.

Post-incident write-ups and release notes are intentionally out of scope: both follow a company-specific format, so the plugin supplies their inputs (confirmed root cause, blast radius, risk classification) rather than a competing template.

## Agents

Stack-agnostic by design - the agents name patterns and boundaries, never a framework. For stack-specific design, use the matching stack plugin's architect. The architect owns the system; the planner owns the plan to build it; the responder owns the live incident lifecycle.

| Agent                  | Description                                                                                                                                                     | Drives                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| architecture-architect | Design authority: requirements analysis, system design, reviewer-facing design briefs, stakeholder briefs, and migration planning (decomposition, consolidation, modernization, schema change) - authoring and review. | `task-analyze-requirements`, `task-design-architecture`, `task-design-brief`, `task-design-stakeholder-brief`, `task-migrate-architecture` |
| architecture-planner   | Delivery planner: design-to-task-graph breakdown and dependency upgrade assessment (effort, Go/No-Go) - authoring and review.                               | `task-breakdown-design`, `task-dependency-upgrade`      |
| oncall-responder       | Incident responder / SRE walking the live incident lifecycle: alert and security-signal triage and routing, containment-first root-cause analysis.          | `task-oncall-triage`                                    |

## Workflow Skills

Workflow skills (`task-*`) for requirements analysis, architecture design, re-architecture, and delivery planning. Invoked as slash commands.

| Skill                               | Description                                                                                                                                                                                                                                                                          |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `task-analyze-requirements`         | Analyze a PRD, epic, or ticket against itself and the current system before design: a requirement register with stable `R<n>` IDs and acceptance checks, ambiguity, conflicts with current rules and contracts, missing cases, infeasible asks with the achievable frontier, design consequences, and questions for the requester with a recommended answer each. Returns a Ready / Ready with defaults / Not ready verdict and a handoff to design. |
| `task-design-architecture`          | Design or review system architecture in a single workflow: boundaries, failure containment, entity model and data consistency, observability, performance, deployment, trade-offs, guardrails and verification plan, API contracts (REST/RFC 9457), and C4 and ER diagrams (Mermaid). Supports `quick`, `standard`, `deep` depths. |
| `task-design-brief`                 | Design an epic as a two-page, diagram-first brief written to win approval: problem, approach, change inventory, reviewer-framed risk, rollout and back-out, and the decisions being asked for. Calibrates to the reviewer's architecture and domain fluency and follows a company template when one exists. Review Mode returns a soundness verdict plus a separate approval-readiness verdict. |
| `task-design-stakeholder-brief`     | Render an existing design as a short document for the people the change affects - client, product and project managers, partner teams, operators: what changes for each party, the integration contract from the integrating party's side, and what each one does. Written to be safe to share outside the company; gaps in the design, open points stated as settled, and withheld items are reported to the author, never written into the file. Update Mode follows a changed design while keeping the author's hand edits. |
| `task-migrate-architecture`         | Plan or review a migration between two system states, selected by shape: **Decompose** (monolith to services), **Consolidate** (merge over-split services), **Modernize** (legacy stack migration), **Schema** (zero-downtime schema change - expand-contract, lock risk, backfill). Supports `quick`, `standard`, `deep` depths. |
| `task-dependency-upgrade`                 | Plan or review a library or platform upgrade - changelog analysis, breaking change detection, compatibility conflicts, effort estimate (S/M/L/XL), and Go/No-Go.                                                                                                                    |
| `task-breakdown-design`             | Break a system design (HLD/LLD, ideally a `task-design-architecture` proposal) into an implementable task graph - phases, dependency order, critical path, sizing, scope-creep flags - or review a breakdown someone else authored (severity-tagged findings and a verdict).        |
| `task-oncall-triage`                | Triage an incoming alert, security signal, ticket, or symptom in two phases: a fast provisional First Look (work type, severity, immediate action), then a deep-pass subagent that runs the routed workflow and confirms or overturns it.                                                             |

The design pipeline: `task-analyze-requirements` checks the PO's requirements against the current system and sends the open questions back, `task-design-architecture` produces the design and `task-breakdown-design` turns it into a task graph (or, in review mode, critiques a graph someone else wrote). `task-design-brief` is an alternative to `task-design-architecture`, not a step after it - same analysis, a two-page reviewer-facing document instead of a twelve-section record. Pick by who consumes the artifact: an architecture board, compliance file, or cross-team contract needs the record; an approver who has to sign off needs the brief. Either one feeds `task-breakdown-design`. Once a design exists, `task-design-stakeholder-brief` renders it for the people it affects, who act on the change and approve nothing. The requirement IDs carry through: design sections and tasks cite `R<n>`, and the analysis file is the code review's `--req` source after the build. `task-migrate-architecture` covers the other direction - moving an existing system to a new state rather than designing a new one. All target the architect or tech lead who owns the build. `task-oncall-triage` covers live incident work - triage, route, and drive to a confirmed root cause.

## Atomic Skills

Atomic skills provide focused, reusable patterns. Hidden from the slash menu (`user-invocable: false`) and referenced only by workflow skills.

| Skill                           | Description                                                                                                                  | Composed By                                                                                  |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `system-boundary-design`        | Formal boundary modeling for module and service decomposition                                                                | `task-design-architecture`, `task-migrate-architecture`, `task-analyze-requirements`         |
| `strangler-fig-pattern`         | Strangler fig migration pattern - incremental traffic routing from legacy to new system with coexistence phases              | `task-migrate-architecture`                                                                  |
| `architecture-capacity`         | Throughput estimation, scaling analysis, and bottleneck prediction                                                           | `task-design-architecture`                                                                   |
| `backend-caching`               | Caching strategy, invalidation, stampede protection, key design, TTL sizing, and response payload shaping. Adapts to the detected stack. | `task-design-architecture`                                                                   |
| `architecture-review-lens`      | Review lens for architecture artifacts - severity taxonomy, completeness audit, consistency check, assumptions audit, criteria scoring, verdict | `task-design-architecture`, `task-design-brief`, `task-migrate-architecture`, `task-dependency-upgrade` in their Review Mode |
| `design-audience-calibration`   | Calibrate a design doc to its reviewer - architecture and domain fluency axes set vocabulary, glossing, diagram density, and appendix policy | `task-design-brief`, `task-design-architecture`, `task-analyze-requirements`                  |
| `design-reference-pattern`      | Extract a design-doc house pattern from a company template or approved prior design - section skeleton, depth, diagram and metadata conventions | `task-design-brief`, `task-design-architecture`, `task-migrate-architecture`                  |
| `architecture-data-consistency` | Consistency strategy across data boundaries - strong vs eventual, outbox, saga, compensation, schema evolution               | `task-design-architecture`, `task-migrate-architecture`, `incident-root-cause`, `task-analyze-requirements` |
| `requirements-analysis`         | Requirement register with stable IDs and acceptance checks; ambiguity, conflict, completeness, and feasibility patterns; impact-keyed severity | `task-analyze-requirements`                                                                  |
| `oncall-investigate`            | Structured investigation for non-incident oncall work - support tickets, operational questions, unexpected behavior, performance concerns | `task-oncall-triage`                                                             |
| `incident-root-cause`           | Active production incident investigation with blast radius assessment and containment-first analysis                         | `task-oncall-triage`                                                                         |
| `security-signal-triage`        | Security signal investigation - confirm the indicator, map affected resources, success vs attempt, reversibility-ordered containment by owner, escalation floor | `task-oncall-triage`                                                              |
| `log-analysis`                  | Structured log analysis - time-window isolation, correlation ID tracing, frequency analysis, and healthy/unhealthy comparison | `oncall-investigate`                                                                        |
| `root-cause-hypothesis`         | Generate ranked root cause hypotheses with confidence levels and evidence                                                    | `incident-root-cause`                                                                        |
| `ops-observability-fetch`       | Fetch evidence (issues, metrics, logs, traces, deploys, monitors, security signals) from Sentry/Datadog/Honeycomb MCP; paste-mode fallback | `task-oncall-triage`, `oncall-investigate`, `incident-root-cause`, `log-analysis`, `security-signal-triage` |

## Core Atomics Used

The architecture workflow skills compose with these core atomics via `Use skill:`:

- `nfr-specification` - elicit and structure NFRs from business context into measurable SLOs and constraints
- `tradeoff-analysis` - structured architectural decision and trade-off documentation
- `architecture-guardrail` - layer violation and boundary erosion detection
- `ops-engineering-governance` - engineering process and guardrail evolution
- `review-blast-radius` - failure propagation and change impact scope
- `ops-failure-classification` - classify production failures by type and layer
- `failure-propagation-analysis` - trace failure paths across boundaries
- `ops-observability` - structured logging, metrics, and distributed tracing
- `ops-resiliency` - circuit breakers, retries, timeouts, bulkheads
- `backend-idempotency` - idempotency key pattern for safe retries
- `ops-release-safety` - rollout, rollback, and deployment risk patterns
- `ops-backward-compatibility` - API and data contract compatibility
- `dependency-impact-analysis` - deployment ordering and dependency impact
- `backend-db-migration` - migration sequencing, reverse-migration availability, and rollback
- `backend-db-indexing` - database index strategy and query optimization
- `architecture-concurrency` - threading models and synchronization
- `stack-detect` - project tech stack detection
- `backend-api-guidelines` - REST API design conventions (HTTP methods, RFC 9457 errors, pagination, idempotency)
- `review-change-risk` - pre-implementation risk classification
- `ops-feature-flags` - feature flag lifecycle, gradual rollout, and cleanup
- `review-pr-risk` - score a triggering PR change during incident root-cause analysis

## Skill Dependency Index

### Workflow -> Atomics

| Workflow                            | Atomic Skills Used                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `task-analyze-requirements`         | `stack-detect`, `requirements-analysis`, `design-audience-calibration`, `review-blast-radius` (always); `nfr-specification`, `system-boundary-design`, `architecture-data-consistency`, `ops-backward-compatibility` (signal-triggered) |
| `task-design-architecture`          | `nfr-specification`, `architecture-review-lens` (review mode), `system-boundary-design`, `tradeoff-analysis`, `stack-detect`, `architecture-guardrail`, `review-blast-radius`, `architecture-data-consistency`, `backend-idempotency`, `backend-caching`, `ops-resiliency`, `ops-failure-classification`, `failure-propagation-analysis`, `ops-observability`, `backend-db-indexing`, `architecture-capacity`, `ops-release-safety`, `dependency-impact-analysis`, `architecture-concurrency`, `ops-engineering-governance`, `backend-api-guidelines`, `ops-backward-compatibility`, `design-audience-calibration` and `design-reference-pattern` (when a reviewer profile or reference doc is supplied) |
| `task-design-brief`                 | `stack-detect`, `design-audience-calibration`, `design-reference-pattern`, `review-blast-radius`, `tradeoff-analysis`, `ops-release-safety` (always); `backend-db-migration`, `ops-backward-compatibility`, `system-boundary-design`, `architecture-data-consistency`, `backend-idempotency`, `ops-resiliency`, `failure-propagation-analysis`, `dependency-impact-analysis`, `ops-feature-flags`, `nfr-specification`, `ops-observability` (signal-triggered); `architecture-review-lens` (review mode) |
| `task-design-stakeholder-brief`     | None - it renders an existing design and runs no analysis |
| `task-migrate-architecture`         | `stack-detect`, `design-reference-pattern` (when a reference doc is supplied), `system-boundary-design`, `strangler-fig-pattern`, `architecture-guardrail`, `architecture-data-consistency`, `tradeoff-analysis`, `review-change-risk`, `backend-db-migration`, `backend-db-indexing`, `backend-idempotency`, `ops-backward-compatibility`, `review-blast-radius`, `dependency-impact-analysis`, `failure-propagation-analysis`, `ops-resiliency`, `ops-observability`, `ops-release-safety`, `ops-feature-flags`, `architecture-review-lens` (review mode) |
| `task-dependency-upgrade`                 | `stack-detect`, `ops-backward-compatibility`, `review-blast-radius`, `ops-release-safety`, `dependency-impact-analysis`, `architecture-review-lens` (review mode)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `task-breakdown-design`             | `stack-detect`, `backend-db-migration`, `ops-backward-compatibility`, `dependency-impact-analysis`, `ops-feature-flags`, `review-blast-radius`, `review-change-risk` (breakdown mode); `stack-detect`, `review-blast-radius`, `ops-backward-compatibility`, `backend-db-migration`, `ops-feature-flags` (review mode)                                                                                                                                                                                                                                                                                                                                                                                                          |
| `task-oncall-triage`                | `security-signal-triage`, `oncall-investigate`, `incident-root-cause`, `ops-observability-fetch`, `stack-detect`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

## Usage Examples

**Check a PRD before designing (questions back to the PO):**

```
/task-analyze-requirements
PRD: docs/prd/split-shipments.md
Current system: tmp/onboard-report.md
Requester: PdM, Fulfilment
```

The current-system input is optional; a `task-onboard` report or a readable codebase lets findings cite real states, rules, and contracts, and lets a question be settled by an existing precedent instead of being asked. Re-run with the prior analysis and the requester's answers to close findings; IDs stay stable. Pass the result to `/task-design-architecture` or `/task-design-brief` as `Requirements analysis:`.

**Design a new system architecture (system design + API contracts + diagrams in one output):**

```
/task-design-architecture
Feature: Order payment flow with Stripe integration
Requirements: Handle 500 RPS, zero-downtime deploys, PCI compliance
```

`task-design-architecture` produces all 12 sections at `standard` depth: problem framing, boundaries, components, entity model and data/consistency, failure modes, observability, capacity, deployment, trade-offs, guardrails and verification plan, **API contracts** (endpoint table, RFC 9457 errors, idempotency, multi-tenancy, backward compatibility), and **diagrams** (C4 Container always; sequence/data-flow/deployment/entity-relationship when applicable).

**Get an epic approved (two-page brief, calibrated to the reviewer):**

```
/task-design-brief
Epic: Send order confirmations by SMS as well as email
Current system: Rails monolith, orders table, nightly settlement job reads orders.status
Reviewer: promoted-from-dev team lead, 9 years on this system, no architecture background
Reference: docs/design-template.md
```

The reviewer profile is optional and takes two axes, each `High` or `Low` - architecture fluency and domain fluency. Unstated, it assumes Architecture: Low, Domain: High (the long-tenure approver) and says so on the document's first line. The reference doc is optional too; supply a company template, an already-approved design, or neither.

Instead of passing `Reference:` every time, put the pointers in the consuming project's `CLAUDE.md`:

```markdown
## Design Docs

Template: docs/design-template.md
Reference: docs/designs/2026-04-payments-split.md
Approver: Platform Lead
```

**Tell the people a change affects what changes for them (short, safe to share):**

```
/task-design-stakeholder-brief
Design: docs/designs/order-sms-brief.md
Parties: Fulfilment partner team (integrates), Support desk (operates), Client PM (follows)
```

The design is required - a `task-design-brief`, a `task-design-architecture` proposal, or any HLD; the workflow renders it and designs nothing. Parties are optional and are derived from the design when unnamed. Add `Reference:` with a company template for this kind of document and its headings replace the built-in ones. The response lists what to confirm before sending (open points the document states as settled), what a party needs that the design does not state, and what was withheld. Pass the design again with the shared file to update it after the design changes, or to check it before sending.

**Review someone else's artifact (works on every workflow):**

Pass an existing artifact and the workflow switches to Review Mode automatically. Output: severity-tagged findings (Blocker / Major / Minor / Nit), completeness audit, internal-consistency check, assumptions audit, criteria scoring, questions for the author, and a verdict.

```
/task-design-architecture
[paste a design doc, OpenAPI spec, or proposal here]

/task-migrate-architecture
[paste someone's decomposition, consolidation, modernization, or migration plan]

/task-dependency-upgrade
[paste someone's upgrade assessment]

/task-design-brief
[paste a brief - a colleague's, or your own draft before you send it]
```

`task-design-brief` adds a second verdict on top of the shared one: an approval-readiness call (`Ready to send` / `Send with fixes` / `Not ready`) listing what the reviewer will trip on, phrased as the objections they would raise. Run it on your own draft to find them before the reviewer does.

**Compare two competing architecture proposals:**

```
/task-design-architecture
[paste Proposal A]
---
[paste Proposal B]
```

**Plan a migration:** one workflow, four shapes. The shape is detected from the request; state it explicitly to override.

```
/task-migrate-architecture
System: E-commerce monolith (Java/Spring Boot), 200k LOC, shared PostgreSQL database
Driver: Teams stepping on each other during deploys, order processing can't scale independently
```

```
/task-migrate-architecture
Services: UserService, ProfileService, PreferenceService, AuthService (4 services, 1 team)
Driver: 15 sync calls per login request, distributed monolith, all share the same DB
```

```
/task-migrate-architecture
System: PHP 5.6 monolith on Apache, custom MVC framework, MySQL with stored procedures
Driver: Can't hire PHP 5.6 developers, no community support, scaling ceiling at 200 RPS
```

```
/task-migrate-architecture
Change: Rename user_id column to account_id across orders table (50M rows, multi-service)
Database: PostgreSQL
Deployment: Rolling, zero-downtime required
```

**Assess a dependency upgrade:**

```
/task-dependency-upgrade
Upgrade: Spring Boot 3.3 -> 3.5
```

**Break a system design into an engineering task graph (or review a breakdown):**

`task-breakdown-design` is dual-mode. Paste a design to get a task graph; paste an authored task plan to get a severity-tagged review of it.

```
/task-breakdown-design
[paste a task-design-architecture proposal, HLD, or LLD here]

/task-breakdown-design
[paste an authored task plan; optionally include the design it implements]
```

**Triage an alert, ticket, or symptom:**

```
/task-oncall-triage
[paste the alert, security signal, ticket, Slack message, stack trace, or Sentry/Datadog URL to triage]
```
