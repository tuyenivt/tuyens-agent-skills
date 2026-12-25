---
name: task-design-architecture
description: "Design or review architecture: boundaries, failures, consistency, trade-offs, deployment, guardrails, API contracts (RFC 9457), C4 diagrams."
agent: architecture-architect
metadata:
  category: architecture
  tags: [architecture, design, system-design, trade-offs, risk-analysis]
  type: workflow
user-invocable: true
---

> **Behavioral directive:** Load `Use skill: behavioral-principles` before executing this workflow. These rules govern every step that follows. Then load `Use skill: stack-detect` - the detected stack shapes Sections 3 through 7, 10 and 11 (caching, resiliency, indexing engine, concurrency runtime, observability, capacity, guardrail vocabulary, compatibility, API conventions); when no project context exists, use the stack stated in the request. If a delegated skill is unavailable (standalone use), apply the section's inline instructions on judgment and say so - in New Design Mode as a Section 1 Assumptions item naming the skill and the section it would have shaped, in Review Mode in the lens's Review Context. Delegated skills supply analysis method, not structure: this skill's output contract is the only one - absorb their findings into its sections and never emit their own Output blocks. Two exceptions: Review Mode emits `architecture-review-lens`'s structure, and a loaded house pattern governs headings, order, and metadata slots (Audience and house format, below).

# Architecture Design -- Staff Edition

## Purpose

Staff-level architecture design or review prioritizing boundaries, failure containment, and explicit trade-offs. Produces a structured proposal (or review); no implementation code.

## When to Use

- New feature/system design before implementation
- Pre-implementation design review for Staff/Principal sign-off
- Architecture proposal for cross-team changes
- Reviewing an existing design proposal or comparing competing proposals

Not this workflow when the artifact's only consumer is an approver who will not read a 12-section proposal - `task-design-brief` runs the same analysis and emits a one-to-two-page reviewer-facing document instead. Run this one when a named consumer needs the full record: an architecture board, a compliance file, or a cross-team contract outliving the change. Invoked directly with an approver-only consumer, say so and run `task-design-brief` instead. The routing is keyed on depth: a `quick` direction check produces three sections and a summary, not a 12-section proposal, and stays here whoever reads it.

## Mode Detection

If the user's input makes mode obvious (e.g., "here's a design doc, review it" or "design a payment service"), proceed. A pasted authored design artifact (design doc, proposal, design spec) with no authoring request is Review Mode even without a verb; a requirements document, PRD, or the requester's own rough sketch or direction note - inside the request or in a file - is input to New Design, not an artifact to review, and "is this direction sensible?" about it is always a `quick` New Design run; a direction argued by someone else and pasted for review is Review Mode (the pre-design rule under the factor list). A request asking whether the requirements themselves are clear, complete, or consistent with the current system runs `task-analyze-requirements` instead; its output is this workflow's Requirements analysis input. Otherwise ask: **new design** (full proposal) or **review existing** (evaluate proposal). Default: New Design.

### New Design Mode

Run the Design Model sections the chosen depth produces (all 12 at `standard`).

### Review Mode

For 2+ proposals on the same problem, or a single artifact weighing two or more alternatives (the lens routes that case here), compare first, then apply Review Mode to the winner.

**Comparing proposals.** Score every proposal on the six criteria from `architecture-review-lens` Step 6 (Boundary clarity, Failure containment, Consistency model, Operability, Reversibility, Cost and complexity) at **Strong / Adequate / Weak / Not addressed / N/A**, each with a one-clause evidence citation; longer reasoning goes in a per-proposal profile as labelled lines - Strongest, Weakest, Constraint conflicts (assumptions conflicting with the problem's constraints) - each on its own line and blank-line separated, or they render as one paragraph. Apply the same criteria to all - missing information scores Not addressed, and the omission itself is the citation. Score stated mechanisms and their direct implications; a performance promise without a mechanism is an assertion. More than three candidates: pre-screen to exactly three against the binding constraints, recording each elimination in one line. When a binding NFR or constraint (a latency target, a delivery deadline, an invariant that must hold) is captured by none of the six criteria, add one problem-specific criterion row named for it, applied to all proposals. Rejected proposals receive scores and citations only - no severities.

State the shared problem and its binding constraints (NFRs, team capacity, volume, timeline) before the matrix, and flag scope mismatch (proposals solving different problems) separately from coverage gap (a proposal omitting criteria) - on mismatch, compare against the full underlying problem. Complementary proposals each solving a real problem resolve to which to fund first - ordered by the same decisive criteria - and the funded proposal is the named winner; the follow-up is recorded in the recommendation with a trigger condition and horizon.

Close with a named winner - a tie is not a valid output; when a single artifact weighed the options and the winner is not its author's pick, the Winner line says so. The recommendation names the decisive criteria (those the stated constraints make non-negotiable), the key trade-off accepted, any gaps the winner must close before adoption, and anything worth carrying over from rejected proposals. When the supplied material contains an explicit recommendation from someone other than a proposal's own author (an ADR author's pick among options, a cover note's preference), explicitly agree with or overturn it with reasoning - a proposal advocating itself, or an author's pick among the options in their own artifact, is not an external recommendation, and with none the agree/overturn line is omitted. Do not recommend a hybrid when one proposal is clearly stronger, and do not mistake more detail or better polish for more substance.

The comparison emits as a `## Comparison` section between the lens's Intake and Completeness Audit, in order: problem and binding constraints; eliminations (one line each; omitted when no pre-screen ran); criteria matrix; proposal profiles; recommendation as labelled lines - Winner, Decisive criteria, Trade-off accepted, Gaps to close (F-numbers), Carried over, External recommendation (agree | overturn - reason; omitted when none), Follow-up (complementary proposals only: funding order, trigger, horizon) - each on its own line and blank-line separated, or they render as one paragraph. The lens then runs on the winner only (rejected proposals' scores are final); its criteria-scoring step carries the matrix's scores forward, including any added problem-specific criterion, re-scoring a criterion only where lens findings change it - the step is neither skipped nor re-derived from scratch.

Constraints and facts stated in the request are citable evidence (cite: request); a conflict between the winner and the request is a Per-Factor finding citing the request, not an Internal Consistency finding. When no quantitative target exists for a decisive criterion, derive a working target from the stated symptoms, mark it assumed, and carry it into the winner's gaps-to-close. Because a comparison gates selection rather than deployment, a required factor absent - Missing, not Under-specified - because the winning proposal is pre-design (a direction argued before a full design - a standalone note, or an alternative sketched inside another proposal's document - so sections it never set out to cover are absent) is Major, not Blocker unless the absence would change the selection - selection, not deployment, is the decision being made - and is recorded once, as the F-number on its Completeness Audit row, which gaps-to-close and the verdict's required-changes list reference; the expected verdict for a pre-design winner is Approve with changes, and Needs rework is reserved for defects in what the proposal states or absences that would change the selection. Comparison content is not F-numbered - a defect that matters for the winner's review is numbered once, in the owning lens step, and the Comparison references it (forward references to lens steps that follow are expected).

For a single proposal:

Use skill: `architecture-review-lens` for severity taxonomy, intake, completeness audit, internal-consistency check, assumptions audit, per-factor findings, criteria scoring, questions for the author, and verdict.

Supply this design-specific factor list to the completeness audit. The `Required` column names the factors the verdict turns on; a factor the artifact's scope does not reach reads `N/A` with its reason, Required or not, and is not a gap. Every other factor is Present, Under-specified (partial coverage), or Missing, and the lens's own floors set severity - Under-specified Minor at least, Missing Major at least, Blocker when the decision cannot be made without it. A pre-design artifact reviewed alone (a direction argued before a full design) follows the Comparison rule above for its Missing factors and its expected verdict, reading selection as whether the direction is adopted. A Present or Under-specified factor whose Wrong finding sits in another step appends ` - see F{n}` to its mark in the Completeness table (`Present - see F{n}`), a Present row carrying `-` in its three finding columns and an Under-specified row keeping its own gap finding there; a Wrong finding bearing on two factors is raised once, where the lens places it, and each factor's mark appends ` - see F{n}`. Reviewer arithmetic on the artifact's own numbers lives in the finding it grounds.

| Factor                        | Required | What "Present" Looks Like                                                                  |
| ----------------------------- | -------- | ------------------------------------------------------------------------------------------ |
| Problem framing and NFRs      | Yes      | Business objective, measurable NFRs, explicit constraints                                  |
| System context and boundaries | Yes      | Upstream/downstream, module boundaries, data ownership                                     |
| Component design              | No       | Named components, responsibilities, failure modes                                          |
| Data and consistency model    | Yes      | Per-boundary consistency, partial-failure behavior, recovery; entity ownership, identity, cardinality, lifecycle |
| Failure mode analysis         | Yes      | Per-component failure modes, blast radius, mitigations                                     |
| Security and auth             | Yes      | Authn/authz model, tenant isolation, secret/key rotation, rate limiting and abuse controls                   |
| Observability plan            | No       | Metrics, logs, traces, alerts, SLO candidates                                              |
| Performance and capacity      | No       | Traffic estimates, bottlenecks, scaling model                                              |
| Deployment and rollback       | Yes      | Rollout approach, migration order, rollback trigger                                        |
| Trade-off analysis            | No       | Alternatives considered, why rejected, reversibility                                       |
| Guardrails                    | No       | Architecture constraints implementation must follow                                       |
| Verification plan             | No       | Each NFR target, consistency boundary, contract, migration phase, and the highest-blast-radius failure scenario has a named proof and gate |
| API contracts                 | Yes*     | Endpoints, auth per endpoint, idempotency, multi-tenancy, RFC 9457 errors, backward compat, outbound event contracts |
| Diagrams                      | No       | At minimum a C4 Container; sequence/data-flow/deployment/entity-relationship when relevant |

*Required only when the design exposes an API surface or delivers events/webhooks to consumers outside the design's boundary - another team's service counts as outside.

The factor list mirrors Design Model Sections 1-12 (Security and auth spans Sections 3 and 11; Verification plan sits in Section 10): for per-factor depth, compose that section's atomic skills to evaluate the quality of what the author wrote; a factor with no dedicated atomic (Security and auth, Verification plan, Diagrams, multi-tenancy within API contracts) is evaluated directly against its "What Present Looks Like" column. Treat performance, deployment, trade-offs, API contracts, and diagrams as first-class review targets - when Present or Under-specified, evaluate their substance; when Missing, the completeness finding carries them. Depth levels apply to New Design only; reviews always run the full lens, using the lens's own skip rule for steps that do not fit. Compose a section's atomic only where the factor is Present or Under-specified and a finding's severity turns on the quality of what it covers - a Missing factor is settled in the Completeness Audit and needs no atomic. Diagrams are N/A under Section 12's skip conditions and API contracts when the asterisk condition fails; every factor follows the Required rule above.

Output header: `# Architecture Review` and use the output structure defined in `architecture-review-lens` (tables for audits, lists for findings; report depth as "full") - the Completeness Audit table carries the lens's fixed columns with Required inserted after Factor - Factor, Required, Mark (Present / Under-specified / Missing / N/A), Evidence or gap, `F{n}` (the F-number the row raises, or `-`), Severity, Recommendation - `-` in each of the last three on a row with no Step 2 finding; an N/A reason sits in Evidence or gap. Skip the New Design output template. In this mode the Review Self-Check below replaces the authoring Self-Check (self-checks are applied internally, never emitted in the deliverable):

- [ ] Step 1: behavioral-principles loaded
- [ ] stack-detect loaded second
- [ ] Comparison, when two or more proposals were supplied or a single artifact weighed two or more alternatives: pre-screened to three when more than three came in, each elimination recorded, all scored on the same criteria, a named winner with its decisive criteria, and the external recommendation agreed or overturned when one was supplied, and, when a single artifact weighed the options, the Winner line noting when it departs from its author's pick
- [ ] All factors audited with Required marking applied; verdict driven by highest severity
- [ ] Specific quality findings recorded once in the correct lens step and numbered
- [ ] Every finding cites a doc section; non-Approve verdict lists required changes

## Inputs

| Input                  | Required | Description                                                       |
| ---------------------- | -------- | ----------------------------------------------------------------- |
| Feature requirements   | Yes      | What the system must do                                           |
| Requirements analysis  | No       | A `task-analyze-requirements` output; Section 1 cites its `R<n>` and `Q<n>` IDs. Requester answers supplied beside it are applied to its register and Handoff first, as its re-run would: a row whose Blocking findings are all answered is ungated, and an answered Implied row enters scope or, when declined, is removed; a revised PRD is a `task-analyze-requirements` re-run, not an input here |
| Business context       | No       | Business objective, success criteria, priority                    |
| Existing system sketch | No       | Current architecture, services, and data stores; a `task-onboard` report is the preferred form |
| Constraints            | No       | Performance, compliance, timeline, legacy, team capacity          |
| Traffic assumptions    | No       | Expected request volume, growth projections, burst profile        |
| Integration needs      | No       | External APIs, third-party services, event sources                |
| Reviewer profile       | No       | Architecture and domain fluency, `High` or `Low` each             |
| Reference doc          | No       | Company template or approved prior design; path or pasted content |
| Depth                  | No       | `quick`, `standard` (default), or `deep` - see Depth Levels below |

Handle partial inputs gracefully. When input is missing, state assumptions under Section 1 Assumptions and list what additional context would strengthen the design under Section 1 Open Questions, together with the confirmation questions `nfr-specification` raises for assumed targets.

**Audience and house format (New Design Mode only).** When a reviewer profile is supplied, or a house pattern is loaded, load `Use skill: design-audience-calibration` (with no profile it calibrates on what it can infer, else its recorded default; the reader is the request-named reviewer, else the `Approver:` value, not both); when a reference doc is supplied or the project's instruction file carries a `## Design Docs` section, load `Use skill: design-reference-pattern`; when it reports `Source: built-in` (no usable reference: a section naming only `Approver:` or `Tool:`, or every supplied reference rejected), its built-in skeleton and Content mapping are ignored - this workflow's own template is the skeleton - and only its Approver and Tool values are taken; a `built-in` result is not a loaded house pattern (calibration then loads only on a reviewer profile, and no appendix is added on its account), and the Approver value is written as a `Reviewer:` line below `Written for`, or below `Stack` when `Written for` is absent. In Review Mode load neither - the review's reader is the artifact's author, and approver-fit review belongs to `task-design-brief`. `stack-detect` does still run in Review Mode: it grounds the stack-specific guidance a complete design should carry, and lands in the lens's Review Context as a `- **Stack:**` bullet in the Output header's Stack form, added after the lens's depth item, never as its own block. Neither changes this workflow's analysis or its 12-section content contract: calibration governs prose, glossing, and what moves to an appendix (its diagrams-before-prose rule yields to this template's Section 12; table cells keep raw terms, with a gloss line under the table at Low architecture fluency), and the house pattern governs headings (the H1 becomes the house title slot; the Staff-Level Summary's bullets land in the house summary heading when the skeleton has one, else they resolve through the mapping), order, and metadata slots, with every section mapped to a house heading or appended under the name the pattern's mapping gives it, its number included where the house skeleton is numbered (related items share one section; a house heading that houses several template sections carries each one's tables under its own `####` sub-heading), after the last house section and before any trailing metadata block in this template's order, and the pattern's Reviewer value in the house reviewers slot or as a metadata line below `Written for` - the directive's second exception. Each numbered heading appears exactly once and in order; a house pattern replaces the numbering wholesale rather than interleaving with it. Required content is never dropped to fit a template: when the calibration budget conflicts with the 12-section contract, the contract wins - load-bearing tables and decisions stay in the body, elaboration moves to the appendix, and the C4 Container outranks the diagram budget, with further diagrams relocating to the appendix rather than dropping. When either is loaded the deliverable carries an appendix - the house Appendix section when one exists, else `## Appendix` after the last house section, followed only by the appended sections and then any trailing house metadata block - and the `Written for` / `Format` line in the Output template; unknown metadata slot values read `TBD`. A house pattern carried as front matter stays first, the H1 and the lines below it following. Where neither a project nor the request names a stack, the header's `**Stack:**` line reads `unknown - recommendations stay stack-agnostic` rather than assuming one. Depth selects sections; calibration and the house pattern never add one back - a `quick` output carries no diagram, whatever the diagram budget or a house section's diagram-first convention. The required-content list handed to the house pattern is one item per template section (the Staff-Level Summary included), subsection, or field block the depth produces, with the statement that the deliverable carries no appendix for required content - its appendix holds depth only - so an item the skeleton cannot house resolves as `appended as <name>`; calibration decides body versus appendix first, then the house pattern places the body content. Settle every item's destination before drafting a heading, and write the resulting heading list out in order first, as a working note that is not emitted: several template sections may fold into one house heading, carrying their tables as that heading's sub-tables, and the failure this prevents is inventing a numbered heading the house skeleton does not have.

## Depth Levels

| Depth      | When to Use                                                                      | Sections Produced                                                      |
| ---------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `quick`    | Early ideation, async review, or "is this direction sensible?" check             | Problem framing + boundaries + top 1-2 trade-offs + Staff-Level Summary |
| `standard` | Default - pre-implementation design for Staff/Principal sign-off                 | All 12 sections + Staff-Level Summary (API contracts and C4 Container, or their skip one-liners) |
| `deep`     | Large cross-team changes, capacity-sensitive systems, or post-incident redesigns | Everything at `standard` + capacity model + failure simulation + evolution notes + extra diagrams |

Default: `standard`. Use `quick` for "rough architecture" or "is this direction sensible"; use `deep` for cross-team changes, capacity-sensitive systems, or post-incident redesigns. Deep adds the Capacity Model, Failure Simulation, and Evolution Notes sections in the Output template plus extra diagrams beyond C4 Container.

The Staff-Level Summary ships at every depth. At `quick`, produce template Sections 1, 2, and 9 (top 1-2 decisions only) plus the Staff-Level Summary, keeping template numbering (house headings replace it when a house pattern is loaded); Section 1 elicits only the NFRs those decisions depend on and lists the rest under Open Questions (overriding `nfr-specification`'s every-field rule at this depth); Section 2 covers the boundaries the decision touches plus any caller whose facts change it; omit the other sections silently and waive their Self-Check items. For "is this direction sensible?" inputs, place a one-line verdict immediately below the H1, above any house metadata table: **Direction: {Sensible | Sensible with changes | Reconsider}** - {reason}: Sensible with changes when the proposed mechanism holds with named changes, Reconsider when the mechanism is rejected even though the goal stands. The Self-Check is applied internally, never emitted in the deliverable.

## Rules

- Boundaries and data ownership first, not classes or endpoints
- Every component states a primary failure mode; every module boundary states its failure isolation guarantee
- Every significant decision states at least one trade-off and one rejected alternative with reason
- No implementation code; describe components, responsibilities, and interactions
- Make conflicting constraints explicit; propose resolution options
- Omit empty sections and subsection tables silently; a house heading with no mapped content is kept and carries one line saying why it is empty, since the house skeleton is reproduced in full - except Sections 11 and 12, which require an explicit skip one-liner at the depths where they run - their conditional subsections are omitted silently like any other; output is strategic, concise, high-signal

## Design Model

### 1. Problem Framing

**Run first. This frames the entire design.**

Capture:

- **Business objective** -- what business outcome does this serve
- **Functional scope** -- what must the system do (in / out of scope). With a requirements analysis supplied, each in-scope line cites its `R<n>` IDs; its Handoff's Proceed-on rows are in scope, its Gated rows are listed under Open Questions first, each with its Blocking `Q<n>` and the sections that would change with the answer, its Out of scope until answered rows are out of scope, and each Defaulted answer the design rests on is an Assumption tagged `(assumed: Q<n> recommended)`. A design never resolves a Blocking finding itself
- **Constraints** -- technical debt, legacy systems, team capacity, timeline, budget
- **Assumptions** -- what is assumed true but not yet validated

Use skill: `nfr-specification` to elicit and structure non-functional requirements into measurable SLOs and constraints - its Performance and Availability tables fill the Non-Functional Requirements table one row per metric, and its Scalability, Security, Operability and Data field blocks contribute their stated values as rows in the same table - a field with no signal at all gets its row reading `not specified`, the atomic's own value, never an invented figure. Its Conflicts (with resolution options) go under Constraints, where its `see Conflicts` notes point (`see Constraints`), its Gaps under Open Questions. The NFR output feeds into Section 6 (Observability) as alert baselines and Section 7 (Performance) as capacity targets.

### 2. System Context and Boundaries

Use skill: `system-boundary-design` for formal boundary modeling. When the codebase is readable, Use skill: `architecture-guardrail` for the boundary violations it detects there; with documents only it is not loaded, and Section 10's constraints, or at `quick` the Must Not Cross cells, derive from Section 2's boundaries alone; external systems are Communication Model parties, never Module Boundaries rows. Restate each as a forward constraint in Section 10's Architecture Constraints, or at `quick` in the Must Not Cross cell. It emits review findings, not authored rules. Use skill: `review-blast-radius` to size a Shared cell in Boundary Contracts - run as if the boundary's own change were the diff; its overall `Blast Radius:` value only, without the contract-break parenthetical; in its two-state form, the mitigated value when the `Mitigation:` line's leading tag is `in-place:`, the unmitigated one when it is `required:`.

For each boundary state: what crosses (data, commands, events), what must NOT cross (domain internals), failure isolation guarantee.

### 3. Architecture Overview

Use skill: `architecture-data-consistency` for consistency boundary design. Use skill: `backend-idempotency` for retry safety at integration points. Use skill: `backend-caching` for caching strategy and invalidation. Use skill: `ops-resiliency` for fault tolerance and REST client integration patterns.

For each component, state: what it owns (data, state), what it depends on, primary failure mode. State the security model once here - authn mechanism, authz enforcement point, tenant isolation, secret/key rotation, rate limiting and abuse controls; per-endpoint auth stays in Section 11. The component, communication, and caching tables plus the Security Model block in the Output template are the contract; the Communication Model's Pattern and Notes cells copy `system-boundary-design`'s Pattern and Trade-off strings verbatim, its Data Exchanged string first in Notes and the transport named alongside, and Type reads Sync for Sync API and Direct DB read or write, Async for Async event, Shared cache and Data replication.

### 4. Data and Consistency Model

Use skill: `architecture-data-consistency` for consistency strategy selection. Use skill: `backend-db-indexing` for data access patterns and index strategy - recorded in Data Flow as the lookups each path relies on, each carrying the atomic's recommended index and lock-risk line as a sub-bullet.

For each data boundary: consistency guarantee, partial-failure behavior, recovery mechanism. Name the distributed consistency strategy when applicable (outbox, saga, compensating transactions). The Entity Model, Data Flow, Consistency Boundaries, Saga Steps, and Schema Evolution blocks in the Output template are the contract; `architecture-data-consistency`'s Schema Evolution Plan fills the last, its Risks become Section 5 Failure Scenarios rows (Transaction boundary error or the matching Failure Type, Blast Radius sized by `review-blast-radius` for that boundary, the risk's Recommendation as the Mitigation), and an `unconfirmed boundary` risk also becomes a Section 1 Open Questions item; the atomic's `see Risks` pointers are written `see Section 5` (the house heading's name when a house skeleton renumbers).

**Entity Model.** One row per entity the design creates or changes, plus each existing entity a new relationship points at. Owner is a Module Boundaries row. Key and Uniqueness names the identifier, any natural key that must stay unique, and the tenant scope when Section 3 isolates tenants. Relationships give cardinality (`Order 1-N Shipment`). States and Retention name the lifecycle states, how a record ends (hard delete, soft delete, archive), and the retention period - `not specified` when no NFR or requirement states one, raised under Open Questions. Sensitivity takes `nfr-specification`'s data classification. Columns, types, and DDL belong to the implementing stack's workflow; this table fixes the decisions that are expensive to change later.

### 5. Failure and Risk Analysis

Use skill: `ops-failure-classification` for its Failure Type vocabulary only, in the Scenario column - its block, Evidence line included, is not emitted here. Use skill: `failure-propagation-analysis` for cascading paths. Use skill: `review-blast-radius` for impact scope per scenario - its overall value, read as in Section 2. Use skill: `ops-resiliency` for mitigation patterns. Use skill: `architecture-concurrency` for concurrency risk.

For each high-risk scenario: failure mode, blast radius (Narrow / Moderate / Wide / Critical), mitigation. Cover backpressure and retry amplification explicitly - hand-waved retry storms are a common cause of cascading failure.

### 6. Observability Plan

Use skill: `ops-observability` for logging, metrics, and tracing patterns.

Produce: RED metrics per component boundary, trace span coverage across service boundaries, liveness/readiness checks, alert conditions with severity, and at least one SLO candidate tied to user-facing quality in the SLO Candidate block. SLO baselines come from Section 1 NFRs.

### 7. Performance and Capacity

Use skill: `architecture-capacity` for throughput estimation and bottleneck identification. Use skill: `backend-caching` for cache-based load reduction. Use skill: `backend-db-indexing` for query performance - feeds Bottleneck Prediction.

The bottleneck (component saturating first) and the scaling model are non-optional; every queue- or batch-fed component gets a Queue Depth line. At `standard`, coarse numbers suffice: stated or derived RPS (steady and peak) and the binding bottleneck with its approximate saturation point; the per-component capacity model is deep-only. Name cost drivers when scaling has material cost implications.

### 8. Deployment Strategy

Use skill: `ops-release-safety` for rollout and rollback patterns. Use skill: `dependency-impact-analysis` for deployment ordering.

The rollback trigger (specific condition, not "if something goes wrong") and the migration order vs. code deploy are the load-bearing decisions. Name the rollout mechanism (`ops-release-safety`'s enum: feature flag, canary, blue-green, rolling update, one-shot script, big bang - suffixed `(plan proposed <mechanism>)` when the plan names a mechanism the design does not implement) and feature flags by purpose.

### 9. Trade-Off Analysis

Use skill: `tradeoff-analysis` for structured decision documentation.

For each significant decision: chosen option, alternatives, reasons, what is sacrificed, reversibility, risk-of-being-wrong, and an observable review trigger. Flag Hard-reversibility decisions (messaging broker, consistency model, primary storage, async vs sync) under a **Significant Decisions** subsection - a bullet list referencing the decision tables, not duplicates of them - and require an ADR before implementation.

### 10. Guardrails and Review Guidance

When the codebase is readable, Use skill: `architecture-guardrail` for the violations it detects; each becomes a forward constraint here. Use skill: `ops-engineering-governance` for evolving existing guardrails - enforcement tiers, and its category prefix (`[new]`, `[strengthen]`, `[automate]`, `[broaden]`, `[retire]`) on the Constraint cell and its Enforcement values (`checklist (automate: <mechanism>)` or `review policy (automate: <mechanism>)` for a manual mechanism - a design states no incident Priority, so every manual row carries its automation plan; `contract term` ships bare; `remove: <step>` on a `[retire]` row) in the Enforcement column; its incident-evidence bound and its Guardrails That Held section do not apply to a design, whose constraints trace to Section 2's boundaries instead. Also produce the Review Checklist Additions (one item per constraint a reviewer cannot detect mechanically) and the Drift Detection Points (the signal that says a constraint is eroding).

Each constraint must be concrete and detectable: rule, what violation looks like, consequence - at least one guardrail per module (per Module Boundaries row). "Follow clean architecture" is not a guardrail; "no module under `domain/` may import from `infrastructure/`" is. Include AI-codegen constraints when patterns must be enforced on generated code.

**Verification Plan.** One row per claim a test or signal must prove: each NFR row with a target (Section 1), each Consistency Boundaries row (Section 4), each Section 11 Endpoints row and Outbound Events / Webhooks row, each Schema Evolution phase, the highest-blast-radius Failure Scenario (Section 5), and, with a requirements analysis supplied, each in-scope `R<n>` whose System impact is not `none`, proven by its Acceptance check or, where that reads `pending Q<n>`, by the outcome the requester's answer settles; a row resting on an open Defaulted Q<n> is marked assumed. Level is the cheapest test that proves the claim; a claim no pre-release test can prove names its Section 6 signal at Level `production signal`. Gate is when it must pass.

### 11. API Contracts

Run at `standard` and `deep` for any design exposing an API surface, or delivering events/webhooks, to consumers outside the design's boundary - another team's service counts as outside. Skip with a one-liner only if neither surface exists (e.g., "Internal worker; no external consumers").

Use skill: `backend-api-guidelines` for HTTP semantics, naming, pagination, RFC 9457 errors, idempotency; the multi-tenancy pattern comes from Section 3's Security Model. Use skill: `ops-backward-compatibility` for versioning and breaking-change classification.

The output template (Section 11 in Output) lists the per-endpoint fields the design must produce: endpoint table (method, path, auth, request - including the pagination parameters, with the page-size maximum, on every collection endpoint, or `whole (bounded by <domain fact>, max <N>)` for a collection served whole - response, status), idempotency table (`backend-api-guidelines`' values: `Idempotency-Key required` for each non-idempotent POST or PATCH, `provider event ID dedup` for each inbound webhook, `natural (idempotent method)` (GET, PUT, DELETE, or a PATCH that only sets fields) or `natural (repeat yields the same state)` for any other state-changing endpoint whose idempotency the design relies on), multi-tenancy pattern, RFC 9457 error examples, and a backward-compatibility table when modifying existing APIs. Treat these as first-class - reviewers must be able to evaluate auth, idempotency, multi-tenancy, and pagination from the proposal alone. Section 11's idempotency table is authoritative for the HTTP endpoints this design exposes - the Communication Model row for their caller (one row per caller-callee pair, not per endpoint) writes "see Section 11" (the house heading's name when a house skeleton renumbers) in the Idempotent cell when Section 11 is produced; every other row (internal component-to-component calls, events, queues, outbound HTTP calls to external systems) states Yes/No with its mechanism in Notes. Inbound third-party webhooks fit the endpoint table with auth = signature verification (e.g., Stripe-Signature). Outbound events and webhooks delivered to external consumers are contracts too: the Outbound Events / Webhooks table documents payload schema version, receiver-side auth (e.g., HMAC signature header), ordering, and retry/redelivery semantics. Section 8's Backward Compatibility field summarizes deploy-level compatibility; API-change detail lives in Section 11's table.

### 12. Diagrams

Run at `standard` and `deep`. Skip with a one-liner only if a current accurate diagram exists or the design is too narrow to diagram meaningfully.

Default format: **Mermaid**. Use **PlantUML**, in a `plantuml` fence in place of the template's `mermaid` one, only when explicitly requested - `design-reference-pattern`'s Diagram convention naming PlantUML counts (it carries the `Tool:` value unless the references show a different tool, and the built-in result's `built-in: <tool>` form counts too); a house Diagram convention that is not text-rendered (a draw.io export, screenshots) keeps the Mermaid fence and is named on the `Format` line.

Always: **C4 Container** (major deployable units + tech). When applicable: **C4 Context** (3+ external interactors), **Sequence** (non-obvious ordering or async/sync semantics), **Data flow** (multiple paths through the system), **Deployment** (multi-region, VPC, networking), **Entity relationship** (an Entity Model row New or Changed with a relationship).

**Rules:**

- Every element traces to a component or boundary from Sections 2-3, and an entity relationship diagram's entities to Section 4's Entity Model; never invent elements to "complete" the diagram
- One abstraction level per diagram: a Container diagram shows containers, not the internals of one. The actors and external systems at the system boundary belong on it and are not a level mix
- One `Diagram Notes` block after the last diagram (a house pattern may separate them; diagrams relocated to the appendix get their own block there), one sub-list per diagram carrying Scope / Assumptions / Next level and, on the container diagram's entry only, the form used; assumptions go in Notes, not silently inside the diagram

Use Mermaid: `C4Container` for the C4 Container diagram and `C4Context` for the C4 Context one, `sequenceDiagram` with `autonumber` for sequence, `flowchart LR/TD` for data flow, `erDiagram` for entity relationships, nested `subgraph` blocks for deployment topology. Mermaid's C4 support is still experimental; where the renderer does not carry it, a `flowchart` showing the same containers, actors and external systems satisfies the requirement - say which form was used in Diagram Notes.

## Output

````markdown
# Architecture Design Proposal

**Direction: {Sensible | Sensible with changes | Reconsider}** - {reason} {only on a quick "is this direction sensible?" run}

**Stack:** {<language> / <framework> | <language> (no framework detected) | <stack> (prompt-stated) | unknown - recommendations stay stack-agnostic}

Written for: {design-audience-calibration's Attribution line}. Format: {design-reference-pattern's Attribution sentence | built-in template}{; diagrams: <house convention> kept as Mermaid} {only when calibration or the house pattern was loaded; below the Direction line, above any house metadata table; below house front matter. With a house pattern but no reviewer profile, the axes take the calibration's inferred value, or its default - Architecture Low, Domain High, source assumed default - when no signal exists}

Reviewer: {design-reference-pattern's Reviewer value} {only when design-reference-pattern supplied an Approver and no house reviewers slot holds it; below Written for, or below Stack when Written for is absent}

## 1. Problem Framing

Business Objective:

Functional Scope:

Non-Functional Requirements:

| Category | Metric | Target | Measurement | Notes |
| -------- | ------ | ------ | ----------- | ----- |
| Performance / Availability / Scalability / Security / Operability / Data | p99 latency, RPO, uptime SLO, ... | Measurable threshold | How it is measured | the atomic's note, e.g. (assumed: basis) when defaulted |

Constraints:

- Conflict: {tension} - options: {a} / {b}
- Infeasible: {target} - achievable frontier: {value}

Assumptions:

Open Questions:

## 2. System Context and Boundaries

System Context:

Upstream Dependencies:

Downstream Consumers:

### Module Boundaries

| Module | Owner | Responsibility | Data Owned | Failure Isolation |
| ------ | ----- | -------------- | ---------- | ----------------- |
| Name   | Team, or TBD | What it does | Entities | Guarantee |

**Ownership Rationale:** {contested entity -> boundary, deciding write; unpredicted placements; overridden signals; internal-worker split signals; a merged boundary's second team | None - every placement follows from data ownership}

**Failure Isolation notes:** {`system-boundary-design`'s notes line} {only when it emitted one}

### Boundary Contracts

| Boundary | Crosses     | Must Not Cross          | Failure Propagation |
| -------- | ----------- | ----------------------- | ------------------- |
| A -> B   | Data/events | Internal implementation | Isolated / Shared: Narrow/Moderate/Wide/Critical |

## 3. Architecture Overview

### Components

| Component          | Responsibility                                   | Owns                             | Depends On                      | Primary Failure Mode                   |
| ------------------ | ------------------------------------------------ | -------------------------------- | ------------------------------- | -------------------------------------- |
| Name               | One sentence                                     | Data/state                       | Components                      | How it fails                           |
| NotificationRouter | Routes notifications to channel-specific senders | routing rules, template registry | ChannelSenders, TemplateService | Channel sender timeout; queues back up |

### Communication Model

| Interaction | Type       | Pattern          | Idempotent | Notes             |
| ----------- | ---------- | ---------------- | ---------- | ----------------- |
| A -> B      | {Sync \| Async} | {Sync API \| Async event \| Shared cache \| Data replication \| Direct DB read (violation) \| Direct DB write (violation)}{ (inferred)} | {Yes \| No \| see Section 11} | Data Exchanged string; Trade-off string; transport (REST, gRPC, Kafka); timeout, fallback; idempotency mechanism (Yes/No rows) |

### Caching Strategy

| Cache Target (strategy; key pattern) | Level | TTL      | Invalidation  | Staleness Tolerance | Memory Bound | Stampede Risk                |
| ------------ | ----- | -------- | ------------- | ------------------- | ------------ | ---------------------------- |
| What (`backend-caching`'s Strategy; its Key) | In-process / Distributed / CDN | How long | How refreshed | Acceptable lag | Eviction policy and cap (distributed) \| max entries or weight (in-process) \| n/a - CDN, bounded by the provider; capped key cardinality and TTL with the owning team named when the policy is another team's | Low/Medium/High - mitigation |

Excluded from caching: {`backend-caching`'s list | none}

Existing-cache gaps: {`backend-caching`'s Gaps, one per entry, semicolon-separated, High first: [<Severity>] <component>: <Missing> - <Fix>{; memory cap owned by <owner>, not seen} | <cache> - no gaps{ - memory cap owned by <owner>, not seen} | <cache> - not assessed: <reason> | none - no existing caches}

### Security Model

Authentication:

Authorization enforcement point:

Tenant isolation:

Secret and key rotation:

Rate limiting and abuse controls:

## 4. Data and Consistency Model

### Entity Model {when the design creates or changes an entity}

| Entity | Change | Owner | Key and Uniqueness | Relationships | States and Retention | Sensitivity |
| ------ | ------ | ----- | ------------------ | ------------- | -------------------- | ----------- |
| Shipment | {New \| Changed \| Existing - referenced} | Module Boundaries row | `id`; unique (`order_id`, `carrier_ref`); tenant-scoped by `store_id` | Order 1-N Shipment | pending -> shipped -> delivered; soft delete; retained 7 years | {PII \| cardholder data \| PHI \| confidential business data \| none} |

### Data Flow

[Describe request path, event path, batch path; per lookup a sub-bullet `Recommended index: <index> - Lock risk: <line>` from backend-db-indexing]

### Consistency Boundaries

| Boundary | Pattern | Consistency Model | Staleness Tolerance | Partial Failure Behavior | Recovery Mechanism |
| -------- | ------- | ----------------- | ------------------- | ------------------------ | ------------------ |
| A -> B   | database transaction / shared transaction / outbox + events / saga, orchestrated or choreographed / CQRS + async sync / region-local strong + async replication / additive, backward compatible / dual-field contract versioning / phased removal / unstated - see Section 5 / a defect value from architecture-data-consistency, as found or as proposed | {Strong \| Eventual \| Version-skew}{ (derived)} | Acceptable lag | What happens, the tolerated anomaly, and how concurrent writers resolve | How to recover |

Version skew: {assessed in the Version-skew rows above | none - no rolling deploy changes a flow row's schema or contract}

### Saga Steps {when a saga is named or a write sequence spans boundaries; one table per saga}

#### {saga name}

| Step | Forward Action | Compensation | Idempotency Key |
| ---- | -------------- | ------------ | --------------- |
| Name | What it does | How it unwinds \| `undefined - see Section 5` \| `pivot - go/no-go, no compensation defined` \| `none - retry until success` (post-pivot) | Key and scope |

### Schema Evolution

[Strategy for backward-compatible schema changes; an expand-contract sequence as a Phase / Change / Verify-before-next table, plus the plan's Ships as planned line]

## 5. Failure and Risk Analysis

### Failure Scenarios

| Scenario            | Component | Blast Radius         | Mitigation                |
| ------------------- | --------- | -------------------- | ------------------------- |
| External dependency failure | Name | Narrow/Moderate/Wide/Critical | Circuit breaker, fallback |
| Transaction boundary error  | Name | Narrow/Moderate/Wide/Critical | Mechanism |
| Resource exhaustion         | Name | Narrow/Moderate/Wide/Critical | Mechanism |

### Concurrency Risks

| Risk          | Component | Severity              | Mitigation          |
| ------------- | --------- | --------------------- | ------------------- |
| Specific risk | Name      | {High \| Medium \| Low} | Specific mitigation |

### Retry Amplification

[Assessment of retry storms and backpressure risks]

## 6. Observability Plan

### Metrics

| Metric       | Component | Type                                  | Alert Threshold | Alert Severity |
| ------------ | --------- | ------------------------------------- | --------------- | -------------- |
| request_rate | Name      | RED / Business / Saturation / Absence | Condition       | Page / Ticket / Info |

### Tracing

[Trace span coverage and correlation strategy]

### Health Checks

| Check | Type     | Dependency | Failure Action |
| ----- | -------- | ---------- | -------------- |
| Name  | Liveness | What       | What happens   |

### SLO Candidate

SLI:

SLO:

Error budget:

Burn-rate alert:

Latency alert: {rule | n/a - <why>}

Saturation alert: {rule | n/a - <why>}

Absence alert: {rule | n/a - <why>}

## 7. Performance and Capacity

Capacity Verdict: {Within capacity and headroom met | Within capacity, headroom short | Over capacity at current steady load | Over capacity at current peak | Over capacity at projected steady load | Over capacity at projected peak} - {the bottleneck and the number that decides it}{; unverified: <components with unknown saturation>} {one line per load case `architecture-capacity` models (current, projected growth, proposed configuration), each prefixed `<case>:`}

Traffic Estimate: {stated or derived; say which}

Scaling Model:

Bottleneck Prediction:

Headroom Target: {multiplier over peak, or over long-run average demand for queue-absorbed work, and the usable-capacity derate applied}

Queue Depth: {per queue- or batch-fed component: producer rate, effective consumer rate, peak backlog, recovery time, max depth before back-pressure | none - no queue-fed component}

Next Bottleneck Once Mitigated:

Cost Drivers:

## 8. Deployment Strategy

Rollout Approach: {Feature flag | Canary | Blue-green | Rolling update | One-shot script | Big bang}{ (plan proposed <mechanism>)}

Backward Compatibility: {Yes | No | N/A - no schema change} - {summary}

DB Migration Order:

Rollback Plan:

Rollback Trigger:

Rollback Speed: {Instant | Fast (minutes) | Moderate | Slow | None past the point of no return}

Point of No Return: {the irreversible step - gate: <verification before it> - backup: <export before it> - roll forward: <the action> | none - every part reverts}

Deployment Risks: {none} {the value only when ops-release-safety reports No Risks Found; otherwise the label stands alone over the bullets}
- [Severity: {High | Medium | Low}] {risk, naming the part} - Mitigation: {action} {one per ops-release-safety Risk; omitted on none}

Affected Services:

Deployment Order: {from dependency-impact-analysis | Single deploy; ordering is not the risk - <the verification that is>}

Feature Flags:

## 9. Trade-Off Analysis

### Decision: [Decision Name]

| Aspect        | Detail                     |
| ------------- | -------------------------- |
| Chosen        | What was selected          |
| Alternatives  | What was considered        |
| Reason        | Why this option            |
| Rejected      | Why not alternatives       |
| Trade-off     | What is sacrificed         |
| Reversibility | Easy / Moderate / Hard - work to reverse |
| Risk          | What could make this wrong |
| Unknowns      | Facts the decision needs and does not have, or none |
| Review Trigger | Observable condition that says revisit |

### Significant Decisions

- {Decision name} - Hard reversibility; ADR required before implementation

## 10. Guardrails and Review Guidance

### Architecture Constraints

| Constraint    | Violation Looks Like    | Consequence | Enforcement |
| ------------- | ----------------------- | ----------- | ----------- |
| {[new] \| [strengthen] \| [automate] \| [broaden] \| [retire]} specific rule | How to detect violation | What breaks | CI gate / lint rule / policy-as-code / architecture test / framework constraint / alert / SLO / checklist (automate: <mechanism>) / review policy (automate: <mechanism>) / contract term / remove: <step> (on a `[retire]` row) |

### Review Checklist Additions

- [ ] Item specific to this design
- [ ] Item specific to this design

### Drift Detection Points

- Signal to watch for erosion

### Verification Plan

| Claim | Source | Proven by | Level | Gate |
| ----- | ------ | --------- | ----- | ---- |
| p99 write latency < 500ms | S1 NFR | Load test at peak RPS on staging | {unit \| integration \| contract \| end-to-end \| load \| failure injection \| migration rehearsal \| production signal} | {pre-merge \| pre-release \| rollout phase <n> \| post-release} |

## 11. API Contracts {skipped with a one-liner when no API surface, event, or webhook reaches a consumer outside the design's boundary}

### Endpoints

| Method | Path           | Description  | Auth | Request         | Response            | Status |
| ------ | -------------- | ------------ | ---- | --------------- | ------------------- | ------ |
| GET    | /api/v1/orders | List orders  | USER | `cursor`, `limit` (max 100) | `{ items[], next_cursor }` | 200    |
| POST   | /api/v1/orders | Create order | USER | order payload, `Idempotency-Key` | created order | 201, 400 missing key, 409 in flight, 422 body mismatch |

Conventions: {`backend-api-guidelines`' versioning scheme, rate-limit posture, field naming; any change to a path a design document fixed, as `<fixed path> -> <proposed path>`}

### Idempotency

| Endpoint              | Idempotency | Mechanism                           |
| --------------------- | ----------- | ----------------------------------- |
| POST /api/v1/orders   | Idempotency-Key required | Idempotency-Key header, 24h window |

### Multi-Tenancy

Pattern: [Path segment | JWT claim | Header X-Tenant-ID | Single-tenant - N/A]

Isolation enforced at: [middleware / repository / both]

Rate limits: per-tenant or global

### Error Format

RFC 9457 problem details; example bodies for the error statuses the API actually returns (typically 400, 404, 409, 422).

### Outbound Events / Webhooks {when the design delivers events or webhooks to external consumers}

| Contract        | Schema / Version                  | Receiver Auth         | Ordering          | Retry / Redelivery               |
| --------------- | --------------------------------- | --------------------- | ----------------- | -------------------------------- |
| invoice.paid v1 | Versioned envelope, additive-only | HMAC signature header | Per-endpoint FIFO | Backoff schedule, dead-letter    |

### Backward Compatibility {when modifying an existing API}

| Contract Type | Change | Direction | Consumers (evidence) | Compatible | Action Required |
| ------------- | ------ | --------- | -------------------- | ---------- | --------------- |
| REST API / Event schema / DB schema / Shared library / other | ... | out / in / db | ... | Yes / No / No (unverified) | the matrix action in the detected stack's mechanism; on a No or No (unverified) row, the Breaking Changes block's migration plan and transition window |

## 12. Diagrams {skipped with a one-liner when a current accurate diagram already exists or the design is too narrow to diagram meaningfully}

### Container Diagram (C4)

```mermaid
{Mermaid C4Container code showing major deployable units, data stores, queues, and external systems}
```

### Context Diagram (C4) {when 3+ external interactors}

```mermaid
{Mermaid C4Context code showing the system, its actors, and external systems}
```

### Sequence Diagram - {Flow name} {when ordering or async/sync semantics are non-obvious}

```mermaid
{Mermaid sequenceDiagram code for the flow}
```

### Entity Relationship Diagram {when an Entity Model row is New or Changed and has a relationship}

```mermaid
{Mermaid erDiagram code for the Entity Model rows and their relationships}
```

### Data Flow / Deployment {when applicable}

```mermaid
{Mermaid flowchart or deployment subgraph code}
```

### Diagram Notes

- **{Diagram name}**{ ({C4Container | flowchart fallback | PlantUML})}
  - **Scope:**
  - **Assumptions:**
  - **Next level:**

## Staff-Level Summary {each bullet specific to this design, e.g. "Key systemic risks: Retry amplification from SMS provider timeouts can overload the outbox worker under burst load."}

- Key systemic risks:
- Long-term evolution notes:
- Areas requiring strict review:

## Capacity Model {deep only}

| Component | Limit (native unit) | Per-Request Cost (native unit) | Expected RPS | Peak RPS | Saturation Point | Bottleneck? | Scaling Action |
| --------- | ------------------- | ------------------------------ | ------------ | -------- | ---------------- | ----------- | -------------- |
| Name      | N                   | N                              | N            | N        | N RPS (jobs/s for a queue-fed component) / 0 above current load / N/A (not limiting) / unknown - no usage data | Yes / No / Also below demand / Unknown (beside an `unknown` saturation) | Scale out / up |

## Failure Simulation {deep only}

### Scenario 1: {Most likely high-impact failure}

Walk through the failure end-to-end:

1. {Component} fails due to {cause}
2. {Propagation path} - {affected component}
3. {User-visible impact}
4. {Mitigation that activates}
5. {Recovery path}

**Blast radius:** {Narrow | Moderate | Wide | Critical}

**MTTR estimate:** {minutes / hours}

**Gap identified:** {What the design is missing to contain this faster}

[Repeat for 1-2 additional scenarios in deep mode]

## Evolution Notes {deep only}

- **If traffic doubles**: {What saturates first, what to scale, what must be redesigned}
- **If {key dependency} is removed**: {What breaks, what the fallback is}
- **If team size changes significantly**: {What becomes hard to maintain, what should be simplified}

## Appendix {whenever calibration or a house pattern was loaded; the house Appendix heading when one exists; holds elaboration relocated from the body, each topic with one line saying why it sits here; appended sections follow it under the mapping's names, each with its one-line reason}
````

## Self-Check

- [ ] Step 1: behavioral-principles loaded
- [ ] stack-detect loaded second
- [ ] Every module boundary states responsibility, data ownership, and isolation guarantee
- [ ] Every component lists primary failure mode
- [ ] Every significant decision has a rejected alternative with reason; trade-offs include negatives; each carries a review trigger
- [ ] Consistency model stated per data boundary, with partial-failure behavior
- [ ] Entity Model present when the design creates or changes an entity: owner from Module Boundaries, key, cardinality, lifecycle and retention, sensitivity; no column-level DDL
- [ ] Verification Plan carries a row per NFR target, consistency boundary, contract, schema phase, the top failure scenario, and each impacted in-scope R-ID, each with a level and a gate
- [ ] Highest-blast-radius scenario has a mitigation; retry amplification and backpressure assessed
- [ ] Rollback strategy and rollback trigger present; observability plan names an SLO candidate
- [ ] Guardrails are concrete, detectable rules (one per Module Boundaries row minimum)
- [ ] Security Model block states authn, authz enforcement point, tenant isolation, secret rotation, and abuse controls
- [ ] Section 11 produced when an API surface, event, or webhook reaches a consumer outside the boundary: auth per endpoint, RFC 9457 errors, idempotency on every non-idempotent POST or PATCH and inbound webhook, pagination on collections, multi-tenancy if applicable; outbound event/webhook contracts documented when the design delivers them
- [ ] Section 12 produced at standard/deep, or its skip one-liner: at minimum a C4 Container diagram; every diagram element traces to a component/boundary defined in Sections 2-3, or an ER entity to the Entity Model; Diagram Notes state scope, assumptions, and next level per diagram
- [ ] Section 1 states the problem, the NFRs the design is accountable to, and the constraints; each NFR without a stated value carries nfr-specification's `(assumed: basis)` default with its confirmation question under Open Questions, carries its `(derived: <arithmetic>)` note, or reads `not specified` and is listed there as a gap (an infeasible target under Constraints instead); at `quick`, NFRs the decisions do not depend on appear only under Open Questions; with a requirements analysis supplied, in-scope lines cite R-IDs, Gated rows lead Open Questions with their Q-IDs, and Defaulted answers appear as assumptions
- [ ] Section 7 names the binding bottleneck and the scaling model at every depth where it runs, not only at deep
- [ ] Heading list settled before drafting; every numbered heading appears exactly once, comes from the house skeleton, the template, or the house pattern's mapping rather than being invented, and runs in order; appended sections sit after the appendix under the mapping's names, each with its one-line reason
- [ ] Staff-Level Summary present at every depth, each bullet specific to this design; the Direction line present on a quick direction check
- [ ] Design grounded in stated requirements - no hypothetical future scope
- [ ] If depth = deep: capacity model per component, 2+ failure scenarios simulated, evolution notes cover traffic doubling, sequence/data-flow/deployment diagrams added where applicable

## Avoid

- Class-level design or over-specifying internal component structure
- Architecture astronautics; designing for unstated future requirements
- Generic advice ("use microservices", "add caching") without context-specific reasoning
- Verbose prose where a table communicates more clearly
