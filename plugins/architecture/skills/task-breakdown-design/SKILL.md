---
name: task-breakdown-design
description: "Break a system design (HLD/LLD) into an implementable task graph: phases, dependency order, critical path, sizing - or review one already written."
agent: architecture-planner
metadata:
  category: planning
  tags: [planning, task-breakdown, system-design, hld, lld, critical-path, review]
  type: workflow
user-invocable: true
---

# Design-to-Tasks Breakdown

Turn an approved system design (HLD and/or LLD) into an engineering task graph - or review a breakdown someone else authored against the design it claims to implement. One workflow, two modes. Audience: the architect or tech lead who owns the design and is planning the build.

Consumes a design doc as primary input - ideally the output of `task-design-architecture` (Sections 1-12), but any HLD/LLD works. In Breakdown Mode it produces a task plan; in Review Mode it produces severity-tagged findings and a verdict. Never implementation code or a design doc.

## When to Use

- **Breakdown:** an architecture design is signed off and needs to become buildable tasks; turning an HLD/LLD into a dependency-ordered plan before committing a timeline; surfacing hidden complexity (migrations, backward compat, rollback, observability) the design implies but did not task out.
- **Review:** a colleague's task plan needs sign-off before the team commits; checking a breakdown against the design it claims to implement; sanity-checking dependency order, critical path, and sizing before a timeline is set.

## Mode Detection

A pasted task breakdown (phased tasks, dependencies, sizes) with no authoring request is **Review Mode** even without a verb. A design doc, HLD/LLD, or rough scope handed in for planning is **Breakdown Mode**. If the input contains both a design and a plan built from it, default to Review (the plan is the artifact under review; the design is the ground truth). When both readings stay plausible after that, ask; where no answer can arrive (a subagent, a batch run), proceed in Breakdown and say so.

## Inputs

**Breakdown Mode.** Required: a system design - HLD, LLD, both, or an ADR that fixes the design. A `task-design-architecture` proposal or a `task-design-brief` is the ideal shape but not required. Optional: constraints, exclusions, owning teams, capacity.

When input is a thin sketch rather than a real design, say so, list the design sections that would sharpen the plan, and break down on stated assumptions rather than inventing architecture. Do not design the system here - if a load-bearing decision is absent (sync vs. async, storage choice), raise it as an Open Question or spike, never resolve it silently.

**Review Mode.**

| Input | Required | Notes |
| --- | --- | --- |
| Task breakdown | Yes | The plan under review - phases, tasks, dependencies, sizes |
| Source design | No | The HLD/LLD the plan implements. When present, coverage is checked against it; when absent, coverage is judged against the plan's own stated scope, and the missing design is noted in Review Context |
| Constraints | No | Capacity, deadlines, team boundaries that bound feasibility |

Review the plan as written, not the plan you would have authored. Facts you know that the plan omits (a hidden consumer, a compliance deadline) enter as reviewer assumptions in Review Context and may ground findings - cite them as "reviewer context". Where the plan's own preamble describes the design instead of a separate design being supplied, that preamble is the stated scope: judge coverage against it and record in Review Context that the design itself was unavailable. When neither a design nor a stated scope is present, say so and review only internal soundness (dependencies, sizing, structure).

## Setup - Steps 1 and 2 of both modes

Step 1: Use skill: `behavioral-principles`. Step 2: Use skill: `stack-detect`. Stack output names the test framework, and the migration tool (stack-detect's `Additional` line, else the repository's migration layout read directly - `alembic.ini` or a `<dir>/versions/` beside `env.py` Alembic, `db/migrate/` Rails, `db/migration/` Flyway, `<app>/migrations/` Django - else the framework's or ORM's own - Rails, Django, Prisma - else `unknown`), for the tasks that cite them; in Review Mode it grounds the Coverage Audit's Data row. If unknown, proceed stack-agnostic; when the prompt names a stack and detect returns `unknown`, trust the prompt and record the assumption.

---

## Breakdown Mode

### Step 3 - Map the Design to Work

Read the design and extract the work it implies. Match the design's content to the rows below by topic - the bold label is the key; the trailing S-numbers are `task-design-architecture` section hints, present only when the input follows that template. For a free-form HLD/LLD, ignore the S-numbers and map by heading or topic.

| Design content | Produces |
| --- | --- |
| **Module Boundaries / Components** (S2, S3) | Foundation tasks - one per new/changed module or data owner |
| **Data and Consistency Model** (S4) | Foundation tasks of type `data`, one per New or Changed Entity Model row; schema, migration, backfill |
| **API Contracts** (S11) | Build + Integration tasks per endpoint group; contract tests |
| **Communication Model** (S3) | Integration tasks - events, queues, sync calls between components |
| **Failure and Risk Analysis** (S5) | Ops-Readiness tasks - circuit breakers, retries, idempotency |
| **Observability Plan** (S6) | Ops-Readiness tasks - metrics, traces, alerts, SLO wiring |
| **Performance and Capacity** (S7) | Validation tasks - load/burst tests against stated targets; infrastructure tasks for the stated scaling model |
| **Deployment Strategy** (S8) | Ops-Readiness tasks - rollout mechanism, migration order, rollback drill, flag config |
| **Security Model / Authorization** (S3, S11) | Foundation + Ops-Readiness tasks - authz enforcement on each sensitive surface, audit logging, retention, key rotation |
| **Guardrails** (S10) | Validation tasks - lint/arch-test rules that enforce each guardrail |
| **Verification Plan** (S10) | Validation tasks grouped by Level, each depending on the work its Claim covers; a `rollout phase <n>` or `post-release` Gate is an Ops-Readiness check instead |
| **Trade-Off / Significant Decisions** (S9) | Spikes where a decision is deferred; an `analysis` task per Hard-reversibility decision whose ADR is still unwritten |

State which design sections you drew from. If a required design section is absent (e.g., no failure analysis for a high-blast-radius change), flag it under Open Questions rather than fabricating tasks. A design whose own status is below approved but which the request treats as signed off is broken down as written - its defects raised under Open Questions or as spikes, corrected in a task only as the deep-dive rule in Step 4 allows - its status recorded under Design Coverage.

When the input is a `task-design-brief`, its change-inventory rows are the primary mapping surface - one or more tasks per row, phased by Kind: service -> Foundation scaffold + Build logic (a Modified service -> Build only); table/column, infra -> Foundation (a Modified column whose schema does not change -> Build; a Removed column or endpoint waiting on its readers -> Integration); endpoint, job -> Build; event/queue, third-party -> Integration; config -> Ops Readiness (a flag a Build task reads -> Foundation). A component the diagram marks `- new` or `- changed` but the inventory lacks is a design gap under Open Questions; an unmarked one is current system and yields no task. Its Rollout and Back-out section supplies the Ops-Readiness tasks, and its remaining sections map by heading or topic through the table above. A row whose `Also touches` or `If it goes wrong` cell is marked `assumed` or `unknown` still yields its tasks: that cell is raised by the once-only rule below, and only work depending on it waits on the answer - never plan against it as verified. Its `Spike:` lines become `SP<n>` spikes; its confirm-questions and its `(assumed)` Switch and back-out data values go to Assumptions and Open Questions - each such cell or value raised once, as its `SP<n>` spike when the brief made it a Spike line, otherwise as the Open Question.

### Step 4 - Hidden Complexity Scan

The design names components; this scan names the risks inside building them. Walk the checklist, state which signals apply with one-line evidence citing the design (a section, a heading, or a quoted phrase). The trailing S-references below are `task-design-architecture` hints; on a free-form doc cite the heading instead. Skipping the scan is the most common failure of this workflow.

| Signal | Look for in the design |
| --- | --- |
| Database changes | New table/column/index; zero-downtime required; backfill (S4) |
| Data store migration | Moving data between databases (Postgres->DynamoDB) or caches (Memcached->Redis) |
| API or protocol contract change | New/changed endpoints, field changes, auth-token format (S11) |
| Auth / permissions | New roles, scopes, token formats, key rotation - or a sensitive surface (money, bulk PII, admin action) with authz conspicuously *unstated* (S3, S11) |
| PII / compliance | Bulk export or new exposure of personal data, audit-logging, data-subject-access, retention (a data-export or reporting design implies this even when it never says so) |
| Async / events | New queues, topics, consumers; idempotency requirements (S3) |
| State machine | Lifecycle states + transition rules |
| Domain calculations | Billing, tax, shipping, refunds, prorations |
| Backward compatibility | Old and new behavior coexist during rollout (S8, S11) |
| Rollback | Can it be reverted? What data would be inconsistent? (S8) |
| Feature flag | Design calls for gradual rollout or kill switch (S8) |
| Observability | New flows need logs, metrics, traces (S6) |
| Test surface | Contract, integration, load, webhook replay |
| Deploy coordination | Cross-service or cross-team ordering; consumer SDK distribution (S8) |
| Third-party integration | External APIs, webhooks, SDKs |

A signal is **material** (load the deep-dive) when the design's own text shows it touching production data, money, auth, an externally consumed contract, or the rollout mechanism. Judge that from the source, not from tasks you have not written yet. Otherwise note it and move on. Summarize non-applicable signals in one line ("Checked, not applicable: ...").

Deep-dive mapping (load only when material):

- DB schema or data changes, including a move between databases -> `Use skill: backend-db-migration` (its linked-block form covers the move; a cache-store move has no DDL and is handled inline)
- Schema, API, or protocol contract *change* -> `Use skill: ops-backward-compatibility`. A *net-new* published contract (a new event, endpoint, or export) has no old behavior to stay compatible with; its risk is deployment ordering - provider-first, consumers adopting at their own pace - which needs no deep-dive: name the order in the consumer tasks' `Depends on`. Coexistence behind a flag with no contract change is the Feature flag route
- Cross-service / cross-team dependencies with a named counterpart (a consumer that waits, a team that must deploy) -> `Use skill: dependency-impact-analysis` - its Deployment Order sets the affected tasks' `Depends on` and the Dependency Order (a `Single deploy` line yields a Validation task for the verification it names; `No Impact` yields no ordering), and a consumer whose Owner reads `owner unknown - find before deploy` is written `external (owner unknown)` and raised under Open Questions; a net-new contract with none yet stays inline per the previous bullet
- Flag-gated rollout -> `Use skill: ops-feature-flags` - its Cleanup target yields an Ops Readiness flag-removal task; a permanent flag's Valid states and Review date go in its flag-config task's description
- Work the design implies will touch production data, money, auth, or cross-service contracts -> run `Use skill: review-blast-radius` and `Use skill: review-change-risk` on the single riskiest one, judged from the design before tasks are drafted. Cite `review-change-risk`'s Overall Risk Level (with its `Provisional - N of M domains assumed` note when present) and `review-blast-radius`'s `Blast Radius:` level and Reversibility, not `review-change-risk`'s Reversibility line, in that task's Complexity signals; `review-blast-radius`'s unverified markers ride into the citation as emitted. Where several qualify, take the most sensitive surface - money and data integrity first, then auth, then cross-service contracts - and within one surface the one hardest to reverse

A material signal with no route above is handled inline: name it under Complexity signals and let it shape the task's size and description - the absence of a route is not permission to skip it. Deep-dives inform task descriptions, sizes, and flag rationales - cite their findings inline in the affected task's Complexity signals, in the Scope and Risk Flag they drive, and as one clause each on the Complexity Signals section's `Deep-dives loaded` line; do not paste their output blocks into the artifact. Where a deep-dive's required mitigation contradicts the design's text (a one-deploy rename, a rollout ladder), the task is written with the mitigation and cites the deep-dive, and one Open Question names the design sentence it departs from. A `review-blast-radius` citation carries the line as emitted; in its two-state form the leading `Mitigation:` tag rides along, because it decides which value binds: the mitigated level when the leading tag is `in-place:`, the unmitigated one when it is `required:` (e.g. "Blast Radius: Critical (unmitigated) -> Moderate (with verified PITR) - Mitigation: required: - binds Critical").

### Step 5 - Generate Tasks

Group by phase; include only phases that apply:

- **Foundation** - data model, contracts, infra that other work depends on
- **Build** - primary component logic from the design
- **Integration** - wiring components to each other, events, external services; a removal (a dropped column or endpoint) that waits on its readers leaving
- **Validation** - tests, contract checks, load tests, guardrail enforcement, QA
- **Ops Readiness** - observability, runbooks, flag config, rollback drill

Each task:

- **Name** - action-oriented ("Implement dual-mode /auth/validate"). Never "Backend work" or "Testing".
- **Type** - one of: `implementation`, `infrastructure`, `data`, `validation`, `ops`, `analysis` (specs, contracts, audits, decision records)
- **Description** - one or two sentences; what to build, not how
- **Traces to** - the design section, heading, or component this task implements (e.g., "S3 NotificationRouter", or a free-form heading like "Approach: WebSocket gateway"). An ops-readiness task may trace to an implied need the design carries rather than states (e.g., observability or rollback for a flagged rollout) - that is not scope creep. A task tracing to nothing in the design is scope creep - move it to Scope and Risk Flags. When the design cites requirement IDs (`R<n>`, from a requirements analysis), the trace ends with the IDs the task serves (`S4 Entity Model: Shipment (R2, R5)`). An in-scope R-ID - one cited on an in-scope line of the design's functional scope, or on a change-inventory row's Why cell in a design brief, whatever a supplied analysis says - that no task traces to is listed under Design Coverage's `Requirements without a task` and raised as an Open Question.
- **Depends on** - task name(s), `SP<n>` for a spike outcome, external (<team/system>), workstream (<same-team effort it waits on>), or none
- **Size** - S (under 1 day) / M (1-2 days) / L (over 2 and up to 5 days) / XL (over 5 days - listed under Backlog with a Split note naming the cohorts or waves it breaks into). Size measures engineering effort; fixed elapsed time (soak windows, parallel runs) goes in the description, not the size.
- **Complexity signals** - required for L or XL and on any task citing a deep-dive; cite which Step 4 signals justify the size. The signals check the effort estimate rather than replace it: a task carrying two or more, or any single signal touching production data or an externally consumed contract, rarely lands below L, and one that also spans cohorts, waves, or another team's schedule is sized on its effort across all of them - XL once that passes 5 days. A deep-dive that reads the signal as low risk (backend-db-migration's Low lock risk on an additive column) releases that floor - cite it
- **Split** - the cohorts or waves it breaks into: always on XL, and on any task that ships one mechanism to several teams in waves (Step 6). An XL task is listed under Backlog rather than in a phase
- **Tag** - optional, only `nice-to-have` or `risk-reduction`

When a size hinges on a design decision the doc left open (sync vs. async), state the assumption in the description and the alternative under Open Questions, raise a spike, or both when the decision is load-bearing - break down the assumed path so the plan is usable, and spike the decision so it is not mistaken for settled. Do not pick for the architect. When one open decision governs most of the plan, still break down the assumed path and mark every dependent task with the assumption - a plan the architect can correct beats a spike alone. Shrink to the spike plus decision-independent prep only when the alternatives produce disjoint task sets.

### Step 6 - Dependency Order and Critical Path

A stated capacity bounds how many chains run in parallel - name that count; a stated freeze or release cadence is a Scope and Risk Flag on the tasks it bounds; the plan assigns no engineers or dates. Number tasks with blocking relationships:

```
1. Define JWT spec (no deps)
2. JWKS endpoint infra (requires: 1)
3. Dual-mode /auth/validate (requires: 2)
4. Publish consumer SDK and migration guide (requires: 3)
5. Retire legacy token validation (requires: 4; external (Billing adoption), external (Search adoption))
```

**Critical path** = longest chain by hop count of dependent tasks (do not sum sizes; external dependencies and spikes are not hops) - this skill's hop-count form, not CPM's duration-weighted one. Hops rather than summed effort - the path answers sequencing, not elapsed time. If chains tie on hops, pick the one carrying more external coordination, then larger sizes. Name the chain in arrow form and add one sentence on *why* it pins delivery (size, externality, cross-team sequencing). Where a shorter chain carries materially more risk, name it under Scope and Risk Flags: the critical path answers sequencing, not danger.

When tasks depend on other teams or external systems, name the owning team in `Depends on` so the critical path surfaces team-coordination risk. Another team's deliverable is an `external (<team>)` dependency, not a task - create tasks only for work your team executes. The work your team does to obtain it - raising the request, supplying the schema, verifying the grant - is your task; the deliverable itself stays the external dependency. Where one mechanism your team builds ships to many teams, that is a single task carrying those teams as its Split waves (whatever its size), plus an external dependency for each team whose adoption gates a later task - not one task per team. Spikes carry an `SP<n>` ID - not `S<n>`, which this skill already uses for design sections - and are cited by it in the Dependency Order when other tasks depend on their outcome, but stay in the Spikes section and do not count toward the task count.

### Step 7 - Scope and Risk Flags

Surface plan-level flags, each with a verdict: `proceed`, `proceed - gated on <external dependency>`, `de-scope`, `add spike`, `split epic`.

- **Design gaps:** load-bearing decisions the design left open; required sections absent for the blast radius (e.g., no rollback plan for a Wide change)
- **Scope creep:** work the plan needs that the design did not call for; tasks with no design trace
- **Hidden risks:** L/XL tasks on the critical path; data tasks with rollback complexity; integration blocked on external teams; tasks with unclear complexity (needs a spike); domain-calculation tasks (billing, tax, shipping)
- **XL tasks** stay in the backlog with their Split note; promote to `split epic` only when the cohorts that note names each need their own dependency order and delivery timeline, not merely their own ticket

When the verdict is `add spike`, define:
- **Question:** specific unknown
- **Done condition:** what the spike must produce
- **Time-box:** maximum duration before it concludes with a finding

### Breakdown Output Format

```markdown
# Design-to-Tasks Breakdown: <Feature / System>

**Stack:** <<language> / <framework> | <language> (no framework detected) | <stack> (prompt-stated) | unknown> | **Design source:** <task-design-architecture proposal | design brief | HLD | LLD | HLD + LLD | ADR | sketch> | **Tasks:** <count, Backlog included, spikes excluded>{ | **Capacity:** <stated team constraint> - <N> parallel chains}

## Design Coverage

- Sections/areas drawn from: <list, e.g., S2 boundaries, S4 data model, S11 API>
- Sections absent or thin: <list; each surfaces below as a Design gap or Open Question>
- Requirements without a task: <in-scope R-IDs no task traces to, each also an Open Question | none | n/a - the design cites no requirement IDs>
- Design status: <stated status> - broken down as written at the request's instruction {only when the design's status is below approved}

## Complexity Signals

- **<signal> (material):** <one-line evidence citing the design>
- **<signal> (noted):** <applies but not material - one line>
- **Checked, not applicable:** <non-applicable signals in one line>
- **Deep-dives loaded:** <atomics that fired, each with the value cited in one clause, or "none material"; name any that were unavailable>

## Tasks

### Foundation

#### <Task name>
- **Type:** implementation | infrastructure | data | validation | ops | analysis
- **Description:** <what to build>
- **Traces to:** <design section / component>{ (R<n>, ...)}
- **Depends on:** <one or more of task(s), `SP<n>`, external (<team/system>), workstream (<same-team effort>); or none>
- **Size:** S / M / L / XL
- **Complexity signals:** <Step-4 signals> {on L/XL and on any task citing a deep-dive; omit otherwise}
- **Split:** <cohorts or waves> {on every XL task and on any task shipping in waves; omit otherwise}
- **Tag:** nice-to-have | risk-reduction {omit otherwise}

{repeat per task; omit phases with no tasks}

## Backlog

#### <XL task name>
- **Phase:** <the phase it would sit in>
{then every field from the task template above, Split included}

## Dependency Order

{numbered list with `requires:` clauses}

**Critical path:** Task A -> Task C -> Task E - <why this chain pins delivery>

## Scope and Risk Flags

- **<flag>:** <proceed | proceed - gated on <external dependency> | de-scope | add spike | split epic> - <one-line rationale>

## Spikes

- **SP1 - <short name>**
  - **Question:** <specific unknown>
  - **Done condition:** <what the spike must produce>
  - **Time-box:** <maximum duration before it concludes with a finding>

## Assumptions and Open Questions

- <assumption made due to missing design detail>
- <each Open Question Steps 3-5 raise that would change the breakdown, e.g. a design decision left open, an in-scope R-ID with no task, or a design sentence a deep-dive mitigation departs from>
```

Omit empty sections (Backlog, Spikes, Scope and Risk Flags, Assumptions).

### Breakdown Self-Check

- [ ] Step 1: behavioral-principles loaded
- [ ] **Step 2 (Setup):** stack-detect loaded; prompt-stated stack honored when detect is unknown
- [ ] **Map:** design sections drawn-from and absent listed; every task traces to a design section/component, with its R-IDs when the design cites them; in-scope R-IDs with no task listed under Design Coverage and raised as Open Questions; no architecture invented
- [ ] **Scan:** every applicable signal listed with design-citing evidence; material deep-dive atomics loaded
- [ ] **Tasks:** each has Name, Type (from enum), Description, Traces-to, Depends-on, Size; L/XL and deep-dive-citing tasks cite complexity signals; XL carries Split and sits under Backlog, and a task shipping in waves carries Split whatever its size; team/system named when external; Ops Readiness includes observability/rollback when the design implies them
- [ ] **Dependencies:** critical path named by hop count with a "why" sentence; spikes cited by `SP<n>` where tasks depend on them
- [ ] **Flags:** each flag carries a verdict; design gaps surfaced; spikes have Question + Done + Time-box
- [ ] **Assumptions and Open Questions (Steps 3-5):** populated when the design left decisions open or a task departs from the design's text

---

## Review Mode

Critique a breakdown as written; do not rewrite it. Produce severity-tagged findings and a verdict, grounded in the source design when one is supplied. A defect the plan inherits from its source design (a retry the design prescribes) is a finding on the plan citing the design as its source, since the plan is what is being committed; a finding bearing on two areas is recorded under the first and referenced from the second's Note cell.

### Step 3 - Intake

State in one sentence each: what the plan builds, its stated scope/exclusions, the source design (or "none supplied"), and the plan's task count and critical path as the author states them.

### Step 4 - Coverage Audit

Does the plan cover the work the design (or stated scope) implies? For each area, mark **Covered** (a task implements it), **Under-specified** (named but no real task), **Missing** (no task), or **n/a** (the scope does not reach it). When a source design is supplied, walk it against the areas below - by section when it is a `task-design-architecture` proposal, by change-inventory row when it is a `task-design-brief` (a plan that builds on an `Also touches` or `If it goes wrong` cell the brief marks `assumed` or `unknown` as if verified is Under-specified, Major minimum), by heading or topic when it is a free-form HLD/LLD or a prose excerpt. When no design is supplied, keep the area rows and judge them against the stated scope plus the ops areas it implies (an export needs failure/retry + alerting; a write path needs rollback), marking `n/a` any area the scope does not reach - `n/a` is not Missing. With neither a design nor a stated scope, every area reads `n/a` and Review Context says so; the review is internal soundness only. An area with any Missing item is Missing, not Under-specified. Add a row only for an in-scope item no area covers.

| Area | A complete plan has |
| --- | --- |
| Module boundaries / components | A Foundation/Build task per new or changed component |
| Data and consistency model | Schema, migration (in the stack's migration tool when known), and backfill tasks; rollback data handling |
| API contracts | Endpoint implementation + contract-test tasks |
| Security / PII | Authz tasks on sensitive surfaces (money, bulk PII, admin); audit-logging, retention, data-subject-access tasks when the design exposes personal data |
| Communication / events | Integration tasks for each cross-component call, queue, consumer |
| Failure and risk analysis | Ops-readiness tasks for the design's mitigations (breakers, retries, idempotency) |
| Observability | Metrics/traces/alerts/SLO tasks |
| Performance / capacity | Load-test tasks against stated targets; scaling-config tasks when the design states a scaling model |
| Deployment and rollback | Rollout, migration-order, rollback-drill, flag-config tasks |
| Guardrails | Validation tasks that enforce each guardrail |
| Verification plan | Validation tasks covering every Verification Plan claim at its Level, each depending on the work its Claim covers; a `rollout phase <n>` or `post-release` Gate as an Ops-readiness check |
| Trade-offs and decisions | An `analysis` task per Hard-reversibility decision whose ADR is unwritten; a spike per decision the design left open |

The most common defect is a plan that tasks out the happy-path build and omits migration, backward-compat, rollback, and observability the design calls for. Severity by status:

- **Blocker** - a high-blast-radius area is untasked: rollback or migration on a Wide change, **any money/data-integrity mitigation the design calls for** (idempotency on a money path, dedup, backfill of a required column), **or authz/audit on a sensitive surface the plan exposes** (bulk PII, money movement, admin action).
- **Major** (minimum) - any other Missing area the design or stated scope implies.
- **Minor** (minimum) - Under-specified; **Major** if it forces guesswork on a load-bearing task, or builds on a cell the brief marks `assumed` or `unknown` as if verified.
- Not a finding - scope silence on an area the plan's purpose does not touch (mark it `n/a`, not Missing).

Treat a change as Wide/Critical - and its Missing gap of any kind listed under Blocker above as a Blocker - when it touches a core data model, money movement, bulk PII exposure, or an externally consumed contract (public API, published events, partner export). That trigger is self-sufficient: tag the Blocker from it directly. Load `Use skill: review-blast-radius` only to settle a borderline level (read its Code/Data/User scope against the design, not a codebase) when the call is not obvious.

### Step 5 - Structural Soundness

Check the plan's internal mechanics. Record each as a finding with severity.

- **Dependency graph:** every task states dependencies; no cycles; no task depends on work sequenced after it; another team's deliverable is `external`, not a task the plan owns - a plan that lists one as its own task raises a finding here, not a coverage gap
- **Critical path:** correctly identified (longest chain by hop count, not summed sizes; externals and spikes are not hops; ties break on external coordination, then size; a chain computed by duration is restated by hops in the finding - Minor, kind Wrong, even where the hop-count path differs); the named chain matches the dependency graph. A dependency cycle makes the critical path uncomputable rather than wrong: raise the cycle, and report the path as unassessable until it is broken instead of scoring it as a separate finding
- **Sizing:** L/XL tasks justify their size; XL tasks carry a `split` note and are not silently dropped; sizes are engineering effort, not calendar time. When the coverage gaps invalidate the author's own task-count or timeline claim, fold that into the driving coverage findings - do not raise it as a separate scored finding.
- **Scope creep:** tasks with no design trace and not in stated scope; must-have framing on work that was never agreed
- **Phasing:** foundation work precedes the build that needs it; ops-readiness is not deferred past the risky launch

When a contract/migration/flag gap drives a finding whose severity depends on it, load the atomic (`Use skill: ops-backward-compatibility`, `Use skill: backend-db-migration`, `Use skill: ops-feature-flags`) and cite inline the field it emits - `ops-backward-compatibility`'s `Compatible` value for the change, `backend-db-migration`'s lock risk and strategy, `ops-feature-flags`'s Kill switch and Cleanup target on a release or user-targeting flag, Valid states and Review date on a permanent one - rather than pasting its block; otherwise state the gap in the finding's own words without attributing a value to the atomic.

### Step 6 - Findings and Verdict

Number findings (F1, F2, ...), ordered by severity then number. Each cites a specific task, phase, or omission, carries a severity and one of **Missing** (absent), **Under-specified** (vague), or **Wrong** (incorrect on the facts or not called for, e.g., a miscomputed critical path, a task with no design trace), and recommends the smallest concrete change - do not redesign the plan. Record each root cause once; the verdict is driven by the highest severity, not the count.

| Severity | Meaning |
| --- | --- |
| Blocker | Plan cannot be committed - a load-bearing area is untasked (rollback for a Wide change) or the named critical path is not the longest hop-count chain the dependency graph shows (a duration-weighted chain is Minor; a cycle is scored as the cycle) |
| Major | Significant coverage gap, dependency error, or unjustified XL that must be fixed before commitment |
| Minor | Weak spot to improve; does not block commitment |
| Nit | Naming, formatting, phrasing |

| Verdict | Criteria |
| --- | --- |
| **Approve** | No Blockers and no Majors |
| **Approve with changes** | No Blockers; Majors bounded and specifically addressable |
| **Needs rework** | One or more Blockers, or Majors the author cannot bound into specific pre-commitment changes |

Any non-Approve verdict lists its required changes as a checkbox list (for Needs rework, the items driving the Blockers or the unbounded Majors).

### Review Output Format

```markdown
# Task Breakdown Review: <Feature / System>

## Review Context

- **Plan reviewed:** <one line>
- **Source design:** <supplied | none - coverage judged against stated scope | none and no scope - internal soundness only>
- **Stack:** <<language> / <framework> | <language> (no framework detected) | <stack> (prompt-stated) | unknown>
- **Reviewer assumptions:** <reviewer-context facts; unavailable composed skills, if any>
- **Deep-dives loaded:** <atomics loaded for a finding's severity, or none>

## Intake

<what it builds; scope/exclusions; author-stated task count and critical path>

## Coverage Audit

| Area | Status | Note |
| --- | --- | --- |
| <area> | Covered / Under-specified / Missing / n/a | <task name, or the gap - see F#> |

## Structural Soundness

- **Dependency graph:** <sound | one-line status - see F#>
- **Critical path:** <correct | one-line status - see F#>
- **Sizing:** <sound | one-line status - see F#>
- **Scope creep:** <none | one-line status - see F#>
- **Phasing:** <sound | one-line status - see F#>

## Findings

- **F1 (<Blocker | Major | Minor | Nit>; <Missing | Under-specified | Wrong>):** <finding citing the task/phase/omission>{ - reviewer context: <the fact>}. Recommendation: <smallest concrete change>.
- **F2 ...**

## Verdict

**<Approve | Approve with changes | Needs rework>** - <driving findings>.

Required changes: {omit if Approve}
- [ ] <change tied to a finding>
```

### Review Self-Check

- [ ] Step 1: behavioral-principles loaded
- [ ] **Step 2 (Setup):** stack-detect loaded
- [ ] **Intake:** plan, stated scope/exclusions, source-design status, and the author-stated task count and critical path; reviewer assumptions recorded in Review Context
- [ ] **Coverage:** each area marked Covered/Under-specified/Missing/n/a; no-design reviews key rows to stated scope + implied ops areas; Missing rollback or migration on a Wide change, a money/data-integrity mitigation, or authz/audit on a sensitive surface is a Blocker, other Missing areas Major; scope-silent areas marked `n/a`, not Missing
- [ ] **Structure:** dependency graph, critical path, sizing, scope creep, and phasing each assessed; a cycle reported as making the critical path unassessable rather than scored separately; any deep-dive loaded for a finding's severity named in Review Context
- [ ] **Findings:** each numbered in severity order, cites a specific task/omission, carries a severity and one of Missing / Under-specified / Wrong, recommends the smallest change; each root cause once
- [ ] **Verdict:** driven by highest severity; non-Approve lists required changes as a checklist

---

## Avoid

- Designing the system - resolve open architecture decisions as spikes/questions, never silently
- Recomputing the critical path by summing sizes instead of counting hops
- Reviewing the plan you wish the author had written
