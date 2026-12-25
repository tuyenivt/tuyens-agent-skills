---
name: task-rails-review-security
description: Rails security review - strong params, Devise/JWT, Pundit/CanCanCan, mass assignment, CSRF, OWASP Top 10.
agent: rails-security-engineer
metadata:
  category: backend
  tags: [ruby, rails, security, pundit, devise, owasp, workflow]
  type: workflow
user-invocable: true
---

# Rails Security Review

Stack-specific delegate of `task-code-review-security`. Always full depth - security has cliff-edged consequences; scope by file, not depth.

## When to Use

Rails PR security regression check; pre-deploy hardening on auth/authz/upload/payment/PII paths; Pundit or strong-params drift sweep; Devise/JWT flow audit.

## Severity Rubric

| Severity | Trigger |
| -------- | ------- |
| **Critical** (block deploy) | Unauth RCE, auth bypass (incl. JWT decode with signature verification disabled or `alg: none` accepted), an admin mount (`Sidekiq::Web`, `Flipper::UI`) reachable in production without auth, mass data exfiltration, SQLi on prod path, shell interpolation, `Marshal.load` / `YAML.unsafe_load` (or `load`/`safe_load` with `permitted_classes` widened to an application or gadget-bearing class - `Symbol`, `Date`, `Time` are not a vector; bare `YAML.load` raises `Psych::DisallowedClass` on Ruby 3.1+ and is not itself the vector, and `aliases: true` re-enables anchors, so a nested-alias document blows up when traversed - filed Medium) / `ERB.new(user_input).result` on untrusted input, secrets/`master.key` committed or a hardcoded / fallback signing secret (`ENV[...] || "dev-secret"`), stored or reflected XSS or JS-context injection (`raw` / `.html_safe` / `<%==` / Slim `==` on user content, or a credential rendered into markup - a CSP mitigates, never clears it), a `turbo_stream_from` scope that leaks another user's, role's or tenant's stream, `permit!`/`to_unsafe_h` on a model whose **schema** exposes role/admin/tenant/owner/billing fields (judge by table, not by diff) |
| **High** (block merge) | Authenticated privilege escalation, IDOR via `Model.find(params[:id])` with no `authorize` or policy scoping, SSRF to cloud metadata, missing `authorize`/`verify_authorized` (a policy class no controller invokes is this defect, not a second one), a `Scope#resolve` returning `scope.all` outside an admin branch, a webhook with no signature verification or no replay guard on the provider event id, JWT claim validation disabled (`exp`/`aud`/`iss`) or no revocation strategy (`jti` denylist), refresh or API tokens stored unhashed, open `redirect_to params[:return_to]` with open-redirect protection off (Step 8's predicate), raw-SQL interpolation reachable only through a framework guard (`disallow_raw_sql!` on `.order`/`.pluck`; unguarded paths stay Critical), path traversal via `send_file(params[:path])`, missing CSRF on cookie-auth POST, a `get` route (or `match ... via: :all`) to an action that writes under cookie auth, webhook HMAC compared with `==`, CORS with a reflecting or dynamic `origins` block and `credentials: true` (the literal `'*'` plus credentials raises at boot), raw `render json: @model` exposing sensitive columns, a live credential or token written to a log line, `permit!`/`to_unsafe_h` on any other model |
| **Medium** | Hardening gap with mitigation present, `force_ssl` off or `config.hosts` empty in production, a Custom-flavor session (generator or hand-rolled) that outlives a password reset or a sign-out-everywhere, Action Cable with `disable_request_forgery_protection = true` or an over-broad `allowed_request_origins` (`/.*/`, an unanchored regexp) in production - unset is same-origin only, secrets read from `ENV` at scattered call sites instead of credentials or a single config object, no throttle (`rate_limit` or `Rack::Attack`), or a weak one (IP-only key, per-process store, a `remote_ip` that resolves to the proxy), on an auth or expensive-search endpoint, non-prod debug surface reachable in production (`letter_opener`, `web-console`, mailer previews via `show_previews`), unfixed `bundle audit` advisory with a known exploit path (Low below that), `YAML.load` / `safe_load` with `aliases: true`, open `redirect_to params[:return_to]` with open-redirect protection on (same-host paths still reachable), missing `filter_parameters` entry, raw `render json:` over-exposure of non-sensitive columns, `skip_authorization`/`skip_after_action :verify_authorized` without stated rationale |
| **Low** | Defense-in-depth (a single-record page subscribing to a `turbo_stream_from` scope wider than `[current_user, record]` within the viewer's own data), advisories with no known exploit path, a `params.require(...).permit(...)` chain on Rails 8.0+ |

A defect no row names takes the tier of the row whose defects match it in who can trigger it and what it yields.

**Combined-finding rule.** N actions sharing one missing authorization gate (skipped `before_action`, absent `verify_authorized` enforcement, controller-wide policy hole) file as **one** finding per controller at elevated severity (one level above the worst individual action's own rubric tier - an unauthorized action is High by the row above - capped at Critical), citing the worst payload as the attack scenario. Two defects on one code path with distinct attack chains stay separate findings even when one fix touches both (an unverified JWT signature and an unvalidated `exp` are two) - distinct attack chains, not distinct fixes, is the test here, and it overrides the Output Format's general one-defect-one-finding rule. Findings with their own distinct attack chain (SQLi, path traversal, mass assignment, an unscoped lookup - IDOR) file separately and do **not** restate the missing-authz dimension - the combined finding owns it.

## Invocation

`/task-rails-review-security [<branch>|pr-<N>] [--base <branch>]` - current branch vs base; fails fast on trunk. Subagent invocation with pre-read artifacts skips Steps 2-3 (Step 1 still runs - behavioral rules are per-context); still record Step 2's auth/authz flavors from the artifacts in hand (Gemfile, `app/policies/`) - Steps 5-6 gate on them in every mode. A check whose deciding config is genuinely outside the evidence in hand (an initializer or base controller not readable in this run): file it at its tier, labelled `[Recommend]` whatever the tier, with `verify: <what to check>` in its Fix rather than asserting or skipping - that label stands through verify and overrides the severity mapping, standalone and audit alike; a file read in full, or shown absent from a fully listed tree, is evidence. A schema not in evidence makes the `permit!` row this case: Critical with `verify: db/schema.rb`.

**Audit mode** (no PR/diff: Pundit / strong-params drift sweep, Devise/JWT flow audit): skip Step 3 (and the round gate). Scope = the named surface, read as the code that implements it, not everything reachable through it - a flow audit covers credential issuance and verification (auth config, auth controllers, the `authenticate!` / `require_role!` implementation), not every controller sitting behind them. None named = `app/controllers` + `app/policies` for an authz sweep, auth config + custom auth controllers for a flow audit. Run Steps 4-9 against current code - "diff"-worded checks and gates read as "the resolved surface"; skip axes with no matching surface, state the skip; Step 5 runs for a flow audit only, never for an authz sweep. Severity tiers keep their meanings; read `block deploy/merge` as fix-priority ranks, not gates. Verify: skip `review-finding-verify` (it requires a diff) - instead re-read each cited `file:line` at `HEAD`, drop findings the code does not support, and report `Findings verified: inline (no diff)`. Fill the Summary's `Target:` slot, skip `review-report-writer` checkpointing, and emit the report body as the response - no file is written. Every "skip when the diff ..." gate reads as "skip when the in-scope code has no such surface": gating removes atomic loads and rows with no matching code, never a row whose surface is present. With no `review-finding-verify` pass, a label follows this skill's severity-to-label mapping and the Invocation's `verify:` rule. The named surface bounds what is read, not what is reported: a defect in this lens's category found in any file the reading reached files normally with its `file:line`; a defect in another lens's category takes the `out of lens` line; a named file or directory that does not exist is one `Notes:` entry (`<path> - absent`) and the run proceeds on what exists.

## Workflow

### Step 1 - Load Behavioral Rules
Use skill: `behavioral-principles`.

### Step 2 - Confirm Stack
Use skill: `stack-detect`. Accept pre-confirmed from parent. Where the project's declared stack and its code disagree, record what the code does and note the divergence. If not Rails, redirect to `/task-code-review-security`. Versions: read Ruby / Rails from `.ruby-version` / `Gemfile.lock` (at the reviewed head - `git show <head_ref>:<path>` once Step 3 fixes a commit that is not checked out; `stack-detect` carries them only when the instruction file's stack section declares them, and a declared version the lockfile disagrees with is the divergence case above - the lockfile's value, divergence noted), else `unknown`. Record **auth flavor** (Devise / JWT / custom - hand-rolled sessions or API tokens, the `bin/rails generate authentication` sessions included (its signed `session_id` cookie over a per-login `Session` row satisfies the Custom bullet's hashed-token and `reset_session` checks; review it per `rails-security-patterns`: IP-only `rate_limit`, reset-flow enumeration, `sessions.destroy_all` on reset in 8.0-generated apps); a hand-rolled JWT check through the `jwt` gem is JWT - / hybrid when two coexist, `devise-jwt` included - record both and run each one's bullets / none - no authentication of any kind, the Step 5 flavor bullets run for no flavor) and **authz flavor** (Pundit / CanCanCan / custom - hand-rolled role checks or ownership scoping on every lookup / none - no check of any kind, ownership scoping included, itself the Step 6 finding; an auth-only diff with no resource action records the detected flavor, `None` only when the app has none, with the `Notes:` entry `Authorization: no resource action in the diff` and no finding) - flavor-specific bullets below run only for the detected flavor.

### Step 3 - Resolve the Diff
Use skill: `review-precondition-check` with the invocation's target argument, any `--base`, and `report_type: review-security`, so the handle's `report_path` is this lens's checkpoint and its `prior_checkpoint` that file's frontmatter (or `legacy` when the frontmatter is missing, unparseable, or belongs to another lens or branch). Surface fail-fast verbatim and stop. Skip if parent passed pre-read artifacts.

**Round gate (standalone only).** Capture `base_sha` / `head_sha` via `git rev-parse` on the handle's refs and decide the round before reading any surface: a valid `prior_checkpoint` whose `head_sha`, `base_ref`, and `base_sha` equal the captured ones -> print `No new commits since prior security review.` and stop - no review, no report. Otherwise `round` = its `round` + 1 and `prior_head_sha` = its `head_sha`; no `prior_checkpoint`, or `legacy` (the Step 10 write overwrites the file) -> `round: 1`, no `prior_head_sha`. Then read the diff and log once.

### Step 4 - OWASP Walk (Rails Lens)

Use skill: `rails-security-patterns` for canonical rules (this rubric governs tiers; an atomic's severity informs). Walk the OWASP axes below against the diff; skip an axis when the diff cannot exercise it (state the skip).

| Axis (OWASP Top 10:2025) | Rails check |
| ---- | ----------- |
| A01 Broken Access Control | Every diffed non-index action calls `authorize` and every index `policy_scope` (Pundit; `skip_authorization` / `skip_policy_scope` with rationale, matching the hook the action runs under) or `load_and_authorize_resource` (CanCanCan); no IDOR; tenant isolation; CSRF on cookie-auth POST; SSRF - no `Net::HTTP.get(URI(user_input))` without a hostname allowlist |
| A02 Security Misconfiguration | `force_ssl`, `config.hosts`, `protect_from_forgery`, CSP set; admin and debug mounts auth-gated in production; error pages do not leak |
| A03 Software Supply Chain Failures | `bundle audit` clean; `bin/importmap audit` for JS; lockfile changes reviewed |
| A04 Cryptographic Failures | Rails credentials (or `ENV` through a single config object) for secrets; AR encryption for sensitive columns; bcrypt via `has_secure_password` |
| A05 Injection | No interpolation in `where`/`find_by_sql`/`Arel.sql`; `params[:sort]` allowlisted; no shell-out with user input; XSS - no `html_safe`/`raw`/unescape on user input (Step 7) |
| A06 Insecure Design | Pundit policy per API-exposed model; `ApplicationPolicy` default-denies; rate limiting on sensitive endpoints |
| A07 Authentication Failures | Session / JWT validation (signature, `exp`, `aud`, `iss`); no credentials in VCS |
| A08 Software or Data Integrity Failures | No `Marshal.load` on user input; no `YAML.unsafe_load`, no application or gadget-bearing class in `permitted_classes`, no `aliases: true`; webhook signatures verified |
| A09 Security Logging and Alerting Failures | `filter_parameters` covers password/token/secret/ssn/api_key/credit_card/authorization; no PII in `Rails.logger`; auth failures logged |
| A10 Mishandling of Exceptional Conditions | No fail-open on exception (a rescue that renders success, a `return` that skips the authz filter); abnormal input never bypasses a guard |

### Step 5 - Authentication (only when the diff touches auth code)

"Touches auth" means the diff changes auth configuration, an auth controller, or a session / token / password path - not merely that new code sits behind an inherited `authenticate!`. A new endpoint under existing auth exercises Step 6, not Step 5.

Run the detected flavor's bullet (Devise, JWT or Custom); the Session / Password / Secrets bullets are flavor-independent and always run when the diff touches auth. A diff that touches no flavor's code (Devise, JWT or Custom) runs no flavor bullet - write `Step 5: no flavor bullet ran` in `Notes:`.

- **Devise**: `:lockable`/`:trackable`/`:confirmable`/`:rememberable` per threat model; `password_length >= 8`; `config.paranoid = true` (global - recover, confirm and unlock answer identically for unknown accounts, sign-in hashes the submitted password for an unknown account so timing does not reveal existence, lockable hides lock state); custom controllers preserve `protect_from_forgery` + rate limit
- **JWT**: signature pinned (no `alg: none`); HMAC secret from credentials (or `ENV` through a single config object); `exp`/`aud`/`iss` validated; a revocation strategy (`jti` denylist); refresh rotation or short access lifetime
- **Custom** (hand-rolled sessions / API tokens): credentials checked with bcrypt or `secure_compare`, tokens stored hashed and looked up by token never by a caller-supplied id, `reset_session` on login and logout, expiry enforced server-side
- **Session**: `cookie_store, secure: true, httponly: true, same_site: :lax|:strict`; the cookie store holds ids only (4096-byte cap) and cannot be revoked server-side, so logout-everywhere or forced sign-out needs a server-side session row
- **Password**: `has_secure_password` (bcrypt); never hand-rolled. Prefer `authenticate_by` (Rails 7.1+, constant-time)
- **Secrets**: no creds in code; `master.key`, `.env`, `config/credentials/*.key` gitignored

### Step 6 - Authorization

- [ ] **Pundit**: `verify_authorized` + `verify_policy_scoped` enabled (read `ApplicationController` even when untouched - an absent hook is `_(pre-existing)_` context unless the diff adds the first unauthorized action); `ApplicationPolicy` default-denies; every diffed non-index action calls `authorize` and every index `policy_scope` (or explicit `skip_authorization` / `skip_policy_scope` with rationale)
- [ ] **CanCanCan**: `Ability` comprehensive; `load_and_authorize_resource` on every RESTful controller
- [ ] **IDOR**: every diffed lookup keyed by client input - `find(params[:id])`, `find_by(id:)`, `where(id: params[:ids])`, a nested `:parent_id`, a shallow member route's `:id` (the parent left the URL), a FK in the body - resolves through an ownership scope (`current_user.orders.find(params[:id])` / `policy_scope(Order).find(params[:id])`, 404) or is followed by `authorize` before the record is rendered or written (403); both pass. A bare `Model.find(params[:id])` followed by a render, `update` or `destroy` is the hole, and its Fix is the scoped lookup for the recorded `Authorization:` flavor from `rails-security-patterns`' IDOR table - `current_user.<association>.find` where the app has no policy layer - written against the model's real association
- [ ] **Response exposure**: a diffed `render json:` of a record or relation with no serializer (`render json: @user`, `as_json` / `to_json`) emits every column, `password_digest` and internal fields included - High or Medium by the rubric's column-sensitivity rows, judged by the table's schema; the Fix is the project's serializer with the fields the client reads
- [ ] **Custom / hand-rolled authz**: every action reaches a role or ownership check on a path the request cannot skip - a `before_action` that `return`s without rendering, a guard inside the action that redirects or renders without `return` (`redirect_to` does not halt - the write below it still runs), a check inside one branch of a conditional, or an action added after the filter list all leave it open. Enumerate actions against checks and name the ones with no check. A diffed action that replaces the policy call with a hand-rolled check (Pundit: no `authorize` / `policy_scope` / `skip_authorization` with rationale; CanCanCan: no `load_and_authorize_resource` / `authorize_resource` / `authorize!`, and no `skip_authorize_resource` / `skip_authorization_check` with rationale) files under the High row's missing-authorization item (the policy layer is bypassed); `Authorization:` still records the detected flavor. A surface that does not inherit the policy layer (a token-authenticated API namespace on its own base class) is judged here: ownership scoping on every lookup is its authorization, and an unscoped lookup files as IDOR alone - no combined finding; a controller under the Pundit / CanCanCan base that replaces the policy call is the hand-rolled replacement above.
- [ ] **Authentication skips**: every diffed `skip_before_action` on the authentication callback, and every `allow_unauthenticated_access` (the 8.0 generator's name for the same skip), lists its public actions with `only:` - a bare one opens every action in the controller and its subclasses: with an action among them that needs a signed-in user it files under the Combined-finding rule, and with every action public by design it files Low, defense in depth (the next action added is born public)
- [ ] **Tenant isolation**: scoped at the model layer (`default_scope`, query objects, `acts_as_tenant`), not controller-only

### Step 7 - Input, Mass Assignment, View Escaping

- [ ] **Strong params** explicit allowlist on every diffed `create`/`update`; no `permit!`/`to_unsafe_h`. Ownership FKs (`:user_id`, `:owner_id`, `:tenant_id`, `:account_id`) are never permitted - assigned server-side from `current_user`; other privilege-bearing keys (`:role`, `:admin`, `:approved`) need an admin-only controller + separate policy, or get dropped from permit. An open-hash key (`metadata: {}`) admits every key beneath it - the keys are listed, unless the column is a free-form blob no code reads a key from. On Rails 8.0+ the form is `params.expect`, and a `params.require(...).permit(...)` chain files under the Low row, once - the first chain's `file:line`, the others in its `(also ...)` list: the attack scenario is a scalar where the hash is expected (`?order=x`) raising `NoMethodError`, a 500 where `expect` answers 400, and the Fix converts each chain key by key, an array of hashes or an indexed `*_attributes` hash in its double-bracket form (`items: [[:product_id]]`) - a single bracket under `expect` silently drops the rows
- [ ] **JSON in HTML**: under `load_defaults 8.1` (`escape_json_responses = false`) a `render json:` body no longer escapes `<` / `>` / `&` - one a script tag or `data-*` attribute embeds passes `escape: true`, which restores `<>&` only; template `to_json` still escapes `<>&` but, like that body, not U+2028/9 (`escape_js_separators_in_json = false`), so JSON inlined into a `<script>` goes through `json_escape` on either path; a JSON API response needs neither
- [ ] **`accepts_nested_attributes_for`** limited to expected children; `_destroy: true` only when parent policy authorizes child deletion
- [ ] **File uploads** (`has_one_attached`/`direct_upload`/variants): magic-byte content-type, size limit, user content served from a separate domain or with `Content-Disposition: attachment`, a controller gate before a per-call short-expiry `blob.url(expires_in:)` (blob routes carry no authorization and `urls_expire_in` defaults to nil). Use skill: `rails-active-storage-patterns`
- [ ] **Path traversal**: `File.expand_path` + base-directory containment on user-controlled paths
- [ ] **Shell**: no `system`/backticks/`Open3` with interpolated user input
- [ ] **Views** (server-rendered): audit diffed `.erb`/`.haml`/`.slim` for `<%==`, `!=`, `==` (unanchored - it also appears as `href==x` and `.row == x`), `raw`, `.html_safe`. Use skill: `rails-view-templates` when any template is touched. Slim attributes: bare `class=user_input` evaluates Ruby - quote literals
- [ ] **`sanitize`** requires explicit tag/attribute allowlist - the default list is broader than most features need; the explicit allowlist is the trust boundary
- [ ] **Turbo / ActionCable**: `turbo_stream.append("id", user_input)` (positional content, wrapped `html_safe`) or any `html_safe`/`raw` string is XSS - `html: plain_string` is escaped; use `partial:`. `turbo_stream_from "scope_#{id}"` signs the scope but does not authorize it - `turbo_stream_from` already calls `signed_stream_name`, and `Turbo::StreamsChannel#subscribed` only verifies that signature, so "add a signed stream name" is a no-op fix. The control is the controller rendering the tag only for entitled viewers, and scoping on model objects (`turbo_stream_from current_user, :orders`) rather than a raw id; anything else needs a custom channel with its own `subscribed` check. Use skill: `rails-actioncable-patterns` for new channels and every `turbo_stream_from` scope
- [ ] **Markdown/rich-text**: `Commonmarker`/`Redcarpet`/`Kramdown` output through `sanitize` with allowlist

### Step 8 - Common Rails Surfaces

- [ ] **CSRF**: `protect_from_forgery with: :exception`; `ActionController::API` does not include `RequestForgeryProtection` at all - `protect_from_forgery` is undefined there and raises at load, so an API-only app has no CSRF protection (a controller module, not middleware) and relies on token / JWT auth; `:null_session` applies only to an `ActionController::Base` app serving API endpoints. Flag bare `skip_before_action :verify_authenticity_token`, and a diffed `get` route or `match ... via: :all` whose action writes - GET is never token-checked (High row)
- [ ] **CORS**: `rack-cors` explicit origins; no reflecting or dynamic `origins` block with `credentials: true` (the literal `'*'` plus credentials raises at boot)
- [ ] **Rate limits** (`rate_limit` 7.2+, `scope:` 8.1, or Rack::Attack): on `/login`, `/password`, `/signup`, expensive search - keyed on IP plus the submitted identifier (an IP-only login throttle is bypassed by credential stuffing; Rack::Attack's `req.params` is blind to a JSON body, `rate_limit`'s `by:` reads parsed `params`); the counter store spans processes (`:memory_store` does not); behind a CDN or load balancer with public addresses the IP half is the proxy's unless `config.action_dispatch.trusted_proxies` lists its ranges (`rails-security-patterns`, Rate Limiting)
- [ ] **Open redirect**: `redirect_to params[:return_to]` validated or `allow_other_host: false`; check `config.action_controller.raise_on_open_redirects` (Rails 7.2-8.0: on from `load_defaults 7.0`; deprecated on 8.1+ but still enforced when true) and, on Rails 8.1+, `action_on_open_redirect` (`:raise` from `load_defaults 7.0`; `:log` and `:notify` still redirect) - protection is on when `raise_on_open_redirects` is true, or when `action_on_open_redirect` is `:raise` and `raise_on_open_redirects` is not explicitly false (an explicit false downgrades it to `:log` on 8.1+); that predicate decides the tier. A path-relative target (`redirect_to "orders"`) is appended to the host with no `/` (`http://example.comorders`): it raises under `action_on_path_relative_redirect = :raise` (`load_defaults 8.1`) and whenever open-redirect protection is on, and with both off redirects to that mangled host
- [ ] **Mass assignment via JSON**: strong params in Step 7's form, not `Model.new(JSON.parse(request.raw_post))` or `permit!` / `to_unsafe_h` on a wrapped JSON body (`Model.new(request.raw_post)` itself raises - `raw_post` is a String)
- [ ] **Webhook endpoints**: verify via the provider SDK (`Stripe::Webhook.construct_event`) over hand-rolled HMAC; comparisons use `ActiveSupport::SecurityUtils.secure_compare`, never `==`; enforce timestamp/replay tolerance; read the payload through `request.raw_post` (cached and rewind-safe), never `request.body.read`, which consumes the stream unless something already cached it
- [ ] **Admin/dev mounts**: `Sidekiq::Web`, `Flipper::UI` and other admin engines auth-gated in production (Critical row); mailer previews (`Rails::MailersController`) are routed only when `config.action_mailer.show_previews` is true (default: development only) and then skip the local-request check - a `production.rb` enabling it files with the Medium debug-surface item

### Step 9 - Data Protection

- [ ] PII / sensitive fields encrypted at rest (Active Record Encryption, `encrypts :column`)
- [ ] Custom log lines redact user data (extends `filter_parameters` to manual writes)
- [ ] No sensitive data in URLs - POST body or signed tokens
- [ ] Rails credentials (or `ENV` through a single config object) for third-party keys; per-environment credential files

### Verify Findings (before writing)

Use skill: `review-finding-verify` with this lens's findings, the diff already read, and `base_ref` / `head_ref`. A finding that holds only if a gem or Rails behaves a certain way - a default, a retry rule, a version-gated flag the app's own files do not set, whether or not this skill states it - is settled with Use skill: `rails-gem-source-evidence` before verify rules on it, its block attached to the finding's claim in `findings`, the locked version read from `Gemfile.lock` at `head_ref` (an installed gem at another version is a failed probe). Gem source that atomic read counts as in-tree code for verify, not the out-of-tree package of its `Unverified` rule, and a part it left unread is a construct verify could not read, which its documented-behaviour clause does not settle (the atomic: recall is never the citation); verify rules from there by its own steps, and a row left `Unverified` by an unread part publishes with the atomic's `_(unverified: gem source not read - <reason>)_` group (audit mode, which has no rows, reads the lock at `HEAD` and writes the group on the finding itself). Publish only rows whose Verdict is not `Dropped`, carrying its `Label` and its `Annotation` split into one `_(...)_` group per clause, provenance first (the Location slot's form), and fill the Summary's `Findings verified:` line from its tally in the atomic's Summary form; dropped rows appear only in the tally, never in the body. A finding anchored in an existing file the diff does not touch carries `_(pre-existing)_` even when verify attached no such group (an `Unverified` row carries both groups; an `(absent)` anchor on a path absent at `head_ref` gets no added `_(pre-existing)_` group and keeps the groups verify attached) - without it, reconcile cannot tell a pre-existing finding on an untouched file from one the PR reverted, and an `Addressed` row on it reads `reverted to base state` instead of `fixed on the base branch`. The verify table itself is working material, never a report section - only its labels, annotations and tally reach the report. On round 2+, after verification, re-project the prior report's findings - every tier, the file at the handle's `report_path` - into reconcile's parse shape - one `## High-Impact Findings` section, one `### [Label] file:line` heading per finding from its `Label:` line (the label alone - a trailing `_(carried from round <N>)_` group is re-emitted on the heading as its own group; when the prior report wrote no label, the one its tier maps to in Next Steps) and the `file:line` prefix of its Location line, keeping a `_(pre-existing)_` annotation on the heading (verify's combined `_(pre-existing; newly reachable via ...)_` is written as two groups, `_(pre-existing)_ _(newly reachable via ...)_` - reconcile matches `_(pre-existing)_` exactly), with its `Issue` line written as `Issue:` (the smell) - then Use skill: `review-prior-findings-reconcile` with that projection, the diff, `git diff -M --name-status <base_ref>...<head_ref>`, `head_sha`, `base_ref`, and `git ls-tree -r --name-only <head_sha>` as `head_files`. Its table, note line and tally render as `## Prior Round Reconciliation`; `Still open` and `Needs re-check` rows carry into their prior tier at their prior label with `_(carried from round <N>)_` (`<N>` = the prior report's own `round`) after the Label value and the prior Location annotation kept - the table row and a Next Steps entry are its only other appearances, and a carried finding this round's own pass re-derives publishes once, in the findings sections at this round's tier and label with no carried group and the change noted in the table row's Notes, not twice. A carried finding cites its current `file:line` when the site moved (the table row keeps the prior one verbatim); one this round re-derives went through verify with the rest, one it did not re-derive is not verified and stays out of the tally. A prior label outside `[Must]` / `[Recommend]` stays verbatim in the table and maps before publication: `[Blocker]`, `[High]`, `[Critical]` -> `[Must]`; anything else -> `[Recommend]`; `[Praise]` rows are never carried; the reconciliation table is the one place a label outside `[Must]` / `[Recommend]` is written. Subagent runs skip verification and reconciliation both - the parent verifies and reconciles its own merged set once.

### Step 10 - Write Report

Standalone runs (resolved diff): Use skill: `review-report-writer` with `report_type: review-security` and every field the writer requires - `report_body` (the assembled body), `branch` (the handle's `head_short_name`), `base_ref` / `head_ref` as the handle emitted them, `base_sha` / `head_sha` from the Step 3 round gate, `scope: +sec`, `depth: deep` (this skill always runs full depth; `deep` is its writer value), `stack = ruby-rails` (this plugin's fixed identifier - `stack-detect` emits none), `mode: full`, `round` and `prior_head_sha` from the round gate, and `pr_url` when the request carried a PR/MR URL, else copied from `prior_checkpoint.pr_url` when present. Emit the report body in chat, then the writer's confirmation line. Subagent runs (parent passed pre-read artifacts): skip the writer and return a `Loaded: <atomic skills loaded this run, comma-separated | none>` line, then only `## Findings` with its tier sections and any `out of lens` lines, plus `## Axes Skipped` - no Summary, no Recommendations, no Next Steps, no file - the parent owns the report. (Audit mode skips the writer too and emits the body as the response - see Invocation.) Security-adjacent correctness bugs found en route (a consumed body stream, broken comparisons) stay in the report - they weaken the security posture even when the category is "bug".

## Output Format

The fence below delimits the template for display only - it is not part of the report. Emit `report_body` as raw Markdown so headings, tables, and lists render; never wrap the whole report in a code fence.

Fill rules: `Findings verified:` carries the verify tally on standalone runs and the literal `inline (no diff)` in audit mode (subagent runs emit no Summary). Verify annotations appear on standalone runs only, except `_(unverified: <reason>)_`, which audit mode also writes on a finding resting on code it could not read - a gem's source or code outside the repo; a finding sits in the section matching its severity while its `Label:` line carries the published label, so a `[Recommend]` inside a higher section is correct, not a mismatch to fix; `Overall` counts by section (out-of-lens lines are not counted). `Target:` appears only in audit mode (it replaces writer checkpointing); omit otherwise. **One defect, one finding.** Several checklist rows, or several call sites, that describe one underlying defect file once - at the site where the fix lands, with the other sites named in the Location line after the fix site's `file:line` (`app/a.rb:12 (also app/b.rb:30)`), so the round-2 projection still reads a bare prefix. Genuinely distinct defects at one site, with different fixes, stay separate. Anchor to the narrowest `file:line` the fix touches; a range only when the fix spans contiguous lines. There is no finding count to hit or stay under: file every defect that meets the severity bar and nothing that does not. Two findings are the same defect when one fix removes both; different fixes at one site, or one fix that only masks the second, are two. A pre-existing defect in this lens's category that the reading surfaced in a file the diff does not touch files at its tier, anchored to that file, with verify's `_(pre-existing)_` and label - never moved to Recommendations and never dropped. The reading is the diff plus the base controller, policies, routes, initializers and environment config its checks name - never a repo sweep.

```markdown
## Rails Security Review Summary

- **Stack Detected:** Ruby <version> / Rails <version>
- **Auth:** Devise | JWT | Custom | Hybrid (<flavor> + <flavor>) | None
- **Authorization:** Pundit | CanCanCan | Custom | None
- **Round:** <N>   {round 2+ only}
- **Target:** <surface>   {audit mode only}
- **Overall Posture:** Clean | Issues Found - [<N> Critical / <N> High / <N> Medium / <N> Low]
- **Findings verified:** <per fill rules: `<N> confirmed, <M> reattributed, <U> unverified, <K> dropped{ (<F> false positive, <R> resolved by diff)}` from `review-finding-verify` | inline (no diff)>
- **Notes:** <the Step 2 declared-vs-code divergence, the Step 2 `Authorization: no resource action in the diff` entry, each `verify:` caveat's source, `Step 5 skipped - diff touches no auth code` or `Step 5: no flavor bullet ran` when either applies, each `<path> - absent` audit entry, every entry of the handle's `notes`; omit when none>

[2-3 sentence assessment; call out Rails-specific risks.]

## Findings

### Critical

- **Location:** [file:line - for a combined finding the shared gate's line - the controller's class line when no gate line exists - followed by the actions (`app/controllers/orders_controller.rb:3 #update, #destroy`); for an absent control, the file that should carry it at line 1 (`config/initializers/rack_attack.rb:1 (absent)`; an absent setting inside an existing file: that file's config block line, `(absent)` suffix) - a missing file the PR never had reconciles as `Needs re-check` until the fix creates it (a control the PR deleted anchors at its deleted path's line 1 with the `(absent)` suffix - it reconciles `Obsolete` while the deletion stands, and the round's own full-range pass re-derives the gap), an absent setting in an existing file is read at `head_sha` whether or not the PR touches the file - on an untouched file its `_(pre-existing)_` group only picks the row's note; a fix landing in a new file that is not itself the missing control (a migration) anchors at the line it serves; config or a manifest outside `app/` anchors at its own line; never a bare route] [+ the verify Annotation group(s), provenance first, each its own `_(...)_` - `_(pre-existing)_`, `_(newly reachable via ...)_`, `_(unverified: <reason>)_`, `_(mechanism: <actual>)_` - so an `Unverified` row on an untouched file reads `_(pre-existing)_ _(unverified: <reason>)_`]
- **Label:** [Must] | [Recommend]   {the verified Label; else the severity mapping in Next Steps; a carried finding appends `_(carried from round <N>)_`}
- **Issue:** [Rails terms: "Strong params bypassed via `permit!` in OrdersController#update"]
- **Attack scenario:** [how attacker exploits]
- **Fix:** [Rails remediation with code]

### High

[Same structure]

### Medium

[Same structure]

### Low

[Same structure]

_Omit empty severity sections. If all empty, state "No security issues found."_

## Prior Round Reconciliation

[table, note line and tally from `review-prior-findings-reconcile` - round 2+ standalone runs only; omit the section otherwise]

## Axes Skipped

- <one `- ` bullet per OWASP axis from Step 4 that was skipped, with its reason (`A03 - no dependency change in the diff`); a skipped Step 5 is a `Notes:` entry, not an axis>   {omit the section when every axis ran; subagent runs return it after `## Findings` and the parent does not render it}

## Recommendations

[Prioritized hardening]

## Next Steps

1. **[Implement]** [Must] file:line - [one-line action]
2. **[Delegate]** [Recommend] [scope: dependencies] - [one-line action]

`[Implement]` = localized fix. `[Delegate]` = cross-cutting hardening / dependency upgrade / threat-model. `[scope: <owner>]` names who owns the work - platform, schema, dependencies, infra, load-test, a team - never a lens. `[Implement]` / `[Delegate]` and `[Must]` / `[Recommend]` are independent axes - a `[Delegate]` may carry `[Must]`. Order Must > Recommend. Intent per finding: Critical/High -> [Must]; Medium/Low -> [Recommend]; when the verify pass changed a finding's label, its verified `Label` wins over this mapping. No other label is written. Omit if no issues.
```


**A defect this lens does not own is reported, never dropped.** Another lens's category, a plain correctness bug, or something a gate excluded but the reading surfaced: one `- **out of lens:** file:line - <the defect in one sentence> - owner: <workflow>` line per defect at the end of `## Findings`; owners are `task-rails-review` (correctness, architecture) and the other `/task-rails-review-*` lenses (perf, observability, reliability) - untiered, uncounted in `Overall`, absent from Next Steps; the parent drafts it as a finding. Atomics loaded by any step feed findings into this template; their own output blocks are not emitted. The exception is a defect that makes this lens's own findings unreachable or wrong (a query that always raises, a guard that never runs): that files here at its own severity, because it changes what the rest of the report means.

## Self-Check

- [ ] Step 1: behavioral-principles loaded
- [ ] Steps 2-3 ran (or accepted from parent; audit mode: Step 3 skipped); standalone: `report_type: review-security` passed and the round decided from the handle before the diff was read (or the stop line printed); auth + authz flavor recorded
- [ ] Step 4: OWASP axes walked; skip-reasons stated when an axis didn't apply
- [ ] Step 5: the detected flavor's bullet ran, or `Step 5: no flavor bullet ran` is in Notes; the flavor-independent bullets ran (only when the diff touches auth)
- [ ] Step 6: every diffed action reaches the detected flavor's authorization check; IDOR + authentication skips + tenant isolation checked
- [ ] Step 7: strong params on every diffed create/update; views audited (skipped for API-only)
- [ ] Step 8-9: CSRF/CORS/admin gating/data protection covered
- [ ] Verify pass ran (inline in audit mode; skipped as subagent - the parent verifies); tally or omission per fill rules; prior findings projected and reconciled on round 2+
- [ ] Step 10: report via `review-report-writer` (subagent: `Loaded:` line and findings returned to parent; audit mode: body emitted as the response); confirmation printed when the writer ran; combined-finding rule applied, every finding has an attack scenario, empty severity sections omitted (`No security issues found.` when all are empty)

## Avoid

- Vulnerabilities without an attack scenario
- Generic security advice when a Rails idiom applies
- `permit!`/`to_unsafe_h` as a fix for `ParameterMissing`
- Disabling `verify_authorized` instead of adding the missing call
