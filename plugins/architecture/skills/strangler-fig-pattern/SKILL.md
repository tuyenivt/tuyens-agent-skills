---
name: strangler-fig-pattern
description: "Phased migration plan to incrementally route traffic from legacy to replacement: coexistence, verification gates, per-stage rollback."
metadata:
  category: architecture
  tags: [architecture, migration, strangler-fig, incremental, legacy, modernization]
user-invocable: false
---

# Strangler Fig Pattern

> Primary consumer: `task-migrate-architecture` Section 5 (Phasing and Cutover). The legacy and target stacks named in the Migration Overview come from the caller, which knows both; a single-project detection pass cannot supply the target system's stack, and nothing else in this skill branches on the stack, so none is run here.

## When to Use

- Migrating traffic from a legacy system to a new implementation incrementally
- Decomposing a monolith into services without big-bang rewrite
- Replacing a legacy technology while keeping the system running
- Assessing or unblocking a migration already in flight
- Any migration where parallel run and incremental cutover reduce risk

## Rules

- A capability is the unit of routing and rollback: the smallest slice that can be routed and reverted independently (an endpoint group, event flow, or job - not a single field, not a whole bounded context). Slice larger surfaces until each slice reverts alone
- Legacy and new coexist throughout; rollback to legacy is possible at every stage until the legacy path is removed
- Every migrated capability passes a verification gate before promotion to higher traffic
- Data consistency between legacy and new is addressed explicitly per phase
- Migration order is set by risk and dependency, not convenience or team preference
- Traffic-percentage rollout is unsafe for non-idempotent writes - route writes deterministically (flag, tenant, partition) or make them idempotent first

## Pattern

### Five phases

1. **Intercept** - place a routing layer (proxy, gateway, facade) in front of legacy. All traffic still flows to legacy. Establish baseline metrics (latency, error rate, throughput) per capability and verify the routing layer adds no observable degradation. A capability reads `Intercept` until the routing layer fronts its traffic and its baseline is recorded - a source silent on either reads as not yet - whatever build work has started (for an event or job capability, which has no request traffic, the routing layer is the switch that decides which system consumes the event type or owns the job partition); from then until its first Route step it reads `Build`, whether or not the target exists yet.
2. **Build** - implement the target capability in the new system alongside legacy with no production traffic. Validate with tests and shadow traffic if possible - shadow WRITES only into a side-effect-free target (stubbed providers or isolated environment). Idempotency does not make shadowing safe: a mirrored write carries the caller's key, so where legacy and new keep separate idempotency records each performs the effect, and where they share one the shadow copy can claim the key first and the real write is skipped as a replay. Establish dual-write or data-sync if data ownership is migrating. If existing consumers cannot change (contractual notice periods, clients you do not control), preserve the legacy contract behind a facade at the routing layer and freeze it until those consumers migrate.
3. **Route** - shift traffic gradually with a bake period at each step (e.g., 5% -> 25% -> 100%; default one week per step at production-representative load, shorter only with explicit justification; the same default applies per partition or per event type for job and event capabilities, and a job that runs less often than weekly bakes for one production run). Start with the lowest-risk segment (internal users, read-only operations, low-volume endpoints). Routing methods compose - per-tenant migration is typically data-based partitioning plus a feature-flag registry. Compare responses (shadow or canary).
4. **Verify** - the verification gate (below) is the promotion criterion at every traffic step; Route and Verify alternate until 100%. A capability mid-ladder records `Route` while its bake period at the current share runs and `Verify` once the bake has ended and the gate is being assessed, plus its current share. On a gate failure:

   - **Go to zero** when the failure corrupts data - writes bad state a re-sync cannot repair.
   - **Reduce** for any failure users can feel: elevated errors, a parity failure whose wrong outputs do not corrupt state, or data divergence a re-sync can repair, including a missed freshness target. The capability drops to the highest share below its current one whose gate passed, zero where none did.
   - **Hold** at the current share for every other failure - latency outside its band, an untested rollback, an unchecked downstream consumer, an unhandled edge case. Nothing is harming users yet, and dropping traffic would not fix any of them; the capability simply stops advancing until it passes.

   When failures of more than one kind coincide, the strongest response wins: Go to zero over Reduce over Hold - an error-rate breach is user-felt even when its criterion row also carries a latency breach. Re-promotion after Reduce re-enters Route at the failed step; after Go to zero it restarts at the first step once the data path is repaired - both with a fresh bake period. A capability returned to zero by either response sits in `Rolled back` until it re-enters Route; one reduced to a non-zero share sits in `Verify` at that share until its remediation passes and it re-enters Route at the failed step. Schedule pressure never overrides the gate. Only one capability advances through Route and Verify at a time - the one at the highest share (a partition or event-type share read as n/m, `(whole)` as 0% or 100%), ties broken by migration order; any other already there holds at its share until the advancing one has passed the gate at 100%. A recorded promotion counts as a passed gate at the share it left; a capability at 100% whose gate has not passed is in Route or Verify by the bake rule above, never Decommission, whatever the source calls it. A routing method the Rules forbid for the capability (a percentage split on non-idempotent writes) is a Hold with deterministic routing as the remediation, and Go to zero once corrupted writes are evidenced. Zero is `0%`, `0% (whole)`, `0 of m partitions` or `0 of m event types`, in the capability's own Share form.
5. **Decommission** - entered once the gate has passed at 100%. Verify zero traffic to legacy for migrated capabilities. Remove legacy code paths, data sync jobs, compatibility shims, routing rules, and feature flags; where the plan states a rollback window, removal waits until it has elapsed. Archive legacy documentation.

### Routing Strategy

| Method             | Use When                                         | Trade-off                                     |
| ------------------ | ------------------------------------------------ | --------------------------------------------- |
| URL-path routing   | Capabilities map cleanly to URL paths            | Simple; breaks if paths overlap               |
| Header-based       | Need to route same path to different backends    | Requires client cooperation or gateway logic  |
| Traffic percentage | Gradual rollout of same capability               | Requires stateless or sticky sessions; unsafe for non-idempotent writes, which must route deterministically instead |
| Feature flag       | Per-user or per-tenant migration                 | More control; more complexity                 |
| Data-based         | Route by partition (tenant, region, entity)      | Enables per-tenant migration; complex routing |
| Event subscription | Event-driven consumers with no request traffic   | Cut over per event type; needs dedupe while both consume |
| Job handover       | Batch/cron capabilities (no request traffic)     | Advances one partition at a time, never by percentage |

Batch and cron capabilities migrate by handing over job ownership - exactly one system runs the job per data partition at any time. A capability with a single partition therefore cuts over whole, in one step. Event consumers cut over per event type, with dedupe on the event ID claimed by an atomic insert-if-absent in a store both consumers share, committed in the same transaction as the handler's effect (where the effect lives in another store, an expiring lease plus an idempotent effect), for as long as both systems subscribe - a dedupe record private to each consumer, or a check separate from the claim, stops neither from acting, and a permanent claim committed before its effect drops the event when the handler fails between them.

### Data Migration Strategy

| Strategy                  | Use When                                      | Risk                                           |
| ------------------------- | --------------------------------------------- | ---------------------------------------------- |
| Dual-write                | Both systems must have current data           | Write amplification, consistency risk          |
| CDC (change data capture) or event-fed projection | Async replication acceptable                  | Replication lag, ordering issues               |
| Read from legacy          | New system queries legacy for unmigrated data | Coupling to legacy; latency                    |
| Batch sync                | Freshness tolerance is hours/days             | Stale data, sync job failures                  |
| Shared database           | Both systems use one DB during coexistence    | Schema coupling; migrations must stay additive |
| Allocator handover        | A single-writer resource (gapless sequence, ID allocator) moves atomically per partition | No gradual step within a partition; an unpartitionable series keeps one allocator the other system calls until the legacy path is removed |
| None - stateless          | The capability owns no data; it reads and acts    | Nothing to migrate, so the gate's data-consistency criterion passes by construction |
| Reverse sync (new -> legacy) | Writes have moved to a store legacy does not receive, and rollback must stay open | Runs alongside the forward strategy until the legacy path is removed |
| Full migration            | Clean cutover possible for data partition     | Requires downtime or careful coordination      |

Gapless sequences need exactly one allocator at any instant: hand the role over atomically per partition, never split by percentage, and where a series cannot be partitioned at all keep one allocator and have the other system call it until the legacy path is removed. Schemes unique across generators do not need this - UUIDs, ULIDs, snowflake IDs with worker bits disjoint across both systems, and disjoint pre-allocated ranges; a plain auto-increment or sequence in each system's own database collides and needs one allocator or disjoint ranges. Once writes have moved to a store legacy does not also receive, rollback needs the reverse-sync row above in addition to the forward strategy; state both per capability. Shared database, dual-write that still writes legacy, and stateless capabilities need none.

### Default Migration Order

Stateless read-only -> stateless writes -> stateful with simple data models -> complex domain operations -> shared infrastructure (auth, logging, config) last because its blast radius is widest. A dependency between capabilities (a consumer that needs the producer moved first) overrides this default.

### Verification Gate

Promote a capability only when all hold:

- Functional parity confirmed (same inputs produce equivalent outputs on at least 99.9% of compared requests, or a stated threshold; for batch jobs, dry-run output diffing against the legacy run)
- Error rate at or below baseline; p99 latency within 10% of baseline (override these defaults explicitly if the plan needs different thresholds)
- Data consistency verified (no loss, no duplicates) against a stated freshness target (e.g., CDC lag < 5s p99). Where the strategy has no replication lag - shared database, read from legacy - the target is "no lag by construction" and the check is that the coupling still holds
- Rollback tested and confirmed working - re-validated at each promotion step, and covering the reverse-sync path where one is required
- Downstream consumers unaffected
- Production-traffic edge cases handled

A criterion without evidence scores Fail, not unknown - absence of verification is itself a gate failure. All six criteria appear in every Gate Assessment, each with its evidence or an empty cell that reads Fail.

### Example phase entry

Fields are blank-line separated, because these blocks are emitted into the delivered document where consecutive bare label lines collapse into one paragraph.

```
Capability: GET /orders/{id}

Phase: Verify

Share: 25%

Routing: Traffic percentage at the gateway, 5% -> 25% -> 100%, 1-week bake per step

Data: CDC replication from monolith DB, lag SLO 5s p99

Verification: parity 99.97% over 4 days; error rate 0.31% vs 0.28% baseline; p99 244ms vs 210ms baseline; CDC lag 11s p99 against a 5s SLO; rollback last tested at 5%; downstream settlement batch unchecked; guest checkout routed to legacy

Rollback: gateway config flip, <1 min to 100% legacy; no reverse sync needed while writes remain on legacy
```

The bake at 25% has ended and the gate is being assessed, so the phase reads `Verify`. The Verification line records the state of all six criteria, since any left without evidence scores Fail. This example fails four of the six: the combined error-rate-and-p99 criterion (0.31% against a 0.28% baseline, and 244ms against 210ms - 16% over a 10% band), data consistency (CDC lag misses its SLO), rollback (not re-validated at the current step), and downstream consumers (the settlement batch is unchecked). Functional parity and edge cases pass. It does not promote: the error-rate breach is user-felt, so the action is Reduce to 5%, the highest share below 25% whose gate passed.

## Output Format

```markdown
## Strangler Fig Migration Plan

### Migration Overview

| Aspect            | Detail                                                            |
| ----------------- | ----------------------------------------------------------------- |
| Legacy system     | {name, stack - supplied by the caller}                            |
| Target system     | {name, stack - supplied by the caller}                            |
| Routing layer     | {gateway, proxy, facade, or the ownership switch of an event or job capability} |
| Data strategy     | {every strategy in play from the Data Migration Strategy table}   |
| Capabilities      | {count} ({n} not started / {n} in flight / {n} done){, {n} rolled back} |

### Capability Migration Sequence

| #   | Capability   | Phase | Share | Routing Method | Data Strategy | Verification Status | Rollback Method | Ordered before the next because |
| --- | ------------ | ----- | ----- | -------------- | ------------- | ------------------- | --------------- | ------------------------------- |
| 1   | {capability} | {Intercept \| Build \| Route \| Verify \| Decommission \| Decommissioned \| Rolled back} | {share} | {routing methods} | {data strategies} | {verification status} | {rollback method} | {ordering reason} |

### Capability Phase Entries

{One block per capability in the Example phase entry format: routing layer and method with promotion steps and bake time, data strategy with freshness target, evidence for all six gate criteria, rollback method and time-to-revert.}
```

Overview values. Routing layer reads `mixed - see phase entries` when capabilities sit behind different layers, each entry's Routing line naming its layer. Data strategy lists every strategy in play, including a required reverse sync. `{count}` is the sum of not started, in flight, done and rolled back; the `, {n} rolled back` suffix is emitted when at least one capability reads `Rolled back`. Not started counts Intercept and Build, in flight counts Route, Verify and Decommission, done counts `Decommissioned`.

Sequence table values. `Share` is the current traffic share: a percentage; `{n} of {m} partitions` or `{n} of {m} event types` for job, per-partition allocator and event capabilities; `0% (whole)` or `100% (whole)` for one that cuts over in one step, including a single-partition job or a single-type event consumer. `Routing Method` lists every composed method, each named from the Routing Strategy table; `not chosen - Build` before one is chosen; `n/a - allocator, see Data Strategy` for a single-writer resource. `Data Strategy` lists every strategy in play, each named from the Data Migration Strategy table; `not chosen - Build` before one is; a required reverse sync reads `Reverse sync (planned)` before writes move and `Reverse sync (missing)` once they have moved without one. Either column lists what the plan already names at any phase; where it names none, it reads `not chosen - Build` on an Intercept row too, and `not stated` on a capability already in Route or later. `Verification Status` is `{n} of 6` passing, a criterion without evidence counting as failing; `not started` before the first Route step; `6 of 6` in Decommission and once `Decommissioned`; a capability in Route reads `0 of 6` on its first step, a restart after `Rolled back` included, and otherwise `{n} of 6` from its latest Gate Assessment; `{n} of 6 - rolled back` on a row whose Phase reads `Rolled back`; a capability reduced to a non-zero share reads `{n} of 6` from its latest Gate Assessment. `Rollback Method` is how to revert, and the reverse-sync path where one is required. The ordering reason is the risk or dependency that fixes this position; `holds - {the advancing capability} must pass the gate at 100% first` on every other row in Route or Verify, which wins on a final row too; otherwise `last - nothing follows` on the final row.

Phase and Share reflect status at the time of writing, before any gate action decided below is applied, so a forward-looking plan reads `Intercept`, or `Build` where the rule under Five phases already puts a capability there, with zero in each capability's own Share form, its Verification column reads `not started`, and its phase entries carry the gate criteria as a plan - what will be measured and against what - rather than evidence. Capabilities may sit at Intercept or Build together; the one-at-a-time rule binds Route and Verify, so only one capability advances at a time and the others there hold. A job capability is in Route from the first partition handed over, assessed on the partitions moved so far. A capability that has passed the gate at 100% with legacy code still present sits in `Decommission` until the legacy path, sync jobs and flags are gone, then reads `Decommissioned`.

`#` is migration order, set by risk and dependency. Where a capability couples to one still in the monolith, say so in its phase entry's Data line.

The sequence table doubles as the live tracker during execution: it carries current state, and a Gate Assessment is appended for each capability in Verify; a capability in Route instead gets one line stating when its current bake ends. With none in either, say so in one line rather than dropping the section silently.

For each capability in Verify, append a gate assessment. `Reduce to <share>` names the share the Reduce rule in Verify selects.

```markdown
### Gate Assessment - {capability} at {Share, in the form the sequence table uses}

| Gate Criterion | Status (Pass/Fail) | Evidence |
| -------------- | ------------------ | -------- |
| Functional parity | {Pass/Fail} | {evidence, or empty - which reads Fail} |
| Error rate and p99 | {Pass/Fail} | {evidence, or empty - reads Fail} |
| Data consistency | {Pass/Fail} | {evidence, or empty - reads Fail} |
| Rollback tested | {Pass/Fail} | {evidence, or empty - reads Fail} |
| Downstream consumers | {Pass/Fail} | {evidence, or empty - reads Fail} |
| Edge cases | {Pass/Fail} | {evidence, or empty - reads Fail} |

**Promotion allowed:** {Yes | No - failing criteria | No - holds for {the advancing capability} | No - routing method forbidden}

**Action:** {Promote to <share> | Promote to Decommission, from 100% | Hold at <share> | Reduce to <share> | Go to zero} - {remediation, and what must pass before the next attempt}
```

## Avoid

- Skipping the routing layer - direct client changes are irreversible
- Assuming functional parity without shadow comparison or canary verification
