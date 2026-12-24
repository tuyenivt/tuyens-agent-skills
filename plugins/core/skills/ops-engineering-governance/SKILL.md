---
name: ops-engineering-governance
description: Convert incident lessons into enforceable guardrails and prioritized process improvements that target failure classes.
metadata:
  category: governance
  tags: [governance, process, review, deployment, testing, incident, prevention, guardrails, enforcement]
user-invocable: false
---

# Engineering Governance

## When to Use

- During postmortem, after root cause is identified and containment is in place
- When converting incident lessons into enforceable guardrails or process changes
- When reviewing guardrail effectiveness across a pattern of related incidents - the same output: each failed control's row names the incidents it failed on, `Guardrails That Held` names the incident each control held on, and a control the record never shows running gets neither a failure row nor a `Guardrails That Held` entry
- When setting governance before any incident - rows rest on code facts, and Priority reads `recur` as `occur` and compares each class with the largest blast radius the code facts show reachable, a mitigation the code shows still lowering it

## Rules

- Target the failure **class**, not the specific incident.
- Every guardrail carries one Enforcement value from the Enforcement Tiers table (a `[retire]` row carries `remove: <step>`) and is verifiable; Manual-tier values follow the conditions in Enforcement Tiers.
- Every process change must be actionable, assignable, and tied to a trigger condition.
- Match the weight of the control to the risk it mitigates; prefer structural enforcement over "be careful".
- Weigh a guardrail's cost (deploy friction, reviewer load, false positives) against the blast radius it prevents. Reshape blanket manual gates into risk-scoped automated controls instead of adopting or silently dropping them. A *proposed* gate emits one row: the reshaped guardrail, or the row that control already has, naming what it replaces in its Rule. A proposal that yields neither a row nor a Process Improvements entry ("think harder", or one whose class the evidence does not show) goes under `Proposals Not Adopted`. A gate *already in force* emits the pair: a `[retire]` row for the blanket rule and a `[new]` row for its risk-scoped replacement whose Rule names the gate it replaces, when the replacement covers the class the gate was created for (its motivating incident); otherwise the gate stays and gets a `[strengthen]` row only when the incident evidence shows it too weak; a gate kept solely for coverage emits no row and no replacement row. An ADR or runbook step the incident shows wrong is a `[retire]` row superseded by the row that replaces it and taking that row's priority, Enforcement `remove: <step>` (for an ADR the step marks it `Superseded by ADR-NNNN` and writes the new one; the record stays), Scope `code review` for an ADR and `operations` for a runbook step.
- Prioritize by recurrence risk weighted by blast radius, per the Priority assignment under Guardrail Definition. The bound on the list: at most one row per enforcing control per distinct failure class the incident evidence names (before any incident, the code facts name), plus the `[retire]` rows those rows supersede or the incident evidence or code shows obsolete; a non-retire row or process change with no incident sentence or code fact behind it is wishlist and is cut, and a request for a small set keeps the rows of the highest priority present and names the classes cut, each with any live defect the code shows, on the line under the table; Process Improvements are not limited by it. Two mechanisms that prevent the same class merge into one row when one control enforces both, and stay separate otherwise (a timeout and a circuit breaker set in one client wrapper are one row; a client-side timeout and a vendor contract term are two).
- The incident record is the authority for what happened; the code and its deployment manifests are the authority for what the system does. Read the code the record names and each row's enforcement point, no further. When they disagree (the record names a call or route the code does not have, a timeline that does not add up), cite the contradiction in the row's Failure Class Prevented or the process change's Why, and classify from the code; when the code has no such path at all, classify from the nearest code-confirmed instance of the class and cite both.
- A vendor is in scope when the trigger was theirs: contract terms (latency SLA, status webhook, escalation contact) are guardrails with scope `vendor`.

## Patterns

### Enforcement Tiers

Prefer higher-tier enforcement. `policy-as-code` is a check that refuses a change before it ships (a pipeline deploy gate, a manifest policy); `framework constraint` is a limit the running code or platform enforces on every call (a wrapper every read goes through, a database-enforced statement timeout). Manual enforcement is acceptable only for a class prioritized `next sprint` or `quarterly`, and then the Enforcement cell carries the automation plan: `checklist (automate: <planned mechanism>)` or `review policy (automate: <planned mechanism>)`. A class prioritized `immediate` with only a manual option is a blocker to name in Process Improvements (an entry whose change begins with `Blocker:`), not a row that quietly ships manual. `contract term` is the exception: a vendor class has no higher tier, so its row ships bare at its priority, beside the code-side rows that bound the risk until the contract lands.

| Tier       | Enforcement values                          | Reliability |
| ---------- | ------------------------------------------- | ----------- |
| Automated  | CI gate, lint rule, policy-as-code          | High        |
| Structural | architecture test, framework constraint     | High        |
| Monitored  | alert, SLO (burn-rate alert)                | Medium      |
| Manual     | checklist, review policy, contract term     | Low         |

### Guardrail Definition

Each row of the Guardrails table carries: a category prefix (`[new]` no rule covers this class, or the replacement of a gate, ADR, or runbook step retired in the same table; `[strengthen]` existing rule too weak; `[automate]` manual rule needs an Automated or Structural control; `[broaden]` rule exists but missed the affected area; `[retire]` rule to remove - superseded by a row in the same table, or obsolete); the Rule (specific, enforceable constraint; on a `[retire]` row, the existing rule being removed, quoted as it stands); Scope (one of `code review`, `CI`, `deployment`, `runtime`, `operations`, `vendor` - where the check runs: an architecture test or lint in a pipeline job is `CI`, a gate evaluated at deploy time is `deployment`, an alert or SLO is `operations`); Enforcement (one value from the tiers table, plus `(automate: ...)` on a checklist or review policy; on a `[retire]` row `remove: <step>`); Failure Class Prevented (the category with the incident sentence or code fact behind it in parentheses, or on a `[retire]` row `superseded by <replacement>` / `obsolete - <reason>`; in a pattern review a row whose control failed, a `[retire]` row included, ends `; failed on <incidents>`); Priority.

Priority assignment: **immediate** - the failure class can recur now with comparable or larger blast radius; **next sprint** - recurrence partially mitigated or blast radius reduced; **quarterly** - hygiene or low blast radius. A `[retire]` row takes its replacement row's priority and takes effect once that replacement is live; an `obsolete` retire is `quarterly`. Priority tracks recurrence risk, not lead time: a contract renegotiation that closes an immediate class is `immediate` with a long lead, and the code-side rows that bound the risk meanwhile sit beside it.

### Process Improvement Structure

For each process change, specify: **What** (the change), **Why** (failure class addressed), **Trigger** (when the process activates), **Owner** (role, not individual), **Priority**.

When the incident's failure class (before any incident, the class the code facts show) is one of transaction-boundary change across services, new async/event flow, data-model change with several consumers, new external dependency, auth/authz change, or infrastructure topology change (or the fix introduces one), the Process Improvements list contains a design-doc entry whose Trigger covers that class. A Process Improvement never restates a Guardrails row; it carries what no control enforces. A one-off fix (code that already breaks a new rule, data the incident left wrong) is neither: the row's parenthesis names it as outstanding, and the consuming workflow's action items own it.

Bad - "be more careful with external service calls": no gate, no check that fails, no failure class, so nothing enforces it.

Good - an enforceable guardrail row:

```
| [new] Every outbound HTTP client type is used only from the adapter package, whose call sites go through the breaker-decorating factory; an architecture test fails the build when any other package imports a client type, or when any class other than that factory calls the HTTP library's client factory or builder or declares a client interface outside the adapter package | CI | architecture test | Cascading failure from external dependency timeout (INC-2104, INC-2291: gateway p99 9s pinned the DB pool) | immediate |
```

## Output Format

Consuming workflow skills parse this structure to surface actionable, prioritized governance improvements. Guardrail rows and Process Improvement entries are each ordered by priority, `immediate` first.

```
## Engineering Governance Recommendations

### Guardrails                                   {when at least one row}

| Rule | Scope | Enforcement | Failure Class Prevented | Priority |
| ---- | ----- | ----------- | ----------------------- | -------- |
| {[new] \| [strengthen] \| [automate] \| [broaden] \| [retire]} {specific enforceable constraint; on a [retire] row, the existing rule being removed, quoted} | {code review \| CI \| deployment \| runtime \| operations \| vendor} | {CI gate \| lint rule \| policy-as-code \| architecture test \| framework constraint \| alert \| SLO \| checklist (automate: ...) \| review policy (automate: ...) \| contract term \| remove: <step>} | {failure category (incident sentence or code fact), or `superseded by <replacement>` / `obsolete - <reason>` on a retire row}{; failed on <incidents>} | {immediate \| next sprint \| quarterly} |

Cut for the small set: {failure class{ (<live defect>)}, comma-separated}    {only when a small set was asked for and a class was cut}

### Process Improvements                         {when at least one entry}

- **[Priority: {immediate | next sprint | quarterly}]** {specific process change; `Blocker: ` first when an `immediate` class has only a `checklist` or `review policy` control}
  - Why: {failure class addressed, with the incident sentence or code fact behind it}
  - Trigger: {when this process activates}
  - Owner: {role responsible}

### Guardrails That Held

- {existing control, not a person's ad hoc response, that caught or bounded this failure (in a pattern review: which incident) and what it prevented; a control that fired late or on a symptom is listed with that caveat; or "none"}

### Proposals Not Adopted                        {when a proposal that yields no row and no Process Improvements entry was made}

- {proposal, quoted}: {why no guardrail comes of it}

### No Recommendations                           {instead of Guardrails and Process Improvements, when neither has an entry: one sentence}
```

`Guardrails That Held` is never omitted: a control that stopped a failure is the only evidence that it earns its cost, and with no recommendations this section is the whole finding.

## Avoid

- Architectural rewrites when a targeted control closes the class.
