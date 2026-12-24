---
name: dependency-impact-analysis
description: Map consumers of a changed contract, classify breaking vs additive, derive deployment ordering for shared libraries and services.
metadata:
  category: ops
  tags: [deployment, dependencies, impact, ordering, compatibility]
user-invocable: false
---

# Dependency Impact Analysis

## When to Use

- Change affects shared libraries, APIs, events, or data contracts consumed elsewhere
- Planning deployment order for multi-service or multi-module changes
- Upgrading a dependency consumed by multiple services
- Adding an outbound dependency on another service, or deciding whether the change needs coordinated rollout

## Rules

- Map the dependency graph before classifying impact.
- Classify breaking vs additive per consumer, not in aggregate (the changed component's own previous version is a consumer while a rolling deploy runs both against the surface): the Impact column answers "will this break this consumer if deployed without the ordering below". When the producer code and the contract document disagree, the code is the current contract and the discrepancy is named in the row's Component Changed cell.
- Deployment order follows the direction the payload flows. A field added to what a provider returns or publishes: provider first when every consumer ignores unknown fields, consumer leniency first otherwise. A field a consumer adds to a request it sends: provider accepts it first, always. A removal: consumers stop reading first, then the provider removes; on a retained or replayable event log consumers must tolerate both shapes for the retention window (indefinitely on a compacted topic), and a schema registry's compatibility mode decides the order (`BACKWARD`: consumers first; `FORWARD`: producers first; `FULL`: either order - under `FORWARD` or `FULL` consumers still stop reading the field first, since an old reader decodes its default as a wrong value; `NONE`: the change itself decides; `_TRANSITIVE` variants follow their base mode against every prior version); a registry that rejects the new version under its mode is a blocker resolved before any step: change the schema, and the mode only when no reader or replay relies on it. For Avro, `FULL` rejects removing or renaming a field the older schema gives no default, and adding an enum symbol its readers have no enum `default` for: register a version that adds the default, then make the change once every reader runs it. Under `FULL_TRANSITIVE` the versions without the default still count: the surface stays, its plan has no contract step, and a new enum state goes in a new defaulted field (the old one keeps carrying the closest existing symbol) or a new topic.
- Each `breaking` or `breaking (unproven)` row gets an expand-contract migration plan (see `ops-backward-compatibility`), names the change that resolves it before the breaking step ships, or, for a version-upgrade row, names the release-notes check and the first module upgraded. A change that leaves a consumer running but reading wrong values (a renamed field decoded as zero, a unit change) is `breaking` for that consumer, not `behavioral`.
- Treat minor version bumps as potentially breaking until release notes or a diff in front of you prove otherwise. Below 1.0.0 SemVer guarantees nothing: caret resolvers (npm, Cargo) treat a `0.y` minor bump as a major (`^0.2` stops below `0.3`) while Bundler `~> 0.2` and pip `~=0.2` admit every later `0.y` below `1.0`, and a `0.y.z` patch is unproven the way a 1.x minor is. Release notes that prove a break make it `breaking`, whatever the version number says.

## Patterns

### Dependency Mapping

For each changed component, identify:

1. **Direct consumers** - services/modules that import or call it. The publishing repo's own adoption is a consumer row like any other when its shipped code reads the surface; test code is not a consumer. For a new outbound call, the callee is a row of its own (the caller as its Direct Consumer, the callee's team as its Owner) with Impact `behavioral`: it receives new load and coupling, and must be live and capacity-verified before the caller ships
2. **Transitive consumers** - those that depend on direct consumers, the readers of a table a schema-generic sink (Kafka Connect) writes included
3. **Contract type** - API, event, library, DB table or view; a shared datastore or broker endpoint (its protocol, TLS, or topology) is `API` with `runtime` coupling
4. **Coupling** - compile-time (linked at build or installed as a package, dynamic languages included), runtime (a network call), event (a broker, or a CDC or replication stream, in between)
5. **Ownership** - owning team per consumer, from an ownership file, a service catalogue, or a document naming the team; circumstantial evidence (a ticket's assignee) is written `<team> (inferred from <source>)`; nothing is written `owner unknown - find before deploy`, never guessed. Cross-team consumers need notification before any step that requires action from them

### Impact Classification

| Change                                             | Impact               | Deployment Constraint                                          |
| -------------------------------------------------- | -------------------- | -------------------------------------------------------------- |
| Add optional field to a response or event          | additive for consumers that tolerate unknown fields; breaking for consumers that reject them, resolved by their leniency change | Provider first when every consumer tolerates unknown fields; otherwise consumer leniency first |
| Add a field to a request the consumer sends        | additive when the provider ignores unknown request fields; breaking when it rejects them, resolved by the provider accepting the field first | Provider accepts it first                                      |
| Add required field (a request field the provider requires, or a reader-schema field without a default: new readers cannot decode old or retained data, old readers ignore it) | breaking          | Expand-contract via `ops-backward-compatibility`               |
| Add an enum value                                  | breaking for closed-enum or strict-validating consumers (proto2, Avro readers below 1.9 or without an enum `default`, JSON schema validators); additive for open-enum consumers (proto3, Avro 1.9+ readers with a `default`, lenient JSON) | Per consumer row |
| Make a field nullable                              | breaking for consumers whose type or reader schema has no null (an Avro reader on the bare type, a non-null typed client); additive for consumers that already handle null | Per consumer row |
| Rename a field                                     | breaking for compile-time consumers and name-keyed encodings (JSON, Avro - which resolves by name and needs the alias in each reader's schema first); additive when the wire key is unchanged (Protobuf binary field number) | Per consumer row; Avro: readers adopt the alias first |
| Change type, precision, or semantics of a field    | breaking             | Expand-contract via `ops-backward-compatibility`               |
| Remove a field or surface                          | breaking             | Consumers stop reading first, verified, then remove; retained event logs: tolerate both shapes for the retention window (indefinitely on a compacted topic); under a schema registry its compatibility mode decides the order |
| Behavioral change at a stable schema (logic, ordering, defaults) | behavioral | Canary with consumer monitoring                             |
| Latency or throughput change                       | behavioral           | Load test with the consumer traffic profile; check consumer timeouts and retries |
| New outbound dependency (the callee's row)         | behavioral           | Callee live and capacity-verified before the caller ships      |
| Change confined to a surface no consumer reads     | none                 | No ordering constraint                                         |
| Version upgrade (patch, 1.x and above)            | additive             | Release notes override                                          |
| Version upgrade (minor, or `0.y.z` patch)          | breaking (unproven)  | Check release notes for deprecations and behavior changes; proven additive downgrades the row, proven breaking hardens it |
| Version upgrade (major, or `0.y` minor)            | breaking (one row for consumers on a changed surface), additive (one row for the rest); breaking (unproven) for every consumer when neither notes nor a diff names the changed surface | Compatibility matrix; upgrade one module first |
| Consumer uses an API the new version deprecates    | behavioral           | Migrate off it before the next major                            |

### Version Upgrade Specifics

- **Transitive conflicts**: new version may require updated transitives (e.g., framework requiring newer runtime). Check against each module.
- **Publish vs adopt**: publishing a library version deploys nothing to pinned consumers - each consumer's rebuild is its deploy. A consumer adopts at its next *resolution*, which happens one of four ways: a manifest edit or explicit upgrade (Maven exact pins, pip pins and `--upgrade`, Go's minimum-version selection - a Go major from v2 on is a separate module path `/vN`, never adopted by resolution, while v0 to v1 stays on the base path), a lock refresh (npm, Bundler, Cargo, uv, and poetry lockfiles), a cache refresh for dynamic versions (Gradle caches `2.+` for 24 hours), or a fresh unlocked install (a ranged pip requirement with no lock in a new venv or image build; any consumer that is itself a library, whose lockfile its dependents ignore). Unbounded specifiers (npm `latest` / `*`, Gradle `+` / `latest.release`, Maven `LATEST` / `RELEASE` - still resolved for dependencies, dropped for plugin versions in Maven 3) take a new major on resolve; bounded ranges (`^2`, `~> 2.0`, `2.+`) take minors and patches only; `0.y` specifiers resolve as Rules states. Publish a break under a new major and have unbounded-range consumers, and two-part `~> 0.y` / `~=0.y` consumers (bound to `~> 0.y.0` / `~=0.y.0`), bound their specifier first; the publisher's own levers are the major, an npm dist-tag (`--tag next`), or a Go `/vN` path.
- **Phased rollout**: upgrade one consumer first and run its tests before propagating (monorepo: one module under the shared parent; polyrepo: one low-risk service); when every consumer shares one pin, the phase is a branch build of one module - the in-repo wrapper of the library when one exists, else the consumer with the most call sites - and Deployment Order lists the notes check and the branch build of that module as the steps before the pin, which ships as the last step; `Single deploy` is written only when no such step precedes the pin.
- **Deprecated APIs**: flag consumer usage of newly deprecated APIs; they may be removed in the next major.
- **Blocker strategies** when no compatible transitive exists: **wait** (imminent release), **swap** to a compatible alternative, **shim** if surface is small, **fork** as last resort. Document the strategy and removal condition.

### Deployment Ordering Rules

- Simultaneous only when feature-flagged on both sides
- Cyclic dependencies have no valid order while breaking both ways: make both sides tolerate old and new (additive), deploy in any order, then tighten behind a flag

## Output Format

```
## Dependency Impact Assessment

### Consumers Affected

| Component Changed | Direct Consumers | Transitive Consumers | Contract Type | Coupling | Owner | Impact |
| ----------------- | ---------------- | -------------------- | ------------- | -------- | ----- | ------ |
| {name (change; code-vs-document discrepancy when any)} | {list, each optionally `(rejects unknown fields)` or `(unconfirmed - <why>)`, "none", or "unenumerable: <where they live>"} | {same} | {API \| event \| library \| DB table or view} | {compile-time \| runtime \| event} | {team \| team (inferred from <source>) \| owner unknown - find before deploy} | {breaking \| breaking (unproven) \| additive \| behavioral \| none} |

### Deployment Order

{numbered steps with reasons, or the single line `Single deploy; ordering is not the risk - <the verification that is>`}

### Breaking Changes Requiring Migration

{For each `breaking` or `breaking (unproven)` row: the expand-contract plan via `ops-backward-compatibility`, the change that resolves it before the breaking step ships, or, for a version-upgrade row, the release-notes check and the first module upgraded; "none" when no row is either}

### Cross-Team Notifications                     {when any consumer is owned by another team or its owner is unknown}

- {consumer (owner)}: {required action, "identify the owner", or "none required - informational"}; {deadline relative to deploy}

### No Impact                                    {instead of Deployment Order, Breaking Changes Requiring Migration, and Cross-Team Notifications, when every row is `none`: one sentence}
```

Fill rules:

- One row per component-change and consumer group whose impact, owner, or deployment constraint differs; a change touching two contract surfaces (an event schema and the library that types it) is one row per surface; several changes to one surface in one release are one row whose Impact is the worst of them (`breaking`, `breaking (unproven)`, `behavioral`, `additive`, `none`, worst first), listing the changes.
- Write `none` only when you have checked and there are no consumers. A named consumer whose use of this surface cannot be confirmed (a service listed per-service, not per-endpoint) stays in the list as `(unconfirmed - <why>)` and is planned for, as does one an inventory names but whose manifest and code show no use. When the consumer set cannot be enumerated - a library published to a registry whose dependents you cannot list, callers in repos you cannot read - write `unenumerable: <where they live>` and plan for the worst case: `none` claims a coordinated rollout is unnecessary, which is the opposite of what an unenumerable set implies.
- A change that is additive during expand and breaking at contract takes the classification of its **end state**, with the per-phase safety shown in Deployment Order - the column answers "will this break this consumer without the ordering," not "is every step safe."
- A minor bump at 1.x or above, or a `0.y.z` patch, whose release notes cannot prove it additive fills `breaking (unproven)` - the treat-as-breaking rule decides the plan, and the qualifier tells the reader what evidence would downgrade it. A bump whose diff is in front of you is proven by that diff; a major or `0.y` minor bump with neither notes nor a diff has an unknown changed surface and is one `breaking (unproven)` row for every consumer. `breaking (unproven)` is a version-bump value only: an unconfirmed consumer keeps its row's Impact with the `(unconfirmed - <why>)` marker. A version not yet released (a pre-release channel included) whose notes prove a break is re-tagged under a new major; that step follows the steps in which unbounded-range and `~> 0.y` / `~=0.y` consumers bound their specifiers, and is the first Deployment Order step when there are none, ahead of any phased-rollout notes check or branch build.
- A behavioral or performance change deployable in one step uses the `Single deploy` line and names the verification that is the risk (load test with the tight-loop consumer's profile, canary with consumer monitoring); a numbered list of one step hides that.
- A blocker strategy (wait / swap / shim / fork) is a numbered Deployment Order step, carrying its removal condition.

## Avoid

- Assuming a consumer tolerates a new field without reading how it parses the payload
