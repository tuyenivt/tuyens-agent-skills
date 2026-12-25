---
name: rails-http-client-patterns
description: "Rails HTTP clients with Faraday + Retriable: timeouts, idempotent retries, domain error taxonomy, circuit breakers, WebMock/VCR."
metadata:
  category: backend
  tags: [ruby, rails, faraday, retriable, http, integration]
user-invocable: false
---

## When to Use

- Building a client wrapper for a third-party API
- Adding retries / backoff to an existing integration
- Diagnosing flaky calls, timeout creep, retry storms
- Deciding what to retry, surface as permanent, or push to Sidekiq

Scoped to **Faraday 2+ / Retriable**. For `httpx` / `http.rb` / raw `Net::HTTP`, adapt the principles; code shapes assume Faraday.

## Rules

- Every outbound call has explicit `open_timeout` and `timeout`.
- Credentials travel in headers, never query strings - URLs land in logs, audit rows, and proxies.
- Retry idempotent verbs (`GET HEAD PUT DELETE`) by default; retry `POST` only when `Idempotency-Key` is present.
- Bounded in-process retry: <=3 attempts, exponential backoff with jitter. Long waits live in Sidekiq.
- Every external call goes through a client class - never `Faraday.get` from services or controllers.
- No outbound call inside an open `ActiveRecord::Base.transaction`. It pins a DB connection for the round trip (a slow upstream then exhausts the pool, not just the thread pool), and it inverts failure: the remote side has already acted when the local rollback undoes the row that recorded it. Call before the transaction (with an idempotency key - a crash between the call and the commit is `rails-service-objects`' reconciliation job), or after commit.
- Translate transport / HTTP errors into a domain taxonomy at the client boundary. Callers rescue domain errors only.
- No live HTTP in CI - stub at the boundary (WebMock or VCR), not both in one spec file.

## Patterns

### Client Class

```ruby
# app/clients/shipper_client.rb
class ShipperClient
  Error           = Class.new(StandardError)
  TransientError  = Class.new(Error)        # safe to retry
  PermanentError  = Class.new(Error)        # do not retry
  AuthError       = Class.new(PermanentError)
  NotFoundError   = Class.new(PermanentError)
  ValidationError = Class.new(PermanentError)
  ConflictError   = Class.new(PermanentError)   # 412 / 423: permanent for this attempt; the caller re-reads state and may retry once

  # Carries the header as data, not prose - sidekiq_retry_in reads exception.retry_after
  class RateLimitError < TransientError
    attr_reader :retry_after
    def initialize(message = nil, retry_after: nil)
      super(message)
      @retry_after = retry_after
    end
  end

  def initialize(token: ENV.fetch("SHIPPER_TOKEN"), connection: nil)
    @connection = connection || build_connection(token)
  end

  def create_shipment(order_id:, idempotency_key:)
    response = @connection.post("shipments") do |req|
      req.headers["Idempotency-Key"] = idempotency_key
      req.body = { order_id: order_id }
    end
    response.body.is_a?(Hash) ? response.body : raise(TransientError, "non-JSON 2xx")   # a captive portal or WAF page: :json skipped it
  rescue Faraday::ConnectionFailed, Faraday::TimeoutError, Faraday::SSLError => e
    raise TransientError, e.message
  rescue Faraday::ClientError => e
    raise translate(e)
  rescue Faraday::ServerError => e
    raise TransientError, e.message
  rescue Faraday::ParsingError => e        # :raise_error sits above :json, so a 5xx HTML page labelled JSON lands here
    raise((e.response_status.to_i >= 500 || [408, 425, 429].include?(e.response_status)) ? TransientError : PermanentError, e.message)
    # response_status is nil before Faraday 2.7.7 - every parse failure is PermanentError there
  rescue Faraday::Error => e
    raise PermanentError, e.message          # catch-all: nothing leaves untranslated
  end

  private

  def build_connection(token)
    Faraday.new(url: "https://api.shipper.com/v1/") do |f|
      f.request  :json
      f.request  :authorization, "Bearer", token
      f.response :raise_error
      f.response :json, content_type: /\bjson$/
      f.request  :instrumentation          # the subscriber under Logging; :logger prints the full URL and, by default, the Authorization header
      f.options.open_timeout = 2
      f.options.timeout      = 5
      f.adapter Faraday.default_adapter
    end
  end

  def translate(error)
    case error.response_status
    when 401, 403 then AuthError.new("auth failed")
    when 404      then NotFoundError.new("not found")
    # `[]` not `dig`: Faraday::Utils::Headers is case-insensitive through #[] on every
    # 2.x; `dig` only became so in Faraday 2.9.1 (plain Hash#dig on 2.0-2.9.0: nil when the stored casing differs from the key).
    when 408, 425, 429 then RateLimitError.new("rate limited",
                                               retry_after: retry_after_seconds(error.response_headers&.[]("retry-after")))
    # A 409 answering a keyed request is the in-flight duplicate (Stripe sends it without Retry-After): retry it,
    # nil retry_after -> computed backoff. error.response[:request][:headers] is a Faraday::Utils::Headers (case-insensitive).
    when 409 then if error.response&.dig(:request, :headers)&.[]("Idempotency-Key")
                    RateLimitError.new("in-flight duplicate, retry",
                                       retry_after: retry_after_seconds(error.response_headers&.[]("retry-after")))
                  else
                    PermanentError.new("conflict")
                  end
    when 412, 423 then ConflictError.new("precondition failed, re-read state")
    when 422      then ValidationError.new(error.response_body.to_s)
    else               PermanentError.new("rejected: #{error.response_status}")
    end
  end

  # Retry-After is delay-seconds or an HTTP-date; "<date>".to_f is 0.0 and truthy, which
  # would re-fire the job immediately - anything unparseable becomes nil so the reader's fallback applies
  def retry_after_seconds(value)
    return nil if value.blank?
    secs = Float(value, exception: false) || (Time.httpdate(value) - Time.now rescue nil)
    secs&.positive? ? secs : nil     # a past HTTP-date or clock skew yields a negative Float, which is truthy
  end
end
```

A 2xx whose `Content-Type` is not JSON (a captive portal, a WAF page) passes `:raise_error` and skips `:json`, so `response.body` is a `String`: the client checks the type it promised and raises `TransientError`, as `create_shipment` does, instead of handing HTML to the caller.

Expiring tokens (OAuth, 12h bearers): the client owns the refresh - cache the token in `Rails.cache` (TTL slightly under its lifetime, shared so every process and pod refreshes once, not once per worker), and on 401 refresh once and retry once before raising `AuthError`. A 401 is only *permanent* after a fresh token also failed.

One client serving both web and Sidekiq callers keeps the connection default at the web budget and overrides per call (`req.options.timeout = 15`) on job-path operations - don't build two clients.

Callers consume domain errors only:

```ruby
# Result: the project's success/failure value object (rails-service-objects)
class FulfillOrder
  def initialize(order) = @order = order

  def call
    payload = ShipperClient.new.create_shipment(order_id: @order.id,
                                                idempotency_key: "fulfill-#{@order.id}-#{@order.fulfillment_attempt}")
    Result.success(payload)
  rescue ShipperClient::PermanentError => e
    Result.failure([e.message], code: :shipper_rejected)
  rescue ShipperClient::TransientError
    raise  # let Sidekiq retry
  end
end
```

Rescuing `Faraday::Error` in a service couples business logic to the transport. The Transient/Permanent split is the contract: Sidekiq retries transient; permanent becomes a 4xx via `Result.failure`. For full translation patterns, see `rails-exception-handling`.

### Timeouts

| Timeout        | Default  | Recommended | Notes                                              |
| -------------- | -------- | ----------- | -------------------------------------------------- |
| `open_timeout` | 60s (net_http) | 1-2s  | TCP connect + TLS - slow connect signals dead host |
| `timeout`      | 60s (net_http) | 3-10s | Faraday resolves it as `read_timeout \|\| timeout` (likewise write, and connect when `open_timeout` is unset), so it bounds each socket operation, **not** the whole call |

The Recommended column is a starting range, not a limit. Derive `timeout` per dependency: above its p99 for a *successful* call (a payment authorization legitimately runs for seconds; a timeout below that fails real transactions and leaves their outcome unknown) and below what the caller has left - the request budget on the web path, the job's runtime budget in a job. When no value satisfies both, the call does not belong on that path.

Faraday sets no timeout of its own; the adapter's default applies, and `net_http` (the default adapter) uses 60s for open, read and write. So "no timeout configured" means 60s per operation, not infinite - and because `timeout` is per-read, a response that drips bytes can outlive it many times over. A true wall-clock cap needs `rack-timeout` on the web path or an explicit deadline around the call.

Web request path: attempts x (`open_timeout` + `timeout`) plus backoff is the minimum budget (`timeout` is per socket read, so a dripping response runs past it), and it stays under the request timeout - `max: 2` with `open_timeout 2` / `timeout 5` is 21 s plus backoff, so a web-path call gets one attempt or shorter timeouts; push longer work to Sidekiq. Sidekiq path: 10-30s is fine *when nothing downstream is waiting* - but a client called from a bounded worker pool during a multi-minute brownout should keep the web-path tightness, because per-thread stall time is what exhausts the pool. Size it against the pool, then let the circuit breaker carry the rest.

### Middleware Order

Request middleware runs top-down, response bottom-up (last-registered response middleware runs first). Common breakages:

- Registering `:json` (response) before `:raise_error` -> `raise_error` runs first and the raised error carries an unparsed body. Register `:raise_error` above `:json`, as in the client above.
- Registering `:retry` *above* `:raise_error` -> `raise_error` converts the 5xx before `:retry` can see it, so every `retry_statuses` entry is dead. `:retry` must sit closer to the adapter than `:raise_error`. This is the ordering footgun that silently disables the retry config below.
- `:json` (request) skips `JSON.generate` for a `String` body but still sets `Content-Type: application/json` - so a pre-serialized string is sent as-is, and a non-JSON string is silently mislabelled. Pass hashes.
- `:logger` in production -> its request line prints the full URL (query-string tokens included), its default `headers: true` prints the `Authorization` bearer token, and `bodies: true` leaks payload PII; log through the instrumentation subscriber instead.

### Retry Strategy

Retry lives in the separate `faraday-retry` gem since Faraday 2.0 (`gem "faraday-retry"` + `require "faraday/retry"`); without it `f.request :retry` raises `:retry is not registered`. Register it *below* `:raise_error` in the connection block so it sees raw statuses:

```ruby
f.response :raise_error
f.request :retry,
  max: 2, interval: 0.5, interval_randomness: 0.5, backoff_factor: 2,
  max_interval:   2,
  methods:        %i[get head put delete],
  retry_statuses: [408, 425, 429, 500, 502, 503, 504],
  exceptions:     [Faraday::ConnectionFailed, Faraday::TimeoutError, Faraday::RetriableResponse],
  retry_if:       ->(env, _) { env.request_headers["Idempotency-Key"].present? }   # OR-ed with methods:, so a keyed POST retries
```

`exceptions:` **replaces** the gem's default list rather than adding to it, and `Faraday::RetriableResponse` must stay in it: that is the class faraday-retry raises internally to signal a `retry_statuses` hit, and it converts it back to a response only in its own rescue. Omit it and a 429 or 503 escapes the middleware as `Faraday::RetriableResponse`, which the `ClientError`/`ServerError` rescues skip and the `Faraday::Error` catch-all turns into `PermanentError` - Sidekiq then stops retrying a retryable status.

`retry_if` opts `POST` back in only when `Idempotency-Key` is present - required for Stripe-style APIs. A vendor with no idempotency key gets no automatic `POST` retry at any layer: the job's re-attempt reads back by the reference the first attempt sent and re-sends only when nothing is found. `max:` counts retries, not attempts (`max: 2` is three attempts).

Hard quotas (60/min per token) need proactive throttling before any retry logic: a Redis token bucket shared by every process (`rails-work-splitter-patterns`) or a low-concurrency queue, sized per key at the documented quota minus every other consumer's share (a nightly sync on the same key counts). `Retry-After` on 429: faraday-retry sleeps the header value in-process, capped by `max_interval` (default `Float::MAX` - set it, or a Puma thread sleeps for minutes). Past the cap it stops retrying and returns the 429, which `:raise_error` and `translate` then turn into `RateLimitError` for Sidekiq to reschedule. Make the seconds machine-readable - `translate` parses the header into the error (`RateLimitError.new(retry_after: ...)`), and `sidekiq_retry_in` returns the header's delay plus its own random term, `((exception.respond_to?(:retry_after) && exception.retry_after) || 60 * (count + 1)) + rand(60)` (Sidekiq adds its own `rand(10 * (count + 1))` to any returned delay - under 10 s on a first retry, too narrow for jobs released by one reset, so the block's own term widens it). The header is often absent, so the reader falls back rather than trusting it, as `rails-sidekiq-patterns` does - a bare `exception.retry_after` raises `NoMethodError` for every other `TransientError`, and Sidekiq then logs the handler failure and uses its default backoff. On an Active Job class `retry_on`'s `wait:` proc receives only the execution count, so the header is honoured with `rescue_from(ShipperClient::RateLimitError) { |e| executions < 8 ? retry_job(wait: (e.retry_after || 60) + rand(60)) : raise(e) }`. Reactive 429 handling alone herds.

| Layer             | Count | Backoff       | When                                            |
| ----------------- | ----- | ------------- | ----------------------------------------------- |
| Faraday `:retry`  | `max:` 1-2 (2-3 attempts) | <5s total | Transient blips during one request         |
| Retriable wrapper | 2-3   | <5s web, <30s job | Non-Faraday clients / SDK calls: `Retriable.retriable(tries: 3, base_interval: 0.5, multiplier: 2, on: [Sdk::TimeoutError, Sdk::ServerError]) { sdk.call }` - `on:` names the SDK's own transient classes |
| Sidekiq retry     | 5-25  | minutes (5) to about 20 days (25) | Anything that needs to wait out an outage       |
| Don't retry       | -     | -             | 4xx outside the retryable set (408, 425, 429; a 409 answering a keyed request; a 401 once after a token refresh; 412 / 423 after re-reading state); POST without key |

Stacking all three compounds wait time unpredictably. Inside a Sidekiq job, prefer Sidekiq's retry over wrapping in Retriable.

### Circuit Breaker

In-process retries during a sustained outage make the outage worse. Trip after N consecutive failures and short-circuit:

```ruby
require "stoplight"   # keyword form, Stoplight 5+; 6.0 removed the older .with_threshold(5).with_cool_off_time(60) chain, and every call for one name passes identical settings

def create_shipment(order_id:, idempotency_key:)
  Stoplight("shipper.create_shipment", threshold: 5, cool_off_time: 60,
            skipped_errors: [PermanentError]).run do        # translated 4xx must not count as failures
    post_shipment(order_id:, idempotency_key:)              # create_shipment's translating body from the Client Class pattern, extracted - Stoplight sees Transient/PermanentError, never raw Faraday errors
  end
rescue Stoplight::Error::RedLight
  raise TransientError, "shipper circuit open"   # keep an open circuit inside the taxonomy
end
```

Without that rescue (or a fallback) an open circuit raises `Stoplight::Error::RedLight`, a class outside the taxonomy that callers rescuing `TransientError`/`PermanentError` will not catch. The translation runs *inside* the `run` block (wrap the translating method, not the bare `@connection.post`), so nothing leaves untranslated and `skipped_errors:` can name the permanent side - Stoplight counts every `StandardError` otherwise, and five bad payloads open the circuit.

Any one of these warrants a breaker: the call is synchronous on the request path (outages cascade into Puma worker exhaustion); volume is above 10 req/s sustained; the upstream has documented SLOs; or a hard quota is shared with a batch consumer. With none of them - low-volume background work against one upstream - the slot is `none (justified)`, naming what is absent. A job whose hosts are rows it iterates (per-tenant endpoints, a table of webhook URLs), scheduled sweep or event fan-out alike, takes none either: a dead host costs a full timeout on every run, so the failure is recorded on the host's row (`unreachable_until`, backed off) and the job skips a host inside that window - state the job already reads, where a light's default in-memory store is per process and gone on every deploy. A fixed handful of upstreams with a client each is judged by the four conditions above.

Two decisions the breaker forces on the caller:

- **Open-circuit fallback** - decide fail-open vs fail-closed per call site: serve a cached/last-known value (rate quotes, display data), defer to Sidekiq (notifications), or fail the operation (anything moving money - never default to `0.0`-style sentinel values).
- **Recovery herd** - when the breaker closes after an outage, queued Sidekiq retries plus live traffic fire at once and re-trip the partner's rate limit. Stagger re-entry: jittered `sidekiq_retry_in`, and keep the breaker's threshold low enough to re-open fast if recovery is partial.

### Logging

Boundary calls are the line you grep during incidents. Capture method, host, path (not full URL - tokens hide in query strings), status, duration, request ID:

```ruby
ActiveSupport::Notifications.subscribe("request.faraday") do |_, start, finish, _, env|
  Rails.logger.info(event: "http_client", host: env[:url].host, path: env[:url].path,
                    method: env[:method], status: env[:status],
                    duration_ms: ((finish - start) * 1000).round,
                    request_id: env.request_headers["X-Request-Id"])
end
# Wire on the connection - `f.use :instrumentation` raises; the middleware is
# registered on Faraday::Request, not Faraday::Middleware:
f.request :instrumentation
```

`env.request_headers` holds the *outbound* headers, so `X-Request-Id` is nil unless the client sets it. Propagate it on the way out - `req.headers["X-Request-Id"] = Current.request_id` in the request block - or the field logs empty on every call.

### Webhooks (inbound)

Verify signature **before** parsing the body. Persist `webhook_events(provider, event_id)` with a unique index for replay protection. Respond 200 quickly; dispatch work to Sidekiq. For signature verification, see `rails-security-patterns`.

### Testing

WebMock for client unit specs; VCR for service / request specs. One per spec file - mixing cassettes and ad-hoc stubs is confusing. In a suite review each of these is a finding: `allow_any_instance_of(Client)` or an `instance_double` of the client in a request spec (stub the HTTP boundary instead); `match_requests_on` without `:body` for a keyed POST (cassette drift); `allow_http_connections_when_no_cassette`; a cassette holding unfiltered credentials.

```ruby
# WebMock - client unit
RSpec.describe ShipperClient do
  it "raises RateLimitError on 429" do
    stub_request(:post, /shipper.com/).to_return(status: 429)
    expect { described_class.new(token: "test-token").create_shipment(order_id: 7, idempotency_key: "k") }   # ENV.fetch would raise in CI
      .to raise_error(ShipperClient::RateLimitError)
  end
end

# VCR - service-level
VCR.configure do |c|
  c.cassette_library_dir = "spec/cassettes"
  c.hook_into :webmock                     # without it use_cassette records nothing and the call goes live
  c.filter_sensitive_data("<SHIPPER_TOKEN>") { ENV["SHIPPER_TOKEN"] }
  c.filter_sensitive_data("<IDEMPOTENCY_KEY>") { |i| i.request.headers["Idempotency-Key"]&.first }
end
```

## Output Format

In review or diagnosis mode, numbered findings precede the blocks, each citing the violated rule or pattern and `file:line`; the consuming workflow owns the finding envelope, and invoked standalone, order `[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss, or a security hole, `[Recommend]` otherwise.

Every block field holds the corrected value, except a field the reviewed code violates: it holds `<observed> - GAP -> <corrected>` (`none - GAP -> <corrected>` when the code has nothing there), and when the enum value that matches already carries a `GAP`, `FIX` or `BLOCKER` marker in any spelling (` - GAP`, `(GAP)`, `(FIX)`, `(BLOCKER)`, a trailing parenthetical included), that value is the observed half and ` -> <corrected>` follows it. The marker applies to every field, whether or not its enum lists a `GAP` value; a field whose value is several named or `+`-joined parts marks only the violated part.

A violation that belongs to no block - process or deploy config, a schema defect, a sibling skill's concern, a bug seen in passing - is a numbered finding with no block, naming the file and, for a sibling's concern, the owning skill. A violation whose block unit the code lacks (no client class, no transaction, no channel class) gets a block for the unit the fix introduces, its name suffixed `(proposed)`, every field the corrected value with no GAP marker (the finding carries the violation). When the request's premise or a document contradicts the code or schema, the code wins: say so in a finding and proceed on what the code shows.

A request to add code, or to change code the request does not ask you to judge, is build mode: every block field holds the corrected value and no GAP marker (an enum value's own marker is dropped), and a pre-existing violation the change touches is still a numbered finding, placed and labelled as in review mode. A request that names existing code to assess is review mode, and one that reports a symptom or incident in it is diagnosis mode, which follows the review-mode rules; both hold even when the request also asks for the fix.

One block per client class; when methods or caller paths differ in retry or breaker posture, `Retry:` and `Circuit breaker:` name each. A vendor SDK client (Stripe) fills `Base URL:` and `Timeouts:` from the SDK's configuration and `n/a` where the SDK owns them. A call site that bypasses the client class (`Faraday.get` in a service, an SDK called from a service while the client exists) is a finding against Rule 5.

The job backend comes from the Gemfile (`sidekiq` or `solid_queue`), not from stack-detect. An Active Job class (`ApplicationJob`, any backend) retries through `retry_on` / `discard_on` and enqueues with `perform_later`; a `Sidekiq::Job` retries through `sidekiq_options retry:` + `sidekiq_retry_in` and enqueues with `perform_async`. A value named for Sidekiq (`sidekiq only`) takes the channel of whichever backend runs the job. A `rescue` inside `perform` for a class the retry channel owns wins and silently disables that retry - one channel per class.

```
Client: {ClassName}

Base URL: {url}

Auth: {Bearer | API key header | OAuth (refresh: cached TTL + once-on-401) | OAuth token with no refresh - GAP | credentials in query string - GAP | none - public endpoint (cite the doc) or trusted network (say which) | none - GAP (neither documented)}

Timeouts: open={Ns}, read={Ns} (+ per-call overrides for job-path ops); wall-clock cap: {rack-timeout | explicit deadline | none - a slow-drip response is unbounded}

Called inside a transaction: {No | Yes - BLOCKER, name the transaction | not in evidence - callers outside the read set}

Retry: {faraday | retriable | sidekiq only (job path, stated) | none | hand-rolled rescue/retry loop - GAP | stacked - GAP | gem absent - GAP} (one entry per method or caller path when they differ: `charge: faraday ...; capture: sidekiq only`, `web: none; job: sidekiq only`; `none` is a call nothing re-attempts - a one-attempt web path, a sweep its schedule re-runs), max={N | n/a}, backoff={strategy | n/a}, order={:retry below :raise_error | above - dead (GAP) | :retry with no :raise_error - retry_statuses honoured, the exhausted status returns as a plain response (GAP when the caller does not branch on it) | n/a}

Rate budget: {none | Redis token bucket shared across processes | low-concurrency queue | n/a - no hard quota}

Idempotency: {how POST/PATCH replay safety is achieved; the key's derivation is `rails-service-objects`' rule}

Error taxonomy: {domain error classes}

Circuit breaker: {none (justified) | Stoplight threshold/cool-off; skipped errors: permanent 4xx | all StandardError counted - GAP; open-circuit fallback per call site | gem absent - GAP}

Logging: {instrumentation subscriber - host, path, status, duration, request id; bodies off | instrumentation subscriber, request id not propagated outbound - GAP | :logger middleware - full URL and Authorization header in logs (GAP) | bodies: true - GAP | a credential or token in a log line - GAP | none - GAP}

Tests: {WebMock unit | VCR cassettes | both - file paths | none or live HTTP - GAP (spec/ read, nothing stubs the host) | not in evidence (spec/ outside the read set)}
```

## Avoid

- Stacking retry layers (Faraday + Retriable + Sidekiq) - wait times compound unpredictably
- Circuit breakers on every integration - a low-volume background call to one upstream needs none
- Retrying a 4xx outside the retryable set (408, 425, 429, and the conditional 409 / 401 / 412 / 423 cases)
