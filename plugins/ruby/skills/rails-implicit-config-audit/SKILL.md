---
name: rails-implicit-config-audit
description: "Audit hidden Rails configuration: load_defaults version map, new_framework_defaults footguns, implicit AR/AJ/Zeitwerk/callback behaviour."
metadata:
  category: backend
  tags: [ruby, rails, configuration, load_defaults, convention-over-configuration, audit]
user-invocable: false
---

## When to Use

- Workflow needs the set of Rails defaults actually in effect
- Symptom looks like "magic": update spawns unexpected queries, callbacks fire out of order, assignments silently no-op
- Onboarding; before any Rails major-version upgrade

## Rules

- The declared `load_defaults` version is the contract the app was written against. Report state; never call 6.1 "wrong".
- Findings inventory the *current state*. Suggestions are optional cherry-picks from 6.1 onward (Pattern E). Keep them in separate output sections.
- Cite `file:line` on every Finding, Suggestion, and per-model/env entry.
- `Current value` is the *effective* value; when a flag is textually set but not applied (initializer-timing), state both.
- Severity mapping: Critical = security/data-loss exposure (`action_cable.disable_request_forgery_protection = true`, `use_yaml_unsafe_load = true`); High = active correctness bug or a set-but-not-applied flag tied to a reported symptom; Medium = latent footgun; Low = harmless redundancy; Informational = explicit setting matching the baseline, or a newer block's default adopted ahead of the bump and applied (an adoption, not a departure); Divergent-by-design = a deliberate, documented departure needing no action; the same departure undocumented is Medium; a setting two levels fit takes the higher (`force_ssl = false` in production is Critical, not an undocumented Medium). Findings are listed in that severity order.
- Evidence not provided (env files, models): state "not provided" in that section - never silently omit it.

## Patterns

### A. Versioned defaults baseline

`config.load_defaults <version>` in `config/application.rb` sets defaults cumulatively up to that version. Canonical table: [Versioned default values](https://guides.rubyonrails.org/configuring.html#versioned-default-values) (unpinned - the 8.0 block matters for apps on 8.0).

Attribute each flag to the block that actually introduced it. `active_job.enqueue_after_transaction_commit` and `config.yjit` are **7.2** (8.0 deprecates the app-wide enqueue setting for a per-job class attribute but still applies it - only `:always` defers; 8.1 ignores it); on Rails 8.0.x `load_defaults 8.0` adds three - `active_support.to_time_preserves_timezone = :zone`, `action_dispatch.strict_freshness = true`, `Regexp.timeout` - so an app at `load_defaults 7.2` lacks only those; on 8.1 that block sets two (8.1 deprecates `to_time_preserves_timezone`), and on 8.0+ the 7.2 block no longer sets `enqueue_after_transaction_commit`, though it still sets `yjit`, `active_storage.web_image_content_types` (adds webp), `active_record.validate_migration_timestamps` and `active_record.postgresql_adapter_decode_dates`. `load_defaults 8.1` adds seven: `yjit = !Rails.env.local?` (off in development and test, where the 7.2 block turned it on), `action_controller.escape_json_responses = false`, `action_controller.action_on_path_relative_redirect = :raise`, `active_record.raise_on_missing_required_finder_order_columns = true`, `active_support.escape_js_separators_in_json = false`, `action_view.render_tracker = :ruby` and `action_view.remove_hidden_field_autocomplete = true`; on 8.1 the 7.0 block sets `action_controller.action_on_open_redirect = :raise` where it used to set `raise_on_open_redirects = true`. Later blocks keep accruing; read the version map for the Rails actually installed rather than assuming the newest block you know (`rails-gem-source-evidence` locates it). `Regexp.timeout` raises `Regexp::TimeoutError`, a `StandardError`, so a blanket `rescue StandardError` on a matching path swallows the guard it adds.

Enumerate only flags in effect for this project (`load_defaults` + explicit overrides in `config/application.rb`, `config/environments/*.rb` and `config/initializers/*.rb`, `new_framework_defaults_*.rb` included), not every framework flag: a Findings row exists for four things: every explicit setting of a flag some `load_defaults` block sets, wherever it is set; every footgun Pattern C or D reports; every setting the Rules rate Critical or High; and every flag a Behaviour or Diagnosis cites. Nothing outside those four gets a row - not a flag `load_defaults` sets that nothing cites, not a flag only a Suggestion cites, and not an app setting no block governs (`api_only`, `time_zone`, `log_level`, a gem's own key) when it is none of the four: the same key set env-only with a production effect, or rated Critical or High, has its row. Apps pinned at 5.x/6.x usually do so deliberately because raising it touches every component at once - not a defect. One Active Storage flag belongs in the same inventory: `active_storage.variant_processor` (`:vips` from 7.0, `:mini_magick` below); `config.active_storage.service` is an environment override, and `:mirror` there is a `Divergent-by-design` finding that names the move in progress. With no `Gemfile.lock`, `Rails version` is the Gemfile constraint marked `(unverified)` and `Modern default` uses the newest `load_defaults` that constraint admits.

### B. Implicit per-model and per-controller behaviour

Hidden defaults invisible from the call site:

- **Association side effects on save**: `belongs_to ... touch:`, `accepts_nested_attributes_for` with assigned attributes, and callbacks reading `self.<association>` all force association loads during save. `has_many ... autosave:` does so only when the association is *already* instantiated - its callbacks read `association.target`, which is `[]` when unloaded, so it issues no query on its own. When several converge on one symptom (across models if need be), emit a synthesis line tying them to it.
- **Required `belongs_to` validation**: the presence check loads the parent on every save of the child; `belongs_to_required_validates_foreign_key = false` (7.1) checks it only when the foreign key is nil or changed - no parent SELECT on an unchanged key. An explicit `belongs_to_required_by_default = false` (often per environment) turns the requirement off whatever `load_defaults` says - the parent is then checked only where the association declares `optional: false` / `required: true` or the model has an explicit `validates :parent, presence: true`.
- **Missing `inverse_of:` on scoped associations**: simple unscoped pairs have inverted automatically since 4.1 at every `load_defaults` (custom options like `foreign_key:` can defeat detection); `automatic_scope_inversing` (7.0) closes the scoped gap, so apps below 7.0 re-fetch the parent when traversing a scoped association. `has_many_inversing` (6.1) is a different flag: assigning a `belongs_to` also adds the record to the inverse `has_many` target.
- **`default_scope`**: applied to every query through the model, including association loads. Invisible at the call site.
- **Callback side effects**: an `after_save` / `after_create` that enqueues, broadcasts or calls out runs inside the transaction and fires per row on every callback-running save path (`update_columns`, `update_all`, `insert_all`, `delete_all` skip it) - invisible at the call site.
- **`serialize` without a coder**: the pre-7.1 default coder is YAML, loaded with `safe_load` and `yaml_column_permitted_classes` since the CVE-2022-32224 fix - an RCE vector only with `use_yaml_unsafe_load = true`; with `default_column_serializer = nil` (7.1) a coderless `serialize` raises at load.
- **`attr_readonly`**: pre-7.1 silently filters the column out of UPDATE; with `raise_on_assign_to_attr_readonly = true` (7.1) it raises `ActiveRecord::ReadonlyAttributeError` on assignment **to a persisted record**. Assignment on a new record stays legal - that is the point of `attr_readonly`, set-at-create.
- **Job retry defaults**: `retry_on` / `discard_on` in `ApplicationJob` and `sidekiq_options retry:` decide whether and how often a failing job re-runs - inherited by every job class and invisible at the enqueue site.
- **`ApplicationController` `before_action` chain**: Devise, Pundit, and custom filters fire on every action unless skipped.
- **`allow_browser versions: :modern`**: generated into `ApplicationController` for non-API apps since 7.2, it is a `before_action` answering 406 with `public/406-unsupported-browser.html` to a user agent that reports Safari below 17.2, Chrome below 120, Firefox below 121, Opera below 106, or any Internet Explorer. An agent the set does not name (curl, a load-balancer health check), one reporting no version, and a crawler the parser marks as a bot all pass, so the symptom is a customer on an old device, never the uptime probe.
- **Unpermitted params**: with `action_controller.action_on_unpermitted_parameters` unset (no `load_defaults` block sets it), a key missing from `permit` / `expect` is logged in development and test (`:log`) and dropped silently in production (`false`) - the save succeeds and the field never changes. `:raise` in development and test turns the dropped key into `ActionController::UnpermittedParameters`.
- **ParamsWrapper**: `wrap_parameters format: [:json]` (on from `load_defaults 7.0`, `wrap_parameters_by_default`) copies a JSON body's top-level keys under a key named for the controller (`params[:order]`) - only the keys the model knows: its `attribute_names`, stored-attribute accessors, attribute aliases and `<association>_attributes` for each `accepts_nested_attributes_for` association. A virtual attribute (`attr_accessor :coupon`) stays at the top level only, so `params.expect(order: [:coupon])` never sees it from a flat JSON body; a form post is never wrapped.
- **Autoloading (Zeitwerk)**: `autoload_paths` / `eager_load_paths` additions, `autoload_lib(ignore:)`, and anything under `lib/` decide which constants resolve and when. The failure is environment-shaped: with `eager_load = true` a missing path fails at boot when a class body references the constant (superclass, `include`, a class-level call), while a reference inside a method body still boots and raises `NameError` on its first call - including in Sidekiq, which boots through `config/environment.rb` and so eager-loads as the web tier does unless it runs under a different `RAILS_ENV`. Any process whose env leaves `eager_load = false` (development, test outside CI - the generated `test.rb` eager-loads when `ENV["CI"]` is set - and rake tasks not covered by `rake_eager_load`) instead resolves lazily and raises `NameError` only on the first code path that needs the constant. Report the paths, and which processes eager-load.

### C. `new_framework_defaults_*.rb` initializer-timing footgun

`rails app:update` generates `config/initializers/new_framework_defaults_<version>.rb` (versioned since 5.1, so `_6_1`, `_7_0` ... `_8_0`, `_8_1`) with each flip commented out, to be enabled one at a time before bumping `load_defaults`.

**Two kinds of `config.active_record` flag, and two encryption keys, go stale when set in this initializer.** `ActiveRecord::Base` class attributes (`belongs_to_required_by_default`, `automatically_invert_plural_associations`, `cache_versioning`, `collection_cache_versioning`, `has_many_inversing`, `automatic_scope_inversing`, `partial_inserts`, `default_column_serializer`, `run_commit_callbacks_on_first_saved_instances_in_transaction`) are copied out of `config.active_record` only when `ActiveRecord::Base` loads, and something usually loads it before `config/initializers` run - a silent no-op. `ActiveRecord.`-module flags read when a model's class body runs (`run_after_transaction_callbacks_in_order_defined`, `belongs_to_required_validates_foreign_key`, `raise_on_assign_to_attr_readonly`, `generate_secure_token_on`) are copied then too and again in `after_initialize`, so a line that missed the first copy reaches only models loaded afterwards - none of them under `eager_load`, which runs first. Set them in `config/application.rb`. The ones the generator places there:

- `config.active_record.has_many_inversing` ([rails#45683](https://github.com/rails/rails/issues/45683))
- `config.active_record.automatic_scope_inversing` ([rails#46208](https://github.com/rails/rails/issues/46208))
- `config.active_record.run_after_transaction_callbacks_in_order_defined` ([rails#52098](https://github.com/rails/rails/issues/52098))
- `belongs_to_required_by_default` (5.0, in the unversioned `new_framework_defaults.rb`), `cache_versioning` (5.2), `collection_cache_versioning` (6.0), `partial_inserts`, `default_column_serializer`, `run_commit_callbacks_on_first_saved_instances_in_transaction` (class attributes: stale for every model), `belongs_to_required_validates_foreign_key`, `raise_on_assign_to_attr_readonly`, `generate_secure_token_on` (module flags: stale for models loaded before `after_initialize`)
- `config.active_record.encryption.hash_digest_class` and `config.active_record.encryption.support_sha1_for_non_deterministic_encryption` (7.1): copied when `ActiveRecord::Encryption` loads, which loading `ActiveRecord::Base` triggers - the same silent no-op, so the digest stays SHA1 and the SHA1 fallback scheme stays on

`config.active_support.cache_format_version` is one non-AR case (the others: `add_autoload_paths_to_load_path` (7.1), `log_file_size` (7.1, read by the `initialize_logger` bootstrap), `action_dispatch.strict_freshness` (8.0), `active_support.escape_js_separators_in_json` (8.1), each read before `config/initializers/*` runs): the `:initialize_cache` bootstrap builds `Rails.cache` before `config/initializers/*` runs, so setting it there is a silent no-op (the generated template's own comment says to set it in `config/application.rb`).

If the initializer exists and any of these lines is uncommented there, report `Footgun: initializer-timing` regardless of stated intent. The non-AR flags the generator places in that file work from it, except the five named above - `Footgun: initializer-timing` as well; a leftover `active_support.disable_to_s_conversion`, removed in 7.2, or `to_time_preserves_timezone` on 8.1, deprecated there because `to_time` always preserves the zone, does nothing anywhere - a Low redundancy with `Footgun: none`; a runtime-read `ActiveRecord.` flag not listed above (`verify_foreign_keys_for_fixtures`, `marshalling_format_version`, 8.1's `raise_on_missing_required_finder_order_columns`) reaches its reader through the `after_initialize` copy and works from it. For those, report `Footgun: none`.

Two per-model and per-call-site behaviours belong in the Behaviours section beside the config flags: `attachment-blank-param` - `record.files.attach(params[:files])` with a nil or blank param is a silent no-op that reads as success (guard with `present?`, and `attach` on a persisted record returns `nil` on a validation rejection); and `call-site-opt-out` - `redirect_to url, allow_other_host: true` or a `skip_before_action` re-opens, for one action, a protection a config flag or base class closed (`action_on_open_redirect`, named `raise_on_open_redirects` before 8.1; an auth filter), so the Diagnosis cites both the flag and the call site.

### D. Environment-specific overrides

`config/environments/{development,test,production,staging}.rb` can flip behaviour per-env. Failure mode: a correctness- or security-affecting flag is set in one env in a way that hides bugs from another. Recurring examples:

- `strict_loading_by_default = true` in development/test only - every lazy association load raises for developers and passes silently in production (no `load_defaults` version turns this on, so `false` everywhere is the baseline, not a divergence)
- `active_job.queue_adapter = :inline` in development masks the enqueue-inside-transaction race - the job runs on the same thread and connection and sees the uncommitted rows; `:async` surfaces it only intermittently (its own thread and connection), and does *not* mask Active Job serialization errors - it serializes eagerly at enqueue. Whether an enqueue inside a transaction waits for the commit is `rails-transaction-patterns`' rule: on 8.1 a `perform_later` or `deliver_later` waits only when its job class sets `self.enqueue_after_transaction_commit = true` (default `false`) or, on the Sidekiq adapter, when `Sidekiq.transactional_push!` is on, the app-wide `config.active_job.enqueue_after_transaction_commit` is ignored whatever its value - a leftover line is a Low redundancy - and a Sidekiq-native `perform_async` waits only under `Sidekiq.transactional_push!` or when the job class sets `sidekiq_options client_class: Sidekiq::TransactionAwareClient`
- `eager_load = true` in production only surfaces autoload bugs after deploy - the generated baseline, not an override: it enters the report only when an `autoload-path` Behaviour cites it
- `enable_reloading` (7.1) is the inverse of `cache_classes`, and both write one setting (`enable_reloading = v` stores `cache_classes = !v`), so the last line read wins: a hand-converted `production.rb` that keeps the old value (`cache_classes = true` -> `enable_reloading = true`) turns code reloading on in production with no error, and so does an environment file that requires `production.rb` and then sets `cache_classes = false`
- Worker processes are the third environment nobody writes down: Sidekiq loads the same `production.rb` but with its own concurrency, its own pool (`RAILS_MAX_THREADS` vs `concurrency` - `rails-connection-pool-sizing`), and (usually) `eager_load` behaviour set by the same flag - divergences between the web and worker tiers belong in this section even though there is no `config/environments/worker.rb`; cite the manifest or `sidekiq.yml` line as the `File:`

A line `rails new` generates, left at its generated value, is the baseline and not an override. Report any env-only override that affects correctness, security, or production behaviour as `Footgun: env-only` in Findings - any framework's flag, not only AR/AJ (`action_on_open_redirect`, `force_ssl`), when the audited files set it.

### E. Nice-to-have cherry-picks (Rails 6.1 onward)

Individual flips adoptable without bumping `load_defaults`; the 7.2, 8.0 and 8.1 flags in Pattern A are cherry-picked the same way, except that enqueue-after-commit is set per job (8.0 deprecates the app-wide key, 8.1 ignores it), and `Regexp.timeout` is a Ruby global, not a `config.` flag. **Never required; acceptance is per-project.** Most are framework defaults at the version in the `From` column - listing them here means the audited app's pinned `load_defaults` is below that version, so it does not have them yet. The one marked "manual opt-in" is never a default at any version.

| Cherry-pick | From (on by default at this load_defaults and above) | Consider if | Risk | Where |
| ----------- | ------------------------------------ | ----------- | ---- | ----- |
| `active_record.automatic_scope_inversing = true` | 7.0 | Hot serializers/decorators/child callbacks traverse scoped associations; APM shows redundant parent SELECTs | Low | `application.rb` (initializer-timing) |
| `active_record.raise_on_assign_to_attr_readonly = true` | 7.1 | Any `attr_readonly` declarations | Low | `application.rb` (initializer-timing) |
| `active_record.run_after_transaction_callbacks_in_order_defined = true` | 7.1 | Multiple `after_commit` per model AND reverse-order has caused a bug, OR gems with their own `after_commit` chains. (Baseline pre-7.1 behavior: `after_commit` fires in *reverse* declaration order.) | Medium | `application.rb` (initializer-timing) |
| `active_record.partial_inserts = false` | 7.0 | Schema cleanup involving DB defaults, `ignored_columns` use, or Rails as sole source of truth for defaults | Low - Rails skips an unchanged column with a DB default *function* (`CURRENT_TIMESTAMP`, MySQL 8.0.13+ expression defaults such as `(uuid())`), so those keep their DB default; every other column is inserted from the cached `column_defaults`, so a static default changed in the DB while old processes still run (a rolling deploy) inserts the stale value | `application.rb` (initializer-timing) |
| `active_record.belongs_to_required_validates_foreign_key = false` | 7.1 | Saves of a child with a required `belongs_to` show a parent SELECT | Low | `application.rb` (initializer-timing) |
| `active_record.default_column_serializer = nil` | 7.1 | Any `serialize` declarations without explicit coder - an RCE vector only under `use_yaml_unsafe_load = true`, otherwise a load-time error once a coder is required | Medium | `application.rb` (initializer-timing) |
| `active_support.cache_format_version = 7.1` | 7.1 | Cache size/hit rate matters AND every process runs 7.1+ with no rollback planned - the 7.1 serializer still reads 6.1/7.0 entries, but older processes (a rolling deploy, a rollback) cannot read 7.1 entries | Low | `application.rb` (initializer-timing - the `:initialize_cache` bootstrap builds `Rails.cache` before `config/initializers/*` runs, so setting it there is a silent no-op) |
| `action_dispatch.cookies_same_site_protection = :strict` | 6.1 sets `:lax`; `:strict` is never a default (manual opt-in) | Public app with no cross-site auth flows | Medium | env config |

**Surgical alternative to `automatic_scope_inversing`**: add explicit `inverse_of:` (both sides) to the specific scoped associations in hot loops. Low risk - the child's parent becomes the shared in-memory object, and a wrong name raises `InverseOfAssociationNotFoundError` - and no `application.rb` change. Skip for polymorphic `belongs_to` and for `:through` (set on the source associations). Candidates: `rg -nP "has_(many|one)\s+:\w+,\s*->" app/models`.

Two matching rules: when a "Consider if" symptom matches a flag *already in effect*, the flag isn't the fix - route to the surgical alternative (or deeper diagnosis) instead. When an AND-condition is only half-evidenced, still list the Suggestion but name the unmet condition in `Consider if`.

## Output Format

The report is the template below, sections in this order. Diagnosis exists only when the request reports symptoms ("update fires N queries", "callbacks run out of order"): one line per reported symptom, the ones nothing here explains included - an unexplained symptom is a result, and dropping it reads as "audited and clean"; a symptom whose code path was not provided says so on its line. Upgrade Delta exists only when the request names a target `load_defaults` or asks what a past bump changed; for a past bump, the version it moved to is the target and each step is a flag that bump turned on. Every other section always appears: an examined section with zero entries reads `none found`, an unexamined one `not provided` (Rules) - never conflated. Each entry is a bullet with its fields as sub-bullets, so the fields render one per line. An env-only flag appears in Findings with `Footgun: env-only` and again in Environment Overrides with the per-env values - the sections answer different questions. `inverse_of-missing` is reported only where it still bites: scoped associations below 7.0, and at any version associations whose options (`foreign_key:`, `:through`) defeat automatic detection. Findings list flags in effect (set explicitly or by the pinned `load_defaults`); a newer block's flag the app lacks is a Suggestion, not a Finding. When several behaviours converge on one symptom, the Behaviours section ends with one synthesis line naming them and the symptom; it may span models, and names the controller action only when that code was provided.

```
## Implicit Configuration Audit

- Rails version: {from Gemfile.lock | Gemfile constraint (unverified) - no Gemfile.lock}
- config.load_defaults: {version from config/application.rb:NN | none - the call is absent, pre-5.0 defaults apply}
- Target load_defaults: {version the request names | version a past bump moved to | n/a}
- new_framework_defaults: {file - N of the M flips it lists uncommented | absent | not provided}

## Diagnosis {only when symptoms were reported}

- Symptom: {as reported} -> {the Flag or Path of each entry that explains it | not explained by implicit config - {the evidence that would settle it}}

## Upgrade Delta {only when a target is named or a past bump is asked about}

1. {a flag a past bump turned on, in block order | step in adoption order for a target ahead: a gem bump, then one flag per deploy for every flag in every block between the pin and the target (`new_framework_defaults_<version>.rb`, except the Pattern C flags and the five non-AR initializer-timing flags, which go in `config/application.rb`), then the `load_defaults` bump last} - {flag, the block that adds it, what to verify before the next step - for a past bump, what to verify now; for a target ahead, a step the app has already taken (the gem bump, a flag adopted and applied) reads `already done`}

## Findings (baseline state)

- Flag: {any config key - `config.active_record.X`, `config.active_job.X`, `config.autoload_paths`, ...}
  - Source: {file:line | default at load_defaults <version> (config/application.rb:NN)}
  - Current value: {effective value}{; textually <other>}
  - Modern default: {value at the newest load_defaults the installed Rails offers, naming that version | n/a - not a load_defaults flag}
  - Severity: {Critical | High | Medium | Low | Informational | Divergent-by-design}
  - Why it matters: {one sentence}
  - Footgun: {none | initializer-timing | env-only | not provided}

## Implicit Per-Model / Per-Controller Behaviours

- Path: {app/<dir>/<file>.rb:NN | lib/<file>.rb:NN | config/application.rb:NN | config/environments/<env>.rb:NN | config/initializers/<file>.rb:NN}
  - Behaviour: {touch | autosave | nested-attributes | default_scope | inverse_of-missing | callback-touches-association | callback-side-effect | enqueue-in-transaction (perform_later / perform_async inside Model.transaction - Pattern D decides whether it defers) | job-retry-config (retry_on / discard_on / sidekiq_options retry: in ApplicationJob or a job class) | callback-skipped (update_columns / update_all / insert_all bypass) | validation-touches-association | attr_readonly | serialize-without-coder | attachment-blank-param | blanket-rescue (rescue StandardError on a path Regexp.timeout guards) | before_action-chain | allow_browser | unpermitted-params | params-wrapper | call-site-opt-out (allow_other_host: true, skip_before_action) | autoload-path}
  - Effect: {one sentence}

Synthesis: {Behaviours X, Y, Z explain {symptom}{ at <controller>#<action>}} {only when several behaviours converge on one symptom}

## Environment Overrides

- File: {config/environments/<env>.rb:NN | config/sidekiq.yml:NN | deploy manifest:NN}
  - Flag: {full path}
  - Value: {value}
  - Concern: {why this env-only flip matters}

## Suggestions (acceptance per-project)

Not defects, not defaults. Each entry stands alone; skipping is fine.

- Flag: {flag, or `inverse_of:` on <Model#association> for the surgical alternative}
  - Source: {file:line the suggestion applies to | the `load_defaults` line for a flag set nowhere}
  - From version: {6.1 | 7.0 | 7.1 | 7.2 | 8.0 | 8.1 | manual opt-in (never a default) | n/a - model change}
  - Consider if: {condition}
  - Risk: {Low | Medium | High}
  - Where to set: {application.rb | initializer | env config | model | job class}
  - Rationale: {one sentence}
```

## Avoid

- Recommending `config.load_defaults <newer>` as a single change - never right for a mature app
- Confusing "update loads associations" with a `load_defaults` problem when the cause is `touch:` / `autosave:` / nested-attributes / a callback (see `rails-activerecord-patterns`)
