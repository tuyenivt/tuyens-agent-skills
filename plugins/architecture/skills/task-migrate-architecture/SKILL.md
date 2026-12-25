---
name: task-migrate-architecture
description: "Plan or review a system migration: monolith decomposition, service consolidation, legacy modernization, or zero-downtime schema change."
agent: architecture-architect
metadata:
  category: architecture
  tags: [architecture, migration, decomposition, consolidation, modernization, schema, strangler-fig]
  type: workflow
user-invocable: true
---

> **Behavioral directive:** Load `Use skill: behavioral-principles` before executing this workflow. These rules govern every step that follows. Then load `Use skill: stack-detect` - it grounds merge feasibility, target-stack evaluation, and interoperability, and for Shape = Schema it identifies the database engine the Section 3d atomics declare as their input. Engine version comes from stack-detect's `Database` value, an `Additional` line, or a reviewed migration or compose image tag, else Section 1's current-state capture; the migration tool from the `Database` value or an `Additional` line, else the repository's migration layout. If a delegated skill is unavailable (standalone use), apply the section's inline instructions on judgment and say so in the output. When no codebase is accessible, stack-detect runs on the facts stated in the request or plan under review (recorded on the output's Assumptions line; in Review Mode, among Review Context's reviewer assumptions), architecture-guardrail is skipped with a one-line note since it judges code, and claims needing code verification become discovery tasks under Knowledge gaps (in Review Mode, Evidence questions for the author). Delegated skills supply analysis method, not structure: this skill's Output template is the only output contract - absorb their findings into its fields and never emit their own Output blocks.

# Architecture Migration -- Staff Edition

## Purpose

Staff-level plan to move a system from its current state to a target state while it keeps serving traffic: incremental phasing, explicit data ownership transfer, per-phase rollback, and a feasibility verdict. Produces a plan; no implementation code.

For designing a target state with no transition to plan, use `task-design-architecture`. For a library or platform version bump, use `task-dependency-upgrade`.

## When to Use

- Breaking a monolith into independently deployable services, or into a modular monolith
- Merging over-split microservices into fewer, well-bounded services
- Migrating off an outdated language, framework, or architecture pattern
- Changing a production schema where the change is not purely additive (rename, type change, constraint on existing data, table split, backfill at scale)

## Migration Shape

Every migration moves a boundary. The shape names which direction, and selects one shape-specific section on top of the shared spine.

| Shape           | Direction of travel                      | Shape section | Typical trigger                                     |
| --------------- | ---------------------------------------- | ------------- | --------------------------------------------------- |
| **Decompose**   | One system -> many services              | 3a            | Scaling hotspots, deploy contention, team autonomy  |
| **Consolidate** | Many services -> fewer                   | 3b            | Ops overhead, chatty services, distributed monolith |
| **Modernize**   | One system -> equivalent on a new stack  | 3c            | EOL runtime, hiring, maintainability                |
| **Schema**      | One data shape -> another, same system   | 3d            | Rename, type change, constraint add, table split    |

Detect the shape from the request; when two apply, name the primary and run the second as a follow-up phase rather than interleaving both. Modernize + Decompose in one request defaults to modernize-then-decompose - behavioral parity is verifiable only against an unchanged shape. State the chosen shape and the deferred one in the output's Scope line.

Shape = Schema runs Sections 1, 3d, 5, 6, 7 only; Sections 2 and 4 do not apply (a schema change moves no service boundary and transfers no ownership between teams). All other shapes run every section.

## Inputs

| Input                | Required | Description                                                                       |
| -------------------- | -------- | --------------------------------------------------------------------------------- |
| Current state        | Yes      | The system today: modules/services, data model, key flows (Schema: the DDL)       |
| Migration driver     | Yes      | Why move - scaling, autonomy, ops cost, EOL, correctness                          |
| Target state         | No       | Desired end state if known; otherwise the plan evaluates options                  |
| Constraints          | No       | Timeline, team capacity, compliance, uptime, freeze windows                       |
| Dependencies         | No       | Call graph, event flows, shared tables                                            |
| Traffic profile      | No       | Volume, hotspots, peak patterns (Schema: row counts)                              |
| Reference doc        | No       | Company template or an approved prior plan; path or pasted content                |
| Depth                | No       | `quick`, `standard` (default), or `deep`                                          |

When a reference doc is supplied, or the project's instruction file carries a `## Design Docs` section, load `Use skill: design-reference-pattern` (authoring only - in Review Mode do not load it; the review follows the lens's structure, and the house template is not review evidence). Supply it with this workflow's required-content list - one item per Output template section - and state that the deliverable carries no appendix for the required content - its appendix holds depth only - so a required section the skeleton cannot house resolves as `appended as <name>`. When its Source is `built-in`, keep this Output template's headings and order, emit its Reviewer value, unless it reads `none supplied`, on the header's `Reviewer:` line and its Attribution sentence on the `Attribution:` line, and add no Appendix on its account. Otherwise a supplied Reviewer fills the house reviewers slot, or a top metadata line when the pattern has none, its heading order wins over this template's, the Staff-Level Summary included - its content lands in the house summary heading - and the house title slot replaces the H1; a `Divergence` the pattern reports rides under Assumptions. It governs headings, order, and metadata slots only - the one sanctioned exception to the behavioral directive's structure rule; every section this workflow requires maps to a house heading or is appended as the pattern's mapping names it (related items in one section; numbered on from the house skeleton where it is numbered, as the mapping's name carries), after the last house section and before any trailing metadata block, in the Output template's order; the Shape, Scope, Assumptions and Stack header lines ride with the metadata slots, its Attribution sentence fills the header's `Attribution:` line, a house slot this plan does not produce reads `TBD`, and nothing is dropped to fit the template.

Handle partial inputs gracefully. State assumptions explicitly when input is missing. For inputs naming only 1-3 specific services, skip the full landscape and scope the assessment to those and their immediate dependencies.

## Depth Levels

| Depth      | When to Use                                          | Sections Produced                                                                 |
| ---------- | ---------------------------------------------------- | --------------------------------------------------------------------------------- |
| `quick`    | Feasibility check - "should we do this at all?"      | Sections 1, the shape section, top risks from 6, Staff-Level Summary              |
| `standard` | Default - plan for engineering leadership sign-off   | All applicable sections                                                           |
| `deep`     | Large system, multi-team, multi-quarter migration    | All applicable sections + dependency deep-dive + failure simulation               |

At `quick`, keep template numbering, omit unproduced sections silently, waive their Self-Check items, and move the Staff-Level Summary from its usual last position to the top, so the feasibility verdict leads.

**Deep adds:** per-unit transitive dependency enumeration (code, data, config) classified severable or requires-migration; and a failure simulation walking the highest-risk phase end to end - cause -> propagation -> user-visible impact -> mitigation that activates -> recovery - closing with Blast radius {Narrow | Moderate | Wide | Critical}, MTTR estimate, and the gap the plan must close.

**Driver validation gate.** The driver passes when the problem needs what the target state uniquely provides. It fails when a cheaper same-shape remedy addresses it: slow tests -> parallelize; tangled code -> modular monolith; single-team velocity -> CI/CD; "the stack is old" with no EOL, hiring, or scaling consequence -> incremental refactor; a rename for naming hygiene alone -> a model-level alias, or renaming the column before it ships. A request that states no driver is unconfirmed, not failed: plan on the driver the request implies, record it under Assumptions, and make confirming it the first Phase 0 task, ahead of any cadence confirmation. A failed driver makes the honest deliverable Section 1 in full (Knowledge gaps included, and the Landscape where its predicate holds), Section 2 where the shape runs it, and a Staff-Level Summary opening **Not recommended** (at `quick` this list wins over the depth row's), with duration, highest-risk and key prerequisite as N/A and two added lines: "Why not recommended: {reason}" and "Recommended alternative: {what to do instead}". Do not produce hypothetical phases for a migration you are recommending against. Feasibility reads Recommended when the driver passes with no gate outstanding, Conditional when a named prerequisite gate must clear first, Conditional with the unconfirmed items when no driver was stated or no cadence was measurable - the gate first, then the items, when both hold - and Not recommended when the driver fails.

## Rules

- Validate the driver before planning the migration; a cheaper same-shape remedy beats a migration
- Boundaries follow domain ownership, not code structure or convenience
- Every phase is incremental and independently reversible; no big-bang cutover
- Plan data ownership transfer explicitly per unit; one owner per entity in steady state
- Phase order is set by risk and dependency, not convenience
- Every phase states a verification that must pass before the next begins
- No implementation code; omit empty sections

## Migration Model

### 1. Current State Assessment

Run first. Understand what exists before planning its replacement.

Use skill: `architecture-guardrail` to assess current boundary quality.

Capture: deploy frequency, duration, and rollback frequency (this gates the cadence check in 3a); specific pain points with evidence, since vague drivers produce vague plans; integration points; and knowledge concentration (bus factor). Apply the driver validation gate here.

**Landscape predicate.** Build a landscape before the shape section when the current state has more than one independently deployed application whose code or config this migration changes. Backing infrastructure (DB, cache, broker, search) and SaaS integrations this migration leaves unchanged are inventory or integration rows, not systems; a reader whose queries or connector config must change counts as a system wherever it is hosted, and whether or not it is an application - an ETL job, a BI workspace or a saved-query console qualifies, and counts toward the "more than one". A monolith with external dependencies needs no landscape; a schema change with several direct-reader services does. The landscape covers inventory, integrations, and cross-system risks. Enrich any user-supplied inventory rather than restating it.

- Mark every row of the Landscape's integration table **Confirmed** (authored documentation, code-verified, or stated in the request) or **Inferred** (derived from config, naming, or convention - a compose file or IaC alone is Inferred) in its Confidence cell; a Cross-System Risk row carries the same judgement in its Evidence cell, which has no Confidence column; an Inventory row carries the same judgement in Notes where it is not obvious. A row's confidence is that of its least-confirmed cell. Never invent values: an unknown cell reads Unknown, and undocumented systems still get rows - they are usually where the risk lives
- State protocol and coupling separately: protocol is how the call travels (sync REST/gRPC, async event, batch, direct DB or cache); coupling is how failure propagates - **Tight** = caller blocks and target failure propagates, **Loose** = caller continues on target failure. A sync call is loose with a fallback; an async event is tight when the consumer cannot progress without it. When failure behavior is undeterminable, mark Tight and Inferred
- One row per direct edge, From = initiator; describe multi-hop chains in notes, never as one aggregate row. Broker-mediated flows get one row per producer-consumer pair with the topic named; the broker is inventoried as infrastructure. Direct cross-service DB or cache access is an integration row with To = the data's owning system. External SaaS is an integration row marked external
- Cross-system risks fall into single points of failure (shared DB, auth, or broker with no fallback), shared data (more than one writer - name the authoritative writer or record "writer unknown"), and missing capability (implied by the landscape but unowned). Severity rates consequence, not confidence: High = failure halts multiple systems, risks data loss, or breaches a compliance obligation; Medium = degrades function or has a workaround; Low = friction only. Risks cite landscape evidence, not generic concern
- Separate a **Risk** (a finding about the system's design) from a **Gap** (a finding about your knowledge of it - undocumented system, unverifiable integration, unknown owner). Inventory without a risk section is an input, not an output
- An entity the extraction deliberately leaves behind - a single-writer resource such as a gapless sequence, or a shared kernel several units read - is recorded as an explicit carve-out on its Inventory row with the reason, not as a boundary decision, and stays in the owning unit's Data Owned cell (a reader's replicated copy is not ownership). Name which system keeps it and how the other reaches it until decommission

For Shape = Schema, this section is the current DDL, row counts, engine and version, and the deployment model (single service, multi-service, rolling, blue-green) - the cadence and bus-factor items do not apply, and `architecture-guardrail` is not loaded, since a schema change moves no service boundary for it to assess.

### 2. Boundary Analysis [not Schema]

Identify the domain boundaries before drawing new lines.

Use skill: `system-boundary-design` for formal boundary modeling.

Per boundary: owned entities, inbound/outbound dependencies, data access pattern. Surface shared-kernel entities explicitly and minimize them. Name the cross-boundary domain events that become integration contracts. One module owns each entity; cross-boundary access goes through a sync API, an async event, a shared cache, or a replicated read-only copy (`system-boundary-design`'s Pattern enum, one row per From -> To pair and Pattern in the Section 2 map); an existing direct DB read or write is recorded as its `(violation)` value and never survives into the target state; a transitional CDC feed that tails the owner's internal tables (an outbox stream is Data replication) is recorded the same way with `transitional - removed in Phase <N>` in Data Exchanged.

### 3a. Decomposition [Shape = Decompose]

Use skill: `architecture-data-consistency` for inter-service consistency strategy. Use skill: `ops-resiliency` for fault tolerance between services. Use skill: `tradeoff-analysis` for communication model and integration pattern decisions.

**Target shape.** When no target state is supplied, evaluate 2-3 candidate end states (modular monolith, modular core plus selective extraction, full decomposition) against the driver, the cadence-gate result, and team count via `tradeoff-analysis`; name the choice and why the others lose. When one is supplied, validate it against the same criteria and flag concerns rather than skip the analysis.

Map each target service to an owning team; when ownership is unstated, propose the team whose current module work is closest and mark it Proposed. Flag services no team plausibly owns - team-autonomy drivers fail without Conway alignment. Name the communication model (sync vs async) and consistency requirement (strong vs eventual) per interaction. If the target stack differs from the source, add interoperability: serialization contracts, client-library strategy, contract testing across the language boundary.

**Deploy cadence prerequisite.** Independently deployable services require frequent deployment. The test is literal: the current system's deploy frequency below weekly (every-two-weeks fails) makes CI/CD a prerequisite, not a nice-to-have. Recommend establishing continuous deployment first, or a modular monolith as the intermediate step. When only the cadence gate fails and the driver is valid, proceed and make Phase 0 the gate's remedy. A cadence that cannot be measured from the available evidence is unknown, not failed: say so, treat it as failed for planning, and make confirming it the first Phase 0 task.

**Lowest-risk-first candidates.** Analytics/reporting (read-only, isolated), notifications (tolerates eventual consistency), and search (read model over events) are safe first extractions in nearly any system. Recommend one as Phase 1 unless unusually coupled here.

Extraction order criteria:

| Criterion               | Extract first                                       | Extract later                   |
| ----------------------- | --------------------------------------------------- | ------------------------------- |
| Coupling                | Few inbound/outbound dependencies                   | Many cross-cutting dependencies |
| Data sharing            | Owns its data, few shared tables                    | Heavily shared tables           |
| Business criticality    | Non-critical, failure tolerable                     | Revenue-critical, zero-downtime |
| Bounded context clarity | Clear domain boundary                               | Fuzzy boundary, shared logic    |

### 3b. Consolidation [Shape = Consolidate]

Use skill: `system-boundary-design` for boundary redesign. Use skill: `tradeoff-analysis` for merge vs keep-separate on borderline candidates.

Justify every merge by a concrete smell:

| Smell                    | Signal                                                          | Indicates                                    |
| ------------------------ | --------------------------------------------------------------- | -------------------------------------------- |
| Chatty services          | >5 sync calls between two services per user request             | Should be one service or use async           |
| Distributed monolith     | Services must deploy together; change in A requires change in B | Not independently deployable = not a service |
| Nano service             | Wraps a single entity or single CRUD operation                  | Too fine-grained; merge with parent domain   |
| Shared database          | Multiple services read/write the same tables                    | No real boundary; merge or fix ownership     |
| Circular dependencies    | A -> B -> A call chains                                         | Boundary drawn in wrong place                |
| Distributed transaction  | Saga/2PC for what was one DB transaction                        | Artificial split; merge restores atomicity   |
| Single consumer / proxy  | Exists only for one caller, or adds no logic beyond forwarding  | Inline into the consumer or remove the proxy |
| Team mismatch            | One person maintains 5+ services                                | Consolidate to match team capacity           |

Per merge group: which services combine, the resulting service (name, responsibility, data ownership), smells resolved, and boundary improvement. List services that stay separate with the reason - borderline candidates may resolve to "keep separate, fix the boundary", recorded with the boundary fix named. Cross-language merges mean rewriting the smaller service: account for rewrite cost and behavioral fidelity, or co-locate both behind one API instead. The goal is right-sized services, not monolith restoration.

Merge order: blast radius wins when criteria conflict - split a group across phases and merge low-risk members first. Decommission and cleanup belong inside their merge group's phase, not as separate phases.

### 3c. Modernization [Shape = Modernize]

Use skill: `tradeoff-analysis` for target stack selection.

**Target stack.** If unspecified, evaluate 2-3 realistic options on team familiarity, hiring market, ecosystem maturity, performance fit, migration complexity, and long-term viability. Per option: why it fits, trade-offs, choice-specific risks, relative effort. If a target was already chosen, validate against these criteria and flag concerns rather than skip the analysis. "Modern" is not a rationale.

**Behavioral inventory.** The legacy system's behavior is the specification - capture it before rewriting. Cover documented vs undocumented behaviors, edge cases and workarounds, integration contracts (exact request/response and error codes), business rules in code, and business rules in the database (triggers, stored procedures, computed columns). Discovery uses multiple methods: existing tests, production traffic analysis, code reading, stakeholder interviews, shadow testing. In a planning-only run with no codebase access, inventory rows are discovery tasks (method + owner), never hypotheses stated as facts. At `deep`, add a per-capability matrix: Capability | Documented | Has Tests | Undocumented Behaviors | Migration Risk.

**Team transition.** Skills gap to the target stack, training approach (training/pairing/pilot), domain-knowledge extraction from legacy code, staffing model during migration (who maintains legacy while others build new), and the point the team stops maintaining legacy.

Migration order heuristics: non-critical well-understood capabilities first (build migration muscle), then well-tested capabilities (parity is verifiable), then performance bottlenecks (demonstrate value), then core domain logic (highest risk, full verification), then integration points last (highest coordination cost).

### 3d. Schema Change [Shape = Schema]

Use skill: `review-change-risk` to identify risk domains. Use skill: `backend-db-migration` for lock risk, expand-contract sequencing, and backfill safety. Use skill: `backend-db-indexing` for index creation lock behavior. Use skill: `ops-backward-compatibility` for application-level compatibility during transition. Backfill re-runnability is settled here, not delegated: batch by key range and make each batch a no-op on rows already correct, so a resumed run repeats no work; checkpointing is required at the duration threshold below. Load `Use skill: backend-idempotency` only where the migration also changes a write endpoint or consumer's retry or dedupe behaviour; its Gaps land as bullets under the affected Section 5 phase's Prerequisites field, severity kept, not as their own section.

**Classification.** State type and risk before planning steps.

| Type                    | Risk Level | Zero-Downtime Complexity                     |
| ----------------------- | ---------- | -------------------------------------------- |
| Add nullable column     | Low        | Low - single phase                           |
| Add table               | Low        | Low - single phase                           |
| Add index (concurrent)  | Low-Medium | Medium - locking depends on engine           |
| Add NOT NULL constraint | Medium     | High - requires backfill first               |
| Add unique constraint   | Medium     | High - requires data validation first        |
| Add foreign key         | Medium     | High - requires existing data to be valid    |
| Rename column           | High       | Very high - requires expand-contract         |
| Change column type      | High; Low for the widenings `backend-db-migration` excepts | Very high - requires expand-contract; Low - single phase for those widenings |
| Drop column             | High       | High - requires all readers removed first    |
| Drop table              | High       | High - requires all references removed first |
| Backfill existing rows  | Variable   | Medium-High - batch sizing critical          |
| Split or merge tables   | Very High  | Very high - requires dual-write phase        |

"Variable" resolves by scale: Medium below 1M rows, High at or above. Compound migrations classify each sub-change separately, state dependency order, and take the highest sub-change risk as the overall level - or the level the Type table assigns the change as a whole, whichever is higher. Decomposing a table split into steps does not make it less than a table split.

**Lock risk.** Per operation state the lock type in the engine's vocabulary (PostgreSQL: ACCESS SHARE through ACCESS EXCLUSIVE; MySQL: metadata lock + InnoDB row locks - an MDL request queues behind any open transaction that has touched the table, held to commit whether or not a statement is still running, and blocks everything behind it), estimated duration relative to table size, and whether a concurrent/online alternative exists.

| Operation                         | PostgreSQL                                      | MySQL 8.0 (MariaDB boundaries differ)                       |
| --------------------------------- | ----------------------------------------------- | ----------------------------------------------------------- |
| ADD COLUMN (nullable, no default) | Brief lock - safe                               | INSTANT on 8.0.12+ (appended position only before 8.0.29; not on tables with a FULLTEXT index or ROW_FORMAT=COMPRESSED, nor, from 8.0.29, once the table holds 64 instant row versions, which a rebuild resets - INPLACE rebuild on COMPRESSED or at the cap, COPY with writes blocked on a FULLTEXT table); INPLACE rebuild before 8.0.12 |
| ADD COLUMN with DEFAULT (PG11+)   | Metadata only for a non-volatile default; a volatile one still rewrites under ACCESS EXCLUSIVE | INSTANT on 8.0.12+ for a literal default (any position 8.0.29+; same exclusions and fallbacks); INPLACE rebuild with concurrent DML on 5.6-8.0.11. An expression default (`DEFAULT (expr)`, 8.0.13+) is COPY with writes blocked, and a nondeterministic one (`UUID()`, `RAND()`) fails with error 1674 under the default ROW binlog - add nullable and backfill |
| ADD COLUMN with DEFAULT (< PG11)  | Full table rewrite - dangerous                  | -                                                           |
| CREATE INDEX                      | SHARE lock (blocks writes) for the full build; use CONCURRENTLY (cannot run in txn) | Plain secondary index INPLACE, LOCK=NONE; FULLTEXT, SPATIAL and functional indexes need LOCK=SHARED (writes blocked) |
| ADD CONSTRAINT NOT NULL / FK      | FK: full scan under SHARE ROW EXCLUSIVE on both tables (writes blocked), `NOT VALID` defers it. NOT NULL: `SET NOT NULL` scans under ACCESS EXCLUSIVE; PG12-17 defer it via the CHECK proxy below (pre-12: no deferral), PG18+ accepts NOT NULL `NOT VALID` directly | NOT NULL is INPLACE (rebuild, concurrent DML; COPY with writes blocked on a FULLTEXT table). FK is INPLACE under `foreign_key_checks=0`, which validates nothing - reconcile existing rows in a separate checked pass - and COPY otherwise |
| DROP COLUMN                       | Brief lock - safe                               | INSTANT on 8.0.29+ (same exclusions and fallbacks, plus an indexed column, which takes the INPLACE rebuild); INPLACE rebuild with concurrent DML (scales with table size) before |

Flag any step whose traffic-blocking lock (exclusive, or SHARE / LOCK=SHARED blocking writes) is held for a duration that scales with table size at or above 1M rows as high risk. Brief metadata-only exclusive locks pass, but set a lock timeout with retry so they cannot queue behind long transactions - `lock_timeout` on PostgreSQL, `lock_wait_timeout` for metadata locks and `innodb_lock_wait_timeout` for row locks on MySQL. This table shows each operation's naive form; the sequences below avoid the worst cases.

**Expand-contract** applies to any non-additive change. Expand: add new column/table, keep old, dual-write both, read old. Migrate: new populated and validated. Promote: the post-backfill DDL and the read flip, after verification. Contract: drop old in a separate deploy once no readers or writers reference it.

- *PostgreSQL NOT NULL on large tables:* validating with a full scan takes ACCESS EXCLUSIVE. At or above 1M rows use `NOT VALID` + `VALIDATE CONSTRAINT` (ShareUpdateExclusiveLock, non-blocking). Sequence: nullable column -> dual-write -> batched backfill -> `ADD CONSTRAINT ... NOT VALID` -> background `VALIDATE CONSTRAINT` -> `SET NOT NULL` (metadata-only on PG12+ once a validated CHECK exists) -> drop the redundant CHECK. On PG18+ the CHECK proxy is unnecessary: NOT NULL is a catalogued constraint that can be added `NOT VALID` and validated directly. On a rename, relax the old column's NOT NULL before stopping dual-write.
- *MySQL/InnoDB:* prefer `ALGORITHM=INPLACE` or `INSTANT`, verifying support per operation and server version; use pt-osc/gh-ost where the operation forces `COPY` (most type changes, PK drops, charset conversion) or where replica lag must be paced - an INPLACE rebuild is online on the primary but replays serially on replicas. Multi-table `RENAME TABLE` is atomic - use it for cutovers. Unique-index builds fail on duplicate data - dedupe first. For table splits, bake new constraints into the new table's DDL and keep the old table write-complete through the rollback window after cutover (reverse sync from the new table) so a reverse RENAME is lossless.

Name the dual-write mechanism and its failure modes: trigger-based survives mixed app versions during rolling deploys; application-level is simpler to remove. Bidirectional trigger sync must suppress its own echo - `pg_trigger_depth()` or a session flag on PostgreSQL, where unguarded triggers recurse to the stack-depth limit; a session variable on MySQL, where the echoed write fails the originating statement with error 1442. A **swap** (build a new table, rename it into place) strands the dependents that bind to the object - on PostgreSQL indexes, FKs, views, triggers, RLS policies, grants and replication publications; on MySQL indexes, triggers and child FKs, while views and table-level grants bind by name and follow it to the replacement - inventory them as pre-conditions. A plain **rename** carries those dependents with the object on PostgreSQL; what holds the name as text - a string-bodied function or trigger function, a logical-replication subscriber - keeps the old name and fails at its next use, so inventory those instead; on MySQL it breaks by-name views and strands table-level grants on the old name, so re-point them. Build secondary indexes after bulk backfill unless reads need them during dual-write. Skip expand-contract only when the change is purely additive, or downtime is explicitly authorized and scheduled.

**Backfill.** Never run an unbounded UPDATE on a production table - batch by ID range or cursor, 100-1000 rows per batch, looping until the key range is exhausted (a LIMIT-based cursor batch returning fewer rows than the batch size; a fixed-width ID range passing the max id captured at start), then confirm completeness as zero rows where new and old differ. Estimate rows, batch size, rows/sec (1000-5000 for simple updates, less for joins), total duration (flag above 1 hour - risk of failure mid-run), lock held per batch, and retry safety. Any job over ~1 hour needs checkpointed resume; bulk copies via batched `INSERT...SELECT` size by measured rows/sec on a staging slice. Backfills preparing a constraint include data repair: define the survivor policy for duplicates (keep newest, merge, quarantine) and dedupe as a batched idempotent job before adding the constraint. Rows repair cannot resolve get an explicit disposition before the constraint lands - sentinel value, exclusion (archive or delete), or narrowed constraint scope; rows left NULL block NOT NULL. A backfill that approximates semantics (proxy timestamps, derived values) documents the approximation and gets data-owner sign-off before reads flip. Throttle on replica lag, pausing above the staleness the read path already tolerates and resuming at half of it - a second or two where reads are replica-routed, up to 30 s where replicas serve only analytics or CDC, slot lag still watched; the same throttle protects logical-replication/CDC consumers - backfill floods their slots, so watch slot lag, WAL retention, and how schema changes appear in decoded events; a table split also adds the new table to the publication/connector and plans its initial snapshot before cutover. Prefer a background job over an in-migration script for large tables; use application-layer dual-write with lazy migration when the backfill cannot finish before deploy. Two backfills on one table run sequentially and share one throttle budget.

### 4. Data Ownership Transfer [not Schema]

The hardest part of any boundary migration. Plan explicitly per unit.

Use skill: `architecture-data-consistency` for consistency during migration. Use skill: `ops-backward-compatibility` for schema change safety.

Per unit: current layout, target layout, migration strategy, consistency guarantee during transition, and reconciliation. Shared-database separation work (schema separation, write-path inventory) starts first even when the owning services move later.

**Strategy by case:**

- *Already shared DB* (Consolidate): no data migration - schema cleanup, remove artificial boundaries, merge models. Do not apply the full phase template.
- *Same engine, separate DBs:* schema merge with migration scripts; reintroduce the FKs and constraints the original split dropped, validating existing data first.
- *Different engines:* pick the target, migrate data.
- *Event-sourced:* merge event stores, or project to a unified store.
- *Splitting out* (Decompose): shared DB -> schema separation -> separate DB, with CDC or dual-write for sync and a reconciliation job to detect drift.

When data physically relocates, phase it: create the target -> dual-write -> backfill and verify -> read from the target -> stop writing the source -> cleanup. Reads never move before the target is both written and backfilled. Per entity in a decomposition: new service read path (from CDC) -> new service write authority -> remove source reads -> remove source writes -> remove sync infrastructure. State the consistency guarantee at each step.

**Calendar-critical systems.** For mandatory processing windows (payroll, month-end close, regulatory deadlines), identify blackout periods explicitly and schedule risky phases between them with at least a 3-business-day pre-blackout freeze, counted from the blackout's first day.

**Frozen external contracts.** Regulatory or contractual notice periods: preserve the legacy protocol behind a facade at the routing layer and freeze it until the notice period ends. The implementation may migrate behind the facade earlier; only the contract cutover is pinned.

### 5. Phasing and Cutover

The core of the plan.

Use skill: `strangler-fig-pattern` for incremental migration and coexistence [not Schema]. Use skill: `review-blast-radius` to assess per-phase risk. Use skill: `dependency-impact-analysis` for ordering across components and services. Use skill: `ops-release-safety` for rollout and deploy ordering. Use skill: `ops-feature-flags` for traffic routing and consumer cutover.

Rollout cadence follows `strangler-fig-pattern` on the non-Schema shapes and `ops-feature-flags`' Gradual Rollout ladder for the Schema read-path flip - the row matching `ops-feature-flags`' own Risk for the flipped read path; `ops-feature-flags` supplies the flag's lifecycle (owner, cleanup target) and applies to routing config the same way, and a flag's propagation bound rides in the phase's Coexistence field. Once writes have moved, the reverse sync `strangler-fig-pattern` requires is the `+ reverse sync` suffix on that unit's Section 4 Migration strategy row and a Prerequisites bullet on the phase that moves them, naming the rollback window it stays open for. Section 4's blackout rule bounds every shape's phases, Schema included. Prerequisite work (CI/CD, routing layer, event infrastructure, test harness, verification tooling) is **Phase 0**, carried in the summary table with the unit named Foundation and inapplicable fields marked N/A.

Per phase, the Output template fixes the fields. Every phase needs a rollback path and a concrete verification that must pass before the next begins - vague validation ("verify it worked") is not acceptable on a high-risk phase. A phase may move a group of units together when they share a transaction boundary; name the group in the phase header.

A stated horizon, freeze, or blackout window is answered on the Phase Summary's `Window fit` line, which places each phase against it; a stated deploy freeze is a blackout under Calendar-critical systems that no phase deploys into, risky phases also clearing its pre-blackout freeze. When the critical path through the Phase Summary (sequential phases summed, the longest of each parallel set), plus the blackout and pre-blackout freeze days it waits out, exceeds a stated horizon, say so there and re-scope: cut scope or parallelize independent phases - at most one of which contains a Route or Verify step, since `strangler-fig-pattern` advances one capability at a time, and Schema phases within one sub-change cycle stay sequential - never compress verification or bake time. Concurrent phases keep their numbers and name each other in the Phase Summary's Key Dependency column ("parallel with Phase N").

**Consumer migration.** Per affected consumer: strategy, deprecation timeline, coordination. Facade (old APIs preserved, routed internally - lowest disruption), versioned (new API alongside old with a deprecation window), or direct (consumers update - only safe with few consumers and coordinated deploys). For Schema, the equivalent is multi-service deploy ordering: non-app consumers (ETL jobs, BI dashboards, replication slots) need rows too - their "deploy" is a query or config update.

**Rollback.** Designed before the migration runs, per phase: what rollback requires (schema/data/code), data safety (rows that cannot be un-written without loss), time estimate, and trigger condition. Flag any phase whose rollback needs a backup restore - that is a go/no-go decision point. Undoing a merge or a completed backfill is materially harder than undoing a split or an additive change; say so where it applies.

### 6. Risk Analysis

Use skill: `failure-propagation-analysis` for cascading failure assessment - what a phase failure reaches; it admits hypothetical use. `ops-failure-classification` is not loaded here: it is incident-only and requires observed evidence a forward-looking plan does not have. Use skill: `ops-resiliency` for mitigation patterns.

Per high-risk scenario: blast radius (Narrow / Moderate / Wide / Critical), mitigation, rollback. Cover the risks your shape actually carries:

- **Decompose:** distributed transactions where atomicity was free, latency amplification (in-process -> network), dual-write conflicts during transition, partial-extraction smell (service exists but the source still couples to it), operational overhead, team cognitive load
- **Consolidate:** blast-radius increase (one failure now affects more capabilities), scaling mismatch across merged sub-capabilities, newly coupled deploys, data migration loss, rollback cost, ownership ambiguity
- **Modernize:** behavioral divergence, second-system effect, migration fatigue on multi-year efforts, knowledge loss as legacy experts leave, coexistence cost, sunk-cost trap, scope creep (rewrite plus new features doubles risk)
- **Schema:** lock contention on hot tables, backfill overrunning its window, replica or CDC lag, rollback requiring restore, mixed app versions reading a half-migrated shape

### 7. Verification and Governance

Use skill: `ops-observability` for monitoring patterns. Governance is settled here, not delegated: name the review gate each phase must clear, who signs it off, and the artifact that records it, in the Decision Gates slot. `ops-engineering-governance` is not loaded - its output is guardrails and process changes keyed to failure classes, not per-phase decision gates.

A migration dashboard tracks per phase: comparison metrics between old and new paths (latency, error rate, data divergence), traces spanning both, automated reconciliation for data drift, and measurable per-phase success criteria.

Behavioral verification is the gate for Modernize - shadow traffic, replay, or diff testing; matching the source system is what promotes a phase. For other shapes, name the concrete signal that proves the phase succeeded.

Governance: decision gates with an approver by role (EM, Staff, platform lead - not by individual; a `## Design Docs` `Approver:` line fills the house metadata, not the gate), specific rollback triggers, feature flags for traffic routing, and cleanup discipline - removing dead source code and sync infrastructure post-migration, since tech debt is otherwise the predictable outcome. For Schema, gates sit at the expand -> migrate -> promote -> contract transitions, flags govern the read-path flip, and cleanup is the Contract phase.

## Review Mode

When reviewing a migration plan authored by someone else:

Use skill: `architecture-review-lens` for severity taxonomy, intake, completeness audit, internal-consistency check, assumptions audit, per-factor findings, criteria scoring, questions for the author, and verdict.

Depth levels apply to authoring only; reviews run the full lens (standalone formatting defaults; the lens's skip rule covers steps that do not fit). The Section 1, 2 and 3a-7 `Use skill:` lines are authoring delegations and do not run in Review Mode - their tables and criteria are the bar the plan is measured against. Load one only where a finding's severity turns on it. This skill's planning content - the smell table, cadence gate, extraction-order criteria, classification and lock tables, backfill discipline - is valid review evidence; cite it as the bar the plan must meet. Mark structurally inapplicable factors N/A with one line; N/A is not Missing.

Supply the factor list for the plan's shape to the completeness audit. The `Required` column names the factors the verdict turns on; a factor the artifact's scope does not reach reads `N/A` with its reason, Required or not, and is not a gap. Every other factor is Present, Under-specified (partial coverage), or Missing, and the lens's own floors set severity - Under-specified Minor at least, Missing Major at least, Blocker when the decision cannot be made without it. Report depth as "full". Bound the finding set: one finding per root cause; a Present or Under-specified factor whose Wrong finding sits in another step appends ` - see F{n}` to its mark in the Completeness table (`Present - see F{n}`), a Present row carrying `-` in its three finding columns and an Under-specified row keeping its own gap finding there; a Wrong finding bearing on two factors is raised once, where the lens places it, and each factor's mark appends ` - see F{n}`. Supporting documents and code ground findings about what the plan states - including a claim they contradict, which is the sharpest kind - but do not open new subject areas the plan is silent on. A defect they reveal outside the migration's scope is named in one closing line after the Verdict, not scored. Where a Blocker already forces rework, Minors and Nits stay in their lens step as one-line entries, and the Verdict's required changes list the Blockers first. `stack-detect` still runs in Review Mode: it grounds merge feasibility and target-stack claims the plan asserts, and for Schema the engine and version its lock analysis depends on. It lands in the lens's Review Context as a `- **Stack:**` bullet in the Output template's Stack form (`<stack> (plan-stated)` when read from the plan), added after the lens's depth item with a `- **Shape:**` bullet beside it, never as its own block. The driver validation gate applies in review: a driver that fails it makes the Migration driver factor Present-but-wrong at Blocker, and the verdict names the cheaper remedy; a genuine driver stated without cheaper-remedy validation is under-specified at Major. A DB-engine change embedded in a Modernize plan is audited under the Modernize data-migration factor, with the Schema quality checks applied to its cutover steps.

**All shapes:**

| Factor                   | Required | What "Present" Looks Like                                                    |
| ------------------------ | -------- | ---------------------------------------------------------------------------- |
| Current state assessment | No       | Inventory, deploy/operational profile, pain points justifying the migration  |
| Boundary analysis (not Schema) | No | Per-boundary owner, entities, dependencies, and failure isolation; `N/A` for a single-service in-place rewrite |
| Migration driver         | Yes      | Specific and validated against cheaper same-shape remedies; not "it's old"   |
| Phasing                  | Yes      | Sequenced with risk-ordered rationale, not "then we migrate"                 |
| Per-phase rollback       | Yes      | Each phase has a rollback path; irreversible steps flagged explicitly        |
| Per-phase verification   | Yes      | Concrete, checkable criterion gating promotion to the next phase             |
| Risks and mitigations    | No       | Shape-appropriate risks with mitigations, not generic caution                |
| Consumer migration       | Yes*     | Per consumer: strategy, timeline, coordination (Schema: deploy ordering)     |
| Cleanup and decommission | No       | The step that removes dead source code and sync infrastructure, with its trigger |

*Required when consumers are external or cross-team.

**Decompose adds:** domain decomposition with per-service data ownership (Yes); target services named with responsibility and failure mode (Yes); strangler-fig coexistence and traffic routing (Yes); data ownership transfer per service (Yes); cross-cutting concerns - auth, observability, pipeline - as Section 7 observability and the Phase 0 prerequisites (No); governance (No).

**Consolidate adds:** over-split detection with specific signals (Yes); merge candidates with bounded-context rationale (Yes); post-merge boundaries and data ownership (Yes); data reunification including FK reintroduction and backfill (Yes); backward compatibility during transition (No); operations ownership of the merged system - on-call and runbooks (No).

**Modernize adds:** target stack named with rationale (Yes); behavioral inventory and how it is captured (Yes); behavioral verification - shadow, replay, diff (Yes); data migration with schema mapping and dual-run consistency (Yes); phased cutover with rollback gates, not a one-shot swap (Yes); team transition (No); scope discipline - explicit non-goals, carried on the output's `Scope:` line (No).

**Schema adds:** change classification per sub-change (Yes); lock risk per operation with duration and alternative (Yes); expand-contract for non-additive changes or explicit justification for skipping (Yes); application backward compatibility with old and new shape (Yes); batched idempotent backfill when rows need updating (Yes**); backup-restore dependency flagged as go/no-go (No).

**Required only when existing rows need updating.

Quality checks beyond the standard lens - a check's preset severity is a floor, not a ceiling:

- **Big-bang cutover** (code and data in one deploy, or a one-shot swap): Blocker for any system serving real users
- **Shared database across services in steady state** (Decompose): Blocker unless an explicit transitional phase
- **Distributed transactions assumed to behave like local ones** (Decompose): Blocker
- **Merge target without bounded-context rationale** (Consolidate): Major; ignoring bounded contexts recreates the original problem
- **Endpoints unified but data left sharded across old service DBs** (Consolidate): Major; partial consolidation is often worse than none
- **No consumer migration plan** (Consolidate/Decompose/Modernize): Blocker when consumers are external or cross-team; a consumer list with no strategy per consumer is no plan
- **Rewrite without behavioral inventory** (Modernize): Blocker; rewrites without behavioral capture fail to match
- **"Modernize and add features" combined scope** (Modernize): Major minimum; usually doubles timeline and risk
- **Target stack justified only as "modern"** (Modernize): Major
- **Unbounded UPDATE/DELETE on production** (Schema): Blocker; never acceptable
- **NOT NULL, FK, or unique constraint added without backfill or validation** (Schema): Blocker
- **Expand-contract skipped on a non-additive change with no downtime authorization** (Schema): Blocker
- **Rollback requires backup restore but is not flagged go/no-go**: Major minimum, often Blocker
- **No cleanup plan for dead source code post-migration**: Major; tech debt is the predictable outcome. Retiring the whole system passes only when the plan names the decommission step and its trigger; a standby window of any length is not a decommission step
- **Vague verification ("confirm it worked")**: Minor; promote to Major on a High or Critical risk phase

A check fires when its substance is met even if wording differs - a big-bang code merge with a deferred data merge still fires the big-bang check, and a compound schema change that is non-additive in aggregate is not "single phase additive" because each sub-change looks additive alone. Concretely stated but wrong content promotes severity; vagueness does not excuse it. A plan that concretely commits to the opposite of a factor's bar is Present-but-wrong, not Missing - Missing means the plan is silent on it. Record each hit once, in the lens step that owns it (Missing or under-specified factor -> Completeness; internal contradiction -> Internal Consistency; Present-but-wrong content -> the step the lens's placement order names, Per-Factor Findings by default), numbered with the lens's F-numbers.

Output header: `# Migration Plan Review` and use the output structure defined in `architecture-review-lens`. Skip the plan Output template below. In this mode the Review Self-Check replaces the authoring Self-Check (self-checks are applied internally, never emitted in the deliverable):

- [ ] Step 1: behavioral-principles loaded before any step; stack-detect second, carried in Review Context
- [ ] All factors audited for the plan's shape with Required marking applied; verdict driven by highest severity
- [ ] Quality-check hits recorded once in the correct lens step and numbered
- [ ] Every finding cites a plan section; non-Approve verdict lists required changes

## Output

```markdown
# Migration Plan: {Shape} - {system or change}

Shape: {Decompose | Consolidate | Modernize | Schema}

Scope: {what this plan covers; any deferred second shape}

Assumptions: {stated assumptions from partial inputs}

Stack: {<language> / <framework> | <language> (no framework detected) | <stack> (prompt-stated) | <stack> (plan-stated) | unknown}{; engine <database and version>, <migration tool>} {engine clause on Schema only; plan-stated in Review Mode only}

Reviewer: {design-reference-pattern's Reviewer value} {only when design-reference-pattern's Reviewer is not `none supplied` and no house reviewers slot holds it}

Attribution: {design-reference-pattern's Attribution sentence} {only when design-reference-pattern was loaded}

## 1. Current State

Overview:

Deployment Profile: {frequency, duration, rollback rate; Schema: the deployment model (single service, multi-service, rolling, blue-green) instead}

Knowledge Concentration: {bus factor per unit; n/a on Schema}

Pain Points:

### Inventory
<!-- Decompose: modules + coupling. Consolidate: services + consumers + team.
     Modernize: capabilities + test coverage. Schema: tables, row counts, engine/version.
     The shape-specific facts ride in Notes. -->

| Unit | Responsibility | Data Owned | Depends On | Notes |
| ---- | -------------- | ---------- | ---------- | ----- |

Transitive dependencies: {one line per unit - its code, data and config dependencies, each classified severable or requires-migration} {deep only}

Knowledge gaps: {unknown or unverifiable facts: what each blocks + discovery task (method, owner); "none" when the codebase was readable and nothing is outstanding}

### Landscape  <!-- multi-system migrations only; omit otherwise -->

| From (initiator) | To | Protocol | Coupling | Confidence | Notes |
| ---------------- | -- | -------- | -------- | ---------- | ----- |
|  |  | sync call / async event / batch / direct DB / direct cache | Tight/Loose | Confirmed/Inferred |  |

| Cross-System Risk | Category | Affected Systems | Severity | Evidence |
| ----------------- | -------- | ---------------- | -------- | -------- |
|  | SPOF / Shared data / Missing capability | | High/Medium/Low | |

## 2. Boundary Analysis  <!-- omit for Schema -->

| Boundary | Owner | Data Owned | Exposed Contract | Hidden Internals | Failure Isolation | Notes |
| -------- | ----- | ---------- | ---------------- | ---------------- | ----------------- | ----- |

| From | To | Pattern | Data Exchanged | Trade-off |
| ---- | -- | ------- | -------------- | --------- |
|      |    | Sync API / Async event / Shared cache / Data replication / Direct DB read (violation) / Direct DB write (violation){ (inferred)} |  |  |

Shared-kernel entities:

Cross-boundary events:

## 3. {Decomposition | Consolidation | Modernization | Schema Change}

<!-- Decompose: target-shape decision (chosen end state, candidates rejected and why, or the supplied target validated with concerns) + target service inventory (service, responsibility, data owned, owning
     team, communication, consistency) + cadence-gate result + extraction order + the
     communication-model decision (chosen, alternatives, reason, trade-off, reversibility,
     review trigger, risk) + interoperability when the target stack differs.
     Consolidate: smells detected (smell, services, evidence, recommendation) + merge map
     (group, services merging, resulting service, justification) + services staying separate.
     Modernize: target stack decision (chosen, alternatives, reason, trade-off, reversibility,
     review trigger, risk) + behavioral inventory + team transition + migration order.
     Schema: classification per sub-change (type, risk level, zero-downtime complexity) +
     lock risk per operation (step, operation, lock type, duration, lock timeout and retry, alternative) +
     backfill plan (rows, batch size, rows/sec, duration, lock per batch, throttle, checkpoint,
     retry safety, survivor policy and unrepairable-row disposition) +
     dependency order across sub-changes + the overall level (the higher of the highest sub-change and the whole-change Type level). -->

## 4. Data Ownership Transfer  <!-- omit for Schema -->

### {Unit or entity group}

| Aspect                | Detail                              |
| --------------------- | ----------------------------------- |
| Current location      |                                     |
| Target location       |                                     |
| Migration strategy    | CDC or event-fed projection / dual-write / batch sync / read from legacy / shared database / allocator handover / none - stateless / schema merge / schema cleanup only / event-store merge or projection / full migration{ + reverse sync} |
| Transition period     |                                     |
| Consistency guarantee |                                     |
| Reconciliation        |                                     |

## 5. Phases

### Phase 0: Foundation  <!-- when prerequisite work exists -->

What: {CI/CD, routing layer, event infrastructure, test harness}

Verification: {what proves the foundation is ready}

Rollback: {how the foundation is bypassed or removed - a routing layer in front of live traffic reverts to direct-to-legacy by config; N/A only for work that changes no production path, such as CI/CD or a test harness}

Duration:

### Phase {N}: {unit or group}

What:

Prerequisites:

Data strategy: {how ownership or shape moves}

Coexistence: {how old and new run together; routing - job handover named here}

Verification: {concrete criterion gating the next phase}

Rollback: {revert path; data safety; time estimate; trigger; backup restore required or not}

Duration:

<!-- Schema phases are backend-db-migration's Expand / Migrate / Promote / Contract (Apply for
     a single-phase change), Promote widened here to hold the read flip as well as the post-backfill
     DDL - validate, set default, SET NOT NULL - and omitted only when neither remains; each with a step table:
     | Step | Action | Pre-condition | Lock Risk (grade None - DML only (`backend-db-migration`'s `Low - DML only`) / Low / High / Very High, type, duration, timeout and retry) | Rollback | Validation |
     A compound change runs one cycle per sub-change in dependency order, each cycle's
     phases numbered separately; combine cycles only when steps share a deploy or lock
     window. Insert additional deploy phases and renumber as needed; a defaulted column
     on any path but metadata-only (an online InnoDB rebuild included) emits backend-db-migration's
     Expand, Migrate and Promote; any other purely additive change emits one phase, named Apply. -->

### Phase Summary

| Phase | Unit | Risk Level | Duration | Key Dependency |
| ----- | ---- | ---------- | -------- | -------------- |

Window fit: {the phases mapped to the stated horizon and freeze or blackout windows; an overrun named with its re-scope} {only when one was stated}

<!-- `Risk Level` is Low / Medium / High / Critical on every shape - not the Schema classification's five-point scale and not the blast-radius scale. Where a source used another, convert into it and say so - Low -> Low, Low-Medium -> Medium, Medium -> Medium, High -> High, Very High -> Critical, Variable resolved first per Section 3d; on Schema the overall level is Section 3d's overall (the higher of the highest sub-change and the whole-change Type level, converted), raised to `review-change-risk`'s where that is higher, and each phase takes it unless its own worst-case impact is lower - say so on the row; on the other shapes it is the phase's own worst-case impact against that scale. -->

### Consumer Migration  <!-- Schema: multi-service + non-app consumer ordering -->

| Consumer | Current | Target | Strategy | Timeline | Coordination |
| -------- | ------- | ------ | -------- | -------- | ------------ |
|          |         |        | Facade / Versioned / Direct (Schema: query or config update) |  |  |

Phases requiring backup restore to roll back: {list, or "none"}

## 6. Risks and Mitigations

| Risk | Blast Radius | Mitigation | Rollback |
| ---- | ------------ | ---------- | -------- |
|      | Narrow/Moderate/Wide/Critical | | |

## 7. Verification and Governance

### Migration Dashboard

| Phase | Signal | Threshold | Source | Action When Breached |
| ----- | ------ | --------- | ------ | -------------------- |

### Phase Success Criteria

| Phase | Criterion | Measurement | Target |
| ----- | --------- | ----------- | ------ |

Decision Gates: {per phase: the gate, its approver by role, and the artifact that records it}

Rollback Triggers:

Feature Flags:

Cleanup Plan:

## Failure Simulation {deep only}

{Highest-risk phase walked end to end: cause -> propagation -> user impact ->
 mitigation -> recovery.}

**Blast radius:** {Narrow | Moderate | Wide | Critical}

**MTTR estimate:**

**Gap identified:**

## Staff-Level Summary

- Feasibility: {Recommended | Conditional - <the prerequisite gate>{; <driver unconfirmed, cadence unmeasured, or both>: <what confirms each>} | Conditional - <driver unconfirmed, cadence unmeasured, or both>: <what confirms each> | Not recommended}
- Why not recommended: {reason} {only when Feasibility is Not recommended}
- Recommended alternative: {what to do instead} {only when Feasibility is Not recommended}
- {Shape-specific headline: services before -> after; target stack; change type and risk}
- Estimated duration: {weeks or quarters; the critical path through the Phase Summary - sequential phases summed, the longest of each parallel set - each phase's being its bake plus its build or backfill estimate, plus the blackout and pre-blackout freeze days it waits out, basis named}
- Highest-risk phase: {which and why}
- Key prerequisite: {what must happen before the migration starts}

## Appendix {only when design-reference-pattern returned a reference (not `built-in`); the house Appendix heading when one exists}

{elaboration relocated from the body, each topic with one line saying why it sits here}
```

## Self-Check

- [ ] Step 1: behavioral-principles loaded before any step; stack-detect second
- [ ] Shape stated; sections produced match the shape and depth (Schema omits 2 and 4)
- [ ] Landscape built when the predicate holds, every row carrying its confidence; Knowledge gaps listed with discovery tasks
- [ ] House pattern, when loaded: every required section placed or appended with its reason; the Appendix holds depth only
- [ ] Driver validated against cheaper same-shape remedies; a failed driver produced the Not-recommended deliverable, not hypothetical phases
- [ ] Boundaries follow domain ownership; one owner per entity in steady state (not Schema)
- [ ] Shape section complete: cadence gate and extraction order (Decompose) / smells and merge map (Consolidate) / target-stack rationale and behavioral inventory (Modernize) / classification, lock risk, expand-contract and backfill discipline (Schema)
- [ ] Data ownership transfer has an explicit per-unit strategy with consistency guarantee (not Schema)
- [ ] Every phase has a rollback path and a concrete verification gating the next; backup-restore phases flagged
- [ ] Consumer migration or multi-service deploy ordering addressed
- [ ] Shape-appropriate risks carry blast radius and mitigation
- [ ] Verification signals and per-phase success criteria named; decision gates carry gate, approver by role and recording artifact; rollback triggers named; cleanup planned
- [ ] If depth = deep: dependency deep-dive and failure simulation present

## Avoid

- Moving the hardest, most-coupled unit first
- Assuming the new system is better until proven by traffic
