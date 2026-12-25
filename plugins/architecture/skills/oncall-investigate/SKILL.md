---
name: oncall-investigate
description: "Structured non-incident oncall investigation: support tickets, operational questions, unexpected behavior, performance concerns, alert tuning."
metadata:
  category: ops
  tags: [oncall, investigation, user-request, operational, performance, support]
user-invocable: false
---

> **Behavioral directive:** Load `Use skill: behavioral-principles` before executing this workflow.

# Oncall Investigation

Investigation for oncall work that is **not** an active incident: support tickets, operational questions, unexpected behavior, performance concerns, alert tuning. For active incidents (blast radius, containment urgency), use `incident-root-cause`.

## When to Use

- System is not down; the case is specific or recurring, not a broad outage
- User or support team reported something unexpected
- Need to determine if behavior is a bug, expected, or a config issue
- Alert fired - real, spurious, or known condition?

## Inputs

Required: report or symptom. Optional: affected entity (user/order/request ID), time window, expected vs actual behavior. Infer scope from the symptom if not provided. Evidence already in the ticket counts - fetch only what is missing.

## Rules

- Classify the request type before gathering evidence - it determines what to look at
- Verify expected behavior before concluding "bug" (in code, or with no repository access the ticket, runbook or design doc that states it; for alerts, the monitor's intent)
- Always produce a clear finding (Bug | Working as designed | Config | Data | Permission | False positive / known-condition alert | Insufficient evidence | Escalated - see `incident-root-cause`). Known-condition = the signal is real but the load is expected (scheduled job, known peak); it shares the alert-tuning action path
- When a system a check needs is inaccessible (DB, flags, config, cache contents) and the ticket does not answer it, record the check as `Not run` - never skip it silently

## Workflow

### Step 1 - Detect Stack

Consume the stack the calling workflow supplies; run `Use skill: stack-detect` only when none was handed in. Its `Language` and `Framework` are consumed in Step 4, where the framework-implicit behaviours to check (transaction boundaries, ORM callbacks, scheduling, retries, caching, serialization defaults) depend on the framework, and are handed forward on escalation in the Escalation line's `**Stack:**` field, the stack's only home in this output.

### Step 2 - Classify Request

These six values are the `Request Type` enum; use them verbatim here, in Step 5, and in the output.

| Request Type        | Signals                                                          |
| ------------------- | ---------------------------------------------------------------- |
| Data                | Wrong value, missing record, unexpected state                    |
| Access              | User cannot access resource or feature                           |
| Operational         | Batch / cron / queue did not run or completed wrong              |
| Unexpected behavior | Behaves differently than expected, with or without an error thrown (no outage) |
| Performance         | Slow response, timeout, high latency (no outage)                 |
| Alert               | Alert fired, unclear if real or spurious                         |

Tiebreakers. **Data** when the symptom is a wrong value persisted or served for a specific entity - in the DB, a cache, or an API/UI response; **Unexpected behavior** when stored and served values are correct but a code path produces an unexpected outcome. **Alert** when a monitor firing is what is in question; **Performance** when the slowness is reported by a person or a client regardless of whether a monitor fired. **Operational** when a scheduled job did not run or produced wrong output; **Performance** when it ran correctly but too slowly. When a job wrote the wrong value, **Data** if the value is what was reported, **Operational** if the run is.

Request Type describes what was reported; Verdict describes what you found. They share some words and are independent: a Data request routinely ends at a Bug verdict.

### Step 3 - Scope and Blast Radius Check

Narrow first, then verify it is not silently affecting others.

- One entity or many? Reproducible or intermittent? Specific endpoint/feature/data subset? Started at a specific time? Set Time Window from the reported occurrence, widened by `fetch_issue` first-seen/last-seen or the earliest matching log line once Step 5 has run; while the symptom continues, the range ends at the latest occurrence held.
- **Blast radius probe**: query for other entities with the same symptom (e.g., other users with the same status filter); for operational failures, the impact set is other runs of the same job plus downstream consumers of its output; for an alert with no entity, it is whether other hosts or jobs in the same group show the same signal; check error logs/metrics for the same code path - elevated rates suggest wider impact (a symptom that raises no error has only the impact-set half); if traceable to a deploy/config/migration, assume all users on that code path may be affected until proven otherwise. When you cannot run the probe (no DB/log access), mark it `Not run` and name the recommended query as an action item. A probe with more than one part that you could only half-run is `Partially run` - name the half that ran, and carry the unrun half into Remaining Uncertainty. The probe is `N/A` only when there is no entity, no peer group, no prior run and no downstream consumer to check.

**Escalate to `incident-root-cause` if any of:** >=3 distinct users (or tenants) affected within an hour, counting every affected user the ticket names - the reporter when affected, the customers when support staff relay their reports (the staff member is not one) - entities alone do not count, and "N others affected", stated in the ticket or counted by the probe in users or tenants, counts distinct users beyond those the ticket names; error rate on the affected path is more than 2x baseline and more than 10 errors in that hour, so a handful of errors on a quiet path does not qualify; OR a revenue, auth (login or permission check) or data-integrity path shows confirmed multi-user impact or active error-rate elevation. "Confirmed" means observed in evidence - a mechanism that could plausibly affect many users is a reason to run the probe, not a reason to escalate. A criterion already met ends the evaluation - the others are not fetched - and a symptom that raises no error (a wrong or stale value) has no error rate to fetch, so that criterion is `Not met`. Otherwise evaluate the error-rate criterion from evidence in hand; when no error-rate figure is held, fetch it here (`ops-observability-fetch`); when the held `metric_series` is a user-paste block, which carries no `Baseline delta` line, or reads `Baseline delta: no baseline`, which does not say whether the baseline window failed or came back empty, request the same-length window 7 days earlier as its own `query_metrics` call; an empty result from a working transport is a zero baseline, and the criterion then turns on the >10-errors count alone; when that call is unavailable, the criterion is `Not met` if the hour holds 10 or fewer errors, else `Not run` - with no baseline there is nothing to compare against.

Escalating ends this investigation. Fill Request Type, Affected Scope, Blast Radius Probe, Time Window, Escalation and the Verdict line; omit the Expected and Actual lines and the Root Finding section; Recommended Action carries the single hand-off action; put anything still unknown in Remaining Uncertainty. The Escalation line carries the handoff - the symptom, the scope found so far, the detected Language and Framework, and an error or stack trace or a Sentry/Datadog/monitor URL - and Evidence lists the observations it rests on plus a `Not run` bullet for each check that could not be run; the handoff stays on the Escalation line. An error line held in logs counts as the error anchor. `incident-root-cause` needs one of those two anchors to start, so where you hold neither, say so on the line and name what the receiving engineer must capture first.

### Step 4 - Verify Expected Behavior

Before concluding "bug", read the code and confirm what the system is *designed* to do. With no repository access at all, the intended behaviour comes from whatever states it - the ticket, a runbook, a design doc - and the Expected line names which source stood in for the code, since a Bug verdict resting on a description rather than a code path is weaker than one resting on the path itself. When the path is unfamiliar, trace it end to end - entry point -> handler -> service -> persistence - and note any framework-implicit behavior that could explain the symptom on its own (transactions and their boundaries, ORM callbacks/signals, async or scheduled execution, retries, caching, default serialization). A cited change the checkout does not contain means the tree is not the deployed revision: say so in the Expected line's source and carry the unverified reading into Remaining Uncertainty. Check feature flags, config values, A/B assignments, and recent deploys (inaccessible systems: see Rules).

For Alert requests, "expected behavior" means the monitor's intent: compare threshold, evaluation window, and recovery threshold against the observed metric pattern, and check whether the triggering pattern is scheduled or known load.

### Step 5 - Collect Evidence

Use skill: `ops-observability-fetch` for any row whose evidence lives in an APM/logging/error-tracking tool and is not already in the ticket; if the ticket already contains everything needed, skip the fetch entirely - no unavailable blocks. Every `query_logs`, `query_metrics` and `list_deploys` fetch carries a window - the reported occurrence plus enough history to tell new from chronic, and at least 7 days for a recurring pattern - and the affected service. Name the project's actual metric for any `query_metrics` call - that capability has no URL trigger and will otherwise come back asking for one.

Synthesize what comes back into the `Evidence` bullets with its source named; do not paste raw blocks. A block that comes back needing a parameter is answerable - supply it and refetch; a block with no transport, or whose call errored, makes its check `Not run`; an empty result from a working transport is evidence of absence, not `Not run`.

Where a row names `log-analysis`, hand it the failure window or a held log/trace/issue URL (its required inputs), plus the affected service and, when only a URL is held, Step 3's Time Window, which it needs to fetch a `log_window`, and any request ID; fold what it returns into this report: its Key Evidence and Healthy vs Unhealthy deltas into `Evidence`, its trigger, amplifier and causal chain into `Root Finding`, its Log Gaps into `Remaining Uncertainty`.

Some evidence these rows call for lives outside all seven capabilities - DB state, role and entitlement records, flag assignments, migration history. Read those from the systems that hold them, or mark the check `Not run` per the Rules.

| Type                    | Capabilities                              | Primary evidence                                                                                |
| ----------------------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Data**                | `query_logs`, `list_deploys`, `fetch_trace` | DB state for the entity; API/UI response vs DB; the write path (Step 4's code path, or `fetch_trace` when a trace ID is held); visibility filters; recent migrations and deploys |
| **Access**              | `query_logs`                              | Role + permission assignments; feature flag for user/cohort; auth token validity and scope      |
| **Operational**         | `query_logs`, `query_metrics`, `list_deploys` | Execution logs for job/scheduler/worker; queue depth; consumer health; verify the scheduler ran at all |
| **Unexpected behavior** | `query_logs`, `fetch_trace`               | Use skill: `log-analysis` on the failing request; identify executed branch; config/flags at the time |
| **Performance**         | `query_logs`, `query_metrics`, `fetch_trace` | Latency metric (p50/p99) for the affected endpoint over the window and over the same-length window 7 days earlier - name the metric; slow query logs; external dependency latency; use skill: `log-analysis` on the slow window to place the slowness in a causal chain |
| **Alert**               | `query_metrics`, `fetch_monitor`, `fetch_issue` | Metric vs threshold over a multi-day window; monitor config hygiene - `fetch_monitor` returns name, status, threshold, current value and last-triggered, so read evaluation window, recovery threshold and last-edited from the monitor definition itself and mark them `Not run` when you cannot open it |

`fetch_issue` returns first-seen and last-seen, which tell you whether a recurring symptom is new or chronic. Step 4's deploy check uses `list_deploys` on any row when a deploy is a candidate. Where a row names `log-analysis`, invoke it instead of fetching `log_window` and `trace` yourself - it performs that fetch; the Performance row's latency `query_metrics` call stays yours.

**Layer isolation (data issues):** verify what the DB contains, what the API/UI returned, and where they diverge - the bug may be in storage, query, cache, or render. Watch for non-atomic writes across services (e.g., webhook side-effect succeeded but state write failed), timezone mismatches in date filters, soft-delete or pagination scoping silently hiding rows, and the same record served by two read paths (different endpoints, caches, or replicas) returning divergent values. When the diverging layer is a cache, confirm staleness (compare cached value + TTL/written-at against source of truth; when cache contents cannot be inspected, record the inferred staleness under Remaining Uncertainty) and identify the missing invalidation trigger.

### Step 6 - Finding and Action

| Finding                  | Recommended Action                                                  |
| ------------------------ | ------------------------------------------------------------------- |
| Bug                      | Reproduction steps + hand off to the owning engineer; where wrong data is already persisted or cached, the correction is an action too |
| Working as designed      | Document why it is correct; draft response to requester             |
| Config                   | Identify the change; assess change risk                             |
| Data                     | Correct the wrong value: hotfix vs migration for stored data, re-import or re-sync for a bad feed |
| Permission               | Identify role/flag/entitlement to update                            |
| Escalated                | Hand off per Step 3; this skill produces no further finding         |
| False positive / known-condition alert | Name the tuning: raise threshold above known peak, add recovery threshold, widen evaluation window, or mute window for scheduled load - AND state whether the system should change instead (e.g., stagger the load) when the pattern itself is a risk |
| Insufficient evidence    | State what additional logging or data is needed                     |

Where wrong data and a code defect coexist - a stale cache caused by a missing invalidation - the verdict is `Bug` and the data correction is one of its actions. `Data` is for a wrong value with no code defect behind it: a bad import, a manual edit, an upstream feed.

## Output

`Affected Scope` states what you know after the probe and stays consistent with the probe line: an unrun probe cannot yield a confirmed scope, and `None (alert only)` rests on the ticket or monitor stating there is no user-facing impact, not on the probe. A scope the report itself establishes, with the rest unbounded because the probe did not bound it, reads `At least <known scope>, potentially ... more`; a report that establishes users are affected but names and counts none reads `Users affected, count unknown`; `Unknown` is for a report that establishes neither. The probe line reads `Partially run - <the half that ran>` whenever exactly one half (the Step 3 impact-set query: other entities, other runs and downstream consumers, or peer hosts and jobs; or the code-path error check) could not run, whatever the other half found; when neither could run it reads `Not run`; `Confirmed N other <unit> affected` only when the impact-set half counted them - a ticket cross-reference counts as that half run - the unit being what that query counts (users, tenants, entities, runs, consumers, hosts, jobs); and `Potentially affects N other <unit>` when it counted others exposed to the same cause (code path, config or deploy) without confirming the symptom on them. Recommended Action holds 1-3 actions: a `False positive / known-condition alert` verdict includes the tune-vs-fix decision as one, and a probe that could not be run contributes its recommended query - under Escalated, appended to the single hand-off action.

```markdown
## Investigation: {one-line description}

Request Type: {Data | Access | Operational | Unexpected behavior | Performance | Alert}

Affected Scope: {Single entity | N entities | Single user | N users | Users affected, count unknown | Tenant/cohort | Specific feature | All users | None (alert only) | At least <known scope>, potentially {N | an unknown number} more | Unknown - probe {not run | partially run | N/A}}

Blast Radius Probe: {Confirmed isolated | Confirmed N other <unit> affected | Potentially affects N other <unit> | Partially run - <the half that ran> | Not run | N/A - no entity, peer group, prior run or downstream consumer} - {query/source used, or the one recommended}

Escalation: {Not met | Not met - <criterion> not run | Escalated - <criterion met>; handoff: <symptom>, <scope>, **Stack:** <as stack-detect's Stack slot renders it>, <error or stack trace, or Sentry/Datadog/monitor URL held | none held - capture <what> first>}

Time Window: {first occurrence | first to latest occurrence{, recurring <cadence>}{, continuing} | unknown - <what would establish it>}

### Expected vs Actual
- Expected: {what should happen; for alerts, the monitor's intent} - source: {code path <file:line>{, checkout differs from deployed - <what>} | monitor definition | <ticket | runbook | design doc> (no {code | monitor definition} access)}
- Actual: {what is happening - may be correct behavior with a miscalibrated monitor}
- Verdict: {Bug | Working as designed | Config | Data | Permission | False positive / known-condition alert | Insufficient evidence | Escalated - see incident-root-cause}

### Evidence
- {Observation 1 with source - log line, query result, code path, config value}
- {Observation 2}
- {each check that could not be run: "Not run - <what was inaccessible>"}

### Root Finding
{2-4 sentences. Reference specific evidence. Concrete.}

### Recommended Action
- [ ] {Action 1 - who does what}

### Remaining Uncertainty
- {Every check marked Not run, plus any inference the evidence could not settle, each with what would resolve it; or "None - investigation conclusive"}
```

## Self-Check

- [ ] behavioral-principles loaded before Step 1; Step 1: stack taken from the caller or detected
- [ ] Step 2: request type classified, using the enum verbatim, before evidence collection
- [ ] Step 3: blast radius probed - confirmed isolated, quantified, partially run, N/A, or marked Not run with the recommended check
- [ ] Step 3: escalation criteria checked (>=3 distinct users within an hour / error rate over 2x baseline and over 10 errors in that hour / revenue, auth or data-integrity path with confirmed multi-user impact or active error-rate elevation); Escalation line states the outcome, naming any criterion not run, and carries the handoff when Escalated
- [ ] Step 4: expected behavior verified before concluding (code for bugs, or the source that stood in for it; monitor intent for alerts), or n/a - Escalated at Step 3
- [ ] Step 5: fetch performed or deliberately skipped because the ticket already held the evidence; for Data requests, API/UI response compared to DB to isolate the layer; unrunnable checks marked Not run; or n/a - Escalated at Step 3
- [ ] Step 6: verdict named from the enum; a `False positive / known-condition alert` verdict carries the tune-vs-fix decision as an action
- [ ] Finding is conclusive, names what is needed to conclude, or is Escalated; every Not run check reaches Remaining Uncertainty
- [ ] Recommended actions (1-3; the single hand-off when Escalated) are concrete and assigned

## Avoid

- Fishing through logs without a hypothesis - state what signal you needed if absent
- Handing off a "Bug" verdict without a stack trace or reproduction path
