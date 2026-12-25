---
name: task-rails-test
description: Plan Rails test strategy and scaffold RSpec/FactoryBot/Shoulda/Pundit/Sidekiq specs; assess coverage gaps by risk.
agent: rails-engineer
metadata:
  category: backend
  tags: [ruby, rails, rspec, factorybot, testing, workflow]
  type: workflow
user-invocable: true
---

# Rails Test Strategy

Risk-prioritized test planning, coverage assessment, and RSpec scaffolding for Rails apps.

## When to Use

- Test strategy for a new service or module
- Coverage-gap assessment across model / request / service / policy / job / system
- Scaffolding RSpec specs for under-covered controllers or services
- Adding boundary tests (authorization, validation, edge cases) to happy-path specs
- Reviewing test pyramid balance

Not for: test failure debugging, general code review (`task-code-review`).

## Workflow

### Step 1 - Behavioral Principles
Use skill: `behavioral-principles`.

### Step 2 - Stack Detect
Use skill: `stack-detect`. Accept pre-confirmed stack. Where the project's declared stack and its code disagree, record what the code does and note the divergence. If not Rails, stop and name the detected stack so the user can invoke that stack's test workflow. Versions: `stack-detect` carries them only when the instruction file's stack section declares them - otherwise read Ruby / Rails from `.ruby-version` / `Gemfile.lock`, else `unknown`.

### Step 3 - Pyramid

| Layer       | RSpec types                                          | What belongs                                                                  |
| ----------- | ---------------------------------------------------- | ----------------------------------------------------------------------------- |
| Unit        | model, service, policy, job, client, mailer, component, channel, rake | Validations, scopes, rules, Pundit policies and Scope, idempotent job behavior, HTTP-boundary translation |
| Integration | request, system (subset)                             | Controller -> service -> model -> DB; authorization end-to-end                |
| E2E         | system specs with a JS driver (`driven_by :cuprite` / `:selenium`; `driven_by :rack_test` opts out) | Critical journeys only - checkout, signup, payment, data export |

Default pyramid target (by example count): ~70% unit / ~25% request (the Integration row: request specs and `:rack_test` system specs) / ~5% system (the E2E row: JS-driver system specs only) - system specs with JS are slow and brittle. Adjust to app shape - API-only apps fold the system share into request (70 / 30 / 0); JS-heavy UIs shift toward system (60 / 30 / 10). State the adjustment when you deviate.

### Step 4 - Strategy per Spec Type

Use skill: `rails-testing-patterns` for recipes (FactoryBot traits, shoulda-matchers, Pundit/Sidekiq idioms). A Minitest suite (`test/`) is the project's convention: every rule in this workflow applies with Minitest tests under `test/` - request spec -> integration test, no `type:` lines, `test/test_helper.rb` in place of `rails_helper.rb`, `use_transactional_tests` for DB isolation, FactoryBot per the atomic's rule (this workflow's own Minitest rule: an existing fixtures suite stays as is - new tests use its fixtures, every FactoryBot-specific rule - Step 4 Model's `real FactoryBot records` clause (its no-AR-mocking and naming rules still apply), the scaffold FactoryBot bullet and factory files, the checklist's FactoryBot and `build_stubbed` items - does not apply, and `Framework:` / `**Tooling:**` name the fixture style in place of FactoryBot), boundary stubbing through WebMock (or `Minitest::Mock` / `Object#stub` where Mocha is absent - on minitest 6+ both need the `minitest-mock` gem in the `:test` group), `test/{type}/{path}_test.rb` paths, `bin/rails test <files>` as the run command, Rails' `parallelize` as the parallel runner, the pyramid split unchanged by framework; `no controller specs` reads as `no functional tests for actions`. Strategy rules on top:

- **Model**: real FactoryBot records, no AR mocking; behavior-focused names
- **Service**: one example per outcome (Result codes; return values and raised errors when the service has no Result); stub HTTP at the boundary, never AR
- **Client** (`app/clients`): one example per outcome incl. timeout / error -> domain-error translation; WebMock at the HTTP boundary
- **Request**: one example per `(action, role, outcome)`; "rejects unpermitted attributes" for any `params.expect` / `permit`; a foreign-record example (another user's id -> 404 or 403; an action with neither a scoped lookup nor an `authorize` is a Blocking Defect and its example asserts 404, the scoped fix) for every action that looks a record up by a client-supplied id; assert key fields + status (Content-Type on API surfaces), not full body. Signed webhooks: invalid/missing signature is the unauthorized example, malformed payload the validation-error one
- **Policy**: one example per distinct policy *outcome* per action, plus the `Scope` - cover every action, no implicit allows; roles that resolve identically share one example or a shared example group
- **Job**: idempotency (call `perform` twice, side effect once); retry policy asserted on the class's declared options (`sidekiq_options` `retry:` / `dead:` values, or the `retry_on` / `discard_on` declarations on an Active Job class - the atomic ships no retry recipe), never on the backend's retry loop
- **System**: one per critical journey; `driven_by :rack_test` by default and `:selenium, using: :headless_chrome` only for JS flows, per `rails-testing-patterns` (Cuprite only where the `cuprite` gem is already present); query by label / text, not CSS
- **Mailer / Component / Channel / Rake**: per action or state; `render_inline` per component state; subscription + broadcast per channel; a wiring spec per rake task

### Step 5 - Boundaries

**Needs a test:** model validations/scopes/methods/callbacks; service Result branches; Pundit: every action, one example per distinct outcome, and the `Scope`; Sidekiq idempotency / arg shape / retry; every controller action (happy + unauthorized + validation-error); auth flows; API contract (shape, status, headers); critical journeys.

**Does NOT need a test:** Rails-provided behavior (default routing, `belongs_to` loading, default Devise endpoints - test you wired them up, not that they work); generated boilerplate; trivial delegation (`delegate :name, to: :user`).

Assert each behavior at the lowest layer that can catch it; upper layers verify wiring, not re-assert logic (a request spec checks the 422, not every validation message).

### Step 6 - Prioritize by Risk (coverage < 50%, or unknown)

Run **before scaffolding**. Coverage for this trigger: SimpleCov's line-coverage figure when configured; otherwise the per-layer ratio of specced to total units - concrete files for models, services, clients, policies, jobs, mailers, components and channels (abstract `Application*` bases excluded), routed actions for controllers (a routed action with no method, or whose controller file is absent, is still a unit; a method no route reaches is not; framework-provided actions such as `rails/health#show` are not; an unrouted controller is one `## Infra To Confirm` line); a dependency outside the named surface is not one of its units, a unit counted as specced when any spec file targets it - a failing or unrunnable spec still counts, and is named in the `Basis:` value (`- includes N failing: <files>`) - summed into one figure across the layers, and scoped to the surface the request named (an app-wide SimpleCov figure stands in only for an app-wide request); the scope is part of the `Basis:` value; when neither is computable from the evidence, state `none available` and apply the risk order to the gaps that are in evidence. Always state which basis was used. Alphabetical is wrong when authorization holes go unspec'd while plumbing gets full coverage.

1. **Authorization/authentication** - Pundit policy specs for every API-exposed model; request specs asserting 403/404 on every protected action; Devise/JWT flow specs; inbound webhook signature verification (invalid/missing signature -> 401)
2. **Data integrity** - model validations + unique-constraint enforcement; write services (one happy + one failure); Sidekiq mutating jobs (idempotency + retry options)
3. **Business-critical flows** - revenue (checkout, billing, subscription transitions); multi-step state machines (AASM, `state_machines`); public/partner API contract drift (covered by the Step 7 tool)
4. **High-churn code** - frequent recent commits (`git log --since="3 months ago"`); bug-fix history (`git log --grep=fix`); `N/A - no history in evidence` when git carries none
5. **Plumbing** - pass-through controllers, simple CRUD - lower risk, can wait

### Step 7 - API Contract (public/partner APIs)

Plain request specs don't catch drift (renamed key, status 200->204, new required parameter). Pick one:

| Tool        | Approach                                                                       |
| ----------- | ------------------------------------------------------------------------------ |
| `rswag`     | Declare OpenAPI inline; `rake rswag:specs:swaggerize` exports `swagger.yaml`   |
| `committee` | Validate request/response against existing OpenAPI schema                      |
| Hand-rolled | `json_matchers`' `match_json_schema`, or a project matcher over `JSON::Validator`  |

Skip for internal/admin apps with a single frontend consumer where drift is caught by frontend tests; consumer count not in evidence - pick a tool and state `assumed external`.

### Step 8 - Infrastructure Hygiene

Judge evidence per item, not per file set: an item whose config file is in evidence is verified - present and wrong, or absent from a file read in full, files a finding; an item whose file is not in evidence goes to the confirm-checklist - never claimed verified. The checklist lands in the deliverable's `## Infra To Confirm` section (Output Format). Evidence that contradicts itself (a CI profile counting more examples than the spec files hold) is one `## Infra To Confirm` line naming both facts, the absence itself filed once as an Infra Finding; a fixture or factory the existing suite references but does not define is an Infra Finding too.

- [ ] DB isolation: transactional fixtures (default; matches `rails-testing-patterns`) or `database_cleaner-active_record` truncation only for cross-connection state
- [ ] A row or slot naming Sidekiq reads as the app's job backend (the Gemfile's `sidekiq` or `solid_queue`): `require "sidekiq/testing"` implies `:fake` (Sidekiq 8.1.1+ deprecates that require for `Sidekiq.testing!(:fake)` in `rails_helper.rb`), `:inline` per-spec when end-to-end needed, a global `inline!` (`Sidekiq::Testing.inline!`, or `Sidekiq.testing!(:inline)` on 8.1.1+) a finding, not a pass - read the Sidekiq version from `Gemfile.lock`: on 8.1.1+ the scaffolded `rails_helper.rb` uses `require "sidekiq"; Sidekiq.testing!(:fake)`, below 8.1.1 or with no lockfile in evidence it uses `require "sidekiq/testing"` (the atomic's below-8.1.1 form; runs on every version, warns on 8.1.1+); on Solid Queue the `:test` adapter with `perform_enqueued_jobs` / `have_enqueued_job` per-spec is the equivalent, a global `queue_adapter.perform_enqueued_jobs = true` (or `:inline` in `test.rb`) the same finding
- [ ] `WebMock.disable_net_connect!(allow_localhost: true)` in `rails_helper.rb`; existing live third-party calls migrate to boundary stubs (WebMock on the client) or VCR cassettes
- [ ] **Verify HTTP stubs intercept.** WebMock hooks `Net::HTTP` and the major adapters (Typhoeus, Patron, em-http, Excon, http.rb, Curb) - Faraday on those adapters is intercepted. What bypasses it silently: gRPC, raw sockets, shell-outs (`curl`), SDKs with custom non-Ruby transports, and WebMock simply not required in `rails_helper.rb`. Write one stubbed test, assert `expect(stub).to have_been_requested` - if unmatched, wire WebMock in or stub at the SDK client boundary. Silent passthrough leaks production credentials into CI. No runnable environment: the one-test recipe becomes an `## Infra To Confirm` item, not an emitted scaffold
- [ ] `example_status_persistence_file_path` for `--only-failures`
- [ ] `--order random` - tests pass in any order; `rails_helper.rb` resets out-of-transaction state (`Sidekiq::Job.clear_all`, `Rails.cache.clear` only when `test.rb` overrides the generated `:null_store`, memoized singletons)
- [ ] CI runs full suite; local default runs fast unit + request (use `slow:`/`system:` tags)
- [ ] Parallelism for suites > 5 minutes: `parallel_tests` or `turbo_tests` - rspec-core ships no parallel runner, and Rails' `parallelize` is Minitest-only

### Step 9 - Choose Output

| Request                                              | Output                       |
| ---------------------------------------------------- | ---------------------------- |
| "What tests are missing?" / "review coverage"        | Coverage Assessment          |
| "Write tests for X" / "scaffold specs"               | Test Scaffolds               |
| "Test strategy" / "test plan" / coverage < 50%       | Strategy Doc (+ Assessment)  |
| Reviewing existing specs                             | Review (existing specs)      |

When several rows match, emit the union of the matched rows' outputs - the requested deliverable is always among them, never replaced (a scaffold request at low coverage matches the Scaffolds row and the Strategy row, so it emits scaffolds, the Strategy Doc and the Assessment). Merging rule: `Strategy Doc (+ Assessment)` means both blocks, carrying **one** prioritized gap list - it lives in the Strategy Doc's `Gaps to close`, and the Assessment's `Close first` block is omitted. A `coverage < 50%` row matches only on an established figure - `none available` does not escalate the mode, though the risk order still applies to the gaps in evidence. Review mode emits checklist findings + Step 8 infra findings; add the Strategy Doc and Assessment (merged per the rule above) when the `coverage < 50%` row also matches, or an Assessment alone when the evidence shows coverage gaps beyond those already filed as findings. Any other request whose evidence shows checklist defects in the existing specs also matches the Review row: its numbered findings ship after the requested blocks and before the trailing sections, under `## Existing Spec Findings` in the Review envelope (`[Critical | High | Medium]`), Step 8 items staying in `## Infra Findings`. A unit the request calls untested that has a spec is counted specced (Step 6) and reviewed against the checklist - its defects are that row's findings, and its scaffold is one per-file block keyed on the existing spec path followed by the changed lines, per `rails-testing-patterns`' Output Format (the whole file only for a new file).

**Any mode, unseen source:** a file shown to be absent from a fully listed repo is evidence, not an unknown - treat it as verified-missing and file it. When a policy or source file simply isn't shown, work from the roles and actions in evidence plus the conventional set (`guest`/`member`/`admin`), mark unknowns `# TODO: confirm role`, and label invented file or example names as placeholders; an auth secret not in evidence is stubbed in the helper (`Rails.application.credentials` or ENV), marked the same way. A request naming a feature the code does not yet contain lists that feature's specs as `absent` gaps in the risk order and never scaffolds them.

**Review Checklist (existing specs):**

- [ ] Spec types match (model -> model spec, controller -> request spec; no controller specs)
- [ ] Every controller action: happy + unauthorized + validation-error
- [ ] Every Pundit policy: every action, every role that produces a distinct outcome, and the `Scope`
- [ ] Every mutating Sidekiq job: idempotency spec
- [ ] FactoryBot uses state traits (not inline attribute overrides or duplicated factories); default builds a valid record with minimum attributes
- [ ] `build_stubbed` for unit (fake id from 1001, `persisted?` true, and factory-declared associations resolved DB-free; it raises on the persistence methods - `save`, `update`, `reload`, `destroy`, `touch` - but a `has_many` load or a scope on a stubbed record still issues real SQL silently), `build` when the test needs a genuine unsaved record, `create` when the code reads the DB (scopes, `reload`, uniqueness), performs real writes, in request specs, and for policy `Scope` resolution
- [ ] No `allow(SomeModel).to receive(:find)...` - mocking AR is a smell
- [ ] One canonical `auth_headers` helper per suite; a suite with both surfaces names them apart (`session_headers`, `bearer_headers`) and never sends both on one endpoint
- [ ] No `it { should ... }` chains > 5 deep (split into describes)
- [ ] System specs minimal; critical journeys only

## Output Format

Every deliverable opens with one `- **Stack:**` bullet (`stack-detect`'s Stack-slot form, `<Language> / <Framework>`, versions per Step 2) and one `- **Test framework:**` bullet (`RSpec` or `Minitest` per Step 4, with the version where `Gemfile.lock` lists `rspec-core` / `minitest`), then the mode blocks (the requested deliverable first - a requested Review ahead of other requested blocks, those in the order of the list that follows -, then whichever of Strategy Doc, Coverage Assessment, Test Scaffolds and `## Existing Spec Findings` also ship, in that order), then these trailing sections in this order - `## Infra Findings`, `## Infra To Confirm`, `## Blocking Defects` (the per-mode templates do not repeat them):

`## Infra Findings` - Step 8 items that **are** in evidence and are broken (a global `Sidekiq::Testing.inline!`, WebMock absent from `rails_helper.rb`), one line each, `file:line` (or `suite-wide` for runtime, CI or parallelism items) + what breaks. Omit when none; in Review mode they are the first group of the numbered list instead.

`## Infra To Confirm` - Step 8 items **not** in evidence, each line a step routes here by name, plus any step skip rationale and, when the Strategy Doc does not ship, the Step 7 decision as `API contract: <tool>{ (assumed external)} | skipped - <reason>`. Omit when there are none.

A code defect that is not a Step 8 item but blocks the specs being written (no spec can pass against the code as it is) - a scope referencing a column the schema lacks, a body read twice, an auth hole the coverage analysis walked into - is reported, never dropped and never silently designed around: one line under `## Blocking Defects`, giving `file:line`, what it breaks, and who owns the fix (a direct edit for a single-file or migration-only change, `task-rails-implement` for one that spans layers; a security hole also names `task-rails-review-security` to confirm it). Scaffold against the corrected behaviour and say so. An evidenced defect the specs will pin but that does not block them (a job enqueued inside a transaction) is one line under the same heading, marked `non-blocking`; code the request names that does not exist is one line marked `absent`. In Review mode the defect is a numbered finding and the `## Blocking Defects` line only cross-references it.

The Step 7 API-contract decision - the tool chosen, or `skipped - <reason>` - is stated exactly once: in the Strategy Doc's `**API contract:**` slot when that block ships, otherwise as one line under `## Infra To Confirm`.
Assessment or Strategy rows with no matching surface fill as `N/A (<reason>)` - never dropped; a folded pyramid share renders as `0%`.

**Coverage Assessment:** (`Framework:` lists the test gems present, with versions only where the Gemfile or lockfile states them, and names any of RSpec / FactoryBot / shoulda-matchers that is absent; a Minitest suite names Minitest in place of RSpec, and a fixtures suite its fixture style in place of FactoryBot, per Step 4)

```markdown
## Rails Test Coverage Assessment

**Framework:** <test gems present, versions where stated; absent ones named>

**Basis:** {SimpleCov line coverage <n>% | unit ratio <n>/<n> summed across layers (files; controller actions)} - {app-wide | <the named surface>}{ - includes N failing: <files>}   {or `none available`}

**Gaps:**
- **Model:** [uncovered models]
- **Request:** [uncovered actions; missing unauthorized examples]
- **Policy:** [uncovered Pundit policies]
- **Service:** [uncovered services]
- **Job:** [Sidekiq jobs without idempotency specs]
- **Client:** [uncovered HTTP client wrappers]
- **Mailer / Component / Channel / Rake:** [uncovered, when the app has them; `N/A (<reason>)` otherwise]
- **System:** [critical journeys not covered]

**Close first (Step 6 risk order):**   {only when Step 6 ran; omitted when the Strategy Doc ships the merged list}
1. [highest-risk gap - typically authorization or data integrity]
2. [...]

**Pyramid target:** Unit {x}% / Request {y}% / System {z}%   {omitted when the Strategy Doc ships its Pyramid}
```

**Review (existing specs):** opens with `## Rails Test Review` and a `- **Basis:**` bullet (the Assessment's contract), then numbered findings tagged `[Critical | High | Medium]`, each citing `file:line` (file alone when the line isn't in evidence); this workflow owns the finding envelope - the atomic's `[Must]` / `[Recommend]` labels are not written. A whole missing spec layer is one finding anchored to the layer's directory. Assign by consequence: Critical = tests can pass while auth or data-integrity is broken (missing policy or unauthorized-example coverage, HTTP stubs not intercepting); High = green-but-broken risk outside auth (global `Sidekiq::Testing.inline!` / `Sidekiq.testing!(:inline)`, missing validation-error/edge examples, mocked AR); Medium = maintainability (duplicated factories, deep chains, wrong layer). A happy-path-only protected action files two findings: its missing-unauthorized facet at Critical, its missing-validation-error facet at High. One spec with several defects files one finding per facet (a controller spec that also mocks AR: wrong layer at Medium, mocked AR at High). Infra findings (Step 8) first, spec findings (checklist) after, severity-ordered within each group; when the user reported a symptom ("CI green, staging breaks"), open with one line tying the top findings to it. The Assessment block (with the Strategy Doc when Step 9's `coverage < 50%` row matches) appends per the Step 9 rule; a gap already filed as a finding is cross-referenced in whichever block carries the gap list, not restated.

**Test Scaffolds:** a `- **Basis:**` bullet, then `- **Executed:** {N specs passing{, M pending or failing - pinned to Blocking Defects} | N specs written, not executed}` - here **Basis** names the evidence the scaffolds derive from - a different contract from the Assessment's coverage-figure `Basis`; when the union rule ships both blocks, each keeps its own `Basis` inside its own block and neither is hoisted (source files shown; inventions labeled placeholders per the unseen-source rule); the per-file blocks are emitted in this mode only - then, per file written (support files and factories included), `rails-testing-patterns`' per-file block (`Test Type` / `File` / `Contexts` / `Factories` / `Examples`; Component named plainly, since its enum lacks it; in a Minitest suite `File:` holds the `test/` path - `test/test_helper.rb` for Support - and `Factories:` names the fixtures used when the suite has no FactoryBot; a fixture file written is `Test Type: Factory`, `File: test/fixtures/<table>.yml`, the other fields `n/a`) followed by the ready-to-run file in project conventions - for a file that already exists (spec, support file or factory), its changed lines (Step 9). Each scaffold:

- Correct spec type (`type: :model | :request | :job | :mailer | :channel | :system`; policy, service, client and rake specs carry no rspec-rails `type:`; a component spec uses `type: :component` only with `config.include ViewComponent::TestHelpers, type: :component` in `rails_helper.rb`, shipped alongside when absent)
- FactoryBot with state traits (not inline overrides or `Model.new`); missing factories ship as files alongside the specs
- Model: shoulda-matchers for validations and associations
- Request: happy + unauthorized + validation-error
- Policy: every action, one example per distinct outcome, plus the `Scope`
- Job: idempotency + the class's declared retry options (`sidekiq_options` retry / dead, or `retry_on` / `discard_on`; never the backend's retry loop)
- Inline comments only for non-obvious setup

Run `bundle exec rspec <scaffolded files>` (Minitest: `bin/rails test <files>`) and fix failures the scaffold itself causes before presenting; an example pinned to a Blocking Defect - its fix belongs to the owner that line names - is marked `pending "<the line's file:line>"` (Review mode: `pending "finding N"`, `rails-testing-patterns`) or, under Minitest, which has no `pending`, stays a failing test (`skip` would hide the fix landing); either is counted in `Executed:`. If the environment can't execute, say so, list the command for the user, and fill `Executed:` with `N specs written, not executed` - never claim passes.

**Strategy Doc:**

```markdown
## Rails Test Strategy

**Objective:** [what this strategy achieves]

**Pyramid:** Unit {x}% / Request {y}% / System {z}%

**Tooling:** {RSpec | Minitest, FactoryBot (traits), shoulda-matchers, plus what the app shape needs: pundit-matchers | WebMock | VCR | Selenium headless_chrome (system specs with JS; Cuprite where its gem exists)}

**API contract:** [rswag | committee | hand-rolled match_json_schema]{ (assumed external)} | [skipped - <reason>]

**Jobs:** [Sidekiq - default `:fake`, `:inline` per-spec | Solid Queue - `:test` adapter, `perform_enqueued_jobs` per-spec]

**DB isolation:** [transactional fixtures | database_cleaner truncation]

**Parallelism:** [parallel_tests | turbo_tests | Rails parallelize (Minitest) | none]

**Gaps to close (prioritized):**
1. [Highest risk - typically authorization or data integrity]
2. [...]
```

## Self-Check

- [ ] Step 1: behavioral-principles loaded
- [ ] Step 2: stack confirmed
- [ ] Step 3: pyramid mapped to spec types
- [ ] Step 4: `rails-testing-patterns` consulted; per-type strategy applied
- [ ] Step 5: boundaries defined; no duplicated assertions across layers
- [ ] Step 6: risk prioritization applied when coverage is below 50% or unknown; basis and scope stated
- [ ] Step 7: API contract approach chosen (or skip rationale stated)
- [ ] Step 8: infra items verified from evidence or routed to `## Infra To Confirm`; stub interception addressed
- [ ] Step 9: output type matches request (union rule applied); Review Checklist applied when reviewing; Blocking Defects filed, or none found; scaffolds executed and `Executed:` filled from the run, or `N specs written, not executed` with the command listed

## Avoid

- Chasing a coverage number instead of prioritizing by risk
- System specs for things that belong at the request layer (form validation, error rendering)
- Testing Rails internals - test your wiring, not the framework
- Happy-path-only request specs - boundary tests catch the regressions that matter
- Skipping policy specs because the controller has request specs - policies are unit-tested separately
