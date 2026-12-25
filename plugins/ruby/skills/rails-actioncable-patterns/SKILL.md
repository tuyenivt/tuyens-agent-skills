---
name: rails-actioncable-patterns
description: "ActionCable Rails 8.1+ - channel auth, subscription authz (IDOR), turbo_stream_from scope, Redis/Solid Cable adapters, fan-out, channel tests."
metadata:
  category: backend
  tags: [ruby, rails, actioncable, websocket, hotwire, turbo]
user-invocable: false
---

> Load `Use skill: stack-detect` first for framework and version. The broadcast adapter and Hotwire usage are not stack-detect fields - read them here from `config/cable.yml` and the Gemfile, unless the project declares them under `## Tech Stack`. `allowed_request_origins` lives in `config/environments/production.rb`; outside the read set, `Request origins` is `not in evidence` plus that file.

## When to Use

- Adding a channel or `turbo_stream_from` subscription
- Reviewing channel authentication and subscription authorization
- Choosing the broadcast adapter (Redis vs Solid Cable vs async)
- Diagnosing slow broadcasts, fan-out spikes, or IDOR over WebSocket
- Testing channels and broadcasts

## Rules

- `identified_by :current_user` in `ApplicationCable::Connection`; `reject_unauthorized_connection` on missing/invalid identity. Anonymous capability access (an emailed tracking link, no session) adds a second identifier rather than weakening the first: `identified_by :current_user, :verified_resource`, `connect` sets whichever the request carries and rejects when neither verifies, and the resource identifier comes from a signed, expiring token (`find_signed` - the non-bang form returns nil on a bad or expired token, so the reject branch runs) - never a raw id. A stream signed-out visitors may read needs no identity: `connect` leaves `current_user` nil rather than rejecting, and every non-public custom channel rejects a nil user in `subscribed`
- Every channel `subscribed` authorizes the requested resource - never `stream_from` a client-supplied identifier without an ownership check
- `turbo_stream_from` scope is a capability; pass model objects, not public IDs. Per-user data: `turbo_stream_from current_user, :orders`. Shared resources: `turbo_stream_from project, :comments` - authorization is the controller only rendering the tag for permitted viewers
- Keep `allowed_request_origins` strict in production and never set `disable_request_forgery_protection` - cookie-authenticated connections are Cross-Site WebSocket Hijacking targets otherwise
- Redis or Solid Cable in production (table below); `async` in development, `adapter: test` in test - the broadcast matchers require it
- Broadcast from `after_commit`, not `after_save` - subscribers re-querying mid-broadcast see the pre-commit state otherwise, and a rolled-back write is still announced; a bulk write (`update_all`, `insert_all`, `upsert_all`) runs no callbacks, so its writer broadcasts explicitly, once per stream, after the write, and a bulk loop that does run them does the same with the per-row Turbo broadcasts suppressed - `Model.suppressing_turbo_broadcasts { ... }` around the whole transaction, since `after_commit` fires at commit, and closed before the explicit broadcast
- Fan-out to > 100 *distinct targets* goes through one batched background job that enumerates the targets and broadcasts from the job - calling `broadcast_*_later_to` once per target still loops in the request thread and enqueues N jobs. When every target receives the same payload, the fix is one shared stream scoped to the resource they share (`stream_for warehouse`, authorized in `subscribed`), not batching. One broadcast to a stream many subscribers share is a single publish regardless of subscriber count - that cost is the adapter's, not the request thread's, so viewer count alone never triggers this rule
- Channel actions are RPC over a socket - rate-limit per identity (`connection.connection_identifier`, shared by every socket of one user) and validate params like any HTTP endpoint

## Patterns

### Connection Identification

```ruby
module ApplicationCable
  class Connection < ActionCable::Connection::Base
    identified_by :current_user

    def connect
      self.current_user = User.find_by(id: cookies.encrypted[:user_id]) || reject_unauthorized_connection
    end
  end
end
```

For JWT/API apps, carry the token in the `Sec-WebSocket-Protocol` subprotocol header (`consumer.addSubProtocol(token)` client-side; in `connect`, split the header on `,`, strip each entry, and take the one that is neither `actioncable-v1-json` nor `actioncable-unsupported`) - headers stay out of access logs. Query params only for short-lived single-use tickets minted per connection, never the long-lived JWT. A mailed capability token lives as long as the link must (`expires_in:` on the signed id); the per-page cable ticket stays short-lived, and an expired identifier is refused on reconnect, not by dropping live sockets. Devise apps can identify via `env["warden"].user`.

### Subscription Authorization (IDOR Prevention)

```ruby
# Bad - trusts client-supplied id
class OrderChannel < ApplicationCable::Channel
  def subscribed
    stream_for Order.find(params[:order_id])
  end
end

# Good - ownership + policy gate
class OrderChannel < ApplicationCable::Channel
  def subscribed
    order = current_user.orders.find_by(id: params[:order_id])
    return reject unless order && OrderPolicy.new(current_user, order).show?

    stream_for order
  end
end
```

Two roles on one resource (owner + support agent): look the record up unscoped (`Order.find_by(id: params[:order_id])`) and let the policy decide (`OrderPolicy.new(current_user, order).show?` covers both) - the owner-scoped lookup above returns nil for the agent and rejects before the policy runs. Both stream `stream_for order`.

Same rule for Turbo Stream scope:

```erb
<%# Bad - every viewer receives the identical signed tag - leaks across tenants %>
<%= turbo_stream_from "orders" %>

<%# Good - per-user, signed by Rails %>
<%= turbo_stream_from current_user, :orders %>
```

`turbo_stream_from` signs the scope so the signature proves the server emitted it - **not** that the current viewer is entitled. Authorization is the scope the controller chooses to render. For a user-owned resource, scope as `[current_user, record]` (and broadcast to the identical array) - including the owner narrows what a leaked tag grants to one user's view of one record. A record its owner and another role both open (an order its customer and an admin view) is a shared resource. For a shared resource (project, team, room), scope as `[record, :collection]` and gate access in the controller/policy before rendering the tag - every holder of the signed tag can read the stream. A singleton scope with no record (admin dashboard, site status) follows the same shared-resource rule: a bare symbol scope is acceptable exactly when the controller renders the tag only to the entitled audience - the audience gate, not the scope name, is the control.

### Broadcast Adapters

| Adapter      | Use when                              | Trade-off                                  |
| ------------ | ------------------------------------- | ------------------------------------------ |
| `redis`      | Production, >1 app process            | Two Redis conns per process (one blocked in SUBSCRIBE, one publishing) - budget `maxclients` accordingly; the generated `cable.yml` default before Rails 8 |
| `solid_cable`| Production, Rails 8 default; the app already runs the Solid stack and poll latency is acceptable | Table-backed (works on MySQL) and polled (`polling_interval`; the generated `cable.yml` sets 0.1s) - delivery is only as fast as the poll; every cable-serving process polls, so give it its own database or budget the connections; `message_retention` (1 day) and `autotrim` bound the table - `rails-solid-stack-patterns` |
| `async`      | Development, single process           | No cross-process broadcast                 |
| `test`       | Test env                              | Records broadcasts (and still delivers in-process, like async); `have_broadcasted_to` requires it and raises under any other adapter |

```yaml
# config/cable.yml
production:
  adapter: redis
  url: <%= ENV.fetch("REDIS_CABLE_URL") %>
  channel_prefix: app_production
```

Use a dedicated Redis instance for ActionCable in high-volume apps - sharing with Sidekiq/cache causes head-of-line blocking.

### Broadcast from `after_commit`

```ruby
class Order < ApplicationRecord
  after_commit -> { broadcast_replace_later_to [user, :orders], target: ActionView::RecordIdentifier.dom_id(self, :card) }, on: :update
end
```

`dom_id` is a view helper - in model context call it module-qualified as above (or `include ActionView::RecordIdentifier`); bare `dom_id` raises NoMethodError.

`after_save` fires inside the transaction; subscribers re-querying see the pre-commit state, and if the transaction rolls back they have already received an update for a write that never happened.

One canonical broadcast source per message: the model `after_commit` (or an explicit service call) owns it - channel actions that also broadcast what the callback already broadcasts double-deliver. Persist in the action, let the callback announce. The stream a page subscribes to and the stream the model broadcasts on must be the same computed name, and the broadcast `target:` must be a DOM id the page renders (`dom_id(record)` on both sides) - a mismatch in either is a numbered finding, since the update is published and never shown.

Presence and typing indicators are ephemeral channel-action broadcasts, not model callbacks: `subscribed` / `appear` increment a Redis counter per `connection_identifier` and a client-scheduled ~30 s `perform("heartbeat")` refreshes its TTL with `EXPIRE` (Action Cable's own 3 s ping never reaches a channel) (`Rails.cache.increment` sets a TTL only on creation, on Redis and Solid Cache alike, so it cannot carry a heartbeat-refreshed TTL; a Redis-free Solid stack keeps a presence row per socket touched on every heartbeat and counts rows younger than the window), `unsubscribed` decrements it and removes it at zero (several tabs share one identifier, so a plain key deleted on one tab's unsubscribe would drop a user with other tabs open), and a late joiner reads the current set on `subscribed`. The roster carries ids and display names only.

### Fan-Out Batching

```ruby
# Bad - blocks the request thread for one publish per follower
followers.find_each { |f| NotificationChannel.broadcast_to(f, payload) }

# Good - one job per event; the job enumerates off the request thread, filtering
# (mutes, prefs) in the query
BroadcastNotificationJob.perform_later(author.id, payload.as_json)   # an Active Job - perform_async exists only on a Sidekiq::Job; JSON-native args, string keys

# BroadcastNotificationJob#perform(author_id, payload)
User.joins(:follows).merge(Follow.where(author_id: author_id, muted: false))
    .find_each { |follower| NotificationChannel.broadcast_to(follower, payload) }
```

Per-identity rate limiting for channel actions. `connection_identifier` is built from the declared `identified_by` values, so every socket for the same user - two tabs, a reconnect - shares one counter. That is the stronger control (a client cannot buy quota by opening more sockets); per-socket limits need a second identifier (`identified_by :current_user, :socket_id`, with `self.socket_id = SecureRandom.uuid` in `connect`) - which also changes the key `ActionCable.server.remote_connections.where` matches on. A minimal fence on any shared cache store (Redis, memcached, Solid Cache - counter keys are tiny):

```ruby
def send_message(data)
  key = "cable:rl:#{connection.connection_identifier}:send_message"
  count = Rails.cache.increment(key, 1, expires_in: 10.seconds)   # the call built-in rate_limit makes; a shared store, never :memory_store
  return transmit({ error: "rate limited" }) if count && count > 20   # nil on :null_store (the test default) or an unreachable Redis; braces required: transmit(data, via:)
  # ... handle the message
end
```

A loop publishing the same payload N times to one stream is a GAP - replace it with one broadcast; a value that changes hundreds of times a minute (a live counter) is coalesced - a short-interval job broadcasts the current value (at most one job in flight per key: `limits_concurrency key: ..., to: 1, on_conflict: :discard` on Solid Queue, enqueued with `set(wait: <interval>)` where the interval outlasts the job's run - the lock holds until the job finishes, so a change landing mid-run is discarded and its value never broadcast otherwise - `rails-solid-stack-patterns`; Enterprise unique jobs or the `sidekiq-unique-jobs` gem on Sidekiq - `rails-sidekiq-patterns`) - rather than broadcast per event.

Non-`later` broadcast helpers render the partial in the caller's thread. Use the `_later_to` variants (`broadcast_replace_later_to`) from model callbacks and request-path code so rendering happens on Active Job; inline variants are fine from jobs, which already run off-thread. The Turbo directive form (`broadcasts_to ->(o) { [o.user, :orders] }`) wires the `later` variants for create and update; removal on destroy stays inline (`broadcast_remove_to` renders nothing).

### Testing

```ruby
RSpec.describe OrderChannel, type: :channel do
  let(:user)  { create(:user) }
  let(:order) { create(:order, user: user) }
  before { stub_connection current_user: user }

  it "subscribes when the user owns the order" do
    subscribe(order_id: order.id)
    expect(subscription).to be_confirmed
    expect(subscription).to have_stream_for(order)
  end

  it "rejects when the order belongs to someone else" do
    subscribe(order_id: create(:order).id)
    expect(subscription).to be_rejected
  end
end

# From a model/service spec. Pass the computed stream-name string (a Symbol also works) - a
# record or array target without `.from_channel(...)` raises "Broadcasting channel can't be
# inferred", and from_channel(Turbo::StreamsChannel) is wrong for Turbo streams anyway, because
# broadcasting_for prefixes the channel name. perform_enqueued_jobs runs the _later_to render job -
# it needs ActiveJob::TestHelper (rspec-rails 8.0.5+ includes it in every typed Rails group; below that,
# and in an untyped service spec, add config.include ActiveJob::TestHelper) and the :test queue adapter.
# An inline broadcast_to needs no perform_enqueued_jobs; match the payload with .with(a_hash_including("status" => "paid")) - the matcher compares with indifferent access, so symbol keys match too.
it "broadcasts the updated card" do
  expect { perform_enqueued_jobs { order.update!(status: :paid) } }
    .to have_broadcasted_to("#{order.user.to_gid_param}:orders")
end
```

`turbo_stream_from` subscriptions ride `Turbo::StreamsChannel` - there is no custom channel to spec; the broadcast assertion plus a request/system test covering the rendered `turbo_stream_from` tag is full coverage. For Turbo Stream HTTP-side assertions (`text/vnd.turbo-stream.html`), see `rails-testing-patterns`. A Minitest suite uses `ActionCable::Channel::TestCase` (`stub_connection`, `subscribe`, `assert subscription.confirmed?` / `rejected?`, `assert_has_stream_for`), `ActionCable::Connection::TestCase` (`assert_reject_connection { connect }`) and `assert_broadcast_on` / `assert_broadcasts`.

## Output Format

In review or diagnosis mode, numbered findings precede the blocks, each citing the violated rule or pattern and `file:line`; the consuming workflow owns the finding envelope, and invoked standalone, order `[Must]` first and label each finding `[Must]` when it risks incorrect behaviour, data loss, or a security hole, `[Recommend]` otherwise.

Every block field holds the corrected value, except a field the reviewed code violates: it holds `<observed> - GAP -> <corrected>` (`none - GAP -> <corrected>` when the code has nothing there), and when the enum value that matches already carries a `GAP`, `FIX` or `BLOCKER` marker in any spelling (` - GAP`, `(GAP)`, `(FIX)`, `(BLOCKER)`, a trailing parenthetical included), that value is the observed half and ` -> <corrected>` follows it. The marker applies to every field, whether or not its enum lists a `GAP` value; a field whose value is several named or `+`-joined parts marks only the violated part.

A violation that belongs to no block - process or deploy config, a schema defect, a sibling skill's concern, a bug seen in passing - is a numbered finding with no block, naming the file and, for a sibling's concern, the owning skill. A violation whose block unit the code lacks (no client class, no transaction, no channel class) gets a block for the unit the fix introduces, its name suffixed `(proposed)`, every field the corrected value with no GAP marker (the finding carries the violation). When the request's premise or a document contradicts the code or schema, the code wins: say so in a finding and proceed on what the code shows.

A request to add code, or to change code the request does not ask you to judge, is build mode: every block field holds the corrected value and no GAP marker (an enum value's own marker is dropped), and a pre-existing violation the change touches is still a numbered finding, placed and labelled as in review mode. A request that names existing code to assess is review mode, and one that reports a symptom or incident in it is diagnosis mode, which follows the review-mode rules; both hold even when the request also asks for the fix.

`Broadcast adapter` names the production adapter; a test environment on anything but `test` is a numbered finding. Emit one block per channel in scope - the ones the request names, adds or changes, plus any other the same fault governs - and one per stream when streams on the same channel differ in scope or hook (an account balance stream and a global entries stream are two blocks); a channel a finding removes gets no block. Pure `turbo_stream_from` flows have no custom channel: write `Channel: Turbo::StreamsChannel (turbo_stream_from)` and pick the signed-scope authorization value, or `none needed - public stream` for a stream signed-out visitors may read; when the controller rendering the tag is outside the read set, `Authorization in subscribed` is `not in evidence` plus the controller file. Connection-wide fields (`Identified by`, `Broadcast adapter`, `Request origins`) repeat in every block; the finding behind a connection-wide GAP is written once. An existing policy that cannot express the ownership rule (an admin-only `show?`) is a numbered finding owned by `rails-security-patterns`.

```
Channel: <name | Turbo::StreamsChannel (turbo_stream_from)>

Identified by: <current_user | current_user or nil (public streams; non-public custom channels reject nil) | current_user, no reject on a missing user - GAP | session token | unsigned cookie or request-param id - GAP (`cookies[:user_id]`, `request.params[:user_id]`, forgeable) | resource identifier from a raw id - GAP | JWT (transport) + the identifier it resolves to | signed resource ticket (anonymous) | not in evidence - list every identifier the Connection declares, joined with +>

Stream scope: <per-user | per-tenant | per-resource | global - reason (a reason is required; a global stream carrying per-user data is a GAP)>

Authorization in subscribed: <Yes - policy/ownership check | Yes - audience gate (a shared stream its entitled roles read - every signed-in user, or admins only; the check is the role, not a record) | fixed at connect (the identifier is the resource) | Signed scope + controller gate (turbo_stream_from) | Signed scope, controller gate missing - GAP | none needed - public stream (signed-out visitors may read it) | not in evidence - <controller file rendering the tag> | No - GAP>

Authorization in actions: <per-action check + rate limit | per-action check, no rate limit - GAP | no receiving actions | No - GAP>

Broadcast adapter: <redis | solid_cable | async | not in evidence>

Request origins: <allowed_request_origins strict, forgery protection on | unset - same-origin only, plus localhost in development (framework default, compliant; a stated client on another origin makes it a GAP -> allowed_request_origins strict) | allowed_request_origins permissive - GAP | disable_request_forgery_protection - GAP | not in evidence>

Broadcast hook: <after_commit (later) | after_commit enqueuing a broadcasting job (the job broadcasts inline) | after_commit (inline render from a model callback) - GAP | after_commit (inline, hash payload - nothing rendered) | service explicit (later, or inline from a job) | service explicit (inline, hash payload - nothing rendered) | service explicit (inline render, request path) - GAP | broadcasts directive | channel action broadcasting an ephemeral event (typing, presence) | channel action broadcasting persisted data, callback present or not - GAP (persist in the action, announce from after_commit) | after_save - GAP | not in evidence - the broadcaster is outside the read set>

Fan-out volume: <distinct targets per event - batched job | <= 100 distinct targets, one broadcast each from the caller, inline or later (a per-user or per-record stream is one target) | > 100 distinct targets, one broadcast each from the caller, inline or later - GAP | same payload published N times to one stream - GAP (one broadcast) | one broadcast per row of a bulk write to one stream - GAP (suppress, then one broadcast) | single shared stream (subscriber count is not fan-out; a shared stream carrying per-user data is an authorization GAP, not a cost) | not enumerable from the reviewed files | not in evidence>

Tests: <channel spec | channel spec, no rejection case - GAP | broadcast assertion | broadcast assertion + request/system test (turbo_stream_from flows - full coverage) | channel spec + broadcast assertion | not in evidence - specs outside the read set | none - GAP>
```

## Avoid

- A channel action that re-broadcasts what the model callback already announces - double delivery
